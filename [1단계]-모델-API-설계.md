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
| POST   | `/congestion_batch`   | 핀별 혼잡도 분석·요약 |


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
    author_key: str
    created_at: str
    content: str = Field(min_length=1, max_length=500)


class CongestionPost(BaseModel):
    post_id: int = Field(gt=0)
    author_key: str
    created_at: str
    content: str = Field(min_length=1, max_length=500)
    comments: list[CongestionComment]


class CongestionPinInput(BaseModel):
    pin_id: int = Field(gt=0)
    location_name: str
    posts: list[CongestionPost]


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
### 혼잡도 출력스키마

```python
from typing import Literal
from pydantic import BaseModel, Field


class CongestionPinResult(BaseModel):
    pin_id: int = Field(gt=0)
    status: Literal["SUCCESS", "PARTIAL", "FAILED"]
    overall_level: Literal["LOW", "MEDIUM", "HIGH", "UNKNOWN"] | None
    summary: str | None = Field(max_length=40)
    last_reported_at: str | None


class CongestionBatchResponse(BaseModel):
    request_id: str
    requested_at: str
    pins: list[CongestionPinResult]
```

### 혼잡도 입/출력 상세 명세 (`/congestion_batch`)

**Spring은 핀별 게시글·댓글 원문을 보내고, FastAPI는 핀별 최종 혼잡도와 요약만 반환한다.** Spring은 원문 조회·핀 연결·결과 저장·표시·만료를 담당한다. 분석 방법, 내부 캐시, 분할 처리, 집계 계산과 근거 관리는 FastAPI가 담당한다. Spring에 글별 AI 분석 결과를 저장하거나 다시 보내는 로직은 필요하지 않다.

운영 핀은 약 6개이며 10개 미만을 예상한다. 최근 **20분**의 글·댓글 수는 유동적이고 한 핀에 몰릴 수 있다. 일반 커뮤니티 글도 포함되며, 게시글·댓글 본문은 각각 최대 500자다. 이 예상 핀 수를 API의 고정 배열 길이로 강제하지 않는다.

#### 공통 규칙

- 아래 규칙은 기능 3에만 적용한다. 요청·응답은 `Content-Type: application/json`을 사용하며 서버 주소와 인증은 배포 설정으로 공유한다.
- 모든 필드는 필수 키다. `| None`인 응답 필드만 `null`을 허용한다. 배열은 항목이 없으면 `[]`로 보내며 배열 원소에 `null`을 넣지 않는다.
- 시각은 `Z` 또는 `+09:00`처럼 시간대가 포함된 ISO 8601이다. `created_at`은 최초 작성 시각이며 수정 시각으로 바꾸지 않는다.
- ID는 양의 정수다. `pin_id`는 Spring의 기존 핀 식별자이며 AI가 새로 발급하지 않는다. DB의 컬럼명과 무관하게 API에서는 `pin_id`로 연결한다.
- `request_id`는 Spring이 요청마다 생성하는 비어 있지 않은 고유 문자열이다. `author_key`, `location_name`도 비어 있지 않은 문자열이다.

#### Request 필드

| 필드 | 의미 |
| --- | --- |
| `request_id` | 응답을 원래 요청에 연결하고 중복 적용을 막는 ID. |
| `requested_at` | 최근 20분 조회와 집계에 공동으로 사용하는 기준 시각. |
| `pins` | 이번에 분석할 핀 목록. |
| `pins[].pin_id` | Spring의 핀 ID. |
| `pins[].location_name` | 해당 핀의 위치명. 다른 장소의 이야기를 구분하는 문맥. |
| `pins[].posts` | 이 핀의 원글과 그 원글에 속한 댓글 묶음. |
| `posts[].post_id` | 기존 게시글 ID. |
| `posts[].author_key` | 작성자 구분용 익명 키. |
| `posts[].created_at` | 원글 작성 시각. |
| `posts[].content` | 원글 본문, 1~500자. |
| `posts[].comments` | 해당 원글의 최근 20분 댓글, 작성 시각순. |
| `comments[].comment_id` | 기존 댓글 ID. |
| `comments[].author_key` | 댓글 작성자 구분용 익명 키. |
| `comments[].created_at` | 댓글 자신의 작성 시각. |
| `comments[].content` | 댓글 본문, 1~500자. |

**Spring 요청 작성 규칙**

1. 분석 대상은 `requested_at - 20분 < created_at <= requested_at`인 게시글·댓글이다. 댓글은 자신의 작성 시각으로 조회하고, 부모 게시글이 속한 핀의 `posts[].comments`에 넣는다. 부모 원글을 중복해서 넣지 않는다.
2. 최근 댓글의 부모 글이 20분보다 오래됐어도 사용 가능한 부모 본문을 함께 보낸다. 이 원글은 **댓글 해석용 문맥**이며 현재 혼잡 제보로 집계하지 않는다. 범위 밖 원글에는 반드시 범위 안 댓글이 하나 이상 있어야 한다. 20분 이전 댓글 전체까지 전달하지는 않는다.
3. 삭제·블라인드된 원글·댓글은 제외한다. 부모 본문을 사용할 수 없는 댓글도 이번 계약에서는 제외하며 과거 본문을 복원해 보내지 않는다. 댓글 본문을 원글처럼 위장하거나 가짜 부모 원문을 채우지 않는다.
4. 같은 작성자는 원글·댓글 및 핀 간에 같은 `author_key`를 사용한다. 실명·이메일은 필요하지 않다. 요청 간에도 일관된 익명 키를 사용하는 것을 기준으로 하며, Spring은 작성자별 최신 한 건만 남기는 사전 제거를 하지 않는다.
5. 대댓글 기능은 없다. 댓글이 원글뿐 아니라 앞선 댓글에 답할 수 있으므로 댓글을 작성 시각 오름차순, 동시각이면 `comment_id` 오름차순으로 보낸다. FastAPI는 원글과 시간순 댓글을 함께 해석하되 명시되지 않은 답변 관계를 확정하지 않는다.
6. 한 요청에서 `pin_id`, `post_id`, `comment_id`는 각각 중복되지 않는다. 게시글 ID와 댓글 ID는 서로 다른 종류이므로 숫자가 같을 수 있다. 같은 원글을 여러 핀에 중복 배정하지 않는다.
7. 해당 핀의 사용 가능한 대상 원문을 매 요청 보낸다. 기존 분석 객체나 AI 캐시 버전은 보내지 않는다. 내용이 수정되었다면 현재 본문을 보내고 최초 작성 시각은 유지한다. 수정·삭제를 별도 AI API로 통지할 필요는 없다.
8. 대상이 없는 핀은 `posts=[]`로 보낸다. `pins=[]`도 허용하며 이때 응답도 `pins=[]`이고 LLM을 호출하지 않는다. 요청에서 빠진 핀은 삭제 명령으로 해석하지 않는다.

본문을 500자로 자동 절단하거나 댓글을 다른 원글 아래에 옮기지 않는다. 잘못된 타입·중복 ID·미래 시각·댓글의 시간 범위 위반 등은 `422`로 처리한다. 입력량을 제한해야 한다면 Spring과 수신 상한을 별도로 공유하며, 이 계약의 예시는 최근 20건·30건이라는 건수 제한을 뜻하지 않는다.

#### Response 필드

| 필드 | 의미 |
| --- | --- |
| `request_id` | 요청의 값을 그대로 반환한다. |
| `requested_at` | 요청의 분석 기준 시각을 그대로 반환한다. 처리 완료 시각이 아니다. |
| `pins` | 요청한 핀마다 결과 한 개. 배열 순서 대신 `pin_id`로 연결한다. |
| `pins[].pin_id` | 결과를 저장할 핀 ID. |
| `pins[].status` | 혼잡도 판정의 처리 상태: `SUCCESS`, `PARTIAL`, `FAILED`. |
| `pins[].overall_level` | 최종 혼잡 단계 `LOW`·`MEDIUM`·`HIGH`, 판단 근거가 없으면 `UNKNOWN`, 처리 실패면 `null`. |
| `pins[].summary` | 실제 근거를 종합한 한국어 요약, 공백·문장부호 포함 40자 이내. 원인 근거 없음·생성 실패 시 `null`. |
| `pins[].last_reported_at` | 해당 판정에 사용한 유효 제보 중 가장 최근 작성 시각. 근거 없음·처리 실패 시 `null`. |

`is_conflicted`, `report_count`, `evidence_signal_ids`와 글별 `analysis`·`analyses`는 응답에 넣지 않는다. 집계 과정과 근거는 필요한 경우 FastAPI 내부에서 관리한다. 위치명은 Spring이 이미 알고 있으므로 응답에서 반복하지 않는다. 요약 생성 방식·모델·토큰 상한·캐시 구현은 API 계약으로 고정하지 않는다.

| 상태 | 필드 조건 | Spring 처리 |
| --- | --- | --- |
| `SUCCESS` + `LOW/MEDIUM/HIGH` | 사용 가능한 입력을 정상 처리함. `last_reported_at`은 기준 20분 범위 안의 시각. | 등급·요약·제보 시각을 저장한다. |
| `SUCCESS` + `UNKNOWN` | 정상 처리했으나 현재 혼잡도를 판단할 근거가 없음. `summary=null`, `last_reported_at=null`. | 정상적인 근거 없음으로 저장하고 기존 핀 표시를 내린다. |
| `PARTIAL` | 일부 원문을 입력 예산 때문에 제외했거나 일부 분석에 실패함. 처리한 부분의 등급 또는 `UNKNOWN`을 반환하며, 근거가 없으면 요약·제보 시각은 `null`. | **일부 근거의 결과로 기존 핀을 덮어쓰지 않는다.** 기존 정상 결과를 만료 전까지만 유지한다. |
| `FAILED` | 해당 핀의 결과를 만들 수 없음. `overall_level=null`, `summary=null`, `last_reported_at=null`. | 기존 정상 결과를 만료 전까지만 유지한다. |

- `UNKNOWN`은 분석 실패가 아니다. 일반 글만 있거나 문맥이 불분명해 유효 근거가 없을 때도 정상 처리 후 `UNKNOWN`이 될 수 있다. 문맥 불명확 자체는 기술적 실패로 보지 않는다.
- 요약만 생성에 실패하면 판정 상태·등급·제보 시각은 유지하고 `summary=null`로 반환한다. Spring은 정상 판정을 저장하면서 이전 요약을 지운다. 별도 요약 상태 필드는 두지 않는다.
- Spring은 대기 중인 `request_id`와 `requested_at`이 일치하는 결과만 받는다. 이미 적용했거나 대기가 끝난 요청의 결과는 다시 적용하지 않으며 요청 ID 문자열의 크기로 순서를 판단하지 않는다.
- 응답에는 요청한 핀이 빠짐없이 한 번씩 있어야 한다. ID 누락·중복·미요청 핀이 있거나 필드 조건이 틀리면 응답을 적용하지 않는다.
- Spring은 `last_reported_at + 20분`에 도달한 결과를 지도에서 제외한다. 실패·부분 처리·캐시 재사용을 이유로 기존 제보 시각을 현재 시각으로 갱신하지 않는다.
- 분석 중 원문이 수정·삭제·블라인드되어 입력이 무효해진 핀의 결과는 적용하지 않고 다음 주기에 현재 원문을 다시 조회한다.

#### 호출·오류 처리

`POST /congestion_batch` 한 개를 동기 HTTP로 호출한다. 초기 시간 설정은 호출 주기 60초, AI 응답 제한 50초, Spring 대기 제한 55초다. 이전 요청의 처리·저장이 끝나지 않았으면 다음 호출을 건너뛴다. 프록시 제한은 Spring보다 먼저 응답을 끊지 않게 설정한다. 성능 보장 수치가 아니라 양쪽이 공유할 초기 제한이다.

| HTTP | 의미 |
| --- | --- |
| `200` | 핀별 결과 반환. 일부 핀은 `PARTIAL`·`FAILED`일 수 있으며 정상 핀만 적용한다. |
| `413` | 사전에 공유한 HTTP 요청 크기·수신 상한 초과. 이번 요청은 접수하지 않으며 Spring이 전달량·호출 구성을 조정한다. |
| `422` | 기능 3의 요청 필드·ID·시각·본문 길이 등 계약 위반. |
| `503` | 모델 장애로 어느 핀도 결과를 만들 수 없음. |
| `504` | AI가 제한 시간 안에 핀별 응답 자체를 만들지 못함. |
| `500` | 그 밖의 서버 오류. |

오류 본문은 `code`, `message` 두 문자열로 통일한다. HTTP 오류·연결 실패는 기존 정상 결과를 만료 전까지만 유지하고 다음 주기에 재시도한다. `413`·`422`는 같은 잘못된 요청을 반복하지 않고 원인을 수정한다. 프록시 오류처럼 JSON이 없으면 HTTP 상태·연결 예외로 처리한다.

수신 거절(`413`)과 접수 후 내부 분석에서 일부를 처리한 것(`200` + `PARTIAL`)을 구분한다. 내부에서 상한을 적용해 데이터를 제외한 결과를 `SUCCESS`로 반환하지 않는다. 제한 시간에 맞춰 핀별 결과를 만들 수 있으면 `200`으로 반환하고, 뒤늦게 완료된 작업으로 이미 반환한 결과를 변경하지 않는다.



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

- **주요 기능**: 핀별 게시글·댓글 원문을 분석해 최종 혼잡 단계와 요약을 반환한다.
- **Spring 역할**: 최근 20분 원문과 필요한 부모 본문을 핀별로 묶어 전달하고, 정상 핀 결과를 저장·표시·만료 처리한다.
- **AI 역할**: 원글·시간순 댓글의 문맥과 대상 장소를 해석하고, 일반 글을 구분해 핀의 등급·요약을 만든다. 분석·집계·캐시·근거 관리는 AI 내부에서 처리한다.
- **입출력**:
  - 입력: `request_id`, `requested_at`, `pins` — 핀 안에 원글과 해당 댓글 목록을 중첩한다.
  - 출력: `request_id`, `requested_at`, `pins` — 핀마다 `pin_id`, `status`, `overall_level`, `summary`, `last_reported_at`을 반환한다.
- **연동 기준**: 부분 처리·실패와 정상적인 판단 근거 없음을 구분한다. Spring은 글별 AI 판정·근거 ID·제보 수·상충 플래그를 받지 않는다. 모델과 내부 처리량 정책은 별도 구현·평가에서 결정한다.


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



### `/congestion_batch` — POST

#### Request — 여러 핀을 한 번에 분석

하나의 요청에 네 개의 핀을 보낸다. 102는 원글 두 개와 댓글, 103은 오래된 부모 글과 최신 댓글, 104는 일반 커뮤니티 글, 105는 빈 목록의 예시다.

```json
{
  "request_id": "req-20260910-110000",
  "requested_at": "2026-09-10T11:00:00+09:00",
  "pins": [
    {
      "pin_id": 102,
      "location_name": "강남역 11번 출구",
      "posts": [
        {
          "post_id": 101,
          "author_key": "author-a",
          "created_at": "2026-09-10T10:45:00+09:00",
          "content": "11번 출구 앞 사람이 너무 많아서 이동하기 힘들어요.",
          "comments": [
            {
              "comment_id": 201,
              "author_key": "author-b",
              "created_at": "2026-09-10T10:58:00+09:00",
              "content": "지금도 출구 앞에서 줄 서서 움직이고 있어요."
            }
          ]
        },
        {
          "post_id": 102,
          "author_key": "author-c",
          "created_at": "2026-09-10T10:56:00+09:00",
          "content": "강남역 11번 출구 앞 이동 줄이 계속 이어져요.",
          "comments": []
        }
      ]
    },
    {
      "pin_id": 103,
      "location_name": "신논현역 5번 출구",
      "posts": [
        {
          "post_id": 103,
          "author_key": "author-d",
          "created_at": "2026-09-10T10:20:00+09:00",
          "content": "신논현역 5번 출구 앞에 사람이 많이 몰렸네요.",
          "comments": [
            {
              "comment_id": 202,
              "author_key": "author-e",
              "created_at": "2026-09-10T10:55:00+09:00",
              "content": "지금은 사람이 거의 없고 이동하기 편해요."
            },
            {
              "comment_id": 203,
              "author_key": "author-f",
              "created_at": "2026-09-10T10:57:00+09:00",
              "content": "저도 방금 지나왔는데 기다리지 않고 걸어갔어요."
            }
          ]
        }
      ]
    },
    {
      "pin_id": 104,
      "location_name": "양재역 2번 출구",
      "posts": [
        {
          "post_id": 104,
          "author_key": "author-g",
          "created_at": "2026-09-10T10:50:00+09:00",
          "content": "양재역 근처 점심 메뉴 추천해주세요.",
          "comments": []
        }
      ]
    },
    {
      "pin_id": 105,
      "location_name": "역삼역 3번 출구",
      "posts": []
    }
  ]
}
```

103번 핀의 부모 글은 20분 범위 밖이므로 문맥으로만 사용한다. 댓글 202·203은 각각 자신의 작성 시각으로 현재 제보가 된다. 203이 앞선 댓글의 답변일 수 있다는 점은 시간순 본문으로 해석하며 명시적인 대댓글 관계를 가정하지 않는다.

#### Response — 여러 핀 정상 처리 (200)

```json
{
  "request_id": "req-20260910-110000",
  "requested_at": "2026-09-10T11:00:00+09:00",
  "pins": [
    {
      "pin_id": 102,
      "status": "SUCCESS",
      "overall_level": "HIGH",
      "summary": "출구 앞 인파가 많아 줄 서서 이동한다는 제보입니다.",
      "last_reported_at": "2026-09-10T10:58:00+09:00"
    },
    {
      "pin_id": 103,
      "status": "SUCCESS",
      "overall_level": "LOW",
      "summary": "최근 댓글에서는 출구 앞 이동이 원활하다고 합니다.",
      "last_reported_at": "2026-09-10T10:57:00+09:00"
    },
    {
      "pin_id": 104,
      "status": "SUCCESS",
      "overall_level": "UNKNOWN",
      "summary": null,
      "last_reported_at": null
    },
    {
      "pin_id": 105,
      "status": "SUCCESS",
      "overall_level": "UNKNOWN",
      "summary": null,
      "last_reported_at": null
    }
  ]
}
```

Spring은 102·103의 등급·요약·제보 시각을 저장한다. 104는 일반 글뿐이고 105는 데이터가 없으므로 두 핀 모두 정상적인 `UNKNOWN`이며 기존 표시를 내린다. 처리 실패를 뜻하지 않는다.

#### Response — 일부 핀 부분 처리·실패 (200)

같은 요청에 대해 102는 정상 완료, 103은 댓글 202까지 처리했으나 203을 처리하지 못함, 104는 분석 실패, 105는 빈 입력 정상 처리라고 가정한 별도 응답 예시다. 앞의 정상 응답에 이어 두 번째 응답을 전송하는 뜻이 아니다.

```json
{
  "request_id": "req-20260910-110000",
  "requested_at": "2026-09-10T11:00:00+09:00",
  "pins": [
    {
      "pin_id": 102,
      "status": "SUCCESS",
      "overall_level": "HIGH",
      "summary": "출구 앞 인파가 많아 줄 서서 이동한다는 제보입니다.",
      "last_reported_at": "2026-09-10T10:58:00+09:00"
    },
    {
      "pin_id": 103,
      "status": "PARTIAL",
      "overall_level": "LOW",
      "summary": "출구 앞에 사람이 적어 이동하기 편하다는 제보입니다.",
      "last_reported_at": "2026-09-10T10:55:00+09:00"
    },
    {
      "pin_id": 104,
      "status": "FAILED",
      "overall_level": null,
      "summary": null,
      "last_reported_at": null
    },
    {
      "pin_id": 105,
      "status": "SUCCESS",
      "overall_level": "UNKNOWN",
      "summary": null,
      "last_reported_at": null
    }
  ]
}
```

Spring은 102의 결과를 저장하고 105의 표시를 내린다. 103·104는 기존 정상 결과를 덮어쓰거나 만료 시각을 연장하지 않는다. 103에 등급이 있어도 `PARTIAL`이므로 신규 결과로 적용하지 않는다.

#### Response — 전체 처리 시간 초과 (504)

```json
{
  "code": "BATCH_TIMEOUT",
  "message": "혼잡도 처리 시간이 50초를 초과했습니다."
}
```

이 경우 핀별 응답을 반환하지 않는다. Spring은 기존 결과를 각 제보의 만료 전까지만 유지하고 다음 주기에 최근 데이터를 다시 요청한다.
