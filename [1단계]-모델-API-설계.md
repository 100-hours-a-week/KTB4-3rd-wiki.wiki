# [1단계] 모델 API 설계

## 목차

- [1. API 엔드포인트 목록 및 기능](#1-api-엔드포인트-목록-및-기능)
- [2. API 입/출력 명세](#2-api-입출력-명세)
- [3. API 역할 및 연동 관계](#3-api-역할-및-연동-관계)
- [4. API 호출 및 응답 예시](#4-api-호출-및-응답-예시)

---

## 1. API 엔드포인트 목록 및 기능


| Method | 엔드포인트         | 기능 설명     |
| ------ | ------------- | --------- |
| POST   | `/taxi_meter` | 미터기       |
| POST   | `/receipt`    | 영수증       |
| POST   | `/congestion-analyses`   | 혼잡도 분석 (AI 제공, Spring 호출) |


---

## 2. API 입/출력 명세

### 미터기 입력스키마

```python
from pydantic import BaseModel
class TaxiMeterRequest(BaseModel):
    image_URL: str # 미터기 사진 URL
    ride_channel_id: str # 동승 채널 ID

```

### 영수증 입력스키마
```python
from pydantic import BaseModel
class ReceiptRequest(BaseModel):
    ride_channel_id: str # 동승 채널 ID
    image_URL: str # 영수증 사진 URL

```

### 혼잡도 입력스키마

```python
from typing import Annotated, Literal
from pydantic import BaseModel, Field, StringConstraints, model_validator


class CongestionSignal(BaseModel):
    kind: Literal["POST", "COMMENT"]
    signal_id: int = Field(gt=0)
    post_id: int = Field(gt=0)
    author_key: str
    created_at: str
    content: str = Field(min_length=1, max_length=500)

    @model_validator(mode="after")
    def check_parent(self):
        if self.kind == "POST" and self.post_id != self.signal_id:
            raise ValueError("POST는 post_id가 자기 자신이어야 한다")
        if self.kind == "COMMENT" and self.post_id == self.signal_id:
            raise ValueError("COMMENT는 자기 자신을 부모로 가질 수 없다")
        return self


class CongestionSpotInput(BaseModel):
    spot_id: int = Field(gt=0)
    spot_name: str
    signals: list[CongestionSignal]


class CongestionAnalysisRequest(BaseModel):
    request_id: str
    requested_at: str
    spots: list[CongestionSpotInput]
```

### 미터기 출력스키마
```python
from pydantic import BaseModel
class TaxiMeterResponse(BaseModel):
    cost: int # 택시 금액
    success : bool # 성공 여부
```

### 영수증 출력스키마
```python
from pydantic import BaseModel
class ReceiptResponse(BaseModel):
    amount_cost: int # 송금 금액
    transfer_info: str # 이체완료
    sender_name: str # 보낸사람 명
    send_time: str # 보낸 날짜와 시각
    success : bool # 성공 여부
```
### 혼잡도 출력스키마

```python
class CongestionSpotResult(BaseModel):
    spot_id: int = Field(gt=0)
    analysis_status: Literal["SUCCESS", "PARTIAL", "FAILED"]
    congestion_level: Literal["LOW", "MEDIUM", "HIGH", "UNKNOWN"] | None
    cause_summary: Annotated[str, StringConstraints(max_length=40)] | None
    last_reported_at: str | None
    is_conflicted: bool | None
    report_count: int | None = Field(default=None, ge=0)


class CongestionAnalysisResponse(BaseModel):
    request_id: str
    computed_at: str
    spots: list[CongestionSpotResult]
    resend_post_ids: list[int]
```


### 혼잡도 연동 개요

**Spring은 60초마다 신규 게시글·댓글을 모아 보내고, AI는 같은 요청의 응답으로 스팟별 혼잡도를 돌려준다.**

AI는 이미 판정한 신호와 최근 글 묶음의 원문을 메모리에 보관하고, 이번에 받은 신규 신호만 모델로 분석한다. 최종 등급은 최근 20분의 유효한 단계 제보를 근거로 계산한다. 보관 중인 문맥이 없어 판정할 수 없는 글 묶음은 응답에 담아 다음 주기에 다시 받는다.

- **스팟(spot):** 혼잡도를 표시하는 지도상의 위치. `spot_id`로 연결한다. 백엔드 `congestion_spots`의 행에 대응한다.
- **신호(signal):** 이번에 전달된 게시글 또는 댓글 한 건. `kind`와 `signal_id`로 식별한다.
- **글 묶음:** 게시글 1개와 그 게시글에 달린 댓글. `post_id`로 연결하며 문맥 보관의 단위다.
- **단계 제보:** 신호 중 혼잡 단계가 `LOW`·`MEDIUM`·`HIGH`로 판정된 것. 등급 계산에는 이것만 쓴다.

#### 공통 규칙

- 이 절의 규칙은 기능 3에만 적용한다. 요청·응답은 `Content-Type: application/json`을 사용한다.
- 스키마의 모든 필드는 필수 키다. `| None` 필드만 `null`을 허용한다. 빈 목록은 `[]`로 보낸다.
- 시각은 `Z` 또는 `+09:00`처럼 시간대가 포함된 ISO 8601 형식이다. `created_at`은 최초 작성 시각이다.
- `spot_id`, `signal_id`, `post_id`는 Spring의 양의 정수 ID다.
- `kind`가 `POST`면 `post_id`는 자기 `signal_id`와 같고, `COMMENT`면 부모 게시글의 ID다.
- 신호의 유일성 기준은 `(kind, signal_id)` 조합이다. 게시글 100번과 댓글 100번이 같은 요청에 있는 것은 정상이다.
- `request_id`, `author_key`, `spot_name`은 비어 있지 않은 문자열이다.
- 현재 서비스에는 게시글 수정·삭제와 대댓글이 없다. 이번 계약은 신규 게시글·댓글만 다룬다.

---

### A. 요청 작성 규칙 — Spring

1. 60초마다 직전 주기에 작성된 신규 게시글·댓글을 보낸다. 최근 60초를 조회하되 이전 주기에서 전송하지 못한 항목이 있으면 함께 싣는다.
2. 게시글과 댓글을 각각 조회하더라도 요청에서는 한 `signals` 배열에 담는다. 작성 시각 오름차순, 동시각이면 `signal_id` 순으로 정렬한다.
3. 모든 신호는 자신이 속한 스팟에 배치한다. 같은 게시글을 여러 스팟에 배정하지 않는다.
4. 게시글 본문은 최초 전달 때 한 번만 보낸다. 그 뒤 댓글만 추가되면 `kind="COMMENT"`와 `post_id`만 실어 보내며 원글 본문을 반복하지 않는다.
5. 같은 작성자는 게시글·댓글·스팟·주기에 걸쳐 같은 `author_key`를 사용한다. 작성자별 최신 한 건만 남기는 사전 제거는 하지 않는다.
6. 한 요청 안에서 `spot_id`는 중복되지 않고 `(kind, signal_id)`도 중복되지 않는다. 여러 댓글이 같은 `post_id`를 참조하는 것은 정상이다.
7. `created_at <= requested_at`이어야 한다. 전달 지연으로 20분이 지난 신호도 보낼 수 있지만 오래된 제보가 현재 혼잡도 근거로 되살아나지는 않는다. 제보 유효 시간은 작성 시각 기준이다.
8. 신규 항목이 없어도 호출한다. 시간이 지나 제보가 만료되면 결과가 달라지므로 `spots=[]`로 보내 현재 결과를 받는다.
9. 직전 응답에 `resend_post_ids`가 있으면 이번 요청에 해당 글 묶음을 통째로 싣는다(아래 6절).
10. 본문은 자동 절단하지 않는다. 한 요청의 크기를 넘으면 신규 항목을 여러 요청으로 나누되 같은 신호 ID를 유지한다. HTTP 바이트·항목 수 상한은 연동 전 정한다.

---

### B. 응답과 결과 적용

#### 응답 필드

| 필드 | 의미 |
| --- | --- |
| `request_id` | 처리한 요청의 값을 그대로 반환한다. |
| `computed_at` | 이번 결과를 계산한 기준 시각. `requested_at`과 구분한다. |
| `spots` | 이번 응답에 담긴 스팟 결과 목록. |
| `spots[].spot_id` | Spring이 결과를 저장할 스팟 ID. |
| `spots[].analysis_status` | `SUCCESS`, `PARTIAL`, `FAILED`. 아래 적용 표를 따른다. |
| `spots[].congestion_level` | 최종 혼잡 단계 `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`. 부분 처리·실패 시 `null`. |
| `spots[].cause_summary` | 대표 원인 1개의 정형 문장. 공백·문장부호 포함 40자 이내. 원인이 없거나 충돌이 있으면 `null`. |
| `spots[].last_reported_at` | 집계에 사용한 단계 제보 중 가장 최근 작성 시각. 근거 없음·부분 처리·실패 시 `null`. |
| `spots[].is_conflicted` | 등급 집계의 충돌 여부. 부분 처리·실패 시 `null`. |
| `spots[].report_count` | 집계에 사용한 작성자별 단계 제보 수. 부분 처리·실패 시 `null`. |
| `resend_post_ids` | 문맥이 없어 판정하지 못한 글 묶음의 `post_id` 목록. 없으면 `[]`. |

응답에는 이번 요청에 포함된 스팟을 모두 담는다. 요청에 없던 스팟이라도 시간 경과로 결과가 달라졌다면 함께 담는다. 응답에 없는 스팟은 변경이 없다는 뜻이며 Spring은 자체 만료 규칙만 계속 적용한다.

#### 상태별 필드 조건과 Spring 처리

| 상태 | 필드 조건 | Spring 처리 |
| --- | --- | --- |
| `SUCCESS` + `LOW`/`MEDIUM`/`HIGH` | `report_count >= 1`, `last_reported_at` 있음. `is_conflicted`는 boolean. 충돌이 있거나 근거가 1건이면 `cause_summary=null`일 수 있다. | 정상 결과를 저장한다. |
| `SUCCESS` + `UNKNOWN`, 제보 있음 | 등급 동률. `report_count >= 2`, `is_conflicted=true`, `last_reported_at` 있음, `cause_summary=null`. | 제보 충돌로 등급을 정하지 못한 상태로 저장한다. |
| `SUCCESS` + `UNKNOWN`, 제보 없음 | `report_count=0`, `is_conflicted=false`, `cause_summary=null`, `last_reported_at=null`. | 기존 혼잡도 표시를 내린다. 스팟 자체는 삭제하지 않는다. |
| `PARTIAL` | 일부 신호의 분석 실패. 결과 필드 5개는 모두 `null`. | 마지막 정상 결과를 만료 전까지 유지하고 갱신 지연으로 표시한다. |
| `FAILED` | 해당 스팟의 분석·결과 구성 실패. 결과 필드 5개는 모두 `null`. | 위와 같다. |

`UNKNOWN`은 정상 처리 결과이며 기술적 실패가 아니다. 무관한 글이나 해석이 불확실한 댓글만 있으면 제보가 없는 정상 결과가 될 수 있다. `PARTIAL`에는 후보 등급·요약을 담지 않는다.

#### 표시 만료

1. 정상 결과의 `last_reported_at`은 `computed_at - 20분 < last_reported_at <= computed_at`을 만족한다.
2. Spring은 마지막 정상 결과의 `last_reported_at + 20분`에 도달하면 등급·요약 표시를 종료한다. AI 응답을 받지 못해도 종료한다.
3. `PARTIAL`·`FAILED`·HTTP 오류로 기존 정상 결과나 만료 시각을 덮어쓰지 않는다. 새 `SUCCESS`를 받으면 정상 결과를 교체하고 갱신 지연 표시를 해제한다.
4. 응답에 같은 스팟이 두 번 있으면 Spring은 그 응답 전체를 오류로 처리하고 기존 결과를 유지한다.

---

### C. 문맥 재동기화

AI는 글 묶음의 원문과 판정 결과를 **마지막 활동으로부터 24시간** 보관한다. 이 보관은 집계 유효 시간 20분과 별개다. 20분이 지난 게시글이라도 새 댓글이 달리면 그 댓글을 해석할 문맥으로 계속 사용한다.

보관 기간이 지났거나 서버가 재시작해 문맥이 없으면 해당 글 묶음의 `post_id`를 `resend_post_ids`에 담는다.

1. 이번 주기에 그 댓글은 문맥 부족으로 불확실하게 판정한다. 가짜 원글 본문을 만들지 않는다.
2. Spring은 다음 요청에 그 `post_id`의 게시글과 **현재 20분 창 안의 댓글 전체**를 `signals`에 담아 보낸다. 게시글 자체가 20분보다 오래됐어도 함께 보낸다.
3. 이미 판정한 신호가 섞여 와도 된다. AI는 보관 중인 판정을 재사용하고 없는 것만 분석한다.
4. Spring은 같은 `post_id`를 연속으로 두 번 넘게 재전송하지 않는다. 세 번째에도 요청이 오면 AI 문제로 보고 로그를 남긴다.
5. `resend_post_ids`가 비어 있는 것이 정상 상태다. 재시작 직후 한두 주기에만 값이 채워진다.

---

### D. 표시와 오류 처리

#### 지도 표시

| 상황 | 표시 기준 |
| --- | --- |
| 유효한 정상 등급 | 등급·원인 요약·마지막 제보 시각 표시 |
| 제보가 있는 `UNKNOWN` | 제보 충돌로 등급을 정하지 못한 상태 |
| 제보 없는 정상 결과 | 혼잡도 표시 종료 |
| `PARTIAL`·`FAILED`, 이전 정상 결과 유효 | 기존 결과에 갱신 지연 표시 |
| 실패 상태이며 이전 근거가 없거나 만료 | 혼잡 등급 없이 확인 불가 표시 |

Spring→FE API의 실제 표시 필드명은 해당 API에서 확정한다.

#### 시간 예산

AI는 요청당 **50초** 안에 응답한다. Spring의 응답 대기는 **55초**로 둔다. 50초 안에 끝내지 못한 스팟은 `PARTIAL` 또는 `FAILED`로 응답하며, 시간 초과를 이유로 응답 자체를 생략하지 않는다. 처리하지 못한 신호는 다음 주기에 Spring이 다시 보낸다.

#### HTTP 상태

| HTTP | 의미 |
| --- | --- |
| `200` | 분석 요청 처리 완료. 스팟별 성공·실패는 `analysis_status`로 구분 |
| `401` / `403` | 서버 간 인증·권한 오류 |
| `413` | 합의한 수신 상한 초과. 요청을 나누어 전달 |
| `422` | 필드·ID·시각 등 계약 위반. 같은 잘못된 요청을 반복하지 않는다 |
| `429` | 처리량 한도 초과. 다음 허용 시점에 재전송 |
| `500` / `503` | 서버 일시 오류. 다음 주기에 같은 신호를 다시 보낸다 |

오류 본문은 `code`, `message` 두 문자열로 통일한다. HTTP 오류가 없더라도 스팟의 `PARTIAL`·`FAILED`는 별도 처리한다.

---

#### 연동 전 확정할 값

- 스팟 매칭 기준. 게시글 좌표를 어느 반경으로 `congestion_spots`에 붙일지, `type=ROUTE`를 점 하나로 대표해도 되는지.
- 양쪽 서버 주소와 인증 방식.
- HTTP 바이트·항목 수 상한, 연결 대기 시간.
- `author_key` 생성 규칙. 요청 단위 익명 별칭 사용을 권고한다.
- 충돌 시 `cause_summary=null` 처리와 제보 수·충돌의 FE 표현.
- 백엔드 `congestion_scores`에 `last_reported_at`, `is_conflicted`, `report_count` 컬럼 추가. 특히 `last_reported_at`이 없으면 만료 처리가 성립하지 않는다.
- `author_key`는 이번 초안에서 이름을 유지한다. 익명 별칭 규칙을 정할 때 `author_alias`로 함께 정리한다.



---


## 3. API 역할 및 연동 관계



### 1. 미터기 (`/taxi_meter`)

- **주요 기능**: 미터기 사진에서 택시 금액을 추출한다. 
- **핵심 역할**: 미터기 사진에서 택시 금액을 추출하는 역할 
- **입출력**:
  - 입력: `image_URL`, `ride_channel_id`
  - 출력: `cost`, `success`



### 2. 영수증 (`/receipt`)

- **주요 기능**: 영수증 사진에서 영수증 정보를 추출한다. 
- **핵심 역할**: 영수증 사진에서 송금 금액, 이체 완료 정보, 보낸사람 명, 보낸 날짜와 시각을 추출하는 역할 
- **입출력**:
  - 입력: `ride_channel_id`, `image_URL`
  - 출력: `amount_cost`, `transfer_info`, `sender_name`, `send_time`, `success`



### 3. 혼잡도 분석 (`/congestion-analyses`)

- **Spring 역할:** 원본 저장, 스팟 배정, 신규 글·댓글 전달, 최종 스팟 결과 저장·표시·만료, 재전송 요청 처리.
- **AI 역할:** 보관 중인 문맥과 신규 신호로 분석, 스팟별 최종 결과 계산, 문맥이 없는 글 묶음의 재전송 요청.
- **연동 방향:** Spring → AI 단방향. 결과는 같은 요청의 응답으로 돌아온다.


## 4. API 호출 및 응답 예시



### `/taxi_meter` — POST



#### Request

``` json
{
  "image_URL": "https://example.com/image.jpg",
  "ride_channel_id": "1234567890"
}

```



#### Response

``` json
{
  "success": true,
  "cost": 10000
}
```



### `/receipt` — POST



#### Request

``` json
{
  "image_URL": "https://example.com/image.jpg",
  "ride_channel_id": "1234567890"
}
```



#### Response

``` json

{
  "success": true,
  "amount_cost": 10000,
  "transfer_info": "이체완료",
  "sender_name": "카테부",
  "send_time": "2026-09-07T08:15:00+09:00"
}

```



### `/congestion-analyses` — POST, Spring → AI

#### 요청 — 새 글과 기존 글의 새 댓글

스팟 102의 게시글 101은 새 글이고, 같은 스팟의 게시글 100은 이미 전달돼 AI가 문맥을 보관 중이라 새 댓글 201만 보낸다.

```json
{
  "request_id": "req-20260916-110000",
  "requested_at": "2026-09-16T11:00:00+09:00",
  "spots": [
    {
      "spot_id": 102,
      "spot_name": "강남역 11번 출구",
      "signals": [
        {
          "kind": "POST",
          "signal_id": 101,
          "post_id": 101,
          "author_key": "a1",
          "created_at": "2026-09-16T10:59:10+09:00",
          "content": "공연이 끝나서 출구 앞에 사람이 몰렸어요."
        },
        {
          "kind": "COMMENT",
          "signal_id": 201,
          "post_id": 100,
          "author_key": "a2",
          "created_at": "2026-09-16T10:59:40+09:00",
          "content": "지금도 관람객이 많아서 줄 서서 움직여요."
        }
      ]
    }
  ]
}
```

#### 응답 — 정상 결과

```json
{
  "request_id": "req-20260916-110000",
  "computed_at": "2026-09-16T11:00:12+09:00",
  "spots": [
    {
      "spot_id": 102,
      "analysis_status": "SUCCESS",
      "congestion_level": "HIGH",
      "cause_summary": "공연 종료로 인파가 몰리고 있어요.",
      "last_reported_at": "2026-09-16T10:59:40+09:00",
      "is_conflicted": false,
      "report_count": 2
    }
  ],
  "resend_post_ids": []
}
```

Spring은 이 결과를 저장하고, 이후 결과가 오지 않으면 11:19:40에 표시를 종료한다.

#### 응답 — 문맥이 없어 재전송이 필요한 경우

```json
{
  "request_id": "req-20260916-110100",
  "computed_at": "2026-09-16T11:01:09+09:00",
  "spots": [
    {
      "spot_id": 103,
      "analysis_status": "PARTIAL",
      "congestion_level": null,
      "cause_summary": null,
      "last_reported_at": null,
      "is_conflicted": null,
      "report_count": null
    }
  ],
  "resend_post_ids": [140, 141]
}
```

Spring은 다음 요청에 게시글 140·141과 그 글의 20분 창 안 댓글을 함께 싣는다.

#### 응답 — 제보가 모두 만료

```json
{
  "request_id": "req-20260916-112100",
  "computed_at": "2026-09-16T11:21:00+09:00",
  "spots": [
    {
      "spot_id": 102,
      "analysis_status": "SUCCESS",
      "congestion_level": "UNKNOWN",
      "cause_summary": null,
      "last_reported_at": null,
      "is_conflicted": false,
      "report_count": 0
    }
  ],
  "resend_post_ids": []
}
```


### 혼잡도 연동 흐름

```mermaid
sequenceDiagram
    participant S as Spring
    participant A as AI 서버
    S->>A: POST /congestion-analyses (신규 신호)
    Note over A: 보관 문맥 + 신규 신호 분석
    A-->>S: 200 (스팟 결과, resend_post_ids=[])
    Note over S: 결과 저장·지도 표시·만료 검사
    S->>A: POST /congestion-analyses (신규 신호)
    A-->>S: 200 (스팟 결과, resend_post_ids=[140])
    S->>A: POST /congestion-analyses (140번 글 묶음 포함)
    A-->>S: 200 (스팟 결과, resend_post_ids=[])
```

---
