# **배경 (Background)**

### 프로젝트 목표

사용자가 커뮤니티 글 조회부터 작성, 동행모집 참여까지 매끄럽고 직관적인 인터페이스를 통해 빠르고 쉽게 커뮤니티 기능을 사용할 수 있도록 UX를 극대화하고, 프론트엔드 성능과 개발 효율성을 고려해 설계한다.

### 관련 자료

요구사항 분석 문서: [커뮤니티 도메인 요구사항 분석](https://app.notion.com/p/3d5d0d459fc9804a9913d0142a357085?pvs=21)

화면: [커뮤니티 도메인 Figma](https://www.figma.com/design/iE3aNkkCNl2OgCSQ0mOiZz/KTB-%ED%8C%80%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8---3%EC%A1%B0-%EB%AA%A8%EC%97%AC%ED%83%80?node-id=13502-10189&t=8SVKaGQW8bABrEtr-1)

백엔드 API 명세: [API 링크](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?usp=sharing) 

# **목표가 아닌 것 (Non-goals) (Optional)**

**이번 프로젝트에서 다루지 않는 내용:**

- **커뮤니티 활동에 따른 알림 설계**: 알림 도메인 테크스펙 문서에서 다룰 예정입니다.
- **커뮤니티 동행모집 채팅 설계**: 채팅 도메인 테크스펙 문서에서 다룰 예정입니다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 아키텍처 개요

- **프레임워크/라이브러리** : next.js(v16) + react(v19)
    - SSR/ISR 활용 및 라우팅, 이미지최적화 등 편의성 고려
- **상태관리:** zustand
    - 보일러플레이트가 적고 Context API 대비 성능 이점, Redux보다 쉬운 사용성
- **UI** **컴포넌트:** SEED ui 디자인시스템 활용 + 커뮤니티 특화 컴포넌트 개발
- **스타일링:** tailwind CSS
    - 개발 편의성 및 SEED ui 호환성 고려
- **폼 관리:** React Hook Form
    - 폼 상태 관리 및 유효성 검증 효율화
- **데이터 페칭:** Tanstack Query
    - 캐싱, 재시도, 무한스크롤, 서버상태관리 용이성
- **SSR / ISR / SSG 적용 범위**
    - 모든 페이지는 서버컴포넌트를 기본으로 사용하여 하이브리드 렌더링방식 사용
    - 

## 공통 컴포넌트

- BottomNav : 바텀 네비바
    - 역할: 화면 하단에 위치하며, 선택한 메뉴 기능의 페이지로 이동시킨다.
    - 
- Profile : 유저 프로필 이미지
- MyLocation : 유저의 현위치 마커
- PostList : 게시글 리스트
- Post : 게시글 리스트 안에 들어가는 하나의 항목 컴포넌트
- BottomSheet : 바텀시트
- Logo : 서비스 로고
- RetryModal : 요청 불러오기 실패 시 재시도 제공 모달
- LocationPermissionModal : 위치정보 허용 유도 모달
- Badge : 뱃지 컴포넌트
- Buttom : 버튼 공통 컴포넌트
- BottomModal : 게시글 상세정보 확인 모달
- Input : 공통 인풋 컴포넌트 - 댓글, 글작성에 사용
- Toast : 토스트 컴포넌트
- Map : 공통 지도영역 컴포넌트
- Header : 공통 헤더 컴포넌트
    - BackButton : 뒤로가기 버튼
- DropDown : 드롭다운 컴포넌트
- DatePicker : 데이트피커 컴포넌트
- TimePicker: 타임피커 컴포넌트
- Tooltip : 툴팁 컴포넌트
- 

## 도메인 공유 컴포넌트

- AccompanyPin : 동행 모집 핀
- CommunityPin : 커뮤니티 핀
- 
- 

## 주요 페이지

- `/` :
- `/posts/` :
- `/posts/[postId]`:
- `/posts/write/location` :
- `/posts/write/type` :
- `/posts/write?type=accompany` :
- `/posts/write?type=community` :

## 상태 관리 전략

## API 연동

## 라우팅

## 폼 처리 및 유효성 검증

# **이외 고려사항들 (Other Considerations) (Optional)**


- 테스트 전략
- 로깅 및 분석
- UI일관성 유지 방안
- 에러 처리 정책

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**


# **용어 정의 (Glossary) (Optional)**
