# 혼잡도 도메인 테크 스펙

## 목차

- [배경](#배경-background)
- [목표가 아닌 것](#목표가-아닌-것-non-goals)
- [설계 및 기술 자료](#설계-및-기술-자료-architecture-and-technical-documentation)
  - [전체 흐름](#전체-흐름)
  - [두 가지 시간](#두-가지-시간)
  - [누가 무엇을 하나](#누가-무엇을-하나)
  - [데이터베이스 스키마](#데이터베이스-스키마-erd)
  - [저장소](#저장소)
  - [API 명세](#api-명세-api-specifications)
  - [AI 연동 계약](#ai-연동-계약)
- [기술 스택](#기술-스택-technology-stack)

---

## 배경 (Background)

### 프로젝트 목표 (Objective)

커뮤니티에 올라온 글과 댓글을 AI 가 분석해, 역·정류장(스팟)별 혼잡 상태를 지도에 보여 준다. 사용자는 글을 쓰기만 하고, 스팟별로 묶어 분석하고 지도에 그리는 일은 서버가 한다.

#### 핵심 결과 (Key Results)

- 글이 올라온 스팟의 혼잡 상태가 글 작성 뒤 2분 안에 지도에 반영된다.
- 글이 올라오지 않은 스팟은 분석하지 않는다. AI 호출 수가 글 양에 비례한다.
- 서버나 AI 가 재시작해도 분석 요청이 사라지지 않는다.

<br />

### 문제 정의 (Problem)

- 역·정류장이 지금 얼마나 붐비는지 알려 주는 곳이 없다. 커뮤니티에는 "판교역 사람 너무 많아요" 같은 글이 올라오지만 흩어져 있어서 지도에서 한눈에 볼 수 없다.
- AI 분석은 글 하나에 수 초가 걸린다. 사용자 요청마다 부르면 응답을 막고, 모든 스팟을 주기마다 부르면 글이 없는 스팟까지 비용이 든다.

<br />

### 가설 (Hypothesis)

글이 바뀐 스팟만 골라 그 스팟의 최근 글을 묶어 AI 에 보내고, 결과를 저장해 두었다가 지도 조회 때 읽어 주면, 사용자는 기다리지 않고 AI 비용은 글 양에만 비례할 것이다.

<br />

### 관련 자료

- [기능 정의서 CONG-001 홈 혼잡도](https://www.figma.com/design/iE3aNkkCNl2OgCSQ0mOiZz/KTB-%ED%8C%80%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8---3%EC%A1%B0-%EB%AA%A8%EC%97%AC%ED%83%80?node-id=12622-35594&m=dev)
- [기능 정의서 CONG-002 혼잡도 핀 선택](https://www.figma.com/design/iE3aNkkCNl2OgCSQ0mOiZz/KTB-%ED%8C%80%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8---3%EC%A1%B0-%EB%AA%A8%EC%97%AC%ED%83%80?node-id=12622-35548&m=dev)
- [ERD](https://www.erdcloud.com/d/bFLCWE9QxAGPRXRBx)
- AI 연동: [\[1단계\] 모델 API 설계](https://github.com/100-hours-a-week/KTB4-3rd-wiki/wiki/%5B1%EB%8B%A8%EA%B3%84%5D-%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84), [\[3단계\] 서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/KTB4-3rd-wiki/wiki/%5B3%EB%8B%A8%EA%B3%84%5D-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)

---

## 목표가 아닌 것 (Non-goals)

**이번 프로젝트에서 다루지 않는 내용:**

- **제보 기능**: 입력은 커뮤니티 글과 댓글뿐이다. "혼잡·지연·사고"를 따로 제보하는 화면과 API 는 없다.
- **글·댓글 삭제의 즉시 반영**: 지운 글은 다음 분석 때 자연히 빠진다. 삭제만으로 분석을 당기지 않는다.
- **혼잡도 알림**: 상태가 바뀌었다고 사용자에게 푸시하지 않는다.
- **스팟 관리 화면**: 스팟 목록은 운영자가 MongoDB `spots` 컬렉션에 넣는다.

---

## 설계 및 기술 자료 (Architecture and Technical Documentation)

### 전체 흐름

글이 올라오면 그 사실이 Kafka 에 남는다. worker 가 그 글이 어느 스팟에 속하는지 정해 MongoDB 에 적재하고, 스팟별로 잠깐 모았다가 그 스팟의 최근 글과 기존 판정을 담아 분석 요청 토픽에 넣는다. AI 서버가 토픽에서 직접 읽어 분석하고 결과 토픽으로 돌려주면, worker 가 이력, 판정, 최신값, Redis 순서로 쓴다. 웹은 60초마다 조회만 한다.

혼잡도 데이터는 모두 MongoDB 에 둔다.

```mermaid
flowchart TB
    U[사용자] -->|글 · 댓글 작성| REST[rest]
    REST -->|저장| SQL[(MySQL<br/>커뮤니티)]
    REST -->|커밋 뒤| P["글 바뀜 토픽<br/>키 = post_id"]
    P --> G["worker 혼잡도 적재 · 묶기 (Kafka Streams)<br/>스팟을 정해 적재하고<br/>스팟 키로 모아 최소 간격마다 한 번"]
    G -->|적재 · 스냅샷 조회| M[(MongoDB<br/>스팟 · 글 · 판정 · 이력)]
    G -->|스냅샷을 담아 발행| T["혼잡도 분석 요청 토픽<br/>키 = spot_id"]
    T -->|직접 소비| AI[AI 서버]
    AI -->|스팟 결과 + 새 판정| RT["혼잡도 분석 결과 토픽<br/>키 = spot_id"]
    RT --> C[worker 결과 소비자]
    C -->|이력 · 판정 · 최신값| M
    C -->|최신값| R[(Redis<br/>스팟별 최신값)]
    WEB[웹] -->|60초마다 지도 범위 조회| Q[rest] --> R
```

<br />

### 두 가지 시간

| 이름 | 뜻 | 초기값 |
| --- | --- | --- |
| 유효 범위 | 분석 시점에서 몇 분 전 글까지 근거로 쓰는가 | 20분 |
| 최소 간격 | 같은 스팟을 다시 분석하기까지 최소한 띄우는 시간 | 60초 |

둘 다 서버 설정값이고, 유효 범위가 최소 간격보다 짧으면 안 된다. 유효 범위, 최근성 가중치, 사고·지연 확정 건수는 서버가 분석 요청 메시지에 실어 보내고 AI 는 그 값을 쓴다.

<br />

### 누가 무엇을 하나

| 곳 | 하는 일 |
| --- | --- |
| rest | 글·댓글을 MySQL 에 저장하고, 커밋 뒤 글 바뀜 사실을 발행. 혼잡도 데이터는 건드리지 않는다 |
| worker 혼잡도 적재·묶기 (Kafka Streams) | 글이면 좌표로 반경 안 가장 가까운 스팟을 찾고, 댓글이면 부모 글의 스팟을 따라 `signals` 에 넣는다. 스팟 키로 다시 모아 스팟마다 기다리기 시작한 시각을 두고, 최소 간격이 지나면 유효 범위 안 글·댓글과 기존 판정을 모아 분석 요청 한 건으로 발행 |
| AI | 분석 요청 토픽을 직접 읽는다. 판정이 없는 글만 LLM 으로 판정하고, 묶음 전체로 스팟의 상태·점수·대표 원인을 계산해 결과 토픽에 발행. DB 를 보지 않고 상태를 갖지 않는다 |
| worker 결과 소비자 | 결과 토픽을 읽어 상태가 바뀐 틱을 이력에 먼저 쓰고, 새 판정과 최신값을 저장한 뒤 Redis 를 갱신 |
| worker 스케줄러 (하루 1회) | 유효 범위 안에 글이 있는데 분석이 없는 스팟을 찾아 요청을 넣는 안전망 |

AI 는 DB 를 보지 않으므로 분석에 필요한 글은 전부 요청 메시지에 담긴다. 글이 없는 스팟은 어떤 단계도 거치지 않는다. 지도 표시는 마지막 글 시각에 유효 범위를 더한 시점이 지나면 조회 때 내려간다.

<br />

### 데이터베이스 스키마 (ERD)

혼잡도 데이터는 MongoDB 컬렉션 세 개에 둔다. MySQL 에는 혼잡도 테이블이 없다.

#### `spots` — 스팟과 최신값

스팟 하나가 문서 하나다. 지도에 보일 최신 혼잡 상태를 같은 문서에 둔다.

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `_id` | Long | 스팟 ID |
| `type` | String | `ROUTE`(노선) · `STATION`(정류장) |
| `name` | String | 노선명 또는 정류장명 |
| `location` | GeoJSON Point | 좌표 |
| `status` | String | 최신 혼잡 상태. `SMOOTH` · `CONGESTED` · `CROWDED` · `DELAYED` · `ACCIDENT`. 분석 전이나 검증 필요면 없음 |
| `score` | Int | 0~100. 원활 0 ~ 40, 혼잡 41 ~ 70, 붐빔 71 ~ 100 |
| `cause_code` | String | 대표 원인. `ACCIDENT` · `DELAY` · `QUEUE` · `EVENT` · `TRAFFIC` 또는 없음 |
| `cause_summary` | String | 대표 원인 문장. 40자 이내 |
| `report_count` | Int | 근거 글 수 |
| `last_reported_at` | Date | 마지막 근거 글 시각. 여기에 유효 범위를 더한 시점이 지나면 표시를 내린다 |
| `calculated_at` | Date | 마지막으로 반영한 분석의 `as_of`. 오래된 결과를 거르는 기준 |

- **인덱스**: `location` 2dsphere. 글을 쓸 때 가장 가까운 스팟을 찾는 데 쓴다

<br />

#### `signals` — 글·댓글 사본과 판정

글이나 댓글 하나가 문서 하나다. AI 판정은 같은 문서에 붙는다.

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `post_id` | Long | 게시글 ID |
| `comment_id` | Long | 댓글 ID. 원글이면 null |
| `spot_id` | Long | 매인 스팟 |
| `author_key` | String | 작성자 구분 키 |
| `created_at` | Date | 최초 작성 시각 |
| `content` | String | 본문 사본. 500자 이내 |
| `relevant` | Boolean | 혼잡과 관련 있는 글인지. 판정 전엔 없음 |
| `level` | String | `LOW` · `MEDIUM` · `HIGH`. 판정 전엔 없음 |
| `cause_code` | String | 원인 코드. 판정 전이거나 원인이 없으면 없음 |
| `cause_summary` | String | 원인 문장. 판정 전이거나 원인이 없으면 없음 |

- **인덱스**: (`post_id`, `comment_id`) 유일. 같은 글이 두 번 들어가지 않게 한다
- **인덱스**: (`spot_id`, `created_at`). 스팟의 유효 범위 안 글을 모을 때 쓴다
- 글은 반경 안 가장 가까운 스팟에 맨다. 반경 밖이면 넣지 않는다. 댓글은 부모 글의 스팟을 따른다

<br />

#### `congestion_history` — 이력

상태가 바뀐 분석 하나가 문서 하나다. 추가만 하고 고치지 않는다.

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `spot_id` | Long | 스팟 ID. 시계열 컬렉션의 metaField |
| `calculated_at` | Date | 분석의 `as_of`. 시계열 컬렉션의 timeField |
| `status`, `score` | String, Int | 그때의 상태와 점수 |
| `cause` | Object | `code`, `summary` |
| `report_count` | Int | 근거 글 수 |
| `last_reported_at` | Date | 마지막 근거 글 시각 |
| `rules` | Object | 그때 적용한 집계 규칙(유효 범위, 가중치) |
| `evidence` | Array | 근거 글과 판정 목록. 처음엔 비워 둔다 |

- **종류**: 시계열 컬렉션. 보존은 TTL
- **중복**: 시계열 컬렉션은 유일 인덱스를 만들 수 없다. 같은 분석이 한 번 더 들어가면 읽을 때 (`spot_id`, `calculated_at`) 로 거른다

<br />

### 저장소

| 데이터 | 저장소 | 역할 |
| --- | --- | --- |
| 스팟, 글 사본과 판정, 최신값, 이력 | MongoDB | 혼잡도는 커뮤니티 사실을 구독해 자기 데이터를 갖는다. 글과 판정이 한 문서라 스냅샷이 조인 없이 나오고, 가장 가까운 스팟을 `$near` 로 바로 찾는다 |
| 최신값 읽기 | Redis | 캐시. 결과 소비자가 갱신하고 조회 API 가 읽는다. 비어 있으면 MongoDB `spots` 에서 채운다 |

- 글 본문은 MySQL 이 정본이고 `signals` 에 사본이 있다. 수정은 다시 분석하지 않으니 어긋나도 결과가 같다.
- 여러 문서를 묶는 트랜잭션은 쓰지 않는다. 판정은 판정이 없을 때만, 최신값은 `calculated_at < as_of` 일 때만 바꾸므로 각 단계가 멱등이다.
- 이력은 시계열 컬렉션이라 유일 인덱스를 만들 수 없다. 같은 틱이 한 번 더 들어가면 읽을 때 (`spot_id`, `calculated_at`) 로 거른다.

이력 문서 하나는 이렇게 생겼다. `evidence` 는 처음엔 비워 두고, 근거 글 목록이 필요해지면 채운다.

```json
{
  "spot_id": 101,
  "calculated_at": "2026-10-27T08:31:00Z",
  "status": "CROWDED",
  "score": 74,
  "cause": { "code": "EVENT", "summary": "판교 행사로 사람 몰림" },
  "report_count": 6,
  "last_reported_at": "2026-10-27T08:29:40Z",
  "rules": { "window_min": 20, "weights": [1.0, 0.7, 0.4, 0.1] },
  "evidence": []
}
```

<br />

### API 명세 (API Specifications)

- **목차**:
  - 혼잡도 목록 조회 API
  - 혼잡도 핀 상세 조회 API
  - 주기 분석 (Kafka 소비자 - 엔드포인트 아님)
  - 분석 안전망 (배치 - 엔드포인트 아님)

- **공통**:
  - 조회 API 는 로그인한 사용자에게 제공. `Authorization: Bearer {access_token}` 필수
  - 상태가 없는 스팟(검증 필요, 표시 만료)은 목록에 나오지 않는다

---

#### 혼잡도 목록 조회 API

- **API 명세:**
  - `GET /api/congestion/spots?sw_lat&sw_lng&ne_lat&ne_lng`
  - 지도 범위 안의 스팟과 최신 혼잡 상태를 돌려준다. 웹이 60초마다 부른다

- **권한**:
  - 로그인한 사용자

- **응답**:

| 필드 | 뜻 |
| --- | --- |
| `spots[].spot_id` | 스팟 ID |
| `spots[].name`, `type` | 이름, 종류(ROUTE · STATION) |
| `spots[].lat`, `lng` | 좌표 |
| `spots[].status` | 혼잡 상태 |
| `spots[].score` | 점수 0~100 |
| `spots[].last_reported_at` | 마지막 근거 글 시각 |

- **구현 상세**:
  - **클래스 배치**:

| 클래스 | 메서드 |
| --- | --- |
| `CongestionController` | `getSpots(CongestionSpotSearchRequest)` |
| `CongestionQueryService` | `findSpotsInBounds(bounds)` |
| `CongestionLatestCache` | `getAll()` |
| `CongestionSpotRepository` (MongoDB) | `findAllLatest()` |

  - **처리 로직**:
    1. Redis 에서 스팟별 최신값 전체를 한 번에 읽는다. 비어 있으면 MongoDB `spots` 에서 읽어 채운다
    2. 지도 범위 안에 있는 스팟만 고른다
    3. `last_reported_at + 유효 범위` 가 지난 스팟은 뺀다
    4. `200 + data: { spots: [...] }`

---

#### 혼잡도 핀 상세 조회 API

- **API 명세:**
  - `GET /api/congestion/spots/{spot_id}`
  - 핀을 눌렀을 때 말풍선에 보일 내용

- **권한**:
  - 로그인한 사용자

- **응답**:

| 필드 | 뜻 |
| --- | --- |
| `spot_id`, `name`, `type` | 스팟 |
| `status`, `score` | 혼잡 상태와 점수. 상태가 없으면 `null` |
| `cause_code` | 대표 원인 코드. `ACCIDENT`, `DELAY`, `QUEUE`, `EVENT`, `TRAFFIC` 또는 `null` |
| `cause_summary` | 대표 원인 문장. 40자 이내 또는 `null` |
| `report_count` | 근거 글 수 |
| `last_reported_at` | 마지막 근거 글 시각 |

- **구현 상세**:
  - **클래스 배치**:

| 클래스 | 메서드 |
| --- | --- |
| `CongestionController` | `getSpot(Long spotId)` |
| `CongestionQueryService` | `findSpot(Long spotId)` |
| `CongestionLatestCache` | `get(spotId)` |

  - **처리 로직**:
    1. Redis 에서 스팟 하나를 읽는다. 없으면 MongoDB `spots`
    2. 스팟이 없으면 `404`
    3. 표시 만료면 `status`, `score`, `cause_*` 를 `null` 로. 웹은 "혼잡 원인 정보 없음"을 그린다
    4. `200 + data`

---

#### 주기 분석 (Kafka 소비자)

- **트리거**: 글 바뀜 토픽 `community.post.changed`(키 = `post_id`). 글·댓글 저장 커밋 뒤 rest 가 발행한다. 메시지는 `post_id`, 댓글이면 `comment_id`, 작성자 키, 작성 시각, 본문, 원글이면 좌표
- **적재·묶기** (`CongestionBundleStream`, worker, Kafka Streams):
  1. 원글이면 `spots` 에서 `$near` 로 반경 안 가장 가까운 스팟을 찾는다. 없으면 여기서 끝
  2. 댓글이면 `signals` 에서 부모 글의 `spot_id` 를 찾는다. 부모 글이 없으면 여기서 끝. 키가 `post_id` 라 부모 글은 늘 먼저 와 있다
  3. `signals` 에 넣는다. (`post_id`, `comment_id`) 유일이라 두 번 들어가지 않는다
  4. 키를 `spot_id` 로 바꿔 다시 나눈다. 한 스팟은 인스턴스 하나만 맡는다
  5. 상태 저장소에 그 스팟이 없으면 "기다리기 시작한 시각"을 넣는다. 이미 있으면 그대로 둔다
  6. 몇 초마다 도는 주기 실행(punctuator)이 최소 간격이 지난 스팟을 고른다. `signals` 에서 유효 범위 안 글·댓글과 판정을 조회해 `congestion.analysis.request` 에 한 건 발행하고, 상태 저장소에서 지운다(아래 계약)
- **Streams 를 쓰는 이유**: 글 바뀜 메시지는 적재 뒤 커밋되어 다시 오지 않는다. 기다리는 상태를 메모리에만 두면 worker 가 죽을 때 사라져 그 스팟이 다음 글까지 분석되지 않는다. Streams 는 상태를 Kafka 변경 로그에 남겨 다른 인스턴스가 이어받는다. 상태에는 스팟별 시각 하나만 두므로 최소 간격이 길어져도 크기가 같다
- **분석** (AI 서버):
  1. `congestion.analysis.request` 를 직접 읽는다. 파티션당 한 건씩 처리하므로 파티션 수가 AI 가 동시에 처리하는 스팟 수다
  2. 판정이 없는 글만 LLM 에 넣고, 묶음으로 스팟 결과를 계산한다
  3. `congestion.analysis.result` 에 결과와 새 판정을 발행한 뒤 요청의 오프셋을 커밋한다
- **결과 반영** (`CongestionResultConsumer`, worker):
  1. `spots` 의 현재 최신값을 읽는다. `as_of` 가 `calculated_at` 보다 오래됐으면 버린다. 같으면 이미 반영된 결과이니 Redis 만 다시 쓰고 끝낸다
  2. 상태가 바뀌었으면 `congestion_history` 에 틱 문서를 넣는다
  3. `signals` 에 새 판정을 기록한다. 판정이 아직 없는 문서만 바꾼다
  4. `spots` 최신값을 `calculated_at < as_of` 조건으로 갱신한다
  5. Redis 최신값을 갱신한다
- **이 순서인 이유**: 최신값을 먼저 갱신하고 이력을 쓰기 전에 죽으면, 다시 시도할 때 1번에서 이미 반영된 결과로 보여 그 틱이 이력에서 빠진다. 이력을 먼저 쓰면 다시 시도할 때 이력이 한 번 더 들어갈 뿐이고 읽을 때 거른다
- **실패**:

| 상황 | 처리 |
| --- | --- |
| LLM 호출 실패, 시간 초과 | AI 가 재시도 뒤 DLT 로 보낸다. 그 스팟은 직전 값을 유지하고 다음 글이 오면 다시 분석된다 |
| 요청 형식 오류 | AI 가 바로 DLT |
| AI 인스턴스가 죽음 | 오프셋 커밋 전이라 다른 인스턴스가 처음부터. AI 가 상태를 갖지 않아 결과가 같다 |
| 적재·묶기가 죽음 | 커밋 전 메시지는 다른 인스턴스가 처음부터 읽는다. `signals` 는 유일 인덱스라 두 번 들어가지 않는다. 기다리던 스팟은 변경 로그에서 복원되어 이어서 기다린다 |
| 리밸런스·복원 중 | 묶기가 잠깐 멈춘다. 대기 복제본으로 복원 시간을 줄이고, 멈춘 사이 간격이 지난 스팟은 복원 직후 요청된다 |
| 요청 발행 뒤 상태 삭제 전에 죽음 | 요청이 한 번 더 나간다. 결과는 `as_of` 로 걸러진다 |
| 결과 반영 실패 | Spring 재시도 토픽 3회 뒤 DLT |
| 같은 결과가 두 번 옴 | 판정은 없을 때만, 최신값은 `as_of` 조건이라 한 번만 반영된다. 이력은 한 번 더 들어갈 수 있고 읽을 때 거른다 |
| MongoDB 장애 | 적재와 결과 반영이 재시도 뒤 DLT 로 간다. 조회는 Redis 의 마지막 값으로 버틴다 |

- 엔드포인트가 아니지만 명세에 적는 이유 — 클라이언트가 관측하는 변화다. 글을 쓰면 최소 간격 뒤 지도의 핀이 바뀐다.

---

#### 분석 안전망 (배치)

- **트리거**: 스케줄러 (하루 1회, `CongestionSweepScheduler`, worker 에서만)
- **대상**: `signals` 에 유효 범위 안 글이 있는데 `spots.calculated_at` 이 그보다 오래된 스팟
- **처리 로직**: 스팟마다 `signals` 에서 스냅샷을 모아 `congestion.analysis.request` 에 한 건 발행. 정상이라면 대상이 0건이다

---

### AI 연동 계약

Spring 이 스팟 하나의 스냅샷을 요청 토픽에 넣으면 AI 가 직접 읽어 결과 토픽에 돌려준다. AI 는 DB 를 보지 않고 상태를 갖지 않는다.

| 토픽 | 키 | 발행 | 소비 |
| --- | --- | --- | --- |
| `congestion.analysis.request` | `spot_id` | worker 혼잡도 적재·묶기 | AI 서버 |
| `congestion.analysis.result` | `spot_id` | AI 서버 | worker 결과 소비자 |

두 메시지 모두 `event_id`, `schema_version` 을 넣고 헤더에 `trace_id` 를 싣는다. 요청 메시지는 스팟의 20분 치 글이라 보통 수 KB 이고, 본문 500자 글이 수백 건이어도 Kafka 기본 상한 1MB 안이다.

- **요청 메시지**

| 필드 | 뜻 |
| --- | --- |
| `spot_id`, `as_of` | 스팟과 기준 시각 |
| `spot` | 이름, 종류 |
| `posts[]` | 유효 범위 안 글. `post_id`, `author_key`, `created_at`, `content`, `comments[]`(같은 필드 + `comment_id`) |
| `judgments[]` | 이미 판정된 글의 판정. AI 는 여기 없는 글만 LLM 에 넣는다 |
| `rules` | 유효 범위, 최근성 가중치 구간, 사고·지연 확정 건수 |

- **결과 메시지**

| 필드 | 뜻 |
| --- | --- |
| `spot_id`, `as_of` | 요청에서 그대로 |
| `result` | `status`, `score`, `cause_code`, `cause_summary`, `report_count`, `last_reported_at` |
| `new_judgments[]` | 새로 판정한 글. `post_id`, `comment_id`, `relevant`, `level`, `cause_code`, `cause_summary` |

- **집계 규칙** (AI 가 `rules` 로 계산):

| 단계 | 계산 |
| --- | --- |
| 유효한 글 | 유효 범위 안이고 관련 있음으로 판정된 글. 같은 작성자는 최신 한 건 |
| 점수 | 단계별 기준 점수(원활 20, 혼잡 40, 붐빔 70)에 최근성 가중치(3분 미만 1.0, 6분 미만 0.7, 10분 미만 0.4, 그 이상 0.1)를 곱한 평균 |
| 상태 | 점수 구간으로 원활·혼잡·붐빔. 사고 글 3건 이상이면 사고, 지연 글 기준 수 이상이면 지연. 겹치면 사고 > 붐빔 > 지연 > 혼잡 > 원활 |
| 대표 원인 | 최종 상태의 근거 글 중 가장 최근 것의 원인. 40자 |
| 검증 필요 | 유효한 글이 없거나 기준 수 미만. 상태를 비운다 |

---

## 기술 스택 (Technology Stack)

- **Backend**: Java 25 / Spring Boot. 같은 jar 를 `APP_ROLE` 로 rest · websocket · worker 로 나눠 띄운다
- **Database**: MongoDB — 스팟(2dsphere), 글 사본과 판정, 최신값, 이력(시계열 컬렉션). MySQL 은 커뮤니티 정본으로 그대로 두고 혼잡도 테이블은 없다
- **Cache**: Redis — 스팟별 최신값
- **Messaging**: Kafka — 글 바뀜(사실), 혼잡도 분석 요청·결과. Spring Kafka `@KafkaListener`, `@RetryableTopic`
- **Stream processing**: Kafka Streams — 적재·묶기. 스팟 키로 다시 나누고, 기다리는 상태를 상태 저장소(변경 로그)에 두고, 주기 실행으로 요청을 낸다
- **Scheduler**: Spring `@Scheduled` — 분석 안전망 (worker 에서만)
- **외부 연동**: AI 서버(FastAPI)가 Kafka 분석 요청 토픽을 직접 소비하고 결과 토픽에 발행
