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
| POST   | `/congestion_batch`   | 신규 게시글·댓글 접수 (AI 제공, Spring 호출) |
| POST   | `/congestion_results`   | 핀 결과 수신 (Spring 제공, AI 호출·경로 제안) |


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
from pydantic import BaseModel, Field


class CongestionComment(BaseModel):
    comment_id: int = Field(gt=0)
    post_id: int = Field(gt=0)
    author_key: str
    created_at: str
    content: str = Field(min_length=1, max_length=500)


class CongestionPost(BaseModel):
    post_id: int = Field(gt=0)
    author_key: str
    created_at: str
    content: str = Field(min_length=1, max_length=500)


class CongestionPinInput(BaseModel):
    pin_id: int = Field(gt=0)
    location_name: str
    posts: list[CongestionPost]
    comments: list[CongestionComment]


class CongestionBatchRequest(BaseModel):
    request_id: str
    requested_at: str
    pins: list[CongestionPinInput]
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
### 혼잡도 접수 응답·결과 전달 스키마

```python
from typing import Literal
from pydantic import BaseModel, Field


class CongestionBatchResponse(BaseModel):
    request_id: str
    requested_at: str
    status: Literal["ACCEPTED"]


class CongestionPinResult(BaseModel):
    pin_id: int = Field(gt=0)
    status: Literal["SUCCESS", "PARTIAL", "FAILED"]
    overall_level: Literal["LOW", "MEDIUM", "HIGH", "UNKNOWN"] | None
    summary: str | None = Field(max_length=40)
    last_reported_at: str | None
    result_version: int = Field(gt=0)
    computed_at: str
    is_conflicted: bool | None
    report_count: int | None = Field(ge=0)


class CongestionResultRequest(BaseModel):
    delivery_id: str
    pins: list[CongestionPinResult]


class CongestionResultResponse(BaseModel):
    delivery_id: str
    status: Literal["ACKNOWLEDGED"]
```

### 혼잡도 연동 개요

**Spring은 60초마다 신규 게시글·댓글을 보내고 AI는 저장 후 접수 확인을 응답한다. 분석이 끝나면 AI가 Spring의 결과 수신 API로 변경된 핀 결과를 전달한다.**

AI는 글 묶음의 이전 상태·요약과 신규 내용을 분석하고 최근 20분의 유효한 제보를 기준으로 핀 결과를 계산한다. 접수 확인과 분석 완료는 서로 다른 시점이다. 새로운 제보가 없어도 시간 경과로 결과가 달라지면 AI가 갱신 결과를 보낸다.

- **핀:** Spring이 지정한 지도상의 위치. `pin_id`로 연결한다.
- **글 묶음:** 게시글 1개와 그 게시글에 달린 댓글. `post_id`로 연결한다.
- **접수 확인:** 신규 데이터가 저장됐다는 응답. 혼잡도 계산 완료를 뜻하지 않는다.
- **결과 전달:** AI가 Spring API를 호출해 최종 핀 결과 또는 처리 실패 상태를 알리는 요청.

`/congestion_results`는 Spring 측 신규 경로 제안이며 연동 전에 확정한다.

#### 공통 규칙

- 이 절의 규칙은 기능 3에만 적용한다. 요청·응답은 `Content-Type: application/json`을 사용한다.
- 스키마의 모든 필드는 필수 키다. `| None` 필드만 `null`을 허용한다. 빈 목록은 `[]`로 보낸다.
- 시각은 `Z` 또는 `+09:00`처럼 시간대가 포함된 ISO 8601 형식이다. `created_at`은 최초 작성 시각이다.
- `pin_id`, `post_id`, `comment_id`는 Spring의 양의 정수 ID다. 게시글 ID와 댓글 ID의 숫자는 같을 수 있으며 종류별로 구분한다.
- `request_id`, `delivery_id`, `author_key`, `location_name`은 비어 있지 않은 문자열이다.
- 아래 클래스는 필드 구조를 보여준다. 빈 문자열, 시각, 중복 ID, 상태별 필드 조건은 본문의 규칙에 따라 별도 검증한다.

### A. 신규 게시글·댓글 접수 — Spring → AI

`POST /congestion_batch`

#### 요청 필드

| 필드 | 의미 |
| --- | --- |
| `request_id` | Spring이 생성한 전달 요청 ID. 동일 요청 재전송 시 유지한다. |
| `requested_at` | Spring이 이번 전달 요청을 구성한 시각. 재전송 시 유지하며 AI의 분석 완료 시각이나 집계 기준 시각을 뜻하지 않는다. |
| `pins` | 이번에 전달할 신규 항목이 있는 핀 목록. |
| `pins[].pin_id` | Spring이 지정한 핀 ID. |
| `pins[].location_name` | 핀의 위치명. |
| `pins[].posts` | 이 핀의 신규 게시글 목록. 댓글만 추가됐으면 `[]`. |
| `posts[].post_id` | 신규 게시글 ID. |
| `posts[].author_key` | 게시글 작성자 구분 키. |
| `posts[].created_at` | 게시글 최초 작성 시각. |
| `posts[].content` | 게시글 본문, 1~500자. |
| `pins[].comments` | 이 핀의 신규 댓글 목록. 게시글만 추가됐으면 `[]`. |
| `comments[].comment_id` | 신규 댓글 ID. |
| `comments[].post_id` | 댓글이 속한 원글 ID. 해당 원글이 이번 `posts`에 없어도 된다. |
| `comments[].author_key` | 댓글 작성자 구분 키. |
| `comments[].created_at` | 댓글 최초 작성 시각. |
| `comments[].content` | 댓글 본문, 1~500자. |

#### Spring 요청 작성 규칙

1. 60초마다 신규 항목과 아직 접수 확인을 받지 못한 항목을 보낸다. 최근 60초에 작성된 항목만 조회해 미전달 자료를 누락하지 않는다.
2. 게시글은 최초 전달 때 `posts`에 넣는다. 그 뒤 댓글만 추가됐다면 원글 본문을 다시 보내지 않고 `comments`에 새 댓글과 `post_id`를 넣는다.
3. 같은 요청에 신규 원글과 댓글을 함께 넣을 수 있다. 모든 항목은 자신이 속한 핀에 배치하고 같은 원글을 여러 핀에 배정하지 않는다.
4. AI는 보관한 이전 상태·요약으로 댓글을 해석한다. 부모의 이전 상태가 없거나 문맥이 부족한 경우 추가 원문 조회 없이 불확실하게 판정할 수 있다. Spring이 가짜 부모 본문을 채우거나 댓글을 게시글로 바꿔 보내지 않는다.
5. 같은 작성자는 게시글·댓글·핀·전달 주기에 걸쳐 같은 `author_key`를 사용한다. Spring은 작성자별 최신 한 건만 남기는 사전 제거를 하지 않는다.
6. 현재 서비스에는 게시글 수정·삭제와 대댓글 기능이 없다. 이번 계약은 신규 게시글·댓글만 다룬다. 댓글은 작성 시각, 동시각이면 `comment_id` 순으로 보낸다. 명시적인 부모 댓글 관계를 새로 만들지 않는다.
7. 한 요청에서 `pin_id`, `post_id` 목록의 게시글 ID, `comment_id`는 각각 중복되지 않는다. 여러 댓글이 같은 `post_id`를 참조하는 것은 정상이다.
8. `created_at <= requested_at`이어야 한다. 전달 지연으로 20분이 지난 항목도 접수할 수 있지만 오래된 제보가 현재 혼잡도 근거로 되살아나지는 않는다. 제보 유효 시간은 작성 시각 기준이다.
9. 신규·미전달 항목이 없으면 호출을 생략할 수 있다. `pins=[]` 또는 빈 `posts`·`comments`는 삭제나 비활성화 명령이 아니다. 요청에 없는 핀의 결과도 AI가 필요에 따라 갱신한다.

본문은 자동 절단하지 않는다. 한 요청의 크기를 초과하면 신규 항목을 여러 요청으로 나누되 같은 게시글·댓글 ID를 유지한다. HTTP 바이트·항목 수 상한은 연동 전 정한다.

#### 접수 응답 — 202 Accepted

| 필드 | 의미 |
| --- | --- |
| `request_id` | 접수한 요청의 값을 그대로 반환한다. |
| `requested_at` | 접수한 요청의 값을 그대로 반환한다. |
| `status` | `ACCEPTED`. 모든 항목이 저장됐거나 이미 동일한 항목으로 접수됐음을 뜻한다. |

요청 전체를 검증한 뒤 저장하고 응답한다. 일부만 접수한 것을 `ACCEPTED`로 응답하지 않는다. 분석 완료를 기다리지 않으며 접수 응답에는 `pins` 결과를 넣지 않는다.

#### 중복 전달

- 같은 요청을 재전송하면 `request_id`, `requested_at`, 본문을 유지한다. 응답이 유실됐더라도 AI는 저장 여부를 확인해 다시 접수 확인을 반환한다.
- 항목 구성을 바꾸거나 요청을 나누면 새 `request_id`를 사용한다. 개별 항목은 게시글의 `post_id`, 댓글의 `comment_id`로 중복을 구분하므로 요청 ID가 달라도 재적용하지 않는다.
- 같은 요청 ID 또는 동일 종류의 항목 ID가 기존 접수 내용과 충돌하면 `409`다. 오류 없이 같은 자료를 다시 받은 경우는 성공으로 확인한다.
- 신규 전용 서비스에서는 기존 항목 ID를 신규 변경의 식별자로 사용한다. 별도의 `event_id`, `event_version`, `signal_id`는 추가하지 않는다.

### B. 핀 결과 전달 — AI → Spring

`POST /congestion_results` — Spring에서 제공할 경로 제안

#### 전달 필드

| 필드 | 의미 |
| --- | --- |
| `delivery_id` | AI가 생성한 결과 전달 ID. 같은 전달을 재시도할 때 유지한다. |
| `pins` | 결과 또는 처리 상태가 바뀐 핀 목록. 특정 접수 요청의 핀 목록과 일치할 필요는 없다. |
| `pins[].pin_id` | Spring이 결과를 저장할 핀 ID. |
| `pins[].status` | `SUCCESS`, `PARTIAL`, `FAILED`. 아래 적용 표를 따른다. |
| `pins[].overall_level` | 최종 혼잡 단계 `LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`. 부분 처리·실패 시 `null`. |
| `pins[].summary` | 대표 원인 1개의 정형 문장. 공백·문장부호 포함 40자 이내. 원인이 없거나 문장 생성 실패 시 `null`. |
| `pins[].last_reported_at` | 실제 집계에 사용한 유효 제보 중 가장 최근 작성 시각. 근거 없음·부분 처리·실패 시 `null`. |
| `pins[].result_version` | 해당 핀의 결과·처리 상태가 갱신될 때 증가하는 양의 정수. 최신 여부를 비교하는 기준. |
| `pins[].computed_at` | 이번 결과 또는 처리 상태를 계산한 시각. 최초 요청 시각과 구분한다. |
| `pins[].is_conflicted` | 등급 집계의 충돌 여부. 부분 처리·실패 시 `null`. |
| `pins[].report_count` | 실제 집계에 사용한 작성자별 유효 제보 수. 부분 처리·실패 시 `null`. |

`delivery_id`는 최초 접수의 `request_id`와 다른 목적이다. 하나의 핀 결과에 여러 접수 요청이 반영될 수 있다. 신규 접수 없이 시간 경과로 결과가 바뀔 수도 있다. Spring은 접수 요청에 대한 대기가 끝났다는 이유로 결과를 거절하지 않는다.

#### 상태별 필드 조건과 Spring 처리

| 상태 | 필드 조건 | Spring 처리 |
| --- | --- | --- |
| `SUCCESS` + `LOW/MEDIUM/HIGH` | `report_count >= 1`, `last_reported_at` 있음. `is_conflicted`는 boolean. | 정상 결과를 저장한다. 충돌 여부와 제보 수를 함께 사용할 수 있다. |
| `SUCCESS` + `UNKNOWN`, 유효 제보 있음 | 등급 동률. `report_count >= 2`, `is_conflicted=true`, `last_reported_at` 있음, `summary=null`. | 제보 간 충돌로 등급을 정하지 못한 상태로 저장한다. |
| `SUCCESS` + `UNKNOWN`, 유효 제보 없음 | `report_count=0`, `is_conflicted=false`, `summary=null`, `last_reported_at=null`. | 기존 혼잡도 표시를 내린다. 핀 위치 자체는 삭제하지 않는다. |
| `PARTIAL` | 현재 계산 대상의 일부 분석 실패. 등급·요약·제보 시각·충돌·제보 수는 모두 `null`. | 최근 처리 상태만 갱신하고 마지막 정상 결과를 만료 전까지만 유지한다. |
| `FAILED` | 현재 계산 대상에 대한 분석·결과 구성이 실패. 위와 같이 결과 필드 5개는 모두 `null`. | 최근 처리 상태만 갱신하고 마지막 정상 결과를 만료 전까지만 유지한다. |

`UNKNOWN`은 정상 처리 결과이며 기술적 실패가 아니다. 무관한 글이나 해석이 불확실한 댓글만 있으면 유효 제보가 없는 정상 결과가 될 수 있다. 일부 처리 결과를 최종 등급으로 오해하지 않도록 `PARTIAL`에는 후보 등급·요약을 전달하지 않는다.

`report_count=1`이면 근거 부족으로 구분한다. 원인을 뒷받침할 근거가 없으면 `summary=null`이다. 최종 등급이 정해졌더라도 충돌이 있으면 원인을 확정적으로 표현하지 않도록 이 초안에서는 `summary=null`로 둔다. 원인 없이 충돌 안내 문구를 원인 필드에 넣지는 않는다.

#### 최신 결과 적용과 표시 만료

1. Spring은 핀별로 마지막 수신 버전과 마지막 정상 결과를 구분해 저장한다. 더 큰 `result_version`만 적용한다. ID 문자열이나 도착 순서로 최신 여부를 판단하지 않는다.
2. 동일 버전·동일 내용은 중복으로 확인하고 더 작은 버전은 적용하지 않은 채 확인한다. 동일 버전의 다른 내용은 `409`다. AI는 재시작·보관 정리 후에도 핀의 결과 버전을 이전 값보다 작게 다시 발급하지 않는다.
3. 결과 배열에 같은 핀이 두 번 있거나 존재하지 않는 핀이 있으면 전체 요청을 `422`로 거절한다. 요청에 없는 핀은 변경하지 않는다.
4. 정상 결과의 `last_reported_at`은 `computed_at - 20분 < last_reported_at <= computed_at`을 만족해야 한다. 이전 문맥이나 무관 댓글의 시각으로 갱신하지 않는다.
5. Spring은 마지막 정상 결과의 `last_reported_at + 20분`에 도달하면 등급·요약 표시를 종료한다. AI의 비활성화 결과를 받지 못해도 종료한다. 이미 만료한 결과가 늦게 도착하면 표시하지 않는다.
6. `PARTIAL`·`FAILED`·HTTP 오류·재전송으로 기존 정상 결과나 만료 시각을 덮어쓰지 않는다. 새 `SUCCESS`를 받으면 정상 결과를 교체하고 갱신 지연 상태를 해제한다.
7. AI는 등급·요약·제보 시각·충돌·제보 수·처리 상태가 바뀌면 새 버전으로 전달한다. 계산 시각만 달라진 동일 결과를 매 주기 전달하지 않는다. 제보가 없어진 핀도 정상적인 근거 없음 결과로 전달한다.

별도의 `active`, `valid_until` 필드는 추가하지 않는다. 근거 없음은 상태 표로, 표시 만료는 기존 `last_reported_at + 20분` 규칙으로 판별한다. 이 만료 시각까지 결과가 변하지 않는다는 뜻은 아니다.

#### 결과 저장 확인 — 200 OK

| 필드 | 의미 |
| --- | --- |
| `delivery_id` | 확인한 전달 ID를 그대로 반환한다. |
| `status` | `ACKNOWLEDGED`. 모든 핀에 대해 상태를 저장했거나 중복·이전 버전임을 확인했다는 뜻이다. |

Spring은 단순히 요청을 읽은 시점이 아니라 결과를 저장·확인한 뒤 응답한다. `PARTIAL`·`FAILED`도 최근 처리 상태를 저장했다면 확인할 수 있다. 이는 분석 성공을 뜻하지 않는다.

결과 전송에 실패하면 AI는 같은 `delivery_id`와 본문으로 재전송한다. 요청을 나누거나 핀 구성을 바꾸면 새로운 `delivery_id`를 사용하고 기존 핀의 `result_version`은 유지한다. 같은 전달 ID에 다른 본문을 사용하면 `409`다. 일부 저장 후 서버가 중단됐더라도 재전송된 핀별 버전을 확인해 안전하게 마무리할 수 있어야 한다.

### C. Spring·FE 표시와 오류 처리

#### 지도 표시

| 상황 | 표시 기준 |
| --- | --- |
| 유효한 정상 등급 | 등급·원인 요약·마지막 제보 시각 표시. 충돌 및 제보 1건 여부를 구분 |
| 유효 제보가 있는 `UNKNOWN` | 제보 충돌로 등급을 정하지 못한 상태 |
| 정상 처리 결과 유효 제보 없음 | 혼잡도 표시 종료 |
| `PARTIAL`·`FAILED`, 이전 정상 결과는 유효 | 기존 결과에 갱신 지연 표시 |
| 실패 상태이며 이전 정상 근거가 없거나 만료 | 혼잡 등급 없이 확인 불가 표시 |

Spring→FE API의 실제 표시 필드명은 해당 API에서 확정한다. 접수 성공만으로 새 정상 결과가 생겼거나 갱신 지연이 해제됐다고 판단하지 않는다.

#### 실패 위치별 처리

| 상황 | 처리 주체와 동작 |
| --- | --- |
| 신규 데이터 접수의 일시 오류·응답 유실 | Spring이 다음 60초 전달 주기에 같은 요청 또는 같은 항목 ID로 재전송 |
| 접수 후 분석 실패 | AI가 다음 60초 처리 주기에 재시도. 접수 성공을 취소하거나 Spring에 원문 전체를 다시 요구하지 않음 |
| 핀 결과 전송의 일시 오류·응답 유실 | AI가 저장된 결과를 재전송. 이를 위해 모델 분석을 다시 실행하지 않음 |
| AI 장애로 결과 전달 자체가 없음 | Spring은 기존 정상 결과의 만료를 계속 검사 |

#### HTTP 상태

| HTTP | 의미 |
| --- | --- |
| `202` | AI 접수 API에서 요청 전체의 저장·기접수 확인 |
| `200` | Spring 결과 수신 API에서 요청 전체의 저장·버전 확인 |
| `401` / `403` | 서버 간 인증·권한 오류. 연결 설정 수정 |
| `409` | 동일 식별자·버전과 본문의 충돌. 원인 확인 후 수정 |
| `413` | 합의한 HTTP 수신 상한 초과. 요청을 나누어 전달 |
| `422` | 필드·ID·시각·상태별 값 등 계약 위반. 같은 잘못된 요청 반복 금지 |
| `429` | API 수신 처리량 한도 초과. 다음 허용 시점에 재전송 |
| `500` / `503` | 서버·저장소 일시 오류. 저장 여부가 불확실할 수 있으므로 같은 식별자로 재전송 |

오류 본문은 `code`, `message` 두 문자열로 통일한다. 프록시 오류·시간 초과·연결 종료로 JSON이 없으면 HTTP 상태나 연결 예외로 판단한다. HTTP 오류가 없더라도 핀의 `PARTIAL`·`FAILED`는 별도 처리한다.

접수 API의 대기 제한은 저장·확인까지 적용한다. 이전의 AI 분석 50초·Spring 대기 55초 설정은 승계하지 않는다. 응답 대기 종료는 서버 저장이나 이미 접수된 분석 작업을 취소하지 않는다.

#### 연동 전 확정할 운영값

- Spring의 `/congestion_results` 경로, 양쪽 서버 주소와 인증 방식.
- 양쪽 API의 HTTP 바이트·항목 수 상한, 연결·응답 대기 시간.
- 결과 전송 재시도 간격과 재전송 가능한 기간. AI의 기본 24시간 보관보다 긴 재전송을 허용한다면 중복 확인 기록을 함께 유지해야 한다.
- 충돌 시 `summary=null` 처리와 제보 수·충돌의 FE 표현. 이 초안의 적용 표를 기준으로 팀과 확정한다.

수치가 미정인 항목을 성능 보장으로 해석하지 않는다. 원문은 분석 성공 후 정리하더라도 약속한 재전송 기간의 접수 식별 정보는 보존해야 한다.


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



### 3. 혼잡도 분석 (`/congestion_batch`, `/congestion_results`)

- **Spring 역할:** 원본 저장, 핀 배정, 신규 글·댓글 전달, 결과 수신 API 제공, 최종 핀 결과 저장·표시·만료.
- **AI 역할:** 신규 자료를 저장한 뒤 접수 확인, 이전 상태·요약을 활용한 분석, 핀별 결과·처리 상태 전달. 신규 글 없이 시간만 지나 결과가 달라지는 경우도 처리한다.
- **연동 방향:** Spring → AI 접수 API, AI → Spring 결과 수신 API. 접수 요청과 결과 전달은 일대일로 대응하지 않는다.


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



### `/congestion_batch` — POST, Spring → AI

#### Request — 새 원글과 기존 원글의 새 댓글

102번 핀의 게시글 101번은 새 글이다. 같은 핀의 게시글 100번은 이미 접수됐으며 이번에는 그 글의 새 댓글 201번만 보낸다. 게시글 100번의 본문은 반복하지 않는다.

```json
{
  "request_id": "req-20260916-110000",
  "requested_at": "2026-09-16T11:00:00+09:00",
  "pins": [
    {
      "pin_id": 102,
      "location_name": "강남역 11번 출구",
      "posts": [
        {
          "post_id": 101,
          "author_key": "author-a",
          "created_at": "2026-09-16T10:59:10+09:00",
          "content": "공연이 끝나서 출구 앞에 사람이 몰렸어요."
        }
      ],
      "comments": [
        {
          "comment_id": 201,
          "post_id": 100,
          "author_key": "author-b",
          "created_at": "2026-09-16T10:59:40+09:00",
          "content": "지금도 공연 관람객이 많아서 줄 서서 움직여요."
        }
      ]
    }
  ]
}
```

댓글만 추가된 다음 요청에서는 `posts: []`로 보내고 `comments`에 새 댓글만 넣는다.

#### Response — 접수 확인 (202)

```json
{
  "request_id": "req-20260916-110000",
  "requested_at": "2026-09-16T11:00:00+09:00",
  "status": "ACCEPTED"
}
```

Spring은 이 요청의 자료가 접수됐다고 기록한다. 아직 핀의 혼잡도·요약을 갱신하지 않는다.

### `/congestion_results` — POST, AI → Spring

#### Request — 정상 결과 전달

이 예시는 위의 새 제보 2건만 현재 집계에 사용되고 모두 HIGH로 판정된 경우다. 기존 게시글 100번은 문맥에 사용되더라도 집계 근거에는 포함되지 않는 상황을 가정한다.

```json
{
  "delivery_id": "delivery-20260916-001",
  "pins": [
    {
      "pin_id": 102,
      "status": "SUCCESS",
      "overall_level": "HIGH",
      "summary": "공연 종료로 인파가 몰리고 있어요.",
      "last_reported_at": "2026-09-16T10:59:40+09:00",
      "result_version": 12,
      "computed_at": "2026-09-16T11:00:05+09:00",
      "is_conflicted": false,
      "report_count": 2
    }
  ]
}
```

Spring은 핀 102의 저장된 버전보다 12가 크면 정상 결과를 교체한다. 이후 결과가 오지 않으면 11:19:40에 혼잡도 표시를 종료한다.

#### Response — 결과 저장 확인 (200)

```json
{
  "delivery_id": "delivery-20260916-001",
  "status": "ACKNOWLEDGED"
}
```

#### Request — 일부 핀 처리 실패

이후 분석에서 핀 102는 일부 항목 처리에 실패하고 핀 103은 결과를 만들지 못한 경우다. 이 요청도 Spring이 상태를 기록한 뒤 `200 + ACKNOWLEDGED`로 확인한다.

```json
{
  "delivery_id": "delivery-20260916-002",
  "pins": [
    {
      "pin_id": 102,
      "status": "PARTIAL",
      "overall_level": null,
      "summary": null,
      "last_reported_at": null,
      "result_version": 13,
      "computed_at": "2026-09-16T11:01:10+09:00",
      "is_conflicted": null,
      "report_count": null
    },
    {
      "pin_id": 103,
      "status": "FAILED",
      "overall_level": null,
      "summary": null,
      "last_reported_at": null,
      "result_version": 3,
      "computed_at": "2026-09-16T11:01:10+09:00",
      "is_conflicted": null,
      "report_count": null
    }
  ]
}
```

Spring은 102의 최근 수신 버전을 13으로 기록하되, 버전 12의 정상 결과는 11:19:40까지만 유지한다. 핀 103도 자신이 가진 마지막 정상 결과의 유효 시간을 따른다. 이후 AI가 성공 결과를 보내면 더 큰 버전으로 정상 결과를 교체한다.

#### Request — 유효 제보가 있어도 등급 동률

```json
{
  "delivery_id": "delivery-20260916-003",
  "pins": [
    {
      "pin_id": 103,
      "status": "SUCCESS",
      "overall_level": "UNKNOWN",
      "summary": null,
      "last_reported_at": "2026-09-16T11:01:40+09:00",
      "result_version": 4,
      "computed_at": "2026-09-16T11:02:05+09:00",
      "is_conflicted": true,
      "report_count": 2
    }
  ]
}
```

분석 실패가 아니라 제보 충돌로 등급을 정하지 못한 정상 결과다. 다음 예시의 근거 없음과 구분한다.

#### Request — 유효 제보가 모두 만료

```json
{
  "delivery_id": "delivery-20260916-004",
  "pins": [
    {
      "pin_id": 102,
      "status": "SUCCESS",
      "overall_level": "UNKNOWN",
      "summary": null,
      "last_reported_at": null,
      "result_version": 14,
      "computed_at": "2026-09-16T11:21:00+09:00",
      "is_conflicted": false,
      "report_count": 0
    }
  ]
}
```

Spring은 근거 없음 상태를 저장한다. 이 메시지가 늦어지더라도 기존 정상 결과의 만료 시각부터 혼잡도 표시를 내려야 한다.

#### Error — 접수 요청의 식별자 충돌 (409)

```json
{
  "code": "REQUEST_CONFLICT",
  "message": "같은 request_id에 다른 요청 내용이 전달됐습니다."
}
```

### 혼잡도 연동 흐름

```mermaid
sequenceDiagram
    participant S as Spring
    participant A as AI 서버
    S->>A: POST /congestion_batch (신규 글·댓글)
    A-->>S: 202 ACCEPTED (저장 확인)
    Note over A: 이전 상태와 신규 자료 분석
    A->>S: POST /congestion_results (핀 결과·처리 상태)
    S-->>A: 200 ACKNOWLEDGED (저장 확인)
    Note over A: 새 접수 없이 시간 경과로 결과 변경 가능
    A->>S: POST /congestion_results (변경·만료 결과)
    S-->>A: 200 ACKNOWLEDGED
```
