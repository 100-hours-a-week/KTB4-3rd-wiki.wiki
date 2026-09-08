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
| POST   | `/congestion_batch`   | 위치별 혼잡도 분석 및 집계 |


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


class CongestionBatchResponse(BaseModel):
    groups: list[CongestionGroupResult]
    analyses: list[CongestionAnalysisResult]
```

### 혼잡도 입/출력 상세 명세 (`/congestion_batch`)

**MVP 범위:** 신규 신호의 LLM 분석과 위치별 혼잡도 집계를 제공한다. 원인 요약 생성은 제외하며, 응답에 `summary`·`summary_status` 필드를 보내지 않는다. 상충 안내 문구는 화면에서 `is_conflicted` 값에 따라 표시한다.

#### 공통사항: 타입과 nullable 표기

아래 규칙은 기능 3(`/congestion_batch`)에만 적용한다. 요청·응답은 `Content-Type: application/json`을 사용한다. 실제 AI 서버 주소와 인증 설정은 배포 환경에 맞춰 Spring·AI가 공유한다.

| 타입 표기 | 키 생략 | null 허용 | 의미 |
| --- | --- | --- | --- |
| `field: str` / `int` / `bool` | 불가 | 불가 | 지정한 타입의 값을 전달한다. |
| `field: str \| None` | 불가 | 허용 | 문자열 또는 JSON `null`을 전달한다. |
| `field: CongestionAnalysis \| None` / `object \| None` | 불가 | 허용 | 분석 객체 또는 JSON `null`을 전달한다. |
| `field: list[T]` / `list` | 불가 | 불가 | 배열을 전달하며, 항목이 없으면 `[]`로 표현한다. 원소 타입은 스키마를 따른다. |

- **`| None`이 있으면 nullable, 없으면 non-nullable이다.** Python의 `None`은 JSON에서 `null`로 표현한다.
- 현재 혼잡도 스키마의 모든 필드는 기본값이 없으므로 **키는 필수**다. `null` 허용은 키 생략 허용을 뜻하지 않는다.
- 이 규칙은 중첩 객체의 필드에도 적용한다. 분석 객체 자체가 `null`이면 내부 필드는 전달하지 않는다. 배열 원소에는 `null`을 허용하지 않는다.
- 필드마다 언제 `null`을 사용하는지는 아래 주석과 처리 조건을 따른다. Python 스키마는 필드·타입을 보여주며, 아래 입력 조건과 허용 값도 서버에서 검사한다.
- 문서에서 **신호**는 게시글·댓글 1건, **위치 묶음**은 `group_id`가 같은 신호들의 모음이다. `congestion_level`은 신호 1건의 혼잡 단계, `overall_level`은 위치 묶음의 최종 혼잡 단계다.

#### Request 필드 명세

```yaml
requested_at: str # 요청 기준 시각. 조회와 집계 모두 이 값으로 20분을 계산 (ISO 8601)
groups: list # 위치별 신호 목록
  - group_id: str # Spring이 정한 위치 묶음 ID
    location_name: str | None # 위치 묶음의 표시명 (없으면 null)
    signals: list # 이 위치의 최근 20분 신호 목록
      - signal_id: str # 게시글은 post-{게시글 ID}, 댓글은 cmt-{댓글 ID}
        kind: str # 신호 종류 (POST, COMMENT)
        author_key: str # 작성자 구분용 익명 키 — Spring이 요청마다 a1, a2로 매겨 보냄
        created_at: str # 신호의 최초 작성 시각 (ISO 8601, 수정 시각으로 바꾸지 않음)
        parent_post_id: str | None # 댓글이면 부모 게시글 ID, 게시글이면 null
        title: str | None # 신규 게시글의 제목. 제목 없음·댓글·기존 분석 재사용 시 null
        content: str | None # 새로 분석할 원문 (게시글·댓글 모두 1~500자). 기존 분석 재사용 시 null
        analysis: object | None # 이미 분석해둔 결과 (CongestionAnalysis). 신규 분석 대상이면 null
```

**Spring 요청 작성 규칙**

1. 최근 20분은 `requested_at - 20분 < created_at <= requested_at`으로 조회한다. 시각은 `+09:00` 같은 시간대 오프셋 또는 `Z`가 붙은 ISO 8601로 보내며, 삭제·블라인드된 신호는 제외한다.
2. 게시글은 `post-{게시글 ID}`, 댓글은 `cmt-{댓글 ID}`를 사용한다. 한 요청에서 `group_id`와 `signal_id`는 각각 중복되지 않아야 한다. 응답에도 같은 ID가 돌아온다.
3. 같은 작성자는 게시글·댓글 모두 같은 `author_key`를 사용한다. 다른 작성자는 다른 키를 쓰며, 다음 요청에서는 별칭을 다시 매겨도 된다.
4. 댓글은 부모 게시글의 위치 묶음에 넣고, 댓글 자신의 작성 시각으로 조회한다. `parent_post_id`는 댓글이면 `post-{부모 게시글 ID}`, 게시글이면 `null`이다. 부모 신호가 요청에 없어도 댓글을 보낼 수 있다.
5. 새로 분석할 때는 `content`에 원문, `analysis`에 `null`을 보낸다. 기존 분석을 재사용할 때는 반대로 보낸다. 두 키를 모두 포함하되 정확히 하나만 값이 있어야 한다.
6. 제목·본문 수정 또는 모델·프롬프트 변경 시 기존 분석을 재사용하지 않고 원문으로 다시 보낸다. 부모의 분석을 참고한 댓글도 부모 내용이 바뀌면 다시 분석한다.

필수 키 누락, 잘못된 타입·허용 값, 중복 ID, 시간 범위 초과, 잘못된 부모 ID 조합, 원문 길이·배타 조건 위반은 요청 전체를 `422`로 거절한다. 500자 초과 원문을 자동으로 자르지 않는다. `group_id`는 Spring이 정하는 ID이며, 예시의 격자 형식은 필수 규칙이 아니다.

#### Response 필드 명세

```yaml
groups: list # 요청의 group_id마다 결과 1개 (요청 순서와 다를 수 있음)
  - group_id: str # 요청의 묶음 ID
    overall_level: str # 위치의 혼잡 단계 (LOW, MEDIUM, HIGH, UNKNOWN)
    is_conflicted: bool # 제보 간 상충 여부 (true면 "제보 내용이 일치하지 않음" 표시)
    report_count: int # 혼잡 단계 계산에 사용한 단계 제보 수
    evidence_signal_ids: list[str] # 최종 단계 제보의 signal_id 목록 (created_at 최신순)
    last_reported_at: str | None # 그중 가장 최근 작성 시각 (없으면 null)
analyses: list # content로 보낸 신호마다 결과 1개. 기존 analysis로 보낸 신호는 제외
  - signal_id: str # 요청의 신호 ID (배열 순서가 아니라 이 값으로 연결)
    analysis: object | None # 분석 결과, 실패 시 null
```

**Spring 응답 처리 규칙**

- `groups`는 `group_id`, `analyses`는 `signal_id`로 연결한다. 배열 순서에 의존하지 않는다. 요청한 위치 묶음이나 신규 신호의 결과가 빠지거나 ID가 중복되면 해당 응답을 저장하지 않는다.
- `report_count`는 `evidence_signal_ids`의 개수다. `last_reported_at`은 그중 가장 최근 `created_at`이며, 단계 제보가 없으면 `null`이다.
- 정상 분석은 Spring이 저장해 다음 요청에 재사용한다. `UNKNOWN`·무관 판정도 정상 분석이며, `analysis=null`인 실패 결과만 저장하지 않는다.
- 실패 신호가 있는 위치 묶음은 아래 실패 처리 규칙을 먼저 적용한다. 나머지 위치 묶음 결과와 새로 성공한 분석을 함께 저장한다. 처리 중 신호가 수정·삭제됐으면 관련 결과를 저장하지 않고 다음 주기에 다시 계산한다.
- Spring은 `last_reported_at + 20분`에 도달한 결과와 `overall_level=UNKNOWN`인 결과를 지도에서 제외한다. 실패했다고 기존 결과의 만료를 연장하지 않는다. 요청에 빠진 위치 묶음을 삭제 명령으로 해석하지 않는다.

#### 공통 분석 객체 (`CongestionAnalysis`)

`CongestionAnalysis`는 요청의 `analysis`와 응답의 `analyses[].analysis`에서 같은 형식을 쓴다.

```yaml
relevance: str # 혼잡 관련 여부 (RELEVANT, IRRELEVANT, UNCERTAIN)
congestion_level: str # 작성 시점 현재의 혼잡 단계 (LOW, MEDIUM, HIGH, UNKNOWN)
cause_codes: list[str] # 혼잡 원인 코드 — 판정·집계·평가용 (CROWD, TRAFFIC_JAM, LONG_QUEUE, BOARDING_FAILURE, ACCIDENT, DELAY, SERVICE_DISRUPTION)
cause_text: str | None # 신호에서 추출한 원인 한 구절 (예: 퇴근 시간대 인파. 없으면 null)
location_text: str | None # 제목, 본문에서 추출한 상세 위치 표현 (없으면 null)
```

`cause_codes`는 원인 분류용 코드, `cause_text`는 해당 신호에서 추출한 구체적인 사유다. 두 값은 신호 분석 결과로 보관하며, 위치별 요약 문장을 뜻하지 않는다. `location_text`는 원문에서 추출한 위치 표현이며, 이것으로 `group_id`를 바꾸지 않는다.

`relevance=UNCERTAIN`은 혼잡 관련 여부가 불분명하다는 뜻이다. `congestion_level=UNKNOWN`은 혼잡 단계를 정할 수 없다는 뜻이며, 분석 실패와는 다르다. 댓글만으로 판단하기 어렵고 부모 신호도 없으면 추측해 단계를 채우지 않고 `UNKNOWN`을 사용한다.

#### 실패·타임아웃·UNKNOWN 처리

**초기 시간 설정:** AI는 요청 수신부터 응답까지 최대 **50초**, Spring은 응답을 최대 **55초** 기다린다. 호출 주기는 **60초**다. AI는 제한 시간이 지나면 진행 중인 작업을 중단하고 늦게 나온 결과를 사용하지 않는다. 이전 요청의 처리·저장이 끝나지 않았으면 다음 호출은 건너뛴다. 프록시가 있다면 Spring보다 먼저 응답을 끊지 않게 설정한다.

| 상황 | AI 응답 | Spring 처리 |
| --- | --- | --- |
| 일부 신호 분석 실패·시간 초과 | `200`. 해당 `analyses[].analysis=null`. 위치 결과는 성공 분석과 기존 분석으로 계산 | 성공 분석과 정상 위치 묶음은 저장. 실패 신호가 속한 위치 묶음은 새 결과로 덮어쓰지 않고 기존 결과를 만료 전까지만 유지 |
| 단계 제보 0건 또는 `signals=[]` | `200`. 아래의 `UNKNOWN` 결과 | 신호 분석 실패가 없는 경우 기존 핀을 내림. 실패 신호가 있으면 첫 번째 행의 처리 우선 |
| `groups=[]` | `200`, `groups=[]`, `analyses=[]`. LLM 호출 없음 | 기존 위치 결과를 일괄 삭제하지 않음. 만료 규칙은 그대로 적용 |
| 전체 모델 장애로 결과를 만들 수 없음 | `503`, 오류 JSON | 기존 결과를 만료 전까지만 유지하고 다음 주기에 재시도 |
| AI의 50초 제한 안에 응답을 만들지 못함 | `504`, 오류 JSON. `groups`·`analyses`는 반환하지 않음 | 기존 결과를 만료 전까지만 유지하고 다음 주기에 재시도 |
| Spring이 55초 안에 응답을 못 받음·연결 실패 | HTTP 응답이나 JSON이 없을 수 있음 | 호출 실패로 처리. 뒤늦은 결과를 저장하지 않고 다음 주기에 재시도 |
| 입력 오류 / 기타 서버 오류 | `422` / `500`, 오류 JSON | `422`는 입력을 수정. `500`은 다음 주기에 재시도 |

단계 제보가 없을 때 위치 결과는 `overall_level=UNKNOWN`, `is_conflicted=false`, `report_count=0`, `evidence_signal_ids=[]`, `last_reported_at=null`이다. 이번에 새로 분석한 신호는 단계가 `UNKNOWN`이어도 성공했다면 `analyses`에 분석 객체를 반환한다. 기존 분석으로 보낸 신호는 이 배열에 포함하지 않는다.

실패한 신호는 새 신호가 없어도 다음 주기에 다시 처리한다. 이때 최근 20분을 다시 조회하며, 같은 주기에서 즉시 반복 호출하지 않는다. AI가 유효한 응답을 만들 수 있는 부분 실패는 `200`으로 반환하고, 전체 실패·응답 시간 초과는 오류 응답으로 처리한다.

**오류 JSON**은 `code`와 `message` 두 문자열로 통일한다. 두 키 모두 필수이며 `null`을 허용하지 않는다. Spring은 HTTP 상태와 `code`로 처리하고, `message`는 원인 확인용으로 사용한다.

| HTTP | `code` | `message` 예시 |
| --- | --- | --- |
| `422` | `INVALID_REQUEST` | `content와 analysis 중 하나만 값이 있어야 합니다.` |
| `503` | `MODEL_UNAVAILABLE` | `모델 장애로 혼잡도 결과를 만들 수 없습니다.` |
| `504` | `BATCH_TIMEOUT` | `혼잡도 처리 시간이 50초를 초과했습니다.` |
| `500` | `INTERNAL_ERROR` | `혼잡도 처리 중 서버 오류가 발생했습니다.` |

이 형식은 기능 3에서 맞춰 반환할 오류 계약이며, FastAPI 기본 오류 형식을 그대로 사용한다는 뜻은 아니다. 프록시 오류처럼 JSON 형식이 다르거나 본문이 없어도 Spring은 HTTP 상태·연결 예외로 실패를 처리한다.

#### 4번 JSON 예시 해석

`groups`는 위치별 집계 결과이고, `analyses`는 이번에 새로 분석한 신호의 결과다. 예시의 `post-101`은 기존 분석을 재사용하므로 `analyses`에는 `cmt-9001`만 들어간다. 예시의 혼잡 단계·상충 여부는 현재 초기 집계 설정을 적용한 값이다.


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

- **주요 기능**: 게시글·댓글을 분석하고 위치별 혼잡 단계를 집계해 지도에 표시할 결과를 만든다.
- **MVP 처리**: **LLM 신호 분석 → AI 서버 코드 집계 → Spring 저장·지도 표시** 순서로 처리한다. LLM 원인 요약은 MVP에 포함하지 않는다.
- **핵심 역할**:
  - 신규 신호만 LLM으로 분석하고 저장된 분석은 재사용한다. 신호별 원인 정보는 이 분석에서 함께 추출하며, 별도 요약 호출은 하지 않는다.
  - 같은 작성자의 제보가 중복 반영되지 않도록 최신 신호를 사용한다. 혼잡 단계를 판정할 수 있는 신호를 집계하고, 근거가 없으면 `UNKNOWN`을 반환한다.
  - 최종 혼잡 단계, 상충 여부, 사용한 제보 수와 근거 ID를 반환한다. 집계 비율·상충 임계값은 AI 내부의 초기 설정으로 관리하고 평가 후 조정한다.
- **연동**:
  - 입력: `requested_at`, `groups` — Spring이 60초마다 최근 20분 신호를 위치별로 묶어 호출한다.
  - 출력: `groups`, `analyses` — 위치별 집계 결과와 신규 신호 분석 결과를 함께 반환한다.
  - Spring은 위치 묶음 구성, 분석 결과 보관, 저장과 만료를 담당한다. 화면은 혼잡 단계·제보 수·상충 여부를 표시하며 숫자 점수는 제공하지 않는다.
- **추후 검토 — LLM 원인 요약**: 요약용 LLM 호출을 추가할 때의 토큰 비용, 응답 지연, 실패·재시도 및 결과 보관 부담을 사용자 이해도 개선과 비교한다. 효과가 확인되면 요약 기능과 API 필드를 별도로 설계한다.

#### 연동 시퀀스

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
        opt 신규 신호가 있음
            AI->>LLM: 신규 신호 분석 요청
            LLM-->>AI: 신호별 혼잡 단계·원인
        end
        AI->>AI: 위치별 혼잡 단계 집계
        AI-->>BE: groups(위치별 결과) + analyses(신규 분석 결과)
        BE->>DB: 위치별 혼잡도·신호 분석 결과 저장
    end

    FE->>BE: 지도 조회
    BE->>DB: 위치별 혼잡도 조회
    DB-->>BE: 저장된 결과
    BE-->>FE: 위치별 혼잡도
```

위 다이어그램은 MVP 정상 처리 흐름이다. LLM은 신호 분석에 사용하며, 신규 신호가 없으면 저장된 분석으로 집계한다. 내부 분석 호출 횟수는 신호 수와 묶음 처리 방식에 따라 달라진다. 실패·시간 초과 처리는 2번의 상황별 표를 따른다.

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

#### Response — 정상 처리 (200)

```json
{
  "groups": [
    {
      "group_id": "grid-v1:50:14092:41883",
      "overall_level": "LOW",
      "is_conflicted": true,
      "report_count": 2,
      "evidence_signal_ids": [
        "cmt-9001",
        "post-101"
      ],
      "last_reported_at": "2026-09-07T08:14:00+09:00"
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

#### Response — 단계 제보 없음: signals가 빈 위치 묶음 (200)

```json
{
  "groups": [
    {
      "group_id": "grid-v1:50:14092:41883",
      "overall_level": "UNKNOWN",
      "is_conflicted": false,
      "report_count": 0,
      "evidence_signal_ids": [],
      "last_reported_at": null
    }
  ],
  "analyses": []
}
```

#### Response — cmt-9001 분석 실패 (200)

```json
{
  "groups": [
    {
      "group_id": "grid-v1:50:14092:41883",
      "overall_level": "HIGH",
      "is_conflicted": false,
      "report_count": 1,
      "evidence_signal_ids": [
        "post-101"
      ],
      "last_reported_at": "2026-09-07T08:02:00+09:00"
    }
  ],
  "analyses": [
    {
      "signal_id": "cmt-9001",
      "analysis": null
    }
  ]
}
```

#### Response — 전체 처리 시간 초과 (504)

```json
{
  "code": "BATCH_TIMEOUT",
  "message": "혼잡도 처리 시간이 50초를 초과했습니다."
}
```

---



## 5. 연동 흐름

게시글·댓글 작성, 60초 주기 분석, 지도 조회는 서로를 기다리지 않는 별개의 흐름이다. 
