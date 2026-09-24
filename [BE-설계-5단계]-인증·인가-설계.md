# [BE] 인증·인가 정책 (FE 연동 가이드)

## 1. 자격 증명 토큰 종류

토큰은 세 종류이다.

| 토큰 | 전달 방식 | 수명 | 용도 |
|---|---|---|---|
| `access_token` | `Authorization: Bearer {token}` 헤더 | 30분 | 사용자 인증 |
| `refresh_token` | httpOnly 쿠키 | 7일 (절대 만료, 요청마다 회전) | 액세스토큰 재발급 |
| `signup_token` | httpOnly 쿠키 | 15분 | 카카오 인증 이후 **모여타** 회원가입 절차 제공 |

<br />

**규칙**

1. 일반 API는 `Authorization: Bearer` 헤더를 붙인다.
2. `/api/auth/**`, `/api/users`(회원가입) 호출은 `credentials: 'include'` 포함해야 한다.

```js
// 일반 API
fetch(`/api/users/me`, {
  headers: { Authorization: `Bearer ${accessToken}` },
});

// 쿠키를 쓰는 API (재발급·로그아웃·회원가입)
fetch(`/api/auth/tokens`, { method: 'POST', credentials: 'include' });
```

---

## 2. 카카오 소셜로그인 플로우

인가 코드 교환, `state` 검증은 모두 백엔드가 맡는다.

```mermaid
sequenceDiagram
    autonumber
    participant FE as 브라우저 (FE)
    participant BE as 백엔드
    participant KA as 카카오

    FE->>BE: GET /api/auth/kakao/login (location.href 전체 이동)
    BE-->>FE: 302 → 카카오 인증 화면 + Set-Cookie oauth_state
    FE->>KA: 카카오 로그인 · 동의
    KA-->>FE: 302 → /api/auth/kakao/callback?code&state
    FE->>BE: GET /api/auth/kakao/callback?code&state (oauth_state 쿠키 자동 첨부)
    BE->>BE: state 검증
    BE->>KA: 인가 코드 → 토큰 교환 → 프로필 조회
    KA-->>BE: 프로필
    alt 기존 회원
        BE-->>FE: 302 → FRONT_URL/auth/callback?status=ok + Set-Cookie refresh_token
    else 신규
        BE-->>FE: 302 → FRONT_URL/auth/callback?status=signup_required + Set-Cookie signup_token
    else 실패
        BE-->>FE: 302 → FRONT_URL/auth/callback?error=...
    end
```

FE가 관여하는 지점은 1번(시작)과 9~11번(복귀)이며, 그 사이의 리다이렉트는 브라우저가 알아서 따라가므로 FE의 관여가 필요하지 않다.

<br />

**2개의 콜백 구분**

| | 경로 | 누가 받나 |
|---|---|---|
| BE 콜백 API | `GET /api/auth/kakao/callback?code&state` | 백엔드. 카카오가 인가 코드를 보내는 곳. FE는 관여하지 않는다 |
| FE 콜백 페이지 | `${FRONT_URL}/{FE_CALLBACK}?status=...` | 프론트. 처리가 끝난 사용자가 돌아오는 화면 |

`{FE_CALLBACK}`은 **FE가 정하는 경로**(예: `/login/callback`)

> 로그인 시작은 **브라우저 전체 이동(`location.href`)** 이 이루어져야 한다. `fetch`로 부르면 302를 따라가며 카카오 화면의 HTML을 받아올 뿐 로그인이 되지 않는다.

<br />

### FE 콜백 API(`/auth/callback`)가 처리하는 쿼리

| 쿼리 | 상태 | FE가 할 일 |
|---|---|---|
| `?status=ok` | 기존 회원. `refresh_token` 쿠키 발급됨 | `POST /auth/tokens`로 **첫 액세스 토큰을 받고** 홈으로 이동 |
| `?status=signup_required` | 신규 회원. `signup_token` 쿠키 발급됨 (15분) | 회원가입 화면으로 이동 |
| `?error={코드}` | 실패 | 아래 표대로 안내 후 로그인 화면으로 |

<br />

| `error` 값 | 의미 | 권장 문구 방향 |
|---|---|---|
| `INVALID_STATE` | state 불일치·만료 (CSRF 방어) | "로그인이 만료되었어요. 다시 시도해 주세요" |
| `CONSENT_DENIED` | 사용자가 카카오 동의를 취소 | 조용히 로그인 화면으로 복귀 |
| `INVALID_OAUTH_CODE` | 인가 코드가 이미 쓰였거나 만료 | "다시 시도해 주세요" |
| `OAUTH_UNAVAILABLE` | 카카오 응답 지연·장애 | "카카오 로그인이 불안정해요. 잠시 후 다시" |

**`status=ok`여도 콜백 직후 토큰 재발급 1회가 항상 필요하다.**

---

## 3. 액세스 토큰과 재발급

**API**: `POST /auth/tokens` · 요청 본문 없음 · `credentials: 'include'` 필수

```json
// 200
{ "message": "...", "data": { "access_token": "eyJ...", "expires_in": 1800 } }
```

- `expires_in`: 서버 발급 시각 기준 30분 이후 (1800초) 

<br />

### 401을 받았을 때의 처리

- **재시도는 1회만.** 재발급 후에도 401이면 다시 재발급하지 않는다(무한 루프 방지).
- **동시 401은 재발급 요청을 하나로 묶는다(single-flight).** 화면에서 API 3개가 동시에 401을 받아도 재발급은 한 번만 쏘고 나머지는 그 결과를 기다린다.
- 서버에도 **10초 grace window**가 있어 여러 탭이 같은 refresh 토큰으로 동시에 재발급해도 같은 응답을 돌려준다.

<br />

### 재사용 탐지 -> 로그아웃

Access Token 갱신과 함께 Refresh Token도 함게 갱신된다. (RTR 전략)
이미 쓴 옛 토큰이 10초를 넘겨 다시 오면 **탈취로 간주하고 그 기기의 세션 전체를 폐기**한다. -> `401` 반환 & 쿠키 삭제

---

## 4. 로그아웃

**API**: `DELETE /auth/sessions` · `credentials: 'include'` · 응답 `204 No Content`

- **멱등**: 이미 로그아웃된 상태에서 또 불러도 `204` 응답
- **현재 기기의 로그인 세션만 폐기되며,** 다른 기기 로그인은 유지됨
- 서버가 `refresh_token` 쿠키 삭제

---

## 5. 회원가입 세션 (`signup_token`)

신규 사용자는 카카오 인증 직후 **15분짜리 임시 자격**이 쿠키로 발급되고, 회원가입과 닉네임 중복확인 API 호출이 가능하다.

| API | signup_token | access_token |
|---|:---:|:---:|
| `POST /api/users` (회원가입) | O | X |
| `GET /api/users/nickname-availability` (닉네임 중복확인) | O | O |
| 그 외 모든 `/api/users/**` | **X (403)** | O |

- 두 요청 모두 `credentials: 'include'` 필요
- **15분이 지나면 `401`**. 가입 폼을 오래 붙잡고 있으면 제출이 실패할 수 있으므로, 401을 받으면 "인증이 만료되었어요. 카카오 로그인부터 다시 해주세요"로 안내하고, `/auth/kakao/login`으로 보낸다. 
- `POST /users` 성공 응답(`201`)에는 **액세스 토큰이 바로 담겨 온다.** 가입 직후에는 재발급 부를 필요 없다.

---

## 6. 에러 응답과 FE 대응

응답 규격은 전역 예외 처리와 동일하다. 필터 단계에서 나는 401·403도 같은 `ApiResponse` 형태다.

```json
{ "error": { "code": "UNAUTHORIZED" }, "message": "인증이 필요합니다." }
```

| 상태 | `error.code` | 언제 | FE 대응 |
|---|---|---|---|
| `400` | `MALFORMED_REQUEST` | JSON 자체가 깨짐 / 파라미터 타입 불일치 | 요청 생성 코드 결함 |
| `401` | `UNAUTHORIZED` | 토큰 없음 / 만료 / 서명 오류 / signup 세션 만료 | 재발급 1회 → 실패 시 로그인 화면 |
| `403` | `FORBIDDEN` | 자격은 있으나 권한 부족 (예: `signup_token`으로 회원 API 호출) | **재발급하지 않는다.** 흐름이 잘못된 것이므로 적절한 화면으로 유도 |
| `422` | `VALIDATION_ERROR` | 값 검증 실패 (본문 · 쿼리 · 경로) | `details[]`로 필드별 표시 |

---

## 7. 쿠키 설정 (HttpOnly, SameSite)

### ⚠ SameSite=Lax — FE·BE가 같은 상위 도메인 아래 있어야 한다

세 쿠키 모두 `HttpOnly; SameSite=Lax`이고, 운영에서는 `Secure`가 붙는다.

`SameSite=Lax` 쿠키는 **cross-site 요청에 실리지 않는다.
** 즉 프론트와 백엔드가 서로 다른 등록 가능 도메인에 있으면 `POST /auth/tokens`에 쿠키가 안 실려 재발급이 통째로 실패한다.**

| 구성 | 결과 |
|---|---|
| `localhost:3000` → `localhost:8080` | ✅ 동작 (포트는 same-site 판정에 무관) |
| `app.moyeota.com` → `api.moyeota.com` | ✅ 동작 |
| `moyeota.vercel.app` → `api.moyeota.com` | ❌ **쿠키 미전송. 로그인 유지 불가** |

---

## 관련 문서

- [[BE 테크스펙] 사용자 & 인증·인가 도메인](https://github.com/100-hours-a-week/KTB4-3rd-wiki/wiki/%5BBE-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-&-%EC%9D%B8%EC%A6%9D%C2%B7%EC%9D%B8%EA%B0%80-%EB%8F%84%EB%A9%94%EC%9D%B8)
- [API 명세](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
