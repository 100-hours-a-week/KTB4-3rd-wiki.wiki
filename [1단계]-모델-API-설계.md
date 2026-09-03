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
| POST   | `/congestion_extract`   | 게시글에서 혼잡도 분석, 혼잡 원인 추출 |
| POST   | `/congestion_summary`   | 위치별 혼잡 원인 요약 생성 |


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


class CongestionExtractRequest(BaseModel):
    post_id: str
    title: str
    content: str


class CongestionSignal(BaseModel):
    congestion_level: str
    cause_text: str | None
    cause_codes: list[str]


class CongestionSummaryRequest(BaseModel):
    location_name: str
    overall_level: str
    signals: list[CongestionSignal]
```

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


class CongestionExtractResponse(BaseModel):
    relevance: str
    congestion_level: str
    cause_codes: list[str]
    cause_text: str | None
    location_text: str | None
    confidence: float


class CongestionSummaryResponse(BaseModel):
    summary: str
    is_conflicted: bool
```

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



### 3. 혼잡 신호 추출 (`/congestion_extract`)

- **주요 기능**: 커뮤니티 게시글 1건을 분석해 혼잡 신호를 추출한다.
- **핵심 역할**: 
  - 게시글이 혼잡과 관련 있는지 판단, 혼잡 단계, 혼잡 원인, 제목이나 본문 내 상세 위치 표현을 추출하는 역할. 
  - 과거 회상·미래 예상·질문 글은 혼잡 단계를 `UNKNOWN`으로 판정한다. (예시: 과거 회상("아까 막혔었는데"), 미래 예상("주말엔 막힐 듯"), 단순 질문("지금 많이 막히나요?")) 
  -위치별 점수 집계와 핀 표시 판단은 Spring이 담당한다.
- **연동**:
  - 입력: `post_id`, `title`, `content` (게시글 저장 후 Spring이 비동기 호출)
  - 출력: `relevance`, `congestion_level`, `cause_codes`, `cause_text`, `location_text`, `confidence`



### 4. 혼잡 원인 요약 (`/congestion_summary`) — MVP (혼잡 신호 추출) 구현 후

- **주요 기능**: 같은 위치의 추출된 혼잡 신호들을 모아 대표 원인 요약 문장을 생성한다.
- **핵심 역할**: 혼잡도 핀 클릭 시 말풍선에 표시할 요약 텍스트 1문장을 생성하는 역할. 신호 간 내용이 상충하면 `is_conflicted`로 표시한다. 게시글 원문이 아닌 `/congestion_extract`가 추출한 신호만 입력받는다 (작성자 정보 비노출). 최근성·댓글 수 기반 가중치 계산과 중요도순 정렬은 Spring이 수행해 전달하며, 요약 결과의 캐시와 40자 초과 말줄임 처리도 Spring이 담당한다.
- **연동**:
  - 입력: `location_name`, `overall_level`, `signals` (핀 클릭 시 캐시에 요약이 없으면 Spring이 호출)
  - 출력: `summary`, `is_conflicted`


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



### `/congestion_extract` — POST

#### Request

```yaml
post_id: str # 게시글 ID
title: str # 게시글 제목
content: str # 게시글 내용 (최대 500자)
```

#### Response

```yaml
relevance: str # 혼잡 관련 여부 (RELEVANT, IRRELEVANT, UNCERTAIN)
congestion_level: str # 작성 시점 현재의 혼잡 단계 (LOW, MEDIUM, HIGH, UNKNOWN)
cause_codes: list[str] # 혼잡 원인 코드 — 판정·집계·평가용 (CROWD, TRAFFIC_JAM, LONG_QUEUE, BOARDING_FAILURE, ACCIDENT, DELAY, SERVICE_DISRUPTION)
cause_text: str | None # 혼잡 원인 한 구절 — 요약 문장 재료 (예: 퇴근 시간대 인파. 없으면 null), 
location_text: str | None # 제목, 본문에서 추출한 상세 위치 표현 (없으면 null),
confidence: float # 판정 확신도 (0.0 ~ 1.0)
```
> **`cause_codes` vs `cause_text`** — 혼잡 원인을 두 형태로 담으려 한 이유
>
> 예) 게시글: *"퇴근길이라 사람 진짜 많네요. 택시도 안 잡혀요"*
> - `cause_codes: ["CROWD", "BOARDING_FAILURE"]` → **코드용**. 정해진 값만 오므로 서버가 if문으로 처리 가능 (사고·지연 핀 판정, 통계 집계에서 사용)
> - `cause_text: "퇴근 시간대 인파"` → **요약 문장용**. 코드에 없는 구체적 이유("퇴근")를 담아, 핀 클릭 시 요약 문장("퇴근하는 분들이 많아요")의 재료가 됨
>
> `cause_codes`만 있으면 요약을 하기 위한 정보가 부족하고, `cause_text`만 있으면 서버가 사고·지연을 판정할 수 없어 둘 다 필요하다고 판단.
 

#### 응답 예시

```json
{
  "relevance": "RELEVANT",
  "congestion_level": "HIGH",
  "cause_codes": ["LONG_QUEUE", "CROWD"],
  "cause_text": "콘서트 종료 인파",
  "location_text": "판교역 11번 출구",
  "confidence": 0.86
}
```

### `/congestion_summary` — POST

#### Request

```yaml
location_name: str # 위치 표시명 (예: 판교역)
overall_level: str # 위치의 집계된 전체 혼잡 등급 (LOW, MEDIUM, HIGH)
signals: list # 해당 위치의 유효 신호 목록 — Spring이 중요도(최근성·댓글 수) 내림차순으로 정렬해 전달, 첫 신호가 대표 신호
  - congestion_level: str # 신호의 혼잡 단계 (LOW, MEDIUM, HIGH)
    cause_text: str | None # 신호의 혼잡 원인 구절 — 요약 문장 재료
    cause_codes: list[str] # 신호의 혼잡 원인 코드 — 상충 판정용
```

> **정렬을 Spring이 하는 이유** — 어떤 제보를 요약의 중심에 둘지는 계산으로 정할 수 있는 문제이기 때문에 Spring에서 집계할 때 계산해서 받는 것이 맞다고 판단했다.
>
> 예) 2분 전 제보(댓글 12개)와 8분 전 제보(댓글 0개)가 함께 있으면 앞의 것이 대표 신호가 되어야 한다.
> 이 판단을 LLM에 맡기면 호출할 때마다 결과가 달라져 테스트할 수 없다 (사전 실험에서 LLM이 산술 규칙을 어기는 것을 확인).
> 그래서 Spring이 가중치를 계산해 **중요도순으로 정렬한 뒤** 전달하고, 모델은 "첫 신호를 중심으로 요약"만 하면 된다.
> 정렬 기준이 바뀌어도 Spring만 수정하면 되고, 신호가 많을 때 상위 N건만 잘라 보낼 수도 있다.

#### Response

```yaml
summary: str # 대표 혼잡 원인 요약 문장 (40자 초과 시 Spring이 말줄임 처리)
is_conflicted: bool # 신호 간 상충 여부 (true면 "제보 내용이 일치하지 않음" 표시)
```

#### 호출 예시

```json
{
  "location_name": "판교역",
  "overall_level": "HIGH",
  "signals": [
    { "congestion_level": "HIGH", "cause_text": "콘서트 종료 인파", "cause_codes": ["LONG_QUEUE", "CROWD"] },
    { "congestion_level": "HIGH", "cause_text": "택시가 안 잡힘", "cause_codes": ["BOARDING_FAILURE"] },
    { "congestion_level": "MEDIUM", "cause_text": null, "cause_codes": ["CROWD"] }
  ]
}
```

#### 응답 예시

```json
{
  "summary": "콘서트 종료 인파로 택시 대기가 길어요",
  "is_conflicted": false
}
```

