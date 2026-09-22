# 사용자·인증 도메인 테크 스펙

## 목차

1. [배경](#배경-background)
2. [목표가 아닌 것](#목표가-아닌-것-non-goals)
3. [설계 및 기술 자료](#설계-및-기술-자료-architecture-and-technical-documentation)
4. [기술 스택](#기술-스택-technology-stack)
5. [용어 정의](#용어-정의-glossary)

---

## 배경 (Background)

### 프로젝트 목표 (Objective)

사용자의 서비스 이용에 필요한 최소한의 정보를 필요한 시점에 필요한 만큼만 수집하는 흐름을 통해 이용 장벽을 낮춘다.

또한 일반 회원가입 대신 소셜 로그인을 제공하여 회원가입 과정의 사용자 이탈률을 줄인다.

#### 핵심 결과 (Key Results)

- 회원가입 화면 진입 → 가입 완료 전환율 70% 달성
- 전체 사용자 대비 택시팟 매칭에 필요한 정산 계좌 등록률 50% 달성

### 문제 정의 (Problem)

- 일반 회원가입에서는 사용자가 직접 아이디와 비밀번호를 설정하고 인증까지 거쳐야 하므로 중간에 이탈하는 경우가 많다.
- 계정 정보 수집 시점이 회원가입, 택시팟 첫 진입, 카풀 첫 진입으로 흩어져 있다.
  - 회원가입: 닉네임, 약관 동의, 계좌
  - 택시팟 첫 진입: 계좌
  - 카풀 첫 진입: 동승 선호도, 차량 정보
- 모든 정보를 한 번에 받으면 가입 양식이 길어져 이탈 가능성이 커지고, 필요한 정보를 받지 않으면 기능 진입 단계에서 사용자가 막힌다.
- 가입 후 정보를 추가할 경로가 API 계약에 없었다. 계좌 입력을 건너뛴 사용자는 계좌 미등록으로 택시팟 이용이 거부되어 이후에도 기능을 시작할 수 없었다.

### 가설 (Hypothesis)

계정 정보를 모든 서비스에서 공통으로 필요한 닉네임·약관 동의와 특정 기능에서 필요한 계좌·동승 선호도·차량 정보로 나눈다.

기능별 정보는 실제로 필요한 시점에 독립된 하위 리소스로 수집한다. 그러면 가입 이탈을 늘리지 않으면서 기능별 필수 정보를 확보할 수 있다.

### 관련 자료

- [기능 정의서](https://www.figma.com/design/iE3aNkkCNl2OgCSQ0mOiZz/KTB-%ED%8C%80%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8---3%EC%A1%B0-%EB%AA%A8%EC%97%AC%ED%83%80?node-id=7223-21707&t=wAi9TNyD7sQCLcSX-1)
- [화면 기획 및 디자인](https://www.figma.com/design/iE3aNkkCNl2OgCSQ0mOiZz/KTB-%ED%8C%80%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8---3%EC%A1%B0-%EB%AA%A8%EC%97%AC%ED%83%80?node-id=7223-21707&t=wAi9TNyD7sQCLcSX-1)

---

## 목표가 아닌 것 (Non-goals)

**이번 프로젝트에서 다루지 않는 내용:**

- **가장 최근 조회한 사용자의 현재 위치 저장**: 사용자 위치 주변 게시글 조회 화면에서 수행되는 기능으로, 순수 사용자 정보만을 다루는 이번 범위에 포함되지 않습니다.
- **계좌 삭제**: 계좌 정보를 삭제하는 기능은 추후 필요해지는 시점에 추가합니다.

---

## 설계 및 기술 자료 (Architecture and Technical Documentation)

### 데이터베이스 스키마 (ERD)

사용자 도메인의 주요 테이블과 관계를 정의한다.

- [ERDCloud에서 ERD 보기](https://www.erdcloud.com/d/bFLCWE9QxAGPRXRBx)

#### 주요 테이블

- `users`: 사용자 정보 (사용자 ID, 이름, 닉네임, 성별, 프로필 이미지 URL, 은행명, 계좌번호 등)
- `oauth_accounts`: 소셜 로그인 계정 정보 (소셜 로그인 계정 ID, 사용자 ID, OAuth 공급자, OAuth 계정 식별자, 연동 시각 등)
- `user_agreements`: 사용자 약관 동의 정보 (사용자 ID, 약관 버전, 필수 약관 동의 시각, 계좌정보 제3자 제공 동의 여부·변경 시각, 마케팅 수신 동의 여부·변경 시각)
- `sessions`: 로그인 세션 (세션 ID, 사용자 ID, 절대 만료 시각). 기기 하나의 로그인이 행 하나
- `session_tokens`: 리프레시 토큰 회전 체인 (토큰 해시, 세션 ID, 대체된 시각). 회전할 때마다 행이 하나씩 쌓임
- `signup_sessions`: 회원가입 세션 (토큰 해시, OAuth 공급자, OAuth 계정 식별자, 카카오 닉네임, 만료 시각)
- `ride_preferences`: 동승 선호도 정보 (사용자 ID, 대화 선호도, 흡연 여부, 음악 선호도, 반려동물 동반 선호도 등)
- `owned_cars`: 자차 정보 (자차 ID, 소유주 ID, 차종, 차량번호)
- `reports`: 사용자 또는 메시지 신고 정보 (신고자, 피신고자, 신고 메시지, 신고 사유, 상세 사유, 신고 시각)

#### DDL (Data Definition Language)

```sql
CREATE TABLE users (
  id                BIGINT       NOT NULL AUTO_INCREMENT,
  name              VARCHAR(30)  NOT NULL,
  nickname          VARCHAR(30)  NOT NULL,
  gender            ENUM('MALE','FEMALE') NOT NULL,
  profile_image_url VARCHAR(500) NULL,
  bank_name         VARCHAR(30)  NULL,
  account_no        VARBINARY(255) NULL,
  created_at        DATETIME(6)  NOT NULL,
  updated_at        DATETIME(6)  NOT NULL,
  withdrawn_at      DATETIME(6)  NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uk_users_nickname (nickname),
  CONSTRAINT chk_users_bank_pair CHECK ((bank_name IS NULL) = (account_no IS NULL))
);

CREATE TABLE oauth_accounts (
  id               BIGINT       NOT NULL AUTO_INCREMENT,
  user_id          BIGINT       NOT NULL,
  provider         ENUM('KAKAO') NOT NULL,
  provider_user_id VARCHAR(64)  NOT NULL,
  connected_at     DATETIME(6)  NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uk_oauth_provider_uid (provider, provider_user_id),
  CONSTRAINT fk_oauth_user FOREIGN KEY (user_id) REFERENCES users (id)
);

CREATE TABLE user_agreements (
  id                             BIGINT      NOT NULL AUTO_INCREMENT,
  user_id                        BIGINT      NOT NULL,
  term_version                   INT         NOT NULL,
  required_agreed_at             DATETIME(6) NOT NULL,
  account_third_party_agreed     BOOLEAN     NOT NULL,
  account_third_party_changed_at DATETIME(6) NOT NULL,
  marketing_agreed               BOOLEAN     NOT NULL,
  marketing_changed_at           DATETIME(6) NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uk_agreements_user (user_id),
  CONSTRAINT fk_agreements_user FOREIGN KEY (user_id) REFERENCES users (id)
);

CREATE TABLE sessions (
  id                  BIGINT      NOT NULL AUTO_INCREMENT,
  user_id             BIGINT      NOT NULL,
  absolute_expires_at DATETIME(6) NOT NULL,
  created_at          DATETIME(6) NOT NULL,
  PRIMARY KEY (id),
  KEY idx_sessions_expires (absolute_expires_at)
);

CREATE TABLE session_tokens (
  token_hash    VARCHAR(64) NOT NULL,
  session_id    BIGINT      NOT NULL,
  superseded_at DATETIME(6) NULL,
  created_at    DATETIME(6) NOT NULL,
  PRIMARY KEY (token_hash),
  FOREIGN KEY (session_id) REFERENCES sessions (id) ON DELETE CASCADE
);

CREATE TABLE signup_sessions (
  token_hash       VARCHAR(64)   NOT NULL,
  provider         ENUM('KAKAO') NOT NULL,
  provider_user_id VARCHAR(64)   NOT NULL,
  name             VARCHAR(30)   NOT NULL,
  expires_at       DATETIME(6)   NOT NULL,
  created_at       DATETIME(6)   NOT NULL,
  PRIMARY KEY (token_hash),
  KEY idx_signup_sessions_expires (expires_at)
);

CREATE TABLE ride_preferences (
  user_id           BIGINT NOT NULL,
  pref_conversation ENUM('QUIET','LIGHT','WELCOME') NOT NULL,
  pref_smoking      ENUM('NO_SMOKING','SMOKING_OK') NOT NULL,
  pref_music        ENUM('SILENT','SOUND_OK','MUSIC_WELCOME') NOT NULL,
  pref_pet          ENUM('NOT_ALLOWED','SMALL_OK','ALLOWED') NOT NULL,
  created_at        DATETIME(6) NOT NULL,
  updated_at        DATETIME(6) NOT NULL,
  PRIMARY KEY (user_id),
  CONSTRAINT fk_ridepref_user FOREIGN KEY (user_id) REFERENCES users (id)
);

CREATE TABLE owned_cars (
  id         BIGINT      NOT NULL AUTO_INCREMENT,
  user_id    BIGINT      NOT NULL,
  model      VARCHAR(50) NOT NULL,
  number     VARCHAR(20) NOT NULL,
  created_at DATETIME(6) NOT NULL,
  updated_at DATETIME(6) NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uk_cars_user (user_id),
  CONSTRAINT fk_cars_user FOREIGN KEY (user_id) REFERENCES users (id)
);
```

<br />

### API 명세 (API Specifications)

- **목차**:
    - 카카오 로그인 시작 API
    - 카카오 로그인 콜백 API
    - 액세스 토큰 재발급 API
    - 로그아웃 API
    - 이미지 업로드 URL 발급 API
    - 회원가입 API
    - 닉네임 중복확인 API
    - 내 정보 조회 API
    - 내 프로필 수정 API
    - 회원탈퇴 API
    - 정산 계좌 조회 API
    - 정산 계좌 등록 · 수정 API
    - 동승 선호도 조회 API
    - 동승 선호도 저장 API
    - 차량 등록 API
    - 내 차량 목록 조회 API
    - 차량 정보 수정 API
    - 차량 삭제 API
    - 신고하기 API

---

### 카카오 로그인 흐름 도식

> **다이어그램:** 카카오 로그인 흐름 이미지 추가 필요

<br>

#### 카카오 로그인 시작 API

- **API 명세:**
    - `GET /auth/kakao/login`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한:**
    - 없음 (비로그인)
- **구현 상세:**
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `OAuthLoginController` | `startLogin(String provider)` |
        | `OAuthLoginService` | `buildAuthorizeRedirect(OAuthProvider provider)` |
        | `KakaoOAuthClient` | `buildAuthorizeUri(String state)` |
    - **요청**: 없음. 경로는 `/auth/{provider}/login`으로 매핑하며, 파싱 실패 시 `404`
    - **처리 로직**:
        1. `state` 생성
            1. CSPRNG로 32바이트 난수 → base64url
        2. `state` 쿠키 발급
            1. `Set-Cookie: oauth_state=...; Max-Age=300; HttpOnly; Secure; SameSite=Lax; Path=/auth`
            2. `SameSite=Lax`인 이유 - 카카오에서 콜백으로 돌아오는 요청은 다른 사이트에서 오는 top-level GET 내비게이션이라 `Strict`면 쿠키가 실리지 않아 검증이 항상 실패함
        3. 리다이렉트
            1. `302 Location: https://kauth.kakao.com/oauth/authorize?client_id={REST_API_KEY}&redirect_uri={백엔드 콜백}&response_type=code&state={생성값}`
            2. `redirect_uri`는 서버 설정값이며 카카오 개발자 콘솔 등록값과 일치해야 함
    - **엔드포인트 설정 이유**: `state` 생성·검증을 백엔드가 소유하기 위함

<br>

#### 카카오 로그인 콜백 API

- **API 명세:**
    - `GET /auth/kakao/callback?code={code}&state={state}`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한 :**
    - 없음 (비로그인)
    - 브라우저가 `oauth_state` 쿠키를 자동으로 붙여옴
- **구현 상세 :**
    - **클래스 배치:**


        | **클래스** | **메서드** |
        | --- | --- |
        | `OAuthLoginController` | `callback(String provider, String code, String state, String error, String oauthStateCookie)` |
        | `OAuthLoginService` | `handleCallback(OAuthProvider provider, CallbackParams params)` |
        | `KakaoOAuthClient` | `fetchProfile(String code)`  - 토큰 교환 + 프로필 조회 |
        | `SignupSessionStore` | `create(String tokenHash, OAuthUserProfile profile, LocalDateTime expiresAt)` |
        | `AuthSessionService` | `issue(Long userId)` |
    - **요청 (Query)**: `code` (카카오 인가 코드) + `state`(진입 시 발급한 값)
    - **처리 로직:**
        1. `state` 검증
            1. `oauth_state` 쿠키와 쿼리 `state`를 상수 시간 비교
            2. 쿠키 누락 · 불일치 → `302 {FRONT}/auth/callback?error=INVALID_STATE`
            3. 어느 경우든 쿠키 삭제 (`Max-Age=0`)
        2. 동의 취소 확인
            1. 카카오가 `error=access_denied`로 보낸 경우 → `?error=CONSENT_DENIED`
        3. 토큰 교환 · 프로필 조회 - `KakaoOAuthClient.fetchProfile(code)`
            1. 서버 대 서버로 `POST kauth/oauth/token`(`client_secret` 포함) → `GET kapi/v2/user/me`
            2. 코드 무효 · 만료 → `?error=INVALID_OAUTH_CODE`
            장애 · 타임아웃 → `?error=OAUTH_UNAVAILABLE`
            카카오가 닉네임을 주지 않음 → ?error=OAUTH_UNAVAILABLE 
            3. 카카오 액세스 토큰은 이 메서드 밖으로 나가지 않음
        4. 회원 판정 - OAuthAccountRepository.findActiveUserId(provider, providerUserId). 탈퇴하지 않은 회원만 찾음.
            1. 행 없음(신규) → `SignupSessionStore.create(...)`
            → `Set-Cookie: signup_token; Max-Age=900; Path=/users`
            → `302 ...?status=signup_required`
            이 시점에 `users` 행을 만들지 않음
            2. 행 있음 (기존) → `AuthSessionService.issue(userId)`
            → `Set-Cookie: refresh_token; Max-Age=604800; Path=/auth`
            → `302 ...?status=ok`
        5. 응답
            1. 모든 응답이 `302`이며 본문이 없음. 실패도 JSON이 아니라 `error` 쿼리로 전달
            2. `access_token`은 여기서 주지 않으며, 프론트가 랜딩 후 `POST /auth/tokens`로 받음

<br>

#### 액세스 토큰 재발급 API

- **API 명세:**
    - `POST /auth/tokens`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한:**
    - `Cookie: refresh_token` (httpOnly)
- **구현 상세:**
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `AuthTokenController` | `reissue(String refreshToken)` |
        | `AuthSessionService` | `reissue(String refreshToken)` |
    - **요청**: 본문 없음. 쿠키가 유일한 입력
    - **세션 저장 구조**:
      - 세션은 한 번의 로그인에서 파생된 토큰 사슬로, 기기 하나가 세션 하나이며 회전해도 세션은 유지됨.
      - v1은 MySQL에 저장하고 v2에서 Redis로 옮김. 토큰은 원문이 아니라 SHA-256 해시로 저장함.
        
        **[V1]**
        | **테이블** | **주요 컬럼** | **정리** |
        | --- | --- | --- |
        | `sessions` | `id`, `user_id`, `absolute_expires_at`(로그인 후 7일, 회전해도 늘지 않음) | 만료 세션 청소 배치(예정) |
        | `session_tokens` | `token_hash`(PK), `session_id`(FK, `ON DELETE CASCADE`), `superseded_at` | 세션 삭제 시 함께 삭제 |
        - `superseded_at` 은 이 토큰이 회전으로 대체된 시각. 값이 없으면 현재 토큰
        
        <br />

        **[V2]**
        - family는 한 번의 로그인에서 파생된 토큰 사슬로, 기기 하나가 family 하나이며 회전해도 family는 유지됨.

        | **키** | **값** | **TTL** |
        | --- | --- | --- |
        | `rt:{token}` | `{userId, familyId, supersededBy?}` | family 잔여 수명 |
        | `rtfam:{familyId}` | `{userId, absoluteExpiresAt}` | 7일(절대) |
        | `rtfam:user:{userId}` | `familyId` Set | 최장 잔여 수명 |
    - **처리 로직**:
        1. 쿠키 존재 확인 → 없으면 `401 UNAUTHORIZED`

        [V1]   
        2. `session_tokens` 를 토큰 해시로 조회 → 없으면 `401 UNAUTHORIZED` + `Set-Cookie: refresh_token=; Max-Age=0`
        3. 세션의 `absolute_expires_at` 확인 → 지났으면 세션 삭제 후 `401` + 쿠키 삭제
        4. 재사용 판정 - 토큰에 `superseded_at` 이 있으면
            1. `now - superseded_at <= 10초` → grace: **액세스 토큰만 발급하고 `Set-Cookie` 는 내려주지 않음**
            2. `now - superseded_at >  10초` → 재사용 탐지. 세션 삭제 → `401` + 쿠키 삭제. 탐지 사실은 `userId` · `sessionId` · 시각을 로그에 남김.
        5. 회전
            1. 조건부 UPDATE로 옛 토큰에 `superseded_at = now` 표시 (`WHERE superseded_at IS NULL`). 영향 행이 0이면 다른 요청이 먼저 회전한 것이므로 4-1과 같이 처리
            2. 새 토큰 생성 → 해시를 `session_tokens` 에 추가 (`session_id` 승계)
        
        [V2]  
        2. `rt:{token}` 조회 → 없으면 `401 UNAUTHORIZED` + `Set-Cookie: refresh_token=; Max-Age=0`
        3. `rtfam:{familyId}` 조회 → 없으면 `401`
        4. 재사용 판정 - `rt:{token}`에 `supersededBy`가 있으면
            1. `now - rotatedAt <= 10초` → grace: supersededBy 토큰으로 재응답
            2. `now - rotatedAt >  10초` → 재사용 탐지. `rtfam:{familyId}` 삭제 → `401` + 쿠키 삭제. 탐지 사실은 `userId` · `familyId` · 시각을 로그에 남김.
        5. 회전
            1. 새 토큰 생성 → `rt:{new}` 저장 (`familyId` · `absoluteExpiresAt` 승계)
            2. `rt:{old}.supersededBy = new`, `rotatedAt = now` 로 표시  
        
        6. 액세스 토큰 발급 - `sub = userId`, 수명 30분
        7. 응답 - `200 + data: { access_token, expires_in: 1800 }`

            `Set-Cookie: refresh_token={new}; Max-Age={absoluteExpiresAt까지 남은 초}; Path=/auth; HttpOnly; Secure; SameSite=Lax`

    - **RTR 채택**
        - **채택 근거**:
            - RTR의 가치는 탈취를 막는 것이 아니라 알아채는 것에 있음
            - 회전이 없으면 탈취자가 7일 내내 조용히 쓰는 동안 서버에도 사용자에게도 아무 신호가 생기지 않아, 유출을 감지할 수단이 구조적으로 존재하지 않는 상태가 됨
            - 회전이 있으면 정상 사용자의 다음 재발급에서 충돌이 드러남.
    - **grace window 10초를 두는 이유**
        - 10초 안에는 옛 토큰이 와도 액세스 토큰을 발급해 정상 사용자가 튕기지 않게 함. 리프레시 쿠키는 먼저 도착한 요청이 이미 갱신했으므로 다시 내려주지 않음.
        - 10초 안에는 옛 토큰이 와도 새 토큰을 그대로 재응답해 정상 사용자가 튕기지 않게 함.
    - **CSRF**: 쿠키만으로 인증하는 상태 변경 요청이지만, `refresh_token`이 `SameSite=Lax` 이상이라 cross-site `POST`에는 쿠키가 실리지 않으므로, 별도 CSRF 토큰을 두지 않음.

<br>

#### 로그아웃 API

- **API 명세:**
    - `DELETE /auth/sessions`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한:**
    - `Cookie: refresh_token`
        - 폐기 대상은 세션이고, family를 지목할 수 있는 것은 리프레시 토큰
        - 액세스 토큰의 payload는 `sub`(userId)만이라 어느 기기의 세션인지 알 수 없음.
        - 액세스 토큰만으로는 "이 기기 로그아웃"을 표현할 수 없음.
- **구현 상세:**
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `AuthTokenController` | `logout(String refreshToken)` |
        | `AuthSessionService` | `revokeSession(String refreshToken)` |
    - **처리 로직**:

        **[v1]**
        1. 쿠키의 토큰 해시로 `session_tokens` 를 조회해 `session_id` 를 얻는다
        2. 세션 단위로 폐기 - `sessions` 행 삭제 (`session_tokens` 는 함께 삭제됨)
            1. 제시된 토큰이 이미 회전으로 대체된 것이어도 폐기한다. `superseded_at` 을 검사하지 않음
            2. 쿠키가 없거나 토큰이 이미 사라졌어도 예외를 던지지 않음

        **[v2]**
        1. 쿠키의 `rt:{token}`에서 `familyId`를 읽는다
        2. family 단위로 폐기 - `rtfam:{familyId}` 삭제 + `rtfam:user:{userId}`에서 해당 `familyId` 제거
            1. 개별 `rt:{token}` 키는 지우지 않아도 됨. 재발급 3단계가 `rtfam`을 확인하므로,
            family가 사라지면 그 사슬의 모든 토큰이 함께 죽고 남은 키는 TTL이 정리
            2. 쿠키가 없거나 `rt:{token}`이 이미 사라졌어도 예외를 던지지 않음

        3. 응답 - `204 No Content` + `Set-Cookie: refresh_token=; Max-Age=0; Path=/auth; HttpOnly; Secure; SameSite=Lax`
    - **멱등**: 몇 번을 불러도 `204`다. "로그인 상태가 아님"은 오류가 아니라 이미 달성된 목표이며, `401`을 주면 클라이언트가 로그아웃을 못 끝내는 상황 발생 가능
    - 이 세션만 폐기하고, 다른 기기 · 브라우저의 세션은 살아 있음

<br>

#### 이미지 업로드 URL 발급 API

- **API 명세:**
    - `POST /images/presigned-url`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=224571766#gid=224571766)
- **권한:**
    - 회원가입 세션 보유자 (`Cookie: signup_token`) - `purpose=PROFILE`만 요청 가능
    - 로그인한 사용자 `Authorization: Bearer {access_token}`
- **구현 상세:**
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `ImageUploadController` | `issuePresignedUrl(PresignedUrlRequest request)` |
        | `ImageUploadService` | `issue(UploadScope scope, PresignedUrlCommand command)` |
        | `ImagePurpose` | 용도별 정책(enum) - 키 prefix · 허용 타입 · 크기 상한 |
        | `S3Presigner` | `presignPutObject(...)` |
    - **요청 (Request Body)**: `purpose`, `content_type`, `content_length` 전부 필수
    - **요청 DTO**: `PresignedUrlRequest`(record)


        | **필드** | **검증** | **`reason`** |
        | --- | --- | --- |
        | `purpose` | `@NotNull` · 지원 용도(`PROFILE`) | `REQUIRED` · `INVALID_ENUM` |
        | `content_type` | `@NotBlank` · `image/jpeg` · `image/png` · `image/webp` 중 하나 | `REQUIRED` · `INVALID_ENUM` |
        | `content_length` | `@NotNull` · 1 이상 5,242,880(5MB) 이하 | `REQUIRED` · `OUT_OF_RANGE` |
    - **처리 로직**:
        1. 형식 검증 → 실패 시 `422 VALIDATION_ERROR`
        2. 권한별 용도 확인
            1. 회원가입 세션 보유자가 `PROFILE` 이외의 용도를 요청하면 `403 FORBIDDEN`
        3. 키 생성 - `tmp/{purpose}/{scope}/{uuid}.{ext}`
            1. 키는 서버가 만들며 클라이언트는 키를 고르지 못함
            2. `scope`는 회원가입 세션이면 `s-{signup_token 해시 앞 16자}`, 로그인 사용자면 `u-{userId}`
            3. `ext`는 `content_type`에서 서버가 결정
        4. URL 서명 - `S3Presigner.presignPutObject(...)`
            1. 만료 300초
            2. `content_type` · `content_length`를 서명에 포함. 다른 타입 · 크기로 올리면 S3가 `403 SignatureDoesNotMatch`로 거부
        5. 응답 - `200 + data: { upload_url, image_key, expires_in: 300 }`
    - 서버는 파일을 받지 않으며, 프론트가 `upload_url`로 S3에 직접 `PUT`함
    - `tmp/` 경로는 조회가 막혀 있어, 미리보기는 프론트가 선택한 로컬 파일로 띄움
    - **임시 경로 정리**: `tmp/` prefix에 S3 lifecycle 만료 1일을 걸어 가입에 쓰이지 않은 이미지를 S3가 삭제함. 서버에 정리 스케줄러를 두지 않음

<br>

#### 회원가입 API

- **API 명세:**
    - `POST /users`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한:**
    - 회원가입 세션 보유자 (`Cookie: signup_token` - httpOnly)만 회원가입 가능
    > **회원가입 세션 보유자란?**
    >
    > - 카카오 인증과 개인정보 이용 동의를 마쳤지만 추가 정보를 입력하지 않아 아직 서비스 계정이 없는 사용자
    > - `GET /auth/kakao/callback`에서 신규 사용자로 판정되면 서버가 signup_sessions 테이블에 15분 세션을 만들고 (v2에서 Redis) 식별용 쿠키를 발급한다.
    > - 이 세션은 사용자가 카카오 회원번호의 소유자라는 사실을 증명한다.
    > - 이 자격으로 회원가입과 닉네임 중복 확인 API를 호출할 수 있다.
    > - 로그인 세션과는 별개의 개념이다.

- **구현 상세:**
    - **클래스 배치**:


        | **클래스** | **메서드** | **트랜잭션** |
        | --- | --- | --- |
        | `UserController` | `signUp(SignupSessionView signupSession, SignupRequest request)` | - |
        | `UserService` | `register(SignupSessionView signupSession, SignupCommand command)` | **`TransactionTemplate`** |
        | `SignupSessionStore`  | `find(String tokenHash) · delete(String tokenHash` |
        | `UserRepository` | `existsByNickname(String nickname)` · `save(User user)` | - |
        | `OAuthAccountRepository` | `save(OAuthAccount account)` | - |
        | `ImagePromotionService` | `promote(String signupToken, String imageKey)` | - (S3) |
        | `UserAgreementRepository` | `save(UserAgreement agreement)` | - |
        | `UserAgreement` | `agree(User user, AgreementsCommand command, LocalDateTime now)` | - |
        | `User` | `register(...)` | - |
    - **요청 (Request Body)**: `nickname`(필수), `gender`, `agreements`(필수, 5개 키 전부), `profile_image_key`(선택), `bank_name` + `account_no`(선택, 둘 다 보내거나 둘 다 생략)
    - `name` 은 본문으로 받지 않고 회원가입 세션에 담긴 카카오 닉네임을 쓴다. gender 는 본문에서 필수로 받는다.
    - **요청 DTO**: `SignupRequest`(record). Bean Validation 어노테이션으로 형식 검증을 선언하며, 필드 선언 순서가 곧 `details[]` 순서이자 대표 `field` 결정 순서입니다.


        | **필드** | **애노테이션** | **`reason`** |
        | --- | --- | --- |
        | `nickname` | `@NotBlank` · `@Size(min=2, max=12)`  · `@Pattern("^[가-힣A-Za-z0-9]+$")` | `REQUIRED` · `LENGTH_OUT_OF_RANGE` · `INVALID_FORMAT` |
        | `gender` | `@NotBlank · @Pattern("^(MALE|FEMALE)$")` | `REQUIRED · INVALID_ENUM` |
        | `agreements` | `@NotNull` · `@Valid` (`AgreementsRequest` record) | `REQUIRED` |
        | `agreements.service` · `agreements.location` · `agreements.gender` | `@NotNull` · `@AssertTrue` | `REQUIRED` |
        | `agreements.account_third_party` · `agreements.marketing` | `@NotNull` | `REQUIRED` |
        | `profile_image_key` | `@Size(max=500)` | `LENGTH_OUT_OF_RANGE` |
        | `bank_name` | `@Pattern("^(kb|shinhan|woori|hana|nh|ibk|kakao|toss)$")` | `INVALID_ENUM` |
        | `account_no` | `@Pattern("^\\d(?:-?\\d){9,13}$")`| `INVALID_FORMAT` |
        | `bank_name` , `account_no` | `@BankAccountPair` - 둘 다 있거나 둘 다 없어야 함 | `REQUIRED`, `field`는 `bank_name` |
    - **처리 로직**:
        1. 회원가입 세션 인증 - 시큐리티 필터 (컨트롤러 진입 전)
            1. `signup_token` 쿠키 값을 SHA-256으로 해시해 `SignupSessionStore.find(tokenHash)` 로 조회
            2. 세션이 있고 만료 전이면 `SIGNUP` 권한을 부여. 쿠키 없음 · 미발급 · 만료면 권한이 없어 인가 단계에서 `401 UNAUTHORIZED`
            3. 컨트롤러는 `@SignupPrincipal SignupSessionView` 로 세션(카카오 식별자 · 닉네임)을 받음. 서비스에서 다시 조회하지 않음
        2. 형식 검증 - Bean Validation
            1. `@Valid @RequestBody` 가 컨트롤러 진입 시점에 처리
            2. 실패하면  `MethodArgumentNotValidException`이 발생해 `VALIDATION_ERROR`  + `details[]` 로 응답
            - `nickname`: 2~12자 (공백 · 특수문자 · 이모지 불가)
            - `gender`: MALE · FEMALE 중 하나
            - `agreements`: 5개 키 전부 필수. `service` · `location` · `gender`는 `true` 필수
            - `profile_image_key`: 최대 500자. 키의 소유 · 존재 여부는 계정 생성 단계에서 검증
            - `bank_name`: 은행 코드 8개 중 하나
            - `account_no`:  ‘-’ 제거 후 숫자 10~14자리로, 실계좌 여부는 검증하지 않음.

        3. 계정 생성

            1. 닉네임 중복 판단

                `UserRepository.existsByNickname(nickname)` → `true` 면 `409 NICKNAME_DUPLICATE`

            2. 프로필 이미지 확정 (요청에 있을 때만) - `ImagePromotionService.promote(...)`
                1. 키가 `tmp/profile/s-{현재 signup_token 해시 앞 16자}/`로 시작하는지 확인 → 아니면 `422 VALIDATION_ERROR`. 다른 세션의 키나 남의 `profile/` 키를 막음
                2. `HeadObject`로 존재 · 크기 · 타입 확인 → 없으면 `422 IMAGE_NOT_EXISTS`
                3. `CopyObject`로 `profile/{uuid}.{ext}`에 복사. 실패하면 가입 전체를 실패시킴(`500`). `tmp/` 원본이 남아 있어 같은 요청으로 재시도 가능

            3. 사용자 저장

                `User.register(...)`  엔티티 생성(확정된 `profile/` 키 전달) → `UserRepository.save(user)`

            4. 카카오 계정 연결

                `OAuthAccountRepository.save(OAuthAccount.link(user, session.provider(), session.providerUserId()))`

            5. 약관 동의 저장

                `UserAgreementRepository.save(UserAgreement.agree(user, agreements, now))`
                - `required_agreed_at` · `account_third_party_changed_at` · `marketing_changed_at` 모두 가입 시각
                - `term_version`은 서버가 가진 현재 약관 버전
                - 필수 3종은 개별 컬럼 없이 `required_agreed_at` 하나로 기록
        
        4. 로그인 세션 발급
            1. 트랜잭션 밖에서 `AuthSessionService.issue(userId)` 호출
            2-1. 계정 생성 트랜잭션과 분리된 별도 트랜잭션
            2-2. Redis 쓰기이므로 DB 트랜잭션에 포함되지 않음 (v2)
        5. 회원가입 세션 정리
            1. `SignupSessionStore.delete(tokenHash)` → 실패해도 예외를 던지지 않고 로그만 남김(만료 세션 청소 배치가 결국 정리)
        6. 응답
            1. `201 Created` + `Location: /users/{id}`
            2. `Set-Cookie: refresh_token` + `Set-Cookie: signup_token=; Max-Age=0`
            3. `data: { user_id, access_token, profile_image_url, created_at }`
    - **트랜잭션 관리**:
        - 토큰 발급 실패가 회원가입을 롤백시키면 안 되고(가입은 이미 사실)
        - 반대로 커밋 후 발급이 실패해도 사용자는 카카오 로그인을 다시 시도하면 기존 회원으로 복구됨.
        - 닉네임 중복 판단과 프로필 이미지 확정(S3 호출)은 트랜잭션 밖에서 먼저 수행하고, 사용자 저장 · 카카오 계정 연결 · 약관 동의 저장만 `TransactionTemplate` 안에서 처리함.

<br>

#### 닉네임 중복확인 API

- **API 명세**:
    - `GET /users/nickname-availability?nickname={nickname}`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한**:
    - 회원가입 세션 보유자 (`Cookie: signup_token`)
    - 마이페이지 닉네임 변경에서도 같은 확인이 필요하므로 `Authorization: Bearer` 도 포함
- **구현 상세**:
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `UserController` | `checkNickname(String nickname)` |
        | `UserService` | `isNicknameAvailable(String nickname)` |
        | `UserRepository` | `existsByNickname(String nickname)`  |
    - **요청 (Query)**: `nickname`(필수). DTO가 없으므로 컨트롤러 메서드 파라미터에 `@Size(min=2, max=12)` · `@Pattern` 직접 선언
    - **처리 로직**:
        1. 형식 검증 - Bean Validation
            1. 실패하면 `HandlerMethodValidationException` → `422 VALIDATION_ERROR`
        2. 중복 조회 → `UserRepository.existsByNickname()`
        3. 응답
            1. `200 + data.available: true | false`
            2. 중복은 오류가 아니라 정상 응답이므로 `Exception`을 던지지 않음
    - 탈퇴한 사용자의 닉네임은 중복에서 제외
    - 입력 중 디바운스 호출이라 호출 빈도가 잦지만, 유니크 인덱스 단건이라 병목 아님

<br>

#### 내 정보 조회 API

- **API 명세:**
    - `GET /users/me`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=224571766#gid=224571766)
- **권한:**
    - 로그인한 사용자 (본인) `Authorization: Bearer {access_token}`
- **구현 상세:**
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `UserController` | `getMe()` |
        | `UserService` | `findMe(Long userId)` |
        | `UserRepository` | `findById(Long id)` |
    - **처리 로직**:
        1. PK 단건 조회 → 없으면 `401 UNAUTHORIZED`
        2. 응답 조립
            1. `200 + data: { id, nickname, profile_image_url, has_bank_account, has_ride_preference, has_car }`
            2. `has_*`는 **등록 여부만** 반환하고 값은 반환하지 않으며, 값은 각 하위 리소스 조회 API가 담당

<br>

#### 내 프로필 수정 API

- **API 명세**:
    - `PATCH /users/me`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한**:
    - 로그인한 사용자 (본인): `Authorization: Bearer {access_token}`
- **구현 상세**:
    - **클래스 배치**:


        | **클래스** | **메서드** | **트랜잭션** |
        | --- | --- | --- |
        | `UserController` | `updateMyProfile(UpdateProfileRequest request)` | - |
        | `UserService` | `updateProfile(Long userId, UpdateProfileCommand command)` | `@Transactional` |
        | `UserRepository` | `findById` · `existsByNicknameAndIdNot(nickname, userId)` | - |
        | `User` | `changeNickname(...)` · `changeProfileImage(...)` | - |
    - **요청 (Request Body)**: `nickname`(선택), `profile_image_url`(선택)


        | **필드** | **애노테이션** | **`reason`** |
        | --- | --- | --- |
        | `nickname` | `@Size(min=2, max=12)` ,  `@Pattern("^[가-힣A-Za-z0-9]+$")` | `LENGTH_OUT_OF_RANGE` · `INVALID_FORMAT` |
        | `profile_image_url` | `@Size(max=500)`  | `LENGTH_OUT_OF_RANGE` · `INVALID_FORMAT` |
    - **처리 로직**:
        1. 형식 검증 - Bean Validation → 실패 시 `422`
        2. 사용자 조회 - `UserRepository.findById(userId)`
        3. 닉네임 변경 (요청에 있을 때만)
            1. 현재 닉네임과 같은 값이면 아무 일도 하지 않음.
            2. `existsByNicknameAndIdNot(nickname, userId)` → `true` 면 `409 NICKNAME_DUPLICATE`
        4. 프로필 이미지 변경 (요청에 있을 때만)
            1. 허용 오리진 검사 - 우리 스토리지 URL만 저장한다. 임의 외부 URL 저장 금지
            2. 명시적 `null`이면 기본 이미지로 되돌림.
        5. 응답 - `200 + data: { nickname, profile_image_url, updated_at }`
    - 닉네임 변경 빈도 제한은 두지 않음.

<br>

#### 회원탈퇴 API

- **API 명세**:
    - `DELETE /users/me`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한**:
    - 로그인한 사용자 (본인) `Authorization: Bearer {access_token}`
- **구현 상세**:
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `UserController` | `withdraw()` |
        | `UserService` | `withdraw(Long userId)` |
        | `CompanionQueryPort` | `existsActiveHost(Long userId)` |
        | `SettlementQueryPort` | `existsUnsettled(Long userId)` |
        | `UserRepository` | `findById(Long id)` |
        | `User` | `withdraw(LocalDateTime now)` |
        | `AuthSessionService` | `revokeAll(Long userId)` |
        | `KakaoUnlinkClient` | `unlink(String providerUserId)` |
        | `OAuthAccountRepository` | `findByUserId(Long userId)` · `deleteByUserId(Long userId)` |
    - **처리 로직**:
        1. 멱등 처리
            1. 이미 `withdrawn_at`이 있으면 아무것도 하지 않고 `204`
        2. 차단 조건 검사 → `409`
            1. 진행 중인 동행의 방장 → `ACTIVE_HOST_EXISTS`
            2. 미완료 정산 내역 보유 → `409 UNSETTLED_SETTLEMENT_EXISTS`
        3. 파기 · 익명화
            1. `withdrawn_at = now()`
            2. `account_no = NULL`, `bank_name = NULL` - 즉시 파기
            3. `profile_image_url = NULL`, `nickname` 익명화
            4. `User.withdraw()` 안에서 한 번에 파기를 수행해 "일부만 파기된 상태" 방지
            5. `oauth_accounts` 행 삭제
        4. 보유한 모든 세션 폐기
            1-1. 해당 사용자의 sessions 행을 모두 삭제
            1-2. `AuthSessionService.revokeAll(userId)` - `rtfam:user:{userId}`가 가진 모든 family를 폐기 (v2)
        5. 카카오 연결 끊기
            1. `KakaoUnlinkClient.unlink(...)` - 비동기 + 재시도 큐 
        6. 응답 - `204 No Content` + `Set-Cookie: refresh_token=; Max-Age=0`
        7. 사용자 조회 → 이미 `withdrawn_at`이 있으면 다시 `204` (멱등)
    - **삭제되지 않는 데이터**: 신고 · 평가 · 동행 이력, 게시글·댓글은 “탈퇴한 사용자”로 표시
    - **재가입**: 계정 복구가 아니라 완전한 신규 가입

<br>

#### 내 계좌 조회 API

- **API 명세**:
    - `GET /users/me/bank-account`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한**:
    - 로그인한 사용자 (본인) `Authorization: Bearer {access_token}`
- **구현 상세**:
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `BankAccountController` | `getMyBankAccount()` |
        | `BankAccountService` | `findMine(Long userId)` |
        | `UserRepository` | `findById(Long id)` |
        | `BankAccount` | `masked()` |
    - **처리 로직**:
        1. 사용자 조회 후 계좌 유무 판정
        2. 등록됨 → `200 + data: { bank_name, account_no_masked }`
            1. 원본 계좌번호를 그대로 반환하지 않고, 마스킹해서 반환함.
            2. 마스킹 규칙 - 뒤 4자리를 제외한 모든 자리를 `*`로 치환 (`**5678`)
        3. 미등록 → `200 + data: null`

<br>

#### 정산 계좌 등록 · 수정 API

- **API 명세**:
    - `PUT /users/me/bank-account`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한**:
    - 로그인한 사용자 (본인) `Authorization: Bearer {access_token}`
- **구현 상세**:
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `BankAccountController` | `putMyBankAccount(BankAccountRequest request)` |
        | `BankAccountService` | `replace(Long userId, BankAccountCommand command)` |
        | `UserRepository` | `findById(Long id)` |
        | `User`  | `changeBankAccount(BankAccount account)` |
        | `AccountNoCryptoConverter` | 저장 경계에서 AES-256-GCM 암·복호화 |
    - **요청 (Request Body)**: `bank_name`, `account_no` (계좌 정보) 둘 다 필수
    - **처리 로직**:
        1. 형식 검증 → 실패 시 `422`. 하나만 보내면 누락된 쪽이 `REQUIRED`
        2. 정규화 - `account_no`에서 `-` 제거
        3. `User.changeBankAccount(...)` → 없으면 등록, 있으면 교체. 암호화는 컨버터가 저장 시점에 수행
        4. 응답 - `200 + data: { bank_name, account_no_masked }`
    - 은행명과 계좌번호는 한 쌍이라 부분 수정이 불가하기 때문에 `PATCH` 대신 `PUT` 사용
    - 진행 중 남은 정산이 있어도 변경을 막지 않음 - `settlements.payee_bank_name / payee_account_no`가 생성 시점 스냅샷을 가져 이미 청구된 건은 영향받지 않음.
    - 실계좌 여부는 검증하지 않음

<br>

#### 동승 선호도 조회 API

- **API 명세**:
    - `GET /users/me/ride-preferences`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한**:
    - 로그인한 사용자 (본인) `Authorization: Bearer {access_token}`
- **구현 상세**:
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `RidePreferenceController` | `get()` |
        | `RidePreferenceService` | `findMine(Long userId)` |
        | `RidePreferenceRepository` | `findById(Long userId)`  |
    - **처리 로직**:
        1. `user_id`를 PK로 단건 조회
        2. 있으면 `200 + data: { pref_conversation, pref_smoking, pref_music, pref_pet, created_at, updated_at }`
        3. 없으면 `200 + data: null`
    - 부분 선택 상태는 존재하지 않음.

<br>

#### 동승 선호도 저장 API

- **API 명세:**
    - `PUT /users/me/ride-preferences`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=349701043#gid=349701043)
- **권한:**
    - 로그인한 사용자 (본인) `Authorization: Bearer {access_token}`
- **구현 상세:**
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `RidePreferenceController` | `put(RidePreferenceRequest request)` |
        | `RidePreferenceService` | `save(Long userId, RidePreferenceCommand command)` |
        | `RidePreferenceRepository` | `save(RidePreference pref)` |
    - **요청 (Request Body)**: `pref_conversation` , `pref_smoking` , `pref_music` , `pref_pet` 4개 항목 전부 필수
    - **요청 DTO**: `RidePreferenceRequest`(record). 전부 `@NotNull` + enum 바인딩


        | **필드** | **허용 값** | **`reason`** |
        | --- | --- | --- |
        | `pref_conversation` | `QUIET` · `LIGHT` · `WELCOME` | `REQUIRED` · `INVALID_ENUM` |
        | `pref_smoking` | `NO_SMOKING` · `SMOKING_OK` | `REQUIRED` · `INVALID_ENUM` |
        | `pref_music` | `SILENT` · `SOUND_OK` · `MUSIC_WELCOME` | `REQUIRED` · `INVALID_ENUM` |
        | `pref_pet` | `NOT_ALLOWED` · `SMALL_OK` · `ALLOWED` | `REQUIRED` · `INVALID_ENUM` |
    - **처리 로직**:
        1. 형식 검증 → 하나라도 누락되면 `422 VALIDATION_ERROR` ("선택하지 않은 항목이 있어요")
        2. upsert - PK가 `user_id`라 존재 여부와 무관하게 `save()` 한 번으로 끝남
        3. 응답 - `200 + data: { updated_at }`
    - 부분 저장 불가를 스키마가 강제함
    - 카풀 등록 · 동승 요청이 `422 RIDE_PREFERENCE_REQUIRED`로 이 리소스의 존재에 의존함

<br>

#### 차량 등록 API

- **API 명세**:
    - `POST /users/me/cars`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=452532955#gid=452532955)
- **권한**:
    - 로그인한 사용자 (본인) `Authorization: Bearer {access_token}`
- **구현 상세**:
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `OwnedCarController` | `register(OwnedCarRequest request)` |
        | `OwnedCarService` | `register(Long userId, OwnedCarCommand command)` |
        | `OwnedCarRepository` | `save(OwnedCar car)` |
        | `OwnedCar` | `register(Long userId, String model, String number)` |
    - **요청 (Request Body)**: `model`(필수, 최대 50자), `number`(필수, 최대 20자). 부분 저장 불가하며, 둘 다 있어야 차량이 등록됨.
    - **요청 DTO**: `OwnedCarRequest`(record)


        | **필드** | **애노테이션** | **`reason`** |
        | --- | --- | --- |
        | `model` | `@NotBlank` · `@Size(max=50)` | `REQUIRED` · `LENGTH_OUT_OF_RANGE` |
        | `number` | `@NotBlank` · `@Size(max=20)` · 차량번호 형식 제약 | `REQUIRED` · `LENGTH_OUT_OF_RANGE` · `INVALID_FORMAT` |
    - **처리 로직**:
        1. 본문 검증 → 실패 시 `422` 에러.
        2. 중복 등록 차단 `existsByUserId(userId)` → `true` 면 `409 CAR_ALREADY_REGISTERED`
        3. 차량 정보 생성·반환

            `201 Created` + `Location: /users/me/cars/{id}` + `data: {id, created_at}`.

    - 자차(`OWNED_CAR`) 카풀 등록의 선행 조건. 차량 정보를 등록하지 않으면 카풀 등록 거부.
    - 차량 등록은 선택 사항 - 카풀 서비스 미이용·카풀 미등록 사용자는 끝까지 등록하지 않아도 됨.

<br>

#### 내 차량 목록 조회 API

- **API 명세**:
    - `GET /users/me/cars`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=452532955#gid=452532955)
- **권한**:
    - 로그인한 사용자 (본인)의 차량 목록만을 조회 가능
- **구현 상세**:
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `OwnedCarController` | `list()` |
        | `OwnedCarService` | `findMine(Long userId)` |
        | `OwnedCarRepository` | `findAllByUserId(Long userId)` |
    - **처리 로직**:
        1. access_token의 `user_id`로 `owned_cars` 조회
    - 등록된 차량이 없으면 `404`나 `data: null`이 아니라 빈 배열 `{cars: []}` 반환. 컬렉션 조회의 "결과 없음"은 정상 상태이며, 단일 리소스의 "없음"(`200 + data: null`)과 구분됨.
    - 최초 진입 시 차량 등록 모달을 띄울지 분기하는 용도로 사용하고, 빈 배열이면 모달 노출.

<br>

#### 차량 정보 수정 API

- **API 명세:**
    - `PUT /users/me/cars/{car_id}`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=452532955#gid=452532955)
- **권한:**
    - 로그인한 사용자 - **본인 소유 차량만**
    - 타인의 `car_id`를 지정하면 `404 NOT_FOUND`
- **구현 상세:**
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `OwnedCarController` | `update(Long carId, OwnedCarRequest request)` |
        | `OwnedCarService` | `update(Long userId, Long carId, OwnedCarCommand command)` |
        | `OwnedCarRepository` | `findByIdAndUserId(Long carId, Long userId)` |
        | `OwnedCar` | `change(String model, String number)` |
    - **요청 (Path)**: `car_id`
    - **요청 (Request Body)**: `model`(필수), `number`(필수) - 부분 수정 불가
    - **처리 로직**:
        1. 소유 확인 겸 조회 - `findByIdAndUserId(carId, userId)`
            1. 없으면 `404 NOT_FOUND`
        2. 형식 검증 → `422`
        3. `OwnedCar.change(...)` → 변경 감지 또는 명시적 저장
        4. 응답 - `200 + data: { updated_at }`
    - **멱등**: 같은 본문을 다시 보내도 결과가 같다 (`PUT`의 정의)

<br>

#### 차량 삭제 API

- **API 명세:**
    - `DELETE /users/me/cars/{car_id}`
    - [API 문서](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=452532955#gid=452532955)
- **권한:**
    - 로그인한 사용자 - 본인 소유 차량만. 타인의 `car_id`는 `404 NOT_FOUND`
- **구현 상세:**
    - **클래스 배치**:


        | **클래스** | **메서드** |
        | --- | --- |
        | `OwnedCarController` | `delete(Long carId)` |
        | `OwnedCarService` | `delete(Long userId, Long carId)` |
        | `OwnedCarRepository` | `findByIdAndUserId` · `delete` |
    - **요청 (Path)**: `car_id`
    - **처리 로직**:
        1. 소유 확인 겸 조회 - 없으면 `404 NOT_FOUND`
        2. hard delete - 차량 정보는 이력을 보존할 이유가 없다
        3. 응답 - `204 No Content`
    - **멱등**: 존재하지 않는 차량을 삭제하면 `404`

<br>

#### 신고하기 API

- **API 명세:**
    - `POST /reports`
    - **API 문서:** 링크 추가 필요
- **권한:**
    - 로그인한 사용자 `Authorization: Bearer {access_token}`
- **구현 상세:**
    - **클래스 배치:**

        | 클래스 | 메서드 |
        | --- | --- |
        | `ReportController` | `report(ReportRequest request)` |
        | `ReportService` | `report(Long reporterId, ReportCommand command)` |
        | `ReportRepository` | `existsUserReport(reporterId, reportedUserId)` · `save(Report report)` |
        | `UserRepository` | `existsById(Long id)` |
        | `MessageQueryPort` | `findReportable(Long messageId)` — 메시지 신고 시 `sender_id`와 `type` 확인 |
        | `Report` | `create(...)` |

    - **요청 본문:**
        - `reported_user_id`(필수): 피신고자 ID
        - `reported_message_id`(선택): 메시지 신고일 때 신고 대상 메시지 ID
        - `reason`(필수): `ABUSE`, `UNSETTLED`, `NO_SHOW`, `ETC` 중 하나
        - `reason_text`(선택): 최대 500자이며 `reason='ETC'`이면 필수

    - **신고 유형 판별:** 별도의 `target_type`을 사용하지 않는다. `reported_message_id`가 없으면 사용자 신고, 있으면 메시지 신고로 처리한다.

    - **요청 예시:**

        ```json
        {
          "reported_user_id": 7,
          "reported_message_id": null,
          "reason": "NO_SHOW",
          "reason_text": null
        }
        ```

    - **요청 DTO:** `ReportRequest` record

        | 필드 | 검증 | `reason` |
        | --- | --- | --- |
        | `reported_user_id` | `@NotNull` | `REQUIRED` |
        | `reported_message_id` | 선택 | - |
        | `reason` | `@NotNull` 및 Enum 바인딩 | `REQUIRED` · `INVALID_ENUM` |
        | `reason_text` | `@Size(max=500)` | `LENGTH_OUT_OF_RANGE` |
        | `reason`, `reason_text` | `@ReasonTextRequired` — `reason='ETC'`이면 `reason_text` 필수 | `REQUIRED`, `field=reason_text` |

    - **처리 로직:**
        1. Bean Validation으로 형식을 검증한다. 실패하면 `422 VALIDATION_ERROR`를 반환한다.
        2. `reported_user_id == reporter_id`이면 자기 자신에 대한 신고로 판단하여 `422 VALIDATION_ERROR`를 반환한다.
        3. 신고 대상을 확인한다.
            1. 사용자 신고: `users`에서 피신고자 존재 여부를 확인한다. 없으면 `404 NOT_FOUND`를 반환한다.
            2. 메시지 신고: 메시지가 존재하고 `sender_id = reported_user_id`, `type = 'TEXT'`인지 확인한다. 불일치하면 `422 VALIDATION_ERROR`를 반환한다.
            3. 본인의 메시지와 시스템 메시지는 신고할 수 없다.
        4. 중복 신고 여부를 확인한다. 중복이면 `409 DUPLICATE_REPORT`를 반환한다.
            1. 메시지 신고: `(reporter_id, reported_message_id)` Unique 제약 위반을 Insert 시점에 처리한다.
            2. 사용자 신고: `reported_message_id IS NULL` 조건으로 `existsUserReport(reporterId, reportedUserId)`를 조회한다.
            3. 동일한 사용자가 작성한 서로 다른 메시지는 각각 신고할 수 있으며 사용자 신고 횟수와 별도로 관리한다.
        5. 인증 사용자 ID를 `reporter_id`로 사용하여 `reports` 행을 생성한다.
        6. `201 Created`, `Location: /reports/{id}`와 신고 정보를 반환한다.

    - **응답 예시:**

        ```json
        {
          "message": "신고가 접수되었습니다",
          "data": {
            "report_id": 4,
            "created_at": "2026-09-06T09:00:00"
          }
        }
        ```

    - **트랜잭션 관리:** 사용자 신고의 중복 검사와 `reports` Insert를 하나의 트랜잭션으로 처리한다.

> **동시성 확인 필요:** 사용자 신고는 `reported_message_id`가 `NULL`이므로 일반적인 Unique 제약만으로 중복을 완전히 방지하기 어렵습니다. 동시에 들어온 요청까지 차단할 수 있는 별도 제약이나 잠금 전략을 결정해야 합니다.

<br>

### 기술 스택 (Technology Stack)

- **Backend**: Java 25
- **Database**: MySQL
- **Cache / Session Store**: v1은 MySQL(sessions · session_tokens · signup_sessions), v2에서 Redis (회원가입·로그인 세션 관리)
- **Infrastructure**: AWS(EC2, RDS, S3, CloudFront 등)
- **외부 연동**: 카카오 로그인 REST API

---

## 용어 정의 (Glossary)

- 회원가입 세션 / `signup_token`: 카카오 인증은 끝났으나 가입은 미완료인 사용자의 임시 자격. 랜덤값을 httpOnly 쿠키로 들고 있음.
  - v1: 서버(v1 MySQL)가 카카오 식별자 · 닉네임을 15분간 보관
  - v2: 서버(Redis)가 카카오 식별자 · 프로필을 15분 TTL로 보관. 가입 완료 시 폐기
- 지연 생성: `users` 행을 카카오 인증 시점이 아니라 추가 정보를 받은 `POST /users`에서 만드는 방식. NOT NULL 불변식을 유지함
- 인가 코드: 카카오가 발급하는 1회용 교환권. 액세스 토큰이 아니며, `client_secret` 없이는 토큰으로 바꿀 수 없다.
- soft delete: `users.withdrawn_at`에 시각을 기록하는 탈퇴. 행은 남고 개인정보(계좌 · 이미지 · 닉네임)만 파기 · 익명화.
- 익명화: 탈퇴자의 `nickname`을 식별 불가능하고 유일한 값으로 치환하는 것
- 마스킹: 계좌번호 뒤 4자리를 제외한 모든 자리를 `*`로 치환해 응답 · 로그에 싣는 것
- `name` / `nickname`: `name`은 카카오 프로필 이름 / `nickname`은 사용자가 정한 별명
- 동승 선호도 상태값:
    - `pref_conversation`: `QUIET` 조용히 / `LIGHT` 가벼운 대화 / `WELCOME` 대화 환영
    - `pref_smoking`: `NO_SMOKING` 금연 / `SMOKING_OK` 흡연 가능
    - `pref_music`: `SILENT` 무음 / `SOUND_OK` 소리 가능 / `MUSIC_WELCOME` 음악 환영
    - `pref_pet`: `NOT_ALLOWED` 불가 / `SMALL_OK` 소형만 / `ALLOWED` 가능
- `oauth_state`:
    - 로그인 진입 시 백엔드가 생성해 쿠키와 authorize URL 양쪽에 실어 보내는 난수.
    - 콜백에서 둘을 대조해 "이 콜백이 로그인을 시작한 그 브라우저의 것인가" 확인함.
    (로그인 CSRF 방어) `SameSite=Lax`
- `redirect_uri`: 카카오가 인가 코드를 실어 브라우저를 되돌려 보낼 주소. 카카오 개발자 콘솔에 등록된 값만 허용되며, 우리는 백엔드 콜백 주소를 등록함.
- 쿠키는 전부 SameSite=Lax. same-site는 cross-site POST 에 쿠키가 실리지 않아 CSRF 토큰을 두지 않는 전제
- 사용자 신고: `reported_message_id` 없이 특정 사용자를 신고하는 방식. 신고자와 피신고자 조합당 한 번만 허용
- 메시지 신고: `reported_message_id`로 특정 사용자 메시지를 신고하는 방식. 본인 메시지와 시스템 메시지는 신고 대상에서 제외
- 오류 코드:
    - `VALIDATION_ERROR`: 값 검증 실패 (`422`). 본문 · 쿼리 · 경로 모두 같다. JSON 파싱 실패 · 파라미터 타입 불일치만 `400 MALFORMED_REQUEST`
    - `NICKNAME_DUPLICATE`: 닉네임 중복 (`409`)
    - `UNAUTHORIZED`: 자격 없음·만료 (`401`). 회원가입 중에는 회원가입 세션 만료를 뜻함.
    - `FORBIDDEN`: 회원가입 세션으로 프로필 이외 용도의 이미지 업로드 URL을 요청함, 또는 회원의 액세스 토큰으로 POST /users 를 호출함 (`403`)
    - `NOT_FOUND`: 남의 차량 등 존재를 모르는 리소스 (`404`)
    - `CAR_ALREADY_REGISTERED` : 이미 등록된 차량 (`409`)
    - `ACTIVE_HOST_EXISTS`: 진행 중인 동행의 방장이라 탈퇴 불가 (`409`)
    - `DUPLICATE_REPORT`: 동일한 사용자 또는 메시지를 이미 신고함 (`409`)
    - `BANK_ACCOUNT_REQUIRED`: 정산 계좌 미등록 상태에서 택시팟 시작 시도 (`422`)
    - `RIDE_PREFERENCE_REQUIRED` · `CAR_REGISTRATION_REQUIRED`: 카풀 등록·요청 시 선호도·차량 미등록 (`422`)
    - `IMAGE_NOT_EXISTS`: `profile_image_key`가 가리키는 이미지가 S3에 없음 (`422`)
