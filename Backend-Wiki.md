# 모여타 Backend Wiki

### [모여타 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](https://github.com/100-hours-a-week/KTB4-3rd-BE)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 설계 문서

### 1단계: ERD 설계

| 문서 | 설명 |
| --- | --- |
| [ERD Cloud](https://www.erdcloud.com/d/bFLCWE9QxAGPRXRBx) | ERD 설계 |
| [테이블 정의서](https://github.com/orgs/100-hours-a-week/projects/378?pane=issue&itemId=239858595&issue=100-hours-a-week%7CKTB4-3rd-wiki%7C46) | 테이블별 정의와 제약사항 |

<br /> 

### 2단계: API 명세

| 문서 | 설명 |
| --- | --- |
| [API 명세](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=224571766#gid=224571766) | 도메인별 API 명세 기술 |

<br /> 

### 3단계: 기술 검토 및 스택 선정 

| 문서 | 설명 |
| --- | --- |
| [기술 검토 및 스택 선정 문서](https://github.com/100-hours-a-week/KTB4-3rd-wiki/wiki/%5BBE-%EC%84%A4%EA%B3%84-3%EB%8B%A8%EA%B3%84%5D-%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0-%EB%B0%8F-%EC%8A%A4%ED%83%9D-%EC%84%A0%EC%A0%95) | 기술 검토 및 스택 선정 근거 기술 |

<br /> 

### 4단계: 도메인별 테크 스펙

| 도메인 | 주요 범위 | 문서 |
| --- | --- | --- |
| 사용자·인증 | 회원가입, 로그인, 세션, 계좌, 동승 선호도, 차량 | [사용자 & 인증·인가 도메인 문서](https://github.com/100-hours-a-week/KTB4-3rd-wiki/wiki/%5BBE-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99%5D-%EC%9C%A0%EC%A0%80-&-%EC%9D%B8%EC%A6%9D%C2%B7%EC%9D%B8%EA%B0%80-%EB%8F%84%EB%A9%94%EC%9D%B8) |
| 동행모집 | 모집글, 참여·퇴장, 정원 및 상태 전이 | [동행 모집 도메인 문서](https://github.com/100-hours-a-week/KTB4-3rd-wiki/wiki/%5BBE-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99%5D-%EB%8F%99%ED%96%89-%EB%AA%A8%EC%A7%91-%EB%8F%84%EB%A9%94%EC%9D%B8) |
| 커뮤니티 | 게시글, 지도 핀 및 댓글 | [커뮤니티 도메인 문서](https://github.com/100-hours-a-week/KTB4-3rd-wiki/wiki/%5BBE-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99%5D-%EC%BB%A4%EB%AE%A4%EB%8B%88%ED%8B%B0-%EB%8F%84%EB%A9%94%EC%9D%B8) |
| 채팅·신고 | 채팅방, 메시지, 읽음 처리 및 신고 | [채팅 도메인 문서](https://github.com/100-hours-a-week/KTB4-3rd-wiki/wiki/%5BBE-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99%5D-%EC%B1%84%ED%8C%85-%EB%8F%84%EB%A9%94%EC%9D%B8) |
| 알림 | 알림 저장, 조회, 읽음 처리 및 향후 발송 구조 | [알림 도메인 문서](https://github.com/100-hours-a-week/KTB4-3rd-wiki/wiki/%5BBE-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99%5D-%EC%95%8C%EB%A6%BC-%EB%8F%84%EB%A9%94%EC%9D%B8) |

> 새로운 도메인 문서를 추가할 때는 이 표와 `_Sidebar`에도 링크를 함께 추가합니다.

---

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
> 예시 <br>
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 
end_of_line | lf | 
indent_style | space | 
insert_final_newline | true | 
trim_trailing_whitespace | true | 
max_line_length | 120 | 

### 2. CheckStyle 설정
> 예시 <br>

항목 | 규칙
-- | --
클래스명 | 
변수명 및 메서드명 | 
상수명 | 
패키지명 | 
탭 사용 | 
줄 바꿈 | 
최대 라인 길이 | 
제어문 블록 {} | 
연산자 배치 | 
import 순서 | 
주석 스타일 | 

### 3. 커밋 메시지 컨벤션
> 예시 
<br>

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 
chore | 
content | 
docs | 
feat | 
fix | 
refactor | 
style | 
test | 
deploy | 

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

### 4. 추가 규칙
> 예시 <br>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
1. [ERD Cloud](https://www.erdcloud.com/d/bFLCWE9QxAGPRXRBx)
2. [ERD 테이블 정의서](https://github.com/orgs/100-hours-a-week/projects/378/views/1?pane=issue&itemId=239858595&issue=100-hours-a-week%7CKTB4-3rd-wiki%7C46)


<br />

## API
[API 명세](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?gid=224571766#gid=224571766)
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |
