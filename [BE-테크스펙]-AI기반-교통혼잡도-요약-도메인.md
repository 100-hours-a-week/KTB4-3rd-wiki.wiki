# AI기반 교통혼잡도 요약 도메인 테크 스펙

## 목차

- [배경](#배경-background)
- [목표가 아닌 것](#목표가-아닌-것-non-goals)
- [설계 및 기술 자료](#설계-및-기술-자료-architecture-and-technical-documentation)
  - [전체 흐름](#전체-흐름)
  - [분석 구간](#분석-구간)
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

- 혼잡 상태가 출퇴근 시간대에는 10분, 그 외에는 60분 단위로 갱신된다.
- 구간 안에 글이 올라오지 않은 스팟은 분석하지 않는다. AI 호출 수가 글 양에 비례한다.
- 서버나 AI 가 재시작해도 분석 요청이 사라지지 않는다.

<br />

### 문제 정의 (Problem)

- 역·정류장이 지금 얼마나 붐비는지 알려 주는 곳이 없다. 커뮤니티에는 "판교역 사람 너무 많아요" 같은 글이 올라오지만 흩어져 있어서 지도에서 한눈에 볼 수 없다.
- AI 분석은 글 하나에 수 초가 걸린다. 사용자 요청마다 부르면 응답을 막고, 모든 스팟을 주기마다 부르면 글이 없는 스팟까지 비용이 든다.

<br />

### 가설 (Hypothesis)

구간마다 글이 올라온 스팟만 골라 그 구간의 글을 묶어 AI 에 보내고, 결과를 저장해 두었다가 지도 조회 때 읽어 주면, 사용자는 기다리지 않고 AI 비용은 글 양에만 비례할 것이다.

<br />

### 관련 자료

- [기능 정의서 CONG-001 홈 혼잡도](https://www.figma.com/design/iE3aNkkCNl2OgCSQ0mOiZz/KTB-%ED%8C%80%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8---3%EC%A1%B0-%EB%AA%A8%EC%97%AC%ED%83%80?node-id=12622-35594&m=dev)
- [기능 정의서 CONG-002 혼잡도 핀 선택](https://www.figma.com/design/iE3aNkkCNl2OgCSQ0mOiZz/KTB-%ED%8C%80%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8---3%EC%A1%B0-%EB%AA%A8%EC%97%AC%ED%83%80?node-id=12622-35548&m=dev)
- [ERD](https://www.erdcloud.com/d/bFLCWE9QxAGPRXRBx)
- AI 연동: [\[1단계\] 모델 API 설계](https://github.com/100-hours-a-week/KTB4-3rd-wiki/wiki/%5B1%EB%8B%A8%EA%B3%84%5D-%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84), [\[3단계\] 서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/KTB4-3rd-wiki/wiki/%5B3%EB%8B%A8%EA%B3%84%5D-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)
- AI 협의: [혼잡도 협의 사항 #341](https://github.com/100-hours-a-week/KTB4-3rd-wiki/issues/341), [혼잡도 분석 API 명세 #342](https://github.com/100-hours-a-week/KTB4-3rd-wiki/issues/342)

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

글이 올라오면 그 사실이 Kafka 에 남고, worker 가 그 글이 어느 스팟에 속하는지 정해 MongoDB 에 적재한다. 구간이 끝나면 worker 스케줄러가 그 구간에 글이 있는 스팟만 골라 스팟마다 분석 요청을 토픽에 넣는다. AI 서버가 토픽에서 직접 읽어 분석하고 결과 토픽으로 돌려주면, worker 가 이력, 최신값, Redis 순서로 쓴다. 웹은 60초마다 조회만 한다.

혼잡도 데이터는 모두 MongoDB 에 둔다.

```mermaid
flowchart TB
    U[사용자] -->|글 · 댓글 작성| REST[rest]
    REST -->|저장| SQL[(MySQL<br/>커뮤니티)]
    REST -->|커밋 뒤| P["글 바뀜 토픽<br/>키 = post_id"]
    P --> G[worker 적재 소비자<br/>스팟을 정해 적재]
    G --> M[(MongoDB<br/>스팟 · 글 사본 · 이력)]
    S[worker 구간 끝 스케줄러<br/>10분 또는 60분마다] -->|구간 글 조회| M
    S -->|스팟마다 한 건| T["혼잡도 분석 요청 토픽<br/>키 = spot_id"]
    T -->|직접 소비| AI[AI 서버]
    AI -->|스팟 결과| RT["혼잡도 분석 결과 토픽<br/>키 = spot_id"]
    RT --> C[worker 결과 소비자]
    C -->|이력 · 최신값| M
    C -->|최신값| R[(Redis<br/>스팟별 최신값)]
    WEB[웹] -->|60초마다 지도 범위 조회| Q[rest] --> R
```

<br />

### 분석 구간

혼잡도는 시계에 맞춘 구간마다 낸다. LLM 호출 비용을 줄이고, 서비스에 그만큼의 실시간성은 필요 없다는 PL 피드백을 반영한 정책이다.

| 시간대 | 구간 길이 | 구간이 끝나는 시각 |
| --- | --- | --- |
| 출퇴근 (평일, 시간대는 협의 중) | 10분 | 07:10, 07:20, … |
| 그 외, 주말·공휴일 | 60분 | 정시 |

구간 하나의 분석에는 그 구간에 작성된 글과 댓글만 쓴다. 출퇴근 시간대가 정시에 시작하고 끝나면 빠지는 구간이 없다.

| 구간 끝 | 보내는 글 |
| --- | --- |
| 07:00 | 06:00 ~ 07:00 (60분 구간, 출근 시간대 시작) |
| 07:10 | 07:00 ~ 07:10 (10분 구간) |
| 10:00 | 09:50 ~ 10:00 (출근 시간대 끝) |
| 11:00 | 10:00 ~ 11:00 (다시 60분 구간) |

결과는 다음 구간이 끝날 때까지 보여 준다. 그 사이 새 결과가 오면 바꾸고, 다음 구간에 글이 없어 새 결과가 오지 않으면 내린다.

<br />

### 누가 무엇을 하나

| 곳 | 하는 일 |
| --- | --- |
| rest | 글·댓글을 MySQL 에 저장하고, 커밋 뒤 글 바뀜 사실을 발행. 혼잡도 데이터는 건드리지 않는다 |
| worker 적재 소비자 | 글이면 좌표로 반경 안 가장 가까운 스팟을 찾고, 댓글이면 부모 글의 스팟을 따라 `signals` 에 넣는다. `spots` 의 마지막 글 시각을 갱신한다 |
| worker 구간 끝 스케줄러 | 구간이 끝나면 그 구간에 글이 있는 스팟만 골라, 스팟마다 구간 글·댓글을 모아 분석 요청 한 건으로 발행. 놓친 구간은 따라잡는다 |
| AI | 분석 요청 토픽을 구독해 두고, 들어오는 대로 혼잡 단계와 원인을 계산해 결과 토픽에 발행. 따로 주기를 두지 않는다. DB 를 보지 않고 상태를 갖지 않는다 |
| worker 결과 소비자 | 결과 토픽을 읽어 화면 상태로 매핑하고, 상태가 바뀌었으면 이력에 먼저 쓰고, 최신값을 저장한 뒤 Redis 를 갱신 |

구간마다 그 구간의 글만 보내므로 같은 글이 두 번 분석되지 않는다. 그래서 글별 판정을 저장해 두었다가 다시 보낼 필요가 없고, AI 는 매 요청을 처음부터 계산한다. AI 는 DB 를 보지 않으므로 분석에 필요한 글은 전부 요청 메시지에 담긴다.

<br />

### 데이터베이스 스키마 (ERD)

혼잡도 데이터는 MongoDB 컬렉션 셋과 기록 문서 하나에 둔다. MySQL 에는 혼잡도 테이블이 없다.

#### `spots` — 스팟과 최신값

스팟 하나가 문서 하나다. 지도에 보일 최신 혼잡 상태를 같은 문서에 둔다.

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `_id` | Long | 스팟 ID |
| `type` | String | `ROUTE`(노선) · `STATION`(정류장) |
| `name` | String | 노선명 또는 정류장명 |
| `location` | GeoJSON Point | 좌표 |
| `last_signal_at` | Date | 마지막으로 글이 적재된 시각. 구간 끝 배치가 글 있는 스팟을 고를 때 쓴다 |
| `status` | String | 화면 상태. `SMOOTH` · `CONGESTED` · `CROWDED` · `DELAYED` · `ACCIDENT`. 분석 전이나 검증 필요면 없음 |
| `congestion_level` | String | AI 가 낸 혼잡 단계. `LOW` · `MEDIUM` · `HIGH` · `UNKNOWN` |
| `causes` | Array | 원인 코드별 제보자 수 |
| `summary` | String | AI 가 낸 요약 문장 |
| `report_count` | Int | 집계에 반영된 제보자 수 |
| `calculated_at` | Date | 마지막으로 처리한 구간의 끝(`window_end`). 분석에 실패한 구간도 포함한다. 오래된 결과를 거르는 기준 |
| `valid_until` | Date | 표시 기한. `window_end` 에서 두 구간 뒤 시각(07:10 결과면 07:30). 다음 구간 결과를 기다리는 동안에도 직전 결과를 보여 주고, 지나면 표시를 내린다 |
| `result_window_end` | Date | 결과를 반영한 구간의 끝. 분석 실패에는 바뀌지 않는다. 핀 상세의 `window_end`(몇 시 기준) |
| `pending_window_end` | Date | 분석 요청을 보낸 마지막 구간의 끝. 이 값이 `calculated_at` 보다 크고 그 다음 구간이 아직 끝나지 않았으면 결과를 기다리는 중(분석 중)이다. 기한은 저장하지 않고 조회 때 구간 계산으로 구한다 |
| `version` | Long | 분석 요청 · 결과 반영 · 실패 구간 넘기기마다 1씩 오른다. Redis 에는 이 값이 지금 값보다 작지 않을 때만 쓴다 |

- **인덱스**: `location` 2dsphere. 글을 쓸 때 가장 가까운 스팟을 찾는 데 쓴다
- **인덱스**: `last_signal_at`. 구간에 글이 있는 스팟을 고르는 데 쓴다

<br />

#### `signals` — 글·댓글 사본

글이나 댓글 하나가 문서 하나다. 구간 끝 배치가 여기서 구간 글을 읽어 요청을 만든다.

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `post_id` | Long | 게시글 ID |
| `comment_id` | Long | 댓글 ID. 원글이면 null |
| `spot_id` | Long | 매인 스팟 |
| `author_key` | String | 작성자 가명 키 |
| `created_at` | Date | 최초 작성 시각. 구간을 자르는 기준 |
| `title` | String | 원글 제목. 30자 이내. 댓글이면 없음 |
| `content` | String | 본문 사본. 280자 이내 |

- **인덱스**: (`post_id`, `comment_id`) 유일. 같은 글이 두 번 들어가지 않게 한다
- **인덱스**: (`spot_id`, `created_at`). 스팟의 구간 글을 모을 때 쓴다
- 글은 반경 안 가장 가까운 스팟에 맨다. 반경 밖이면 넣지 않는다. 댓글은 부모 글의 스팟을 따른다

<br />

#### `congestion_history` — 이력

화면 상태가 바뀐 구간 하나가 문서 하나다. 추가만 하고 고치지 않는다.

| 필드 | 타입 | 뜻 |
| --- | --- | --- |
| `spot_id` | Long | 스팟 ID. 시계열 컬렉션의 metaField |
| `calculated_at` | Date | 구간 끝(`window_end`). 시계열 컬렉션의 timeField |
| `window_minutes` | Int | 구간 길이. 10 또는 60 |
| `status` | String | 그때의 화면 상태 |
| `congestion_level` | String | 그때의 혼잡 단계 |
| `causes` | Array | 원인 코드별 제보자 수 |
| `summary` | String | 요약 문장 |
| `report_count` | Int | 제보자 수 |
| `evidence` | Array | 근거 글 목록. 처음엔 비워 둔다 |

- **종류**: 시계열 컬렉션. 보존은 TTL
- **중복**: 시계열 컬렉션은 유일 인덱스를 만들 수 없다. 같은 구간이 한 번 더 들어가면 읽을 때 (`spot_id`, `calculated_at`) 로 거른다

<br />

#### `congestion_jobs` — 구간 기록

문서 하나에 "마지막으로 요청을 보낸 구간 끝"을 둔다. 구간 끝 배치가 놓친 구간을 따라잡고, worker 여러 대 중 한 대만 보내게 하는 데 쓴다.

<br />

### 저장소

| 데이터 | 저장소 | 역할 |
| --- | --- | --- |
| 스팟, 글 사본, 최신값, 이력, 구간 기록 | MongoDB | 혼잡도는 커뮤니티 사실을 구독해 자기 데이터를 갖는다 |
| 최신값 읽기 | Redis | 캐시. 결과 소비자 · 분석 요청이 `version` 이 같거나 클 때만 쓰고, 조회 API 가 읽는다. 스팟 위치는 GEO 키에 함께 둔다. 다 채운 표시가 없으면 한 곳만 MongoDB `spots` 에서 다시 채운다 |
| 커뮤니티 글·댓글 원본 | MySQL | 그대로 |

#### MongoDB 를 고른 이유

**한 줄로:** 혼잡도 이력은 추가만 하고 스팟과 시간으로 읽는 시계열이고, 모양이 아직 바뀌며, 나중에 통계로 넓히고 전국 규모로 키울 데이터라서, 그 모양을 저장소가 알고 받아 주는 MongoDB 를 쓴다.

**1. 이력은 추가만 하는 시계열이다**

혼잡도 결과는 구간마다 한 건씩 쌓이고, 한 번 쓰면 고치지 않는다. 읽을 때는 늘 "판교역의 오늘 오전"처럼 스팟 하나의 시간 범위를 본다. 시계열 컬렉션은 같은 스팟의 기록을 하루 단위 묶음으로 모아 필드별로 압축하고, 묶음마다 시작·끝 시각을 적어 두어 읽을 때 필요 없는 묶음을 통째로 건너뛴다. 오래된 기록은 보존 기간이 지나면 묶음째 지워진다.

**2. 데이터 모양이 아직 바뀐다**

AI 결과의 모양은 협의하면서 "점수와 원인 하나"에서 "혼잡 단계, 원인별 제보자 수, 요약"으로 바뀌었다. 나중에는 근거가 된 글 목록을 이력 한 건 안에 함께 남길 수도 있다. 문서 저장소는 필드를 더해도 마이그레이션이 없고, 목록 같은 중첩 구조를 문서 하나에 그대로 담는다.

**3. 통계로 넓힐 수 있다**

| 통계 | 예 |
| --- | --- |
| 시간대 패턴 | 평일 오전 8시 판교역은 보통 붐빔 |
| 혼잡 지속 시간 | 어제 판교역이 붐빔이었던 시간 합계 |
| 원인 분포 | 이번 달 강남역 혼잡 원인의 60% 는 행사 |
| 사고 빈도 | 사고 상태가 자주 된 스팟 순위 |

모두 스팟의 시간 범위를 묶어 세는 집계라 시계열 묶음 저장과 그대로 맞는다. 처음 기획할 때는 볼 항목이 자주 바뀌는데, 이력에 필드를 더하는 것만으로 새 통계를 받을 수 있다. 그리고 이력은 나중에 만들 수 없다. 오늘 기록하지 않은 혼잡도는 통계 기능이 생겨도 되살릴 수 없으므로, 기능이 생기기 전부터 그 읽기에 맞는 모양으로 쌓아 둔다.

**4. 커져도 저장소를 바꾸지 않는다**

전국 정류장 규모(스팟 20만 개)가 되면 쓰기가 한 서버의 한계를 넘을 수 있다. MongoDB 는 샤딩이 내장되어 있어서 (`spot_id`, 시각) 키로 데이터를 여러 서버에 나눈다. 쓰기는 스팟마다 퍼지고, 스팟 하나를 읽는 쿼리는 한 서버에서 끝난다. 서버를 더하는 것으로 처리량을 늘리고, 앱 코드는 바뀌지 않는다.

**MySQL 과 나란히 보면**

| | MongoDB | MySQL |
| --- | --- | --- |
| 추가 전용 이력 저장 | 시계열 컬렉션이 묶음·압축 | 행마다 저장, 파티션 직접 관리 |
| 스팟 + 시간 범위 읽기 | 필요 없는 묶음을 건너뜀 | 인덱스 범위 조회 |
| 오래된 기록 정리 | 보존 기간 설정 하나 | 파티션 삭제나 정리 배치 |
| 필드 추가 | 바로 | 컬럼 추가 마이그레이션 |
| 중첩 구조 | 문서 하나에 | 자식 테이블과 조인, 또는 JSON 컬럼 |
| 서버를 넘는 확장 | 샤딩 내장 | Vitess 같은 외부 도구 필요 |
| 여러 행을 묶는 트랜잭션 | 약함 | 강함. 다만 혼잡도는 묶을 일이 없다 |

**근거로 쓰지 않은 것**

| 흔한 이유 | 쓰지 않은 까닭 |
| --- | --- |
| 지금 데이터가 많다 | 지금 규모는 MySQL 도 충분히 받는다. 근거는 양이 아니라 모양과 확장 경로다 |
| NoSQL 은 잠금이 없어 빠르다 | 추가만 하는 데이터는 MySQL 에서도 행 잠금 경합이 없다 |
| 조인이 없어서 빠르다 | 글·댓글을 평평하게 두는 지금 설계는 MySQL 로 옮겨도 조인이 거의 없다 |
| Redis 와 같은 NoSQL 이라 잘 맞는다 | 두 저장소는 서로 데이터를 주고받지 않는다 |

전국 모든 스팟의 1년치를 교차 분석하는 수준이 되면 MongoDB 로도 무거워진다. 그때는 이력을 S3 로 내보내 분석 전용 도구를 옆에 붙인다. 이력을 쌓는 곳은 그대로다.

**치르는 것**

- 글 본문은 MySQL 이 정본이고 `signals` 에 사본이 있다. 글 수정 API 는 없다.
- 최신값은 `calculated_at < window_end` 일 때만 바꾸므로 같은 결과가 두 번 와도 한 번만 반영된다.
- MongoDB 는 복제 세트 3대로 시작한다. 샤딩은 쓰기나 용량이 한 복제 세트를 넘을 때 한다.

이력 문서 하나는 이렇게 생겼다.

```json
{
  "spot_id": 101,
  "calculated_at": "2026-10-27T07:10:00+09:00",
  "window_minutes": 10,
  "status": "CROWDED",
  "congestion_level": "HIGH",
  "causes": [{ "cause_code": "EVENT", "report_count": 1 }],
  "summary": "제보 기준 혼잡도는 매우 혼잡이며, 혼잡 제보자는 2명입니다.",
  "report_count": 2,
  "evidence": []
}
```

<br />

### API 명세 (API Specifications)

- **목차**:
  - 혼잡도 목록 조회 API
  - 혼잡도 핀 상세 조회 API
  - 글 적재 (Kafka 소비자 - 엔드포인트 아님)
  - 구간 끝 분석 요청 (배치 - 엔드포인트 아님)
  - 결과 반영 (Kafka 소비자 - 엔드포인트 아님)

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
| `spots[].status` | 화면 상태 |
| `spots[].window_end` | 몇 시 기준 결과인지. 구간 끝 시각 |

- **구현 상세**:
  - **클래스 배치**:

| 클래스 | 메서드 |
| --- | --- |
| `CongestionController` | `getSpots(CongestionSpotSearchRequest)` |
| `CongestionQueryService` | `findSpotsInBounds(bounds)` |
| `CongestionLatestCache` | `findInBounds(viewport)` |
| `CongestionCacheReloader` | `requestReload()` |
| `SpotRepository` (MongoDB) | `findLatestInBounds(viewport)` · `findAllLatest()` |

  - **처리 로직**:
    1. Redis GEO 키 `congestion:spots:geo` 에서 화면 안 스팟 id 만 찾는다(`GEOSEARCH BYBOX`)
    2. "다 채움" 표시 `congestion:spots:loaded` 가 있으면 그 id 들의 결과만 읽는다(`HMGET congestion:spots:latest`). 표시 확인과 결과 읽기는 Lua 스크립트 한 번이다
    3. 지도 범위 안 · `valid_until` 안 · 상태 있는 스팟만 남긴다
    4. `200 + data: { spots: [...] }`
  - **Redis 로 답하지 못할 때**:

| 상황 | 처리 |
| --- | --- |
| 표시가 없거나 결과가 빠진 스팟이 있음 (배포 · Redis 재시작 뒤) | 다시 채우기를 요청만 하고, MongoDB `$geoWithin` 으로 화면 범위만 읽어 답한다 |
| Redis 실패 · 시간 초과 | MongoDB 화면 범위로 답한다. 다시 채우기는 요청하지 않는다 |

  - **다시 채우기**:
    - `SET congestion:spots:reloading 1 NX EX 30` 에 성공한 한 곳만 한다. 서버가 여러 대여도 한 번이다
    - 요청 밖 전용 스레드에서 MongoDB `spots` 중 결과 있는 스팟을 읽어 500개씩 쓴다. 실패한 묶음은 100 · 200 · 400ms 쉬고 3번까지 다시 쓴다
    - 모든 묶음이 성공해야 표시를 남긴다. 끝내 실패하거나 서버가 죽으면 잠금이 풀리는 30초 뒤 다음 요청이 다시 시작한다
    - 둘이 겹쳐 써도 `version` 비교로 더 새 값만 남는다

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
| `id`, `type`, `name`, `lat`, `lng` | 스팟. 목록 조회의 핀 한 개와 같은 값 |
| `status` | 화면 상태. 상태가 없으면 `null` |
| `window_end` | 몇 시 기준 결과인지. `result_window_end` 라서 분석에 실패해도 마지막 결과의 구간 끝이다 |
| `reason` | 대표 원인 문장(AI 요약). 원인이 없거나 원활(`SMOOTH`)이면 `null` |
| `analyzing` | 분석 중이면 `true`. 이때 `status`, `reason` 은 직전 결과이고 웹은 "혼잡 원인 분석 중"을 그린다 |

| `message` | 언제 |
| --- | --- |
| 혼잡 원인 분석 중 | `analyzing = true`. 원인 없음과 겹치면 이쪽이 먼저 |
| 혼잡 원인 정보 없음 | `reason = null` |
| 조회에 성공했습니다 | 그 밖 |

```json
{
  "message": "조회에 성공했습니다",
  "data": {
    "id": 101, "type": "STATION", "name": "판교역", "lat": 37.3948, "lng": 127.1112,
    "status": "CONGESTED", "window_end": "2026-11-04T23:00:00",
    "reason": "출퇴근하는 사람이 많아요.", "analyzing": false
  }
}
```

- **구현 상세**:
  - **클래스 배치**:

| 클래스 | 메서드 |
| --- | --- |
| `CongestionController` | `getSpot(Long spotId)` |
| `CongestionQueryService` | `findSpot(Long spotId)` |
| `CongestionLatestCache` | `get(spotId)` |

  - **처리 로직**:
    1. Redis 에서 스팟 하나를 읽는다. 없으면 MongoDB `spots`
    2. 스팟이 없으면 `404` `SPOT_NOT_FOUND` "정보를 불러오지 못했어요"
    3. `valid_until` 이 지났으면 `status`, `reason`, `window_end` 를 `null` 로. 웹은 "혼잡 원인 정보 없음"을 그린다
    4. 원인(`causes`)이 없거나 원활이면 `reason` 은 `null`. 원인이 없을 때 AI 요약은 "제보한 사람은 N명이에요."라서 원인 문장으로 쓰지 않는다
    5. `pending_window_end > calculated_at` 이고 지금이 `pending_window_end` 다음 구간의 끝 전이면 `analyzing = true`. 결과가 끝내 오지 않아도 다음 구간이 끝나면 분석 중이 풀린다
    6. `200 + data`. `message` 는 위 표대로

---

#### 글 적재 (Kafka 소비자)

- **트리거**: 글 바뀜 토픽 `community.post.changed`(키 = `post_id`). 글·댓글 저장 커밋 뒤 rest 가 발행한다. 메시지는 `post_id`, 댓글이면 `comment_id`, 작성자 키, 작성 시각, 원글이면 제목과 좌표, 본문
- **처리 로직** (`CongestionSignalConsumer`, worker):
  1. 원글이면 `spots` 에서 `$near` 로 반경 안 가장 가까운 스팟을 찾는다. 없으면 여기서 끝
  2. 댓글이면 `signals` 에서 부모 글의 `spot_id` 를 찾는다. 부모 글이 없으면 여기서 끝. 키가 `post_id` 라 부모 글은 늘 먼저 와 있다
  3. `signals` 에 넣는다. (`post_id`, `comment_id`) 유일이라 두 번 들어가지 않는다
  4. `spots` 의 `last_signal_at` 을 이 글의 작성 시각으로 올린다(`$max`)

---

#### 구간 끝 분석 요청 (배치)

- **트리거**: 스케줄러 (`CongestionWindowScheduler`, worker 에서만). 구간이 끝나고 유예 30초 뒤
- **대상**: 방금 끝난 구간에 글이 있는 스팟. `spots.last_signal_at` 이 구간 시작 이후인 스팟
- **처리 로직**:
  1. `congestion_jobs` 에서 마지막으로 보낸 구간 끝을 읽고, 그 뒤로 끝난 구간을 차례로 처리한다
  2. 구간마다 `congestion_jobs` 의 마지막 구간 끝을 먼저 이 구간 끝으로 갱신한다. 갱신은 조건부라 worker 여러 대 중 갱신에 성공한 한 대만 그 구간을 맡는다
  3. 구간 글·댓글을 스팟별로 모은다. 구간보다 오래된 원글에 구간 안 댓글이 달렸으면 그 원글을 `context_only: true` 로 함께 담는다
  4. 스팟마다 `congestion.analysis.request` 에 한 건 발행하고, 발행에 성공한 스팟의 `pending_window_end` 를 이 구간 끝으로 적는다
- **기록을 먼저 하는 이유**: 구간을 맡을 worker 를 한 대로 정하려면 발행 전에 기록해야 한다. 그래서 발행이 실패하면 그 스팟의 그 구간은 다시 보내지 않고 ERROR 로그만 남긴다. 다음 구간에 글이 있으면 다시 분석된다
- **유예**: 구간 끝 직전에 쓴 글이 적재되기까지 기다린다. 구간은 글의 작성 시각으로 자르므로 늦게 적재된 글도 제 구간에 들어간다
- **목표**: 10분 구간에서 30초 안에 끝낸다. 배치가 늦으면 AI 가 다음 구간 전까지 쓸 시간이 줄어든다
- **고도화 후보** (스팟이 수천 개일 때, 측정으로 비교):

| 단계 | 기준선 | 고도화 |
| --- | --- | --- |
| 글 있는 스팟 찾기 | `signals` 를 구간 시각으로 훑는다 | `spots.last_signal_at` 인덱스로 고른다 |
| 스팟별 글 모으기 | 스팟마다 조회 (N+1) | 집계 한 번 + 문맥용 원글 `$in` 한 번 |
| 요청 발행 | 한 건씩 동기 발행 | 비동기 묶음 발행과 압축 |

---

#### 결과 반영 (Kafka 소비자)

- **트리거**: `congestion.analysis.result`(키 = `spot_id`). AI 서버가 발행한다
- **처리 로직** (`CongestionResultConsumer`, worker):
  1. `spots` 의 현재 최신값을 읽는다. `window_end` 가 `calculated_at` 보다 오래됐으면 버린다. 같으면 이미 반영된 결과이니 Redis 만 다시 쓰고 끝낸다
  2. 분석 실패(`FAILED`)면 최신값은 그대로 두고 `calculated_at` 만 `window_end` 로 올린다. 직전 결과는 `valid_until` 까지 보이고 분석 중은 풀린다
  3. 결과를 화면 상태로 매핑한다(아래 AI 연동 계약)
  4. 화면 상태가 바뀌었으면 `congestion_history` 에 문서를 넣는다
  5. `spots` 최신값을 `calculated_at < window_end` 조건으로 갱신한다. `valid_until` 은 `window_end` 에서 두 구간 뒤(07:10 결과면 07:30). `calculated_at` 이 `pending_window_end` 를 따라잡으므로 분석 중이 풀린다
  6. Redis 최신값을 갱신한다. `version` 이 지금 값보다 작으면 쓰지 않는다
- **이 순서인 이유**: 최신값을 먼저 갱신하고 이력을 쓰기 전에 죽으면, 다시 시도할 때 1번에서 이미 반영된 결과로 보여 그 기록이 이력에서 빠진다. 이력을 먼저 쓰면 다시 시도할 때 이력이 한 번 더 들어갈 뿐이고 읽을 때 거른다
- **실패**:

| 상황 | 처리 |
| --- | --- |
| LLM 호출 실패, 시간 초과 | AI 가 재시도 뒤 DLT 로 보낸다. 그 스팟은 직전 결과를 `valid_until` 까지 유지하고, 다음 구간에 글이 있으면 다시 분석된다 |
| 요청 형식 오류 | AI 가 바로 DLT |
| AI 인스턴스가 죽음 | 오프셋 커밋 전이라 다른 인스턴스가 처음부터. AI 가 상태를 갖지 않아 결과가 같다 |
| 적재 소비자가 죽음 | 커밋 전 메시지는 다른 인스턴스가 처음부터 읽는다. `signals` 는 유일 인덱스라 두 번 들어가지 않는다 |
| 스케줄러가 구간을 놓침 | 다음 실행이 마지막으로 보낸 구간 끝 뒤의 구간을 차례로 보낸다 |
| 같은 구간이 두 번 나감 | 결과는 `window_end` 로 걸러진다 |
| 결과 반영 실패 | Spring 재시도 토픽 3회 뒤 DLT |
| MongoDB 장애 | 적재·배치·결과 반영이 재시도 뒤 DLT 로 간다. 조회는 Redis 의 마지막 값으로 버틴다 |

- 엔드포인트가 아니지만 명세에 적는 이유 — 클라이언트가 관측하는 변화다. 구간이 끝나고 분석이 돌면 지도의 핀이 바뀐다.

---

### AI 연동 계약

Spring 이 구간 끝마다 스팟 하나를 메시지 하나로 요청 토픽에 넣으면, AI 서버가 구독하고 있다가 들어오는 대로 분석해 결과 토픽에 돌려준다. AI 는 DB 를 보지 않고 상태를 갖지 않으며, 따로 주기를 두지 않는다. 메시지 안쪽(`post_bundles`, `result`)은 AI 명세 #342 의 스팟 하나 부분을 그대로 쓰고, 바깥 봉투만 바뀐다. 세부 필드는 AI 와 협의 중이다.

| 토픽 | 키 | 발행 | 소비 |
| --- | --- | --- | --- |
| `congestion.analysis.request` | `spot_id` | worker 구간 끝 스케줄러 | AI 서버 |
| `congestion.analysis.result` | `spot_id` | AI 서버 | worker 결과 소비자 |

두 메시지 모두 다른 토픽과 같은 공통 봉투(`event_id`, `event_type`, `schema_version`, `occurred_at`, `data`)로 감싸고 헤더에 `trace_id` 를 싣는다. AI 분석 함수는 봉투를 모른다. AI 저장소의 Kafka 연결부(BE 담당)가 요청 봉투를 풀어 `data` 에 `event_id`, `schema_version` 을 더해 넘기고, 결과는 봉투로 감싸 발행한다. 직접 호출 API 는 봉투 없이 `data` 와 같은 모양을 쓴다. 요청 토픽의 파티션 수가 AI 가 동시에 처리하는 스팟 수다. AI 는 한 구간의 요청을 다음 구간 요청이 오기 전에 다 처리해야 한다.

- **요청 메시지**

| 필드 | 뜻 |
| --- | --- |
| `spot_id` | 스팟 ID |
| `window_end` | 구간 끝 시각. AI 는 집계에 쓰지 않고 결과에 그대로 돌려준다 |
| `post_bundles[]` | 원글 `post_id`, `title`, `content`, `author_key`, `created_at`, `context_only`, `comments[]`(`comment_id`, `content`, `author_key`, `created_at`) |

`context_only: true` 인 원글은 구간보다 오래된 원글로, 댓글 해석에만 쓰고 집계에서는 뺀다.

```json
{
  "event_id": "c1f0...",
  "event_type": "congestion.analysis.requested",
  "schema_version": 1,
  "occurred_at": "2026-10-13T18:00:30+09:00",
  "data": {
    "window_end": "2026-10-13T18:00:00+09:00",
    "spot_id": 101,
    "post_bundles": [
      {
        "post_id": 20481,
        "title": "지금 잠실역 행사 인파 많아요",
        "content": "지금 잠실역에 있는데 행사 때문에 사람이 너무 많아서 못 움직여요.",
        "author_key": "h_8f2c...",
        "created_at": "2026-10-13T17:53:00+09:00",
        "context_only": false,
        "comments": []
      }
    ]
  }
}
```

- **결과 메시지**

| 필드 | 뜻 |
| --- | --- |
| `spot_id`, `window_end` | 요청에서 그대로 |
| `analysis_status` | `SUCCESS` 또는 `FAILED` |
| `result` | `congestion_level`, `report_count`, `causes[]`(`cause_code`, `report_count`), `summary`. 실패면 `null`. `cause_code` 는 `RUSH_HOUR` · `EVENT` · `ACCIDENT` · `SERVICE_ISSUE`(고장 · 운행 중단) · `DELAY_ISSUE`(그 밖의 지연 · 정체 · 통제) 5개 |
| `analyzed_at` | 분석을 끝낸 시각 |

```json
{
  "event_id": "7d2a...",
  "event_type": "congestion.analysis.completed",
  "schema_version": 1,
  "occurred_at": "2026-10-13T18:00:41+09:00",
  "data": {
    "window_end": "2026-10-13T18:00:00+09:00",
    "spot_id": 101,
    "analysis_status": "SUCCESS",
    "result": {
      "congestion_level": "HIGH",
      "report_count": 2,
      "causes": [{ "cause_code": "EVENT", "report_count": 1 }],
      "summary": "제보 기준 혼잡도는 매우 혼잡이며, 혼잡 제보자는 2명입니다."
    },
    "analyzed_at": "2026-10-13T18:00:41+09:00"
  }
}
```

- **집계** (AI): 같은 작성자는 최신 한 건만 세고, 가장 많은 표를 받은 단계를 혼잡 단계로 낸다. 동률이거나 유효한 제보가 없으면 `UNKNOWN` 이다.

- **화면 상태 매핑** (BE 결과 소비자):

| 조건 | 화면 상태 |
| --- | --- |
| `causes` 에 `ACCIDENT` 제보자 3명 이상 | 사고 (`ACCIDENT`) |
| `HIGH` | 붐빔 (`CROWDED`) |
| `causes` 에 `SERVICE_ISSUE` 또는 `DELAY_ISSUE` 제보자가 기준 수 이상 | 지연 (`DELAYED`) |
| 그 외 `MEDIUM` / `LOW` | 혼잡 (`CONGESTED`) / 원활 (`SMOOTH`) |
| 그 외 `UNKNOWN` | 검증 필요. 상태를 비우고 핀을 그리지 않는다 |

- **협의 중**: 출퇴근 시간대, 지연 확정 기준 수, 점수(0 ~ 100) 제공 여부, 대표 원인 문장 만드는 방식, 스팟당 원글 50개 한도, `author_key` 가명 방식

---

## 기술 스택 (Technology Stack)

- **Backend**: Java 25 / Spring Boot. 같은 jar 를 `APP_ROLE` 로 rest · websocket · worker 로 나눠 띄운다
- **Database**: MongoDB — 스팟(2dsphere), 글 사본, 최신값, 이력(시계열 컬렉션), 구간 기록. MySQL 은 커뮤니티 정본으로 그대로 두고 혼잡도 테이블은 없다
- **Cache**: Redis — 스팟별 최신값
- **Messaging**: Kafka — 글 바뀜(사실), 혼잡도 분석 요청·결과. Spring Kafka `@KafkaListener`, `@RetryableTopic`
- **Scheduler**: Spring `@Scheduled` — 구간 끝 분석 요청 (worker 에서만)
- **외부 연동**: AI 서버(FastAPI)가 Kafka 분석 요청 토픽을 구독하고 결과 토픽에 발행
