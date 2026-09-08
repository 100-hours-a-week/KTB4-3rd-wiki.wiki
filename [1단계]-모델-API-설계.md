# [1단계] 모델 API 설계

## 목차

- [1. API 엔드포인트 목록 및 기능](#1-api-엔드포인트-목록-및-기능)
- [2. API 입/출력 명세](#2-api-입출력-명세)
- [3. API 역할 및 연동 관계](#3-api-역할-및-연동-관계)
- [4. API 호출 및 응답 예시](#4-api-호출-및-응답-예시)
- [5. 연동 흐름](#5-연동-흐름)

---

## 1. API 엔드포인트 목록 및 기능


| Method | 엔드포인트         | 기능 설명     |
| ------ | ------------- | --------- |
| POST   | `/taxi_meter` | 미터기       |
| POST   | `/receipt`    | 영수증       |
| POST   | `/congestion_batch`   | 위치별 혼잡도 분석, 혼잡 원인 요약 |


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
from pydantic import BaseModel

class CongestionAnalysis(BaseModel):
    relevance: str
    congestion_level: str
    cause_codes: list[str]
    cause_text: str | None
    location_text: str | None


class CongestionSignal(BaseModel):
    signal_id: str
    kind: str
    author_key: str
    created_at: str
    parent_post_id: str | None
    title: str | None
    content: str | None
    analysis: CongestionAnalysis | None


class CongestionGroup(BaseModel):
    group_id: str
    location_name: str | None
    signals: list[CongestionSignal]


class CongestionBatchRequest(BaseModel):
    requested_at: str
    groups: list[CongestionGroup]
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
from pydantic import BaseModel

class CongestionAnalysisResult(BaseModel):
    signal_id: str
    analysis: CongestionAnalysis | None


class CongestionGroupResult(BaseModel):
    group_id: str
    overall_level: str
    is_conflicted: bool
    report_count: int
    evidence_signal_ids: list[str]
    last_reported_at: str | None
    summary: str | None
    summary_status: str


class CongestionBatchResponse(BaseModel):
    groups: list[CongestionGroupResult]
    analyses: list[CongestionAnalysisResult]
```

---



## 3. API 역할및 입출력 명세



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



### 3. 혼잡도 분석 (`/congestion_batch`)

- **주요 기능**: 위치별로 모은 게시글·댓글들을 분석해 혼잡 등급과 원인 요약을 만든다.
- **핵심 역할**:
  - 게시글 1건 또는 댓글 1건을 **신호**로 다룬다. 원문이 온 신호만 새로 LLM으로 분석하고, 분석 결과가 온 신호는 그대로 재사용한다.
  - 위치 묶음마다 등급을 정하는 역할. 관련 있는 신호 중 작성자별 최신 1건을 고르고, 그중 `LOW`·`MEDIUM`·`HIGH`로 판정된 것을 **단계 제보**라 한다.
  - 단계 제보가 0건이면 `UNKNOWN`, 1건이면 해당 혼잡 단계로 표시. 2건 이상이면 최다 단계가 2/3 이상일 때도 해당 혼잡 단계로 집계. 미달이면 최신 단계를 쓰지만 `is_conflicted`가 `true`가 된다. 
  - 과거 회상·미래 예상·질문 글은 혼잡 단계를 `UNKNOWN`으로 판정한다. (예시: 과거 회상("아까 막혔었는데"), 미래 예상("주말엔 막힐 듯"), 단순 질문("지금 많이 막히나요?")) 
  - 위치 그룹화, 분석 결과 보관, 결과 저장과 만료 처리는 Spring이 담당.
- **입출력**:
  - 입력: `requested_at`, `groups` (Spring이 60초마다 최근 20분 신호를 위치별로 묶어 호출)
  - 출력: `groups`, `analyses`


---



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



### `/congestion_batch` — POST

#### Request

```yaml
requested_at: str # 요청 기준 시각. 조회와 집계 모두 이 값으로 20분을 계산 (ISO 8601)
groups: list # 위치별 신호 목록
  - group_id: str # Spring이 정한 위치 묶음 ID
    location_name: str | None # 표시·요약용 위치명 (없으면 null)
    signals: list # 이 위치의 최근 20분 신호 목록
      - signal_id: str # 게시글은 post-{게시글 ID}, 댓글은 cmt-{댓글 ID}
        kind: str # 신호 종류 (POST, COMMENT)
        author_key: str # 작성자 구분용 익명 키 — Spring이 요청마다 a1, a2로 매겨 보냄
        created_at: str # 해당 글 최초 작성 시각
        parent_post_id: str | None # 댓글이면 부모 게시글 ID, 게시글이면 null
        title: str | None # 게시글 제목, 댓글이면 null
        content: str | None # 새로 분석할 원문 (게시글과 댓글 모두 최대 500자)
        analysis: object | None # 이미 분석해둔 결과 (CongestionAnalysis)
```

> **`content`와 `analysis`는 둘 중 하나만 채운다** — 같은 글을 매 주기마다 다시 분석하지 않기 위해서 (해당 글에 대한 LLM 호출 불필요)
>
> 새 신호는 `content`에 원문을, 이미 분석한 신호는 `analysis`에 저장해둔 결과를 넣는다. 신호는 수정되지 않는 한 내용이 바뀌지 않으므로 한 번만 분석하면 된다.

#### Response

```yaml
groups: list # 요청의 묶음마다 결과 1개
  - group_id: str # 요청의 묶음 ID
    overall_level: str # 위치의 혼잡 단계 (LOW, MEDIUM, HIGH, UNKNOWN)
    is_conflicted: bool # 제보 간 데이터 일치 여부 (true면 "제보 내용이 일치하지 않음" 표시)
    report_count: int # 등급 계산에 사용한 단계 제보 수
    evidence_signal_ids: list[str] # 등급·요약에 사용한 신호 ID (작성 시각 최신순)
    last_reported_at: str | None # 그중 가장 최근 작성 시각 (없으면 null)
    summary: str | None # 혼잡 원인 요약 문장 — 40자 이내로 생성, 초과 시 Spring이 말줄임
    summary_status: str # 요약 상태 (READY, NO_CAUSE, FAILED)
analyses: list # 이번에 새로 분석한 신호만 — Spring이 저장해두고 다음 요청에 재사용
  - signal_id: str # 요청의 신호 ID (배열 순서가 아니라 이 값으로 연결)
    analysis: object | None # 분석 결과, 실패 시 null
```

> **만료 처리는 Spring이 한다** — 모델 서버는 만료 시각을 반환하지 않는다
>
> `last_reported_at + 20분`이 지난 결과와 `overall_level=UNKNOWN`인 결과는 지도 조회에서 제외한다.

`CongestionAnalysis`는 요청의 `analysis`와 응답의 `analyses[].analysis`에서 같은 형식을 쓴다.

```yaml
relevance: str # 혼잡 관련 여부 (RELEVANT, IRRELEVANT, UNCERTAIN)
congestion_level: str # 작성 시점 현재의 혼잡 단계 (LOW, MEDIUM, HIGH, UNKNOWN)
cause_codes: list[str] # 혼잡 원인 코드 — 판정·집계·평가용 (CROWD, TRAFFIC_JAM, LONG_QUEUE, BOARDING_FAILURE, ACCIDENT, DELAY, SERVICE_DISRUPTION)
cause_text: str | None # 혼잡 원인 한 구절 — 요약 문장 재료 (예: 퇴근 시간대 인파. 없으면 null)
location_text: str | None # 제목, 본문에서 추출한 상세 위치 표현 (없으면 null)
```

> **`cause_codes` vs `cause_text`** — 혼잡 원인을 두 형태로 담으려 한 이유
>
> 예) 게시글: *"퇴근길이라 사람 진짜 많네요. 택시도 안 잡혀요"*
> - `cause_codes: ["CROWD", "BOARDING_FAILURE"]` → **코드용**. 정해진 값만 오므로 서버가 if문으로 처리 가능 (사고·지연 핀 판정, 통계 집계에서 사용)
> - `cause_text: "퇴근 시간대 인파"` → **요약 문장용**. 코드에 없는 구체적 이유("퇴근")를 담아, 핀 클릭 시 요약 문장("퇴근하는 분들이 많아요")의 재료가 됨
>
> `cause_codes`만 있으면 요약을 하기 위한 정보가 부족하고, `cause_text`만 있으면 서버가 사고·지연을 판정할 수 없어 둘 다 필요하다고 판단.

#### `summary_status` 값

| 값 | 의미 | 화면 문구 |
| --- | --- | --- |
| `READY` | 요약 문장을 만들었다 | `summary` 표시 |
| `NO_CAUSE` | 등급은 계산했으나 원인 정보가 없다 | 혼잡 사유 정보 없음 |
| `FAILED` | 요약 생성에 실패했다 | 상세 사유를 확인할 수 없습니다 |

제보간에 내용이 상충이면 `summary="제보 내용이 일치하지 않음"`, `summary_status=READY`를 사용한다.

#### 오류 응답

| HTTP | 의미 |
| --- | --- |
| `422` | 입력 형식이나 조건이 잘못됨 |
| `503` | 모델 호출 실패로 결과를 만들 수 없음 |
| `500` | 그 밖의 서버 오류 |

일부 신호만 분석에 실패한 경우는 오류가 아니다. `200`으로 응답하고 그 신호만 `analysis: null`로 표시한다.

#### 호출 예시

```json
{
  "requested_at": "2026-09-07T08:15:00+09:00",
  "groups": [
    {
      "group_id": "grid-v1:50:14092:41883",
      "location_name": "판교역 3-1 정류장 부근",
      "signals": [
        {
          "signal_id": "post-101",
          "kind": "POST",
          "author_key": "a1",
          "created_at": "2026-09-07T08:02:00+09:00",
          "parent_post_id": null,
          "title": null,
          "content": null,
          "analysis": {
            "relevance": "RELEVANT",
            "congestion_level": "HIGH",
            "cause_codes": ["TRAFFIC_JAM"],
            "cause_text": "3-1 방향 차량이 안 빠짐",
            "location_text": "판교역 3-1 정류장"
          }
        },
        {
          "signal_id": "cmt-9001",
          "kind": "COMMENT",
          "author_key": "a2",
          "created_at": "2026-09-07T08:14:00+09:00",
          "parent_post_id": "post-101",
          "title": null,
          "content": "이제 차가 잘 빠지네요!",
          "analysis": null
        }
      ]
    }
  ]
}
```

#### 응답 예시

```json
{
  "groups": [
    {
      "group_id": "grid-v1:50:14092:41883",
      "overall_level": "LOW",
      "is_conflicted": true,
      "report_count": 2,
      "evidence_signal_ids": ["cmt-9001", "post-101"],
      "last_reported_at": "2026-09-07T08:14:00+09:00",
      "summary": "제보 내용이 일치하지 않음",
      "summary_status": "READY"
    }
  ],
  "analyses": [
    {
      "signal_id": "cmt-9001",
      "analysis": {
        "relevance": "RELEVANT",
        "congestion_level": "LOW",
        "cause_codes": [],
        "cause_text": "정체가 풀림",
        "location_text": null
      }
    }
  ]
}
```

원글은 차량이 빠지지 않는다는 `HIGH` 판정이고, 다른 작성자의 최신 댓글은 차가 잘 빠진다는 `LOW` 판정이다. 단계 제보 2건이 2/3 합의에 미달하므로 최신 단계인 `LOW`를 쓰고 `is_conflicted`로 제보 내용이 일치하지 않음을 함께 알린다. `post-101`은 이미 분석해둔 신호이므로 `analyses`에는 이번에 분석한 `cmt-9001`만 들어간다.


---



## 5. 연동 흐름

```mermaid
sequenceDiagram
    participant FE
    participant BE as Spring
    participant DB as Spring DB
    participant AI as AI 서버
    participant LLM

    FE->>BE: 게시글·댓글 작성
    BE->>DB: 게시글·댓글 저장
    BE-->>FE: 저장 완료
    Note over BE,AI: 작성 시점에는 AI를 호출하지 않는다

    loop 60초마다
        BE->>DB: 최근 20분 신호 조회 (기존 분석 결과 포함)
        DB-->>BE: 신호 목록
        BE->>AI: POST /congestion_batch
        AI->>AI: 분석 결과가 없는 신호만 선별·전처리
        AI->>LLM: 신규 신호 일괄 분석 요청
        LLM-->>AI: 신호별 혼잡 단계·원인
        AI->>AI: 위치별 등급 집계 → 요약 생성
        AI-->>BE: groups(위치별 결과) + analyses(신규 분석 결과)
        BE->>DB: 위치별 혼잡도·신호 분석 결과 저장
    end

    FE->>BE: 지도 조회
    BE->>DB: 위치별 혼잡도 조회
    DB-->>BE: 저장된 결과
    BE-->>FE: 위치별 혼잡도
```

게시글·댓글 작성, 60초 주기 분석, 지도 조회는 서로를 기다리지 않는 별개의 흐름이다. 
