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
| POST   | `/api/v1/post-analyses` | 커뮤니티 게시글에서 혼잡도  추출 |





---

## 2. API 입/출력 명세

### 공통입력스키마

```python
from pydantic import BaseModel


class TaxiMeterRequest(BaseModel):
    image_URL: str
    ride_channel_id: str


class ReceiptRequest(BaseModel):
    ride_channel_id: str
    image_URL: str
    success : bool

from enum import Enum

from pydantic import BaseModel, Field


class PostAnalysisRequest(BaseModel):
    post_id: str
    content: str = Field(min_length=1, max_length=2000)

```

#### 입력 필드 설명

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `post_id` | `str` | 분석 대상 게시글의 ID |
| `content` | `str` | 혼잡도를 분석할 게시글 본문 |

현재 MVP의 AI 모델은 게시글 한 건의 혼잡 관련성과 혼잡 상태를 분석한다.

위치, 작성 시각, 작성자, 데이터 출처 등의 정보는 백엔드에서 관리하며, 현재 AI 모델 추론에 사용하지 않으므로 요청값에서 제외한다.

추후 혼잡도 집계 기능을 구현할 때 위치와 작성 시각은 별도의 집계 API 입력값으로 추가한다.


### 공통출력스키마

```python
class TaxiMeterResponse(BaseModel):
    cost: int


class ReceiptResponse(BaseModel):
    amount_cost: int
    transfer_info: str
    sender_name: str
    send_time: str
    success : bool
```

```python
class RelevanceLabel(str, Enum):
    RELEVANT = "RELEVANT"
    IRRELEVANT = "IRRELEVANT"
    UNCERTAIN = "UNCERTAIN"


class CrowdingLevel(str, Enum):
    LOW = "LOW"
    NORMAL = "NORMAL"
    CROWDED = "CROWDED"
    VERY_CROWDED = "VERY_CROWDED"
    UNKNOWN = "UNKNOWN"


class ReasonCode(str, Enum):
    EMPTY = "EMPTY"
    SEAT_AVAILABLE = "SEAT_AVAILABLE"
    STANDING = "STANDING"
    LONG_QUEUE = "LONG_QUEUE"
    BOARDING_FAILURE = "BOARDING_FAILURE"
    DELAY = "DELAY"
    ACCIDENT = "ACCIDENT"
    CROWD_SURGE = "CROWD_SURGE"
    OTHER = "OTHER"


class PostAnalysisResponse(BaseModel):
    post_id: str
    relevance: RelevanceLabel
    crowding_level: CrowdingLevel
    reason_codes: list[ReasonCode] = []

```

#### 출력 필드 설명

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `post_id` | `str` | 분석한 게시글의 ID |
| `relevance` | `enum` | 게시글이 혼잡도와 관련 있는지 나타내는 값 |
| `crowding_level` | `enum` | 게시글에서 분석한 혼잡 단계 |
| `reason_codes` | `list` | 혼잡도 판단의 근거가 된 원인 목록 |

#### 관련성 분류 기준

| 값 | 설명 | 혼잡도 집계 사용 여부 |
| --- | --- | ---: |
| `RELEVANT` | 혼잡 상태를 직접적으로 언급한 게시글 | 사용 |
| `IRRELEVANT` | 혼잡 상태와 관계없는 게시글 | 제외 |
| `UNCERTAIN` | 내용이 모호하여 혼잡 관련성을 판단하기 어려운 게시글 | 제외 |

`IRRELEVANT`과 `UNCERTAIN`은 모델 분석 실패가 아니라 정상적인 분석 결과다. 따라서 AI API는 `200 OK`로 응답하고, 백엔드가 혼잡도 집계 대상에서 제외한다.

#### 혼잡 단계 분류 기준

| 값 | 설명 |
| --- | --- |
| `LOW` | 이용자가 적거나 자리가 충분한 상태 |
| `NORMAL` | 일반적인 이용에 큰 불편이 없는 상태 |
| `CROWDED` | 사람이 많아 이동이나 탑승에 불편이 있는 상태 |
| `VERY_CROWDED` | 긴 대기열, 탑승 실패 등 심각한 혼잡 상태 |
| `UNKNOWN` | 무관하거나 모호하여 혼잡도를 판단할 수 없는 상태 |

#### MVP 출력 스키마 간소화

MVP에서는 실제 서비스 기능에 필요한 다음 값만 반환한다.

```text
post_id
relevance
crowding_level
reason_codes
```

다음 값은 현재 백엔드에서 활용하지 않거나 검증 기준이 마련되지 않았으므로 MVP 출력에서 제외한다.

- `api_version`: 엔드포인트의 `/v1`으로 관리
- `request_id`: 단건 요청에서는 `post_id`로 요청과 응답 연결
- `analyzed_at`: 백엔드가 결과 저장 시각 관리
- `model_version`: 초기에는 AI 서버 로그에서 관리
- `confidence`: 신뢰도 보정 및 활용 기준 마련 후 추가

특히 검증되지 않은 confidence 값을 임의로 반환하지 않는다. 추후 검증 데이터와 신뢰도 임계값이 마련되고 실제 혼잡도 집계에 사용하게 되면 선택 필드로 추가한다.

---



## 3. API 역할 및 연동 관계



### 1. 미터기 (`/taxi_meter`)

- **주요 기능**: 미터기 사진에서 택시 금액을 추출한다. 
- **핵심 역할**: 미터기 사진에서 택시 금액을 추출하는 역할 
- **연동**:
  - 입력: `image_URL`, `ride_channel_id`
  - 출력: `cost`



### 2. 영수증 (`/receipt`)

- **주요 기능**: 영수증 사진에서 영수증 정보를 추출한다. 
- **핵심 역할**: 영수증 사진에서 송금 금액, 이체 완료 정보, 보낸사람 명, 보낸 날짜와 시각을 추출하는 역할 
- **연동**:
  - 입력: `ride_channel_id`, `image_URL`
  - 출력: `amount_cost`, `transfer_info`, `sender_name`, `send_time`


### 3. 게시글 기반 혼잡도 분석 (`/api/v1/post-analyses`)

- **주요 기능**: 커뮤니티 게시글에서 혼잡 관련성, 혼잡 단계 및 혼잡 원인을 추출한다.
- **핵심 역할**: 사용자가 작성한 자연어 게시글을 백엔드에서 저장하고 활용할 수 있는 구조화된 혼잡 신호로 변환한다.
- **호출 주체**: 프론트엔드가 직접 호출하지 않고 백엔드 서버가 호출한다.
- **입력**:
  - `post_id`
  - `content`
- **출력**:
  - `post_id`
  - `relevance`
  - `crowding_level`
  - `reason_codes`

#### 서비스 연동 흐름

```text
사용자
  ↓ 게시글 작성
Frontend
  ↓
Backend
  ├─ 게시글 DB 저장
  ├─ analysis_status = PENDING
  └─ 사용자에게 게시글 작성 성공 응답
             ↓
      백엔드 분석 작업
             ↓
POST /api/v1/post-analyses
             ↓
        FastAPI AI 서버
             ↓
혼잡 관련성·혼잡 단계·원인 코드 반환
             ↓
Backend
  ├─ AI 분석 결과 저장
  └─ analysis_status = COMPLETED
```

게시글 작성과 AI 분석은 분리한다.

백엔드는 먼저 게시글을 저장하고 사용자에게 작성 성공 결과를 반환한다. 이후 별도의 백그라운드 작업으로 AI API를 호출한다.

따라서 AI 서버가 느리거나 분석에 실패하더라도 사용자의 게시글 작성은 실패하지 않는다.

#### 백엔드 분석 상태

다음 값은 AI API 출력값이 아니라 백엔드가 관리하는 작업 상태다.

| 상태 | 설명 |
| --- | --- |
| `PENDING` | 게시글 저장 후 AI 분석을 기다리는 상태 |
| `PROCESSING` | 백엔드가 AI API를 호출하고 있는 상태 |
| `COMPLETED` | AI 분석이 정상적으로 완료된 상태 |
| `RETRYING` | 일시적인 오류로 재시도를 기다리는 상태 |
| `FAILED` | 정해진 재시도 횟수를 초과한 상태 |

혼잡도와 무관한 게시글도 AI 분석은 정상적으로 완료된 것이므로 백엔드는 `COMPLETED`로 저장한다.

#### 분석 결과 처리

```text
RELEVANT
→ 게시글 정상 노출
→ 혼잡도 분석 결과 저장
→ 추후 혼잡도 집계에 사용

IRRELEVANT
→ 게시글 정상 노출
→ 분석 결과 저장
→ 혼잡도 집계에서 제외

UNCERTAIN
→ 게시글 정상 노출
→ 분석 결과 저장
→ MVP 혼잡도 집계에서 제외

AI API 호출 실패
→ 게시글 정상 노출
→ 백엔드에서 일정 횟수 재시도
→ 재시도 초과 시 FAILED
```

#### 현재 MVP 범위

- 커뮤니티 원글 한 건 분석
- 혼잡 관련성 분류
- 혼잡 단계 분류
- 혼잡 원인 코드 추출
- 분석 결과를 백엔드에 반환

#### 현재 MVP 제외 범위

- 댓글 문맥 분석
- 여러 게시글을 결합한 최종 장소 혼잡도 집계
- 서울시 실시간 도시데이터 연동
- 공식 데이터와 커뮤니티 데이터 융합
- 사용자별 신뢰도 계산
- confidence 기반 가중치 계산
- 게시글 자동 삭제 또는 작성 차단

댓글은 부모 게시글의 문맥에 의존하고 동일한 상황이 중복 집계될 가능성이 있으므로 MVP 분석 대상에서 제외한다.

서울시 실시간 도시데이터는 MVP에서 모델 결과 검증에 활용하고, 실시간 융합 기능은 이후 단계에서 별도의 집계 모듈로 구현한다.

#### 모델 변경 대응

백엔드는 AI 모델의 종류나 내부 출력값을 알 필요가 없다.

```text
규칙 기반 모델
→ 한국어 분류 모델
→ 경량 LLM
→ 파인튜닝 모델
```

모델이 변경되더라도 AI API는 다음 표준값을 유지한다.

```text
relevance
crowding_level
reason_codes
```

이를 통해 모델을 변경하거나 개선하더라도 백엔드 API 연동 코드는 그대로 유지할 수 있다.

#### 오류 처리

| 상황 | HTTP 상태 | 백엔드 처리 |
| --- | ---: | --- |
| 정상 분석 | `200` | 결과 저장 후 `COMPLETED` |
| 혼잡도와 무관한 게시글 | `200` | 결과 저장 후 집계에서 제외 |
| 판단하기 어려운 게시글 | `200` | `UNCERTAIN` 저장 후 집계에서 제외 |
| 본문이 비어 있음 | `422` | 요청 데이터 확인 |
| 모델을 사용할 수 없음 | `503` | 일정 시간 후 재시도 |
| 모델 추론 시간 초과 | `504` | 일정 시간 후 재시도 |
| 재시도 횟수 초과 | 해당 없음 | 백엔드에서 `FAILED` 처리 |




---



## 4. API 호출 및 응답 예시



### `/taxi_meter` — POST



#### Request

```
image_URL : str (미터기 사진 URL)
ride_channel_id : str (동승 채널 ID)
```



#### Response

```
success : bool (성공 여부)
cost : int (택시 금액)
```



### `/receipt` — POST



#### Request

```
ride_channel_id : str (동승 채널 ID)
image_URL : str (영수증 사진 URL)
```



#### Response

```
success : bool (성공 여부)
amount_cost : int (송금 금액)
transfer_info : str (이체완료)
sender_name : str (보낸사람 명)
send_time : 날짜 or str (보낸 날짜와 시각)
```

### `/api/v1/post-analyses` — POST

#### Request

```json
{
  "post_id": "post-1532",
  "content": "강남역 2호선 줄이 너무 길어서 두 대째 못 타고 있어요."
}
```

#### Response — 혼잡 관련 게시글

```json
{
  "post_id": "post-1532",
  "relevance": "RELEVANT",
  "crowding_level": "VERY_CROWDED",
  "reason_codes": [
    "LONG_QUEUE",
    "BOARDING_FAILURE"
  ]
}
```

#### Response — 혼잡도와 무관한 게시글

```json
{
  "post_id": "post-1533",
  "relevance": "IRRELEVANT",
  "crowding_level": "UNKNOWN",
  "reason_codes": []
}
```

#### Response — 판단하기 어려운 게시글

```json
{
  "post_id": "post-1534",
  "relevance": "UNCERTAIN",
  "crowding_level": "UNKNOWN",
  "reason_codes": []
}
```

#### Response — 입력값 오류

```json
{
  "detail": [
    {
      "loc": [
        "body",
        "content"
      ],
      "msg": "String should have at least 1 character",
      "type": "string_too_short"
    }
  ]
}
```

#### Response — 모델 사용 불가

```json
{
  "detail": {
    "code": "MODEL_UNAVAILABLE",
    "message": "혼잡도 분석 모델을 사용할 수 없습니다."
  }
}
```


