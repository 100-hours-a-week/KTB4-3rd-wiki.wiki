# [6단계] 표준화된 도구 통합 및 외부 API 활용 설계

## 혼잡도

### 외부 API 통합 구조

LLM은 OpenAI API의 `gpt-5.6-luna`를 사용한다. 기능 3의 `extractor.py`가 공용 `llm/providers/openai.py`를 통해 게시글 묶음별 신규 신호 판정을 요청한다.

```mermaid
flowchart LR
  S[Spring] -->|"POST /congestion-analyses"| R[FastAPI router]
  R --> V[congestion service]
  V --> E[extractor.py]
  E --> P[llm/providers/openai.py]
  P -->|"Structured Outputs"| O[OpenAI API]
  O --> P --> E
  E -->|"검증된 신호별 판정"| V
  V -->|"스팟 집계 결과"| S
```

| 구성 요소 | 역할 |
| --- | --- |
| `router.py` | 외부 요청·응답 계약 검증 |
| `service.py` | 처리 흐름과 스팟 단위 원자적 반영 관리 |
| `extractor.py` | 게시글 묶음 입력 구성과 신규 신호 출력 검증 |
| `llm/providers/openai.py` | 인증, OpenAI 호출, 타임아웃과 제공자 오류 처리 |
| OpenAI API | 신규 신호의 관련성·혼잡 단계·원인 판정 |
| `aggregator.py` | 최종 스팟 결과와 대표 원인 계산 |

별도의 도구 오케스트레이션 계층은 두지 않는다. 기능 3은 OpenAI API 한 곳을 고정 호출하므로 MCP를 사용하지 않는다.

### 외부 API 운영 정책

| 항목 | 정책 |
| --- | --- |
| 인증 정보 | 환경변수 또는 배포 환경의 Secret으로 관리 |
| 호출 대상 | 신규 신호가 있는 게시글 묶음만 호출 |
| 구조화 출력 | OpenAI Structured Outputs와 Pydantic 조건 검증을 함께 적용 |
| 동시 호출 | `asyncio.Semaphore`로 제한 |
| 내부 마감 | `ANALYSIS_DEADLINE_SECONDS` 적용 |
| 동일 주기 재시도 | 하지 않음. 실패한 변경은 다음 주기에 최신 상태로 다시 받음 |
| 실패 처리 | 해당 게시글 묶음이 속한 스팟을 `FAILED` 처리 |
| 속도 제한 | 제공자 제한을 넘지 않도록 동시 호출 수 조정 |
| 로그 | `request_id`, 모델, 토큰 수, 지연, 성공 여부 기록 |
| 원문 로그 | 게시글·댓글 원문은 기본 로그에 남기지 않음 |
| 비용 측정 | 게시글 묶음별 입력·출력 토큰과 호출 비용 집계 |

### Jev API 도입 검토

Jev API는 혼잡과 무관한 신규 신호를 OpenAI 호출 전에 제외할 수 있는지 검토하는 후보이며 현재 호출 경로에는 넣지 않는다. 고정 평가셋으로 현재 방식과 Jev 사전 분류 방식을 오프라인 비교한다.

```mermaid
flowchart LR
  D[고정 평가셋]
  A["현재 방식<br/>모든 신규 신호 → OpenAI"]
  J["검토 방식<br/>Jev 분류 → 통과 신호 → OpenAI"]
  M[정확도 · 비용 · 지연 비교]

  D --> A --> M
  D --> J --> M
```

평가 항목은 다음과 같다.

- 혼잡 관련 신호 오제외율과 `HIGH` 신호 오제외 건수
- “저도요”처럼 게시글 묶음 문맥이 필요한 댓글의 오제외율
- OpenAI 판정 대상 신호·토큰·호출 수와 총비용 감소율
- Jev 호출이 추가하는 지연시간과 전체 50초 제한 준수율
- Jev 장애·타임아웃 비율

다음 조건을 모두 만족할 때만 도입한다.

1. `HIGH` 신호 오제외가 팀의 허용 기준 이내다.
2. 전체 판정 정확도가 현재 방식보다 낮아지지 않는다.
3. OpenAI 호출량 또는 총비용이 유의미하게 감소한다.
4. Jev 호출 시간을 포함해 AI 응답 제한 50초를 지킨다.

도입 후 Jev 호출이 실패하거나 제한 시간을 넘으면 해당 신호를 제외하지 않고 OpenAI 분석으로 전달한다. Jev의 판단은 신호 판정 캐시에 저장하지 않으며 최종 관련성·혼잡 단계·원인은 OpenAI 출력만 사용한다.

### 유지보수성과 비용 영향

- OpenAI 제공자 코드는 공용 `llm` 계층에 두고 기능 3의 입력 구성과 출력 검증은 `extractor.py`에 둔다.
- 외부 API 오류는 기능 3의 `FAILED` 계약으로 변환해 제공자 예외가 라우터 밖으로 노출되지 않게 한다.
- 토큰·지연·실패율을 게시글 묶음 단위로 측정해 모델 비용과 동시 호출 수를 조정한다.
- Jev API는 검증을 통과하기 전까지 운영 의존성에 포함하지 않는다.
