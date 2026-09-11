# 커뮤니티 도메인 — FE 테크스펙 보완본

작성일: 2026-09-11 · 기준 원문: 2026-09-10 18:19 KST 수정본(21 revisions)

이 문서는 원문의 기술 방향과 화면 흐름을 유지하면서 Props 계약, 상태 소유권, 컴포넌트 관계, 누락 항목을 통합한 보완 명세다. 실제 코드 구현과 백엔드 계약은 별도 검증이 필요하다. 기존 화면 이미지와 참고 링크는 마지막 절에 보존했다.

**구분 규칙:** 원문에 없는 기본값·추가 Props·경계 처리·라우팅 보완은 이 보완본의 제안이다. 명칭·문법·명확한 참조 오류는 교정했다. 백엔드 계약과 제품 정책이 필요한 사항은 ‘확인 항목’에 남겼다. Props는 프로젝트 wrapper의 목표 계약이며 Base UI의 원시 API와 동일하다고 가정하지 않는다.

## 1. 목표와 범위

지도에서 주변 커뮤니티·동행모집 게시글을 찾고, 목록과 상세를 확인하며, 댓글 작성·동행 참여·게시글 등록을 매끄럽게 수행한다. 모바일 사용성, 접근성, 데이터 재사용과 유지보수성을 함께 고려한다.

알림 전달과 채팅방 내부 설계는 별도 도메인 범위다. 동행 참여 결과를 받고 채팅방으로 이동하는 경계 계약은 이 문서에서 다룬다.

## 2. 기술과 책임 경계

| 영역 | 선택 | 책임 |
|---|---|---|
| 프레임워크 | Next.js 16 + React 19 | App Router, 서버 렌더링, 상호작용 경계 |
| 공통 UI | Base UI + Tailwind CSS | 접근성 primitive와 프로젝트 디자인 토큰 |
| 공유 UI 상태 | Zustand | 위치, 선택 게시글 식별자, 바텀시트, 초안 |
| 서버 상태 | TanStack Query v5 기준 보완 | 캐시, 재시도, 요청 취소, 무한스크롤 |
| 폼 | React Hook Form + Zod | 값, 필드 오류, 제출 검증 |
| 지도 | Kakao Maps JavaScript SDK | 지도·오버레이·장소 검색 |
| 검증·관측 | Vitest, RTL, MSW, Playwright, Storybook, GA, Sentry | 동작·접근성·실패 검증 |

공통 UI는 도메인 store나 API를 직접 가져오지 않는다. 페이지 컨테이너와 feature hook이 데이터를 받아 Props로 내리고 UI는 callback으로 사용자 의도를 올린다. 서버→클라이언트 경계에는 직렬화 가능한 데이터를 전달한다. 일반 callback과 SDK 인스턴스는 클라이언트 경계 안에서 생성한다.

서버 응답을 Zustand와 Query에 중복 저장하지 않는다. 같은 입력값을 RHF와 Zustand가 동시에 수정하지 않는다. RHF가 편집 상태를 소유하고 초안 저장소에는 스냅샷을 단방향으로 저장한다.

## 3. 페이지·라우팅·렌더링

| 경로 | 기능·구성 | 진입·전환 정책 |
|---|---|---|
| `/` | Map, 핀, 내 위치, CommunityViewTabs, 프로필 Menu, BottomSheet/PostList, PostDetailModal, 작성 링크, BottomNav | 위치와 bounds 준비 후 핀·주변 목록 병렬 조회. 한 요청 실패가 다른 영역을 가리지 않음 |
| `/posts` | Header/BackButton, PostList, BottomNav | 홈의 동일 조건 캐시 재사용. 직접 진입 시 위치·검색 조건 준비 |
| `/posts/[postId]?type=companion 또는 community` | 유형별 상세, 댓글/참여 | 보완 제안: 유형을 URL에 포함해 ID 충돌·새로고침 식별 문제 해결 |
| `/posts/write/location` | Map, LocationPickerPin, SearchLocationInput, LocationList, 확정 버튼 | 결과를 draft.location에 저장. 뒤로가기는 검색 목록이 열렸으면 목록 닫기, 아니면 홈 |
| `/posts/write/type` | CommunityButton, CompanionButton, 다음 버튼 | 위치 없으면 위치 선택으로 replace. 유형 확정 후 작성 폼 |
| `/posts/write?type=companion` | CompanionPostForm | 날짜·시간·출발지·목적지·이동수단·인원·내용 |
| `/posts/write?type=community` | CommunityPostForm | 제목·내용. 작성 성공 후 초안 삭제·캐시 무효화·홈 이동 |

URL의 `type=accompany`는 과거 표기로 받아 `companion`으로 정규화한다. 내부 enum은 COMPANION/COMMUNITY다. 상세 URL의 type이 없으면 ID 전역 유일성 또는 유형 resolver 계약이 확인되기 전까지 두 API를 추측 호출하지 않고 목록으로 이동할 안내를 제공한다.

상세 뒤로가기는 앱이 기록한 진입 경로(/ 또는 /posts)로 돌아간다. 외부 직접 진입은 /posts를 fallback으로 사용한다. 임의 query 문자열을 외부 이동 주소로 쓰지 않는다. 참여 성공 결과의 roomId로 `/chat/[roomId]`에 이동한다.

### 서버 렌더링과 캐시

페이지·레이아웃은 Server Component, 지도·폼·무한스크롤·모달 제어는 Client Component로 둔다. 상세의 공개 본문은 `use cache`와 태그를 적용하고, 개인별 권한·참여 가능 여부·인원은 별도 동적 조회로 분리한다. 공개 여부가 확인되지 않은 본문에 공유 캐시를 적용하지 않는다.

`cacheComponents: true`를 전제로 범위를 명시한다. use cache만으로 백엔드 변경을 자동 감지하지 않는다. 변경 경로에서 태그 무효화를 호출해야 한다. `revalidateTag(tag, 'max')`는 stale-while-revalidate이며 Server Action의 `updateTag`는 즉시 만료가 필요한 경우 사용한다. ‘on-demand ISR’ 표현을 서버 본문 캐시와 명시적 무효화로 구체화한다. [Next.js use cache](https://nextjs.org/docs/app/api-reference/directives/use-cache), [revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag)

댓글 첫 페이지는 요청별 서버 QueryClient로 prefetch하고 dehydrate/HydrationBoundary로 전달한다. 클라이언트 동일 key가 초기 데이터를 이어받아 이후 페이지 조회·댓글 등록 갱신을 담당한다. 서버 QueryClient를 사용자 요청 간 공유하지 않는다. 모달은 클라이언트 Query로 같은 데이터 계약을 사용한다. 서버 본문 캐시와 브라우저 Query 캐시는 별개이므로 mutation 후 각각 필요한 무효화를 수행한다.

## 4. 표준 이름과 공통 계약

| 기존 혼용 | 표준 이름 |
|---|---|
| AccompanyPin/DetailContent/Button/Skeleton | CompanionPin/CompanionDetailContent/CompanionButton/CompanionDetailSkeleton |
| BottomModal | PostDetailModal |
| Post/PostProps | PostItem/PostItemProps |
| CompanionPost/CommunityPost | CompanionPostItem/CommunityPostItem |
| RetryModal/RetryModalProps | RetryNotice/RetryNoticeProps |
| Dropdown | Select |
| TextArea | Textarea |
| LocationPosition/MapCoordinate | MapCoordinate, coordinate prop |
| SEED UI 호환성 설명 | Base UI와 프로젝트 토큰 재사용 |

```ts
type AsyncStatus = 'idle' | 'loading' | 'success' | 'error';
type PostType = 'COMPANION' | 'COMMUNITY';
type MapCoordinate = { latitude: number; longitude: number };
type MapBounds = { southWest: MapCoordinate; northEast: MapCoordinate };
type MapViewport = { center: MapCoordinate; level: number; bounds: MapBounds };
type PostReference = { type: PostType; id: number };
type DateValue = string; // 검증된 YYYY-MM-DD, 시간대 없는 달력 날짜
type TimeValue = string; // 검증된 HH:mm, 24시간
type LocationPermissionStatus = 'prompt' | 'requesting' | 'granted' | 'denied' | 'unavailable';
type Place = { id: string; name: string; address: string; coordinate: MapCoordinate };
type PostAuthor = { nickname: string; profileImageUrl: string | null };
type BasePostSummary = { id: number; title: string; author: PostAuthor; distanceM: number };
type CompanionPostSummary = BasePostSummary & {
  type: 'COMPANION'; currentCount: number; capacity: number;
  departureAt: string; isExpired: boolean;
};
type CommunityPostSummary = BasePostSummary & {
  type: 'COMMUNITY'; commentCount: number; createdAt: string;
};
type PostSummary = CompanionPostSummary | CommunityPostSummary;
type CompanionDetail = CompanionPostSummary & {
  content: string; origin: Place; destination: Place; transport: string;
  canJoin: boolean; joinDisabledReason: string | null;
};
type CommunityDetail = CommunityPostSummary & { content: string; location: Place };
type CommentData = { id: number; author: PostAuthor; content: string; createdAt: string };
type PinData = { postRef: PostReference; coordinate: MapCoordinate; label: string };
type SelectOption<T extends string = string> = { value: T; label: React.ReactNode; disabled?: boolean };
type TagItem = { id: string; label: string };
type MenuItem = { id: string; label: string; disabled?: boolean };
```

타입은 FE 표시 모델 제안이다. 응답 DTO와 같은 모양이라고 가정하지 않는다. adapter에서 snake_case 변환·좌표 검증·누락값 처리를 수행한다. Place.id는 검색 제공자 ID 또는 좌표 선택의 임시 ID다. departureAt/createdAt은 시간대가 포함된 ISO 문자열로 정규화한다.

모든 컴포넌트는 공통 `className?: string`을 지원하며 기본값은 없다. 최외곽 추가 스타일이며 아래 표에서는 반복 생략한다. ReactNode/ReactElement/Ref 등은 React 타입을 import한다. native 속성을 확장할 때 프로젝트가 재정의한 prop은 Omit한다.

value를 받으면 제어형, defaultValue만 받으면 비제어형이다. 제어형에서는 대응 변경 callback이 필수다. null은 미선택, undefined는 prop 생략이다. open/defaultOpen과 snapPoint/defaultSnapPoint에도 같은 원칙을 적용하고 생명주기 중 제어 모드를 바꾸지 않는다. 잘못된 조합은 가능하면 TypeScript union으로 막는다.

## 5. 컴포넌트별 Props와 내부 상태

### BottomNav

서비스 주요 메뉴의 하단 내비게이션.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| 추가 전용 Props 없음 | — | — | 공통 className 사용. 메뉴 경로는 앱 navigation 설정 |

**내부 상태와 이벤트**

선택 상태를 따로 저장하지 않고 usePathname에서 파생한다. trailing slash 정규화 후 /는 정확 일치, 다른 경로는 pathname === href 또는 pathname.startsWith(href + "/")로 비교한다. /posts 계열의 홈 강조는 명시적 경로 그룹으로 매핑한다. 이동은 Next Link가 담당한다.

**예외·접근성·스타일**

동시에 두 메뉴가 활성화되지 않도록 가장 구체적인 경로를 선택. aria-current와 nav label 제공. 하단 높이+safe area만큼 본문 여백.

**Storybook·검증:** 홈·하위 경로·trailing slash·유사 prefix·키보드

### Header

제목·로고·액션을 배치하는 sticky 헤더.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| title | ReactNode | 선택, 없음 | 페이지 h1 제목 |
| logo | ReactNode | 선택, 없음 | 브랜드 슬롯 |
| leftSlot | ReactNode | 선택, 없음 | 뒤로가기 등 왼쪽 액션 |
| rightSlot | ReactNode | 선택, 없음 | 오른쪽 보조 액션 |

**내부 상태와 이벤트**

내부 상태 없음. 이벤트는 슬롯 소유자 책임. 모든 슬롯이 비었을 때만 생략하며 rightSlot만 있어도 렌더링한다.

**예외·접근성·스타일**

높이/padding 토큰과 top:0 sticky. h1 중복 방지. 긴 제목은 말줄임하되 접근성 이름 유지.

**Storybook·검증:** 제목·로고·각 슬롯 단독·빈 헤더·긴 제목

### BackButton

부모가 정한 뒤로가기 동작.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| onBack | () =&gt; void | 필수 | 검색 결과 닫기 또는 이전 화면 이동 |
| label | string | 선택, 뒤로가기 | 접근성 이름 |
| disabled | boolean | 선택, false | 연속 이동 차단 |

**내부 상태와 이벤트**

history를 자체 관리하지 않는다. 활성화 시 onBack 한 번 호출. 검색 열림 여부와 fallback 경로는 부모가 판단한다.

**예외·접근성·스타일**

Button type=button. 아이콘만 보여도 label 유지.

**Storybook·검증:** 검색 닫기·일반 이동·disabled

### Logo

로고 크기와 비율.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| variant | 'full' &#124; 'symbol' | 선택, full | 워드마크/심볼 |
| size | 'sm' &#124; 'md' &#124; 'lg' | 선택, md | 크기 토큰 |
| href | string | 선택, 없음 | 있으면 링크 |
| alt | string | 선택, 서비스 로고 | 대체 텍스트; 장식은 빈 문자열 |

**내부 상태와 이벤트**

상태 없음. href 유무에 따라 링크 또는 표시 전용으로 렌더링한다.

**예외·접근성·스타일**

링크에는 비어 있지 않은 accessible name. full 비율, symbol 정사각형, 공간 예약.

**Storybook·검증:** variant·size·링크·장식

### Avatar

프로필 이미지와 fallback.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| src | string &#124; null | 선택, null | 이미지 URL; 없으면 fallback |
| alt | string | 필수 | 사용자 식별 대체 텍스트 |
| size | 'sm' &#124; 'md' &#124; 'lg' | 선택, md | 댓글/목록·기본·상세 강조 크기 |

**내부 상태와 이벤트**

Base UI가 idle→loading→loaded/error를 소유한다. src 변경 시 새 로드 상태로 전환한다. 별도 fetch 상태를 복제하지 않는다. 이미지 없음·실패는 fallback, 로딩 중에도 크기 유지.

**예외·접근성·스타일**

이미지 클릭은 부모 Menu trigger. 빈/오류 URL 처리.

**Storybook·검증:** 정상·null·실패·src 교체·size

### CommunityViewTabs

커뮤니티/혼잡도 페이지 이동.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| value | 'community' &#124; 'congestion' | 필수 | URL에서 계산한 활성 화면 |

**내부 상태와 이벤트**

selected state 없음. /와 /congestion Link가 이동하고 URL 변경이 value를 갱신한다.

**예외·접근성·스타일**

서로 다른 페이지 이동이므로 nav/link와 aria-current 사용.

**Storybook·검증:** 각 활성 화면·키보드

### Menu

프로필 trigger의 명령 메뉴.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| trigger | ReactElement | 필수 | 접근 가능한 버튼. Avatar는 그 내부 |
| items | MenuItem[] | 필수 | 고유 id, label, 선택적 disabled |
| onAction | (id: string) =&gt; void | 필수 | 부모의 명령 실행 |
| open | boolean | 선택, 비제어 | 외부 열림 상태 |
| defaultOpen | boolean | 선택, false | 비제어 초기 열림 |
| onOpenChange | (open: boolean) =&gt; void | 제어형 필수 | 열림/닫힘 요청 |

**내부 상태와 이벤트**

Base UI가 open/highlight/focus를 관리한다. 명령 선택 후 닫고 trigger에 focus 복귀. 비동기 실행은 부모가 담당하고 items.disabled에 반영한다.

**예외·접근성·스타일**

빈 목록은 생략/잠금. id 중복 금지.

**Storybook·검증:** Escape·방향키·disabled·빈 목록

### Button

Base UI 기반 액션 버튼.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| children | ReactNode | 필수 | 텍스트/아이콘 |
| variant | 'primary' &#124; 'secondary' &#124; 'ghost' &#124; 'danger' | 선택, primary | 시각 위계 |
| size | 'sm' &#124; 'md' &#124; 'lg' | 선택, md | 높이/padding |
| loading | boolean | 선택, false | 진행 여부, 즉시 잠금 |
| disabled | boolean | 선택, false | 실행 불가 |
| type | 'button' &#124; 'submit' &#124; 'reset' | 선택, button | 폼 제출은 submit 명시 |
| onClick | MouseEventHandler&lt;HTMLButtonElement&gt; | 선택, 없음 | 클릭. submit은 form에서 처리 |
| aria-label | string | 아이콘 전용이면 필수 | 버튼 이름 |
| 기타 native button Props | ComponentPropsWithoutRef&lt;'button'&gt;에서 재정의 Props 제외 | 선택 | name/form/onFocus 등 |
| ref | Ref&lt;HTMLButtonElement&gt; | 선택, 없음 | 실제 button focus 참조 |

**내부 상태와 이벤트**

요청 상태는 부모 소유. effectiveDisabled=disabled||loading. 잠금과 aria-busy는 즉시 적용하고 spinner만 1초 지연. 완료/unmount 시 지연 timer 해제.

**예외·접근성·스타일**

label 공간·접근성 이름 유지. 이동은 Link.

**Storybook·검증:** variant·size·focus·disabled·빠른 완료·중복 클릭

### IconButton

아이콘 액션의 Button wrapper.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| icon | ReactNode | 필수 | 장식 아이콘 |
| label | string | 필수 | aria-label 매핑 |
| Button 나머지 Props | children/aria-label 제외 | Button 기본값 | onClick/disabled/loading/type/size/variant/ref 전달 |

**내부 상태와 이벤트**

독립 상태 없음. 잠금·지연 spinner는 Button 규칙.

**예외·접근성·스타일**

정사각형 hit area. 아이콘 aria-hidden.

**Storybook·검증:** label·키보드·loading

### Text

의미 태그와 타이포그래피.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| children | ReactNode | 필수 | 내용 |
| as | 'p' &#124; 'span' &#124; 'h1' &#124; 'h2' &#124; 'h3' | 선택, p | 의미 태그 |
| variant | 'body' &#124; 'caption' &#124; 'heading' | 선택, body | 글꼴 크기/두께 |
| tone | 'default' &#124; 'muted' &#124; 'danger' | 선택, default | 색상 |

**내부 상태와 이벤트**

내부 상태 없음. as와 variant는 의미와 시각을 각각 결정한다.

**예외·접근성·스타일**

heading 순서·p 중첩 주의. 사용자 HTML 직접 주입 금지.

**Storybook·검증:** 태그·긴 문장·tone

### Badge

짧은 상태 표시.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| children | ReactNode | 필수 | 짧은 문구 |
| variant | 'neutral' &#124; 'primary' &#124; 'success' &#124; 'warning' &#124; 'danger' | 선택, neutral | 상태 색 |
| size | 'sm' &#124; 'md' | 선택, sm | 크기 |
| aria-label | string | 선택, 없음 | 축약 문구 보충 |

**내부 상태와 이벤트**

내부 상태 없음. 부모 데이터에서 표시 파생.

**예외·접근성·스타일**

빈 값 생략. 짧은 문구로 제한, 색 외 텍스트 제공.

**Storybook·검증:** variant·size·빈 값·긴 문구

### TagGroup

게시글 속성 나열.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| items | TagItem[] | 필수 | 고유 id와 label |
| label | string | 선택, 게시글 속성 | 목록 이름 |

**내부 상태와 이벤트**

상태 없음. 날짜·거리·인원은 부모 formatter에서 문자열로 만든다.

**예외·접근성·스타일**

빈 배열 생략, 중복 key 금지, 좁은 화면 wrap.

**Storybook·검증:** 0/1/여러 항목·긴 태그

### Map

카카오 지도 본체와 overlay context. 빈 명세를 보완한다.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| center | MapCoordinate | 필수 | 지도 중심, 사용자 좌표와 별개 |
| level | number | 선택, 3 | SDK 확대 수준 |
| onViewportChange | (viewport: MapViewport) =&gt; void | 필수 | idle 시 center/level/bounds 통지 |
| onReady | () =&gt; void | 선택, 없음 | 초기 생성 완료 |
| onError | (error: Error) =&gt; void | 선택, 없음 | SDK 로딩/생성 실패 |
| children | ReactNode | 선택, 없음 | 마커/핀 overlay |
| aria-label | string | 선택, 주변 게시글 지도 | 지도 영역 이름 |

**내부 상태와 이벤트**

공유 loader는 idle→loading→ready/error. mapRef는 DOM mount와 SDK ready 이후 한 번 생성한다. listenerRef/ResizeObserver는 ref로 보관하며 store에 넣지 않는다. center/level 변경은 기존 인스턴스에 반영한다. 최초 유효 bounds와 drag·zoom·프로그램 이동 후 idle의 viewport를 부모로 올린다. 같은 값은 이동/통지 생략하여 반복 루프 방지. resize 시 relayout 후 중심 복구. unmount에서 이벤트 removeListener, observer disconnect, overlay 분리, 참조 해제. 존재 미확인 destroy API를 가정하지 않는다. Strict Mode 재마운트도 중복 listener 없이 동작. fetch는 부모 hook 책임.

**예외·접근성·스타일**

명시적 높이·relative container. 잘못된 좌표로 생성/이동 금지. SDK 실패는 RetryNotice로 전달. 숨김→표시·회전 처리. [Kakao Maps API](https://apis.map.kakao.com/web/documentation/)

**Storybook·검증:** SDK 지연/실패·재시도·좌표 변경·drag/zoom·resize·cleanup

### MyLocationMarker

내 위치와 정확도 원.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| coordinate | MapCoordinate &#124; null | 필수 | null이면 숨김. 기존 position 통일 |
| accuracy | number &#124; null | 선택, null | 미터 단위 정확도 반경 |
| visible | boolean | 선택, true | 표시 여부 |

**내부 상태와 이벤트**

React 선택 상태 없음. Map context를 쓰는 overlay adapter hook이 markerRef/circleRef를 생성·갱신·해제한다. Map은 지도 본체만 소유한다. null/visible=false면 지도에서 분리.

**예외·접근성·스타일**

위도 -90..90, 경도 -180..180 유한값. 잘못된 accuracy는 원 생략. 권한 요청 안 함.

**Storybook·검증:** 좌표 변경·null·숨김·정확도·invalid

### MyLocationButton

위치 조회와 지도 이동 요청.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| onLocate | () =&gt; void &#124; Promise&lt;void&gt; | 필수 | 위치 hook과 center 변경 |
| status | AsyncStatus | 선택, idle | 조회 UI 상태 |
| disabled | boolean | 선택, false | 사용 불가 |
| aria-label | string | 선택, 내 위치로 이동 | 버튼 이름 |

**내부 상태와 이벤트**

위치·권한 상태 없음. 부모는 요청 직전 loading, finally에 복구. loading이면 즉시 중복 잠금. 성공 시 부모만 center 변경.

**예외·접근성·스타일**

권한 거부·환경 미지원·좌표 취득 실패 구분.

**Storybook·검증:** idle·loading·성공·오류

### CompanionPin

COMPANION 지도 게시글 핀.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| pin | PinData | 필수 | postRef.type=COMPANION, id/좌표/label |
| selected | boolean | 선택, false | 부모 postRef와 일치 여부 |
| onSelect | (postRef: PostReference) =&gt; void | 필수 | 상세 선택 요청 |

**내부 상태와 이벤트**

선택은 부모 소유. overlay adapter가 DOM/SDK 참조와 listener 관리. 좌표 변경은 위치만 갱신. 클릭/키보드는 postRef만 전달. unmount 시 overlay와 listener 해제.

**예외·접근성·스타일**

유형을 모양/label로 구별. invalid 좌표 생략. 버튼 overlay의 키보드 focus. type:id key.

**Storybook·검증:** 선택·좌표 변경·동일 ID 다른 타입·키보드·정리

### CommunityPin

COMMUNITY 지도 게시글 핀.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| pin | PinData | 필수 | postRef.type=COMMUNITY, id/좌표/label |
| selected | boolean | 선택, false | 부모 postRef와 일치 여부 |
| onSelect | (postRef: PostReference) =&gt; void | 필수 | 상세 선택 요청 |

**내부 상태와 이벤트**

선택은 부모 소유. overlay adapter가 DOM/SDK 참조와 listener 관리. 좌표 변경은 위치만 갱신. 클릭/키보드는 postRef만 전달. unmount 시 overlay와 listener 해제.

**예외·접근성·스타일**

유형을 모양/label로 구별. invalid 좌표 생략. 버튼 overlay의 키보드 focus. type:id key.

**Storybook·검증:** 선택·좌표 변경·동일 ID 다른 타입·키보드·정리

### LocationPickerPin

화면 중앙의 위치 선택 핀.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| isMoving | boolean | 선택, false | 지도 이동 중 표현 |
| label | string | 선택, 선택할 위치 | 보조 설명 |

**내부 상태와 이벤트**

좌표 상태 없음. Map 중심은 부모 소유. 이 핀은 고정 CSS overlay이며 SDK Marker가 아니다.

**예외·접근성·스타일**

pointer-events:none. 선택 주소는 별도 읽을 수 있는 Text 영역.

**Storybook·검증:** 정지·drag·safe area

### SearchLocationInput

검색 입력과 뒤로가기.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| value | string | 필수 | 검색 문자열 |
| onValueChange | (value: string) =&gt; void | 필수 | 입력 변경 |
| onSearch | (query: string) =&gt; void | 필수 | Enter/검색 버튼 확정 |
| onBack | () =&gt; void | 필수 | 결과 닫기/이전 이동 |
| loading | boolean | 선택, false | 검색 중복 제출 잠금 |
| placeholder | string | 선택, 장소를 검색해 주세요 | 입력 힌트 |

**내부 상태와 이벤트**

입력값은 부모 소유. composition ref만 내부 관리. 입력마다 검색하지 않는다. form submit 한 경로에서 trim 후 공백 아니면 onSearch. 부모 검색 hook이 request sequence로 이전 응답 무시.

**예외·접근성·스타일**

한글 조합 Enter 중복 방지. BackButton/Input/검색 Button 조합.

**Storybook·검증:** Enter·버튼·공백·IME·경쟁 응답

### LocationList

장소 검색 결과.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| places | Place[] | 필수 | 정규화 결과 |
| status | AsyncStatus | 필수 | 초기/검색중/성공/오류 |
| selectedId | string &#124; null | 선택, null | 선택 강조 |
| onSelect | (place: Place) =&gt; void | 필수 | 지도 위치 이동/선택 |
| onRetry | () =&gt; void | 선택, 없음 | 실패 검색 재시도 |
| errorMessage | string | 선택, 없음 | 오류 안내 |

**내부 상태와 이벤트**

데이터 복제 없음. idle 안내, loading 지연 표시, success 빈 배열은 결과 없음, error 재시도. 부모가 항목 선택 후 center/선택 위치 갱신하고 목록 닫기.

**예외·접근성·스타일**

ul/li 버튼 목록. 이전 query 응답이 현재 결과를 덮지 않게 부모가 차단.

**Storybook·검증:** 초기·성공·빈 결과·실패

### LocationItem

장소 한 항목.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| place | Place | 필수 | 장소명/주소/좌표 |
| selected | boolean | 선택, false | 선택 여부 |
| onSelect | (place: Place) =&gt; void | 필수 | 선택 요청 |

**내부 상태와 이벤트**

내부 상태 없음. 지도/API 직접 호출 없이 place 전달.

**예외·접근성·스타일**

긴 주소 줄바꿈. 버튼 이름에 장소·주소. 잘못된 좌표는 adapter 제외.

**Storybook·검증:** 긴 주소·선택·키보드

### BottomSheet

주변 목록을 담는 하단 Drawer.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| open | boolean | 선택, 비제어 | 외부 열림 상태 |
| defaultOpen | boolean | 선택, false | 비제어 초기 상태 |
| onOpenChange | (open: boolean) =&gt; void | 제어형 필수 | 열림/닫힘 요청 |
| snapPoints | (number &#124; string)[] | 선택, ["240px", 1] | 숫자는 viewport 비율, 문자열은 지원 CSS 길이 |
| snapPoint | number &#124; string &#124; null | 선택, 비제어 | 현재 높이 |
| defaultSnapPoint | number &#124; string &#124; null | 선택, 240px | 초기 높이; custom snapPoints면 유효값 함께 지정 |
| onSnapPointChange | (point: number &#124; string &#124; null) =&gt; void | 높이 제어형 필수 | 확정 높이 통지 |
| modal | boolean | 선택, false | 지도 병행은 false, 배경 차단 필요 시 true |
| title | ReactNode | 필수 | Drawer 제목 |
| description | ReactNode | 선택, 없음 | 보조 설명 |
| children | ReactNode | 필수 | PostList 등 |
| showViewAllButton | boolean | 선택, false | 전체보기 표시 |
| onViewAll | () =&gt; void | 전체보기 표시 시 필수 | 목록 페이지 이동 요청 |

**내부 상태와 이벤트**

제어형 open/snap은 부모/store 단일 소유. 비제어만 Base UI가 소유. drag 중 진행값을 매 프레임 store에 저장하지 않고 확정 snap만 전달한다. 전체보기는 높이 변경과 별개 이동 이벤트.

**예외·접근성·스타일**

홈 modal=false에서는 지도 입력 유지, backdrop/body lock/focus trap 강제하지 않음. true에서만 배경 차단. Escape/swipe 닫기 지원. handle은 닫기 버튼 아님. 빈/유효하지 않은 snap 설정 거부. 내부 scroll과 safe area. [Base UI Drawer](https://base-ui.com/react/components/drawer)

**Storybook·검증:** 부분 열림·snap 전환·전체보기·Escape/swipe·지도 병행

### PostDetailModal

지도 위에 떠 있는 비모달 상세 미리보기 패널. BottomModal 표준화.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| open | boolean | 필수 | postRef != null에서 파생 |
| onOpenChange | (open: boolean) =&gt; void | 필수 | 닫기는 false |
| onViewDetail | () =&gt; void | 필수 | 유형 포함 상세 URL로 이동 |
| title | ReactNode | 필수 | 패널 접근성 제목, 보완 추가 |
| children | ReactNode | 필수 | 상세 컨테이너/상태 UI |

**내부 상태와 이벤트**

완전 제어형. 닫기/Escape는 false 요청. 데이터 조회는 부모. postRef 변경 시 부모가 해당 데이터로 교체한다. 닫을 때 focus가 패널 내부라면 원래 선택 trigger로 복귀.

**예외·접근성·스타일**

지도 조작 가능한 region으로 제안. aria-modal/focus trap/backdrop 미사용. 닫기·상세 버튼 상시 노출. BottomNav 위 여백/safe area. 실제 modal 여부는 디자인 합의 항목.

**Storybook·검증:** 닫기·이동·긴 내용·A→B·focus

### PostList

게시글 목록과 조회 상태.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| posts | PostSummary[] | 필수 | 페이지를 펼친 캐시 목록 |
| status | AsyncStatus | 필수 | 초기 조회 상태 |
| errorMessage | string | 선택, 없음 | 초기/갱신 오류 |
| hasNextPage | boolean | 선택, false | 추가 페이지 존재 |
| isFetchingNextPage | boolean | 선택, false | 추가 조회 중 |
| nextPageError | string | 선택, 없음 | 추가 조회 오류 |
| onPostSelect | (post: PostSummary) =&gt; void | 선택, 없음 | 모달/상세 선택 |
| onRetry | () =&gt; void | 선택, 없음 | 조회 재시도 |
| onLoadMore | () =&gt; void | 선택, 없음 | 다음 cursor 요청 |

**내부 상태와 이벤트**

데이터 state 없음. 캐시 목록이 있으면 refetch 실패에도 유지+오류 안내. 데이터 없을 때만 초기 skeleton/오류로 대체. success 빈 배열은 empty. 목록 hook의 IntersectionObserver는 실제 scroll root를 사용하고 cleanup. hasNextPage && !isFetchingNextPage이고 추가 오류가 없을 때만 자동 조회. 실패 후 자동 반복을 멈추고 재시도 버튼 사용.

**예외·접근성·스타일**

type:id key. onPostSelect 없으면 읽기 전용. 추가 실패가 전체 목록을 지우지 않음.

**Storybook·검증:** 초기·empty·갱신 실패·추가 실패·끝 페이지·ID 충돌

### PostItem

유형별 목록 항목 분기.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| post | PostSummary | 필수 | discriminated union |
| onSelect | (post: PostSummary) =&gt; void | 선택, 없음 | 항목 선택 |

**내부 상태와 이벤트**

상태 없음. type에 따라 CompanionPostItem/CommunityPostItem 렌더. 이벤트 없으면 읽기 전용.

**예외·접근성·스타일**

PostList는 ul, PostItem은 li 소유. 하위 유형 항목에서 li 중첩 금지.

**Storybook·검증:** 두 유형·긴 제목·읽기 전용

### CompanionPostItem

Avatar·제목·TagGroup으로 출발시각·인원/정원·만료 표시.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| post | CompanionPostSummary | 필수 | 유형별 요약 |
| onSelect | (post: CompanionPostSummary) =&gt; void | 선택, 없음 | 상위 선택 이벤트 |

**내부 상태와 이벤트**

상태 없음. 공통 formatter로 표시 파생. API 상세 조회 안 함.

**예외·접근성·스타일**

0인 수치를 숨기지 않음. 만료는 텍스트도 제공. 제목 한 줄 clamp, 버튼 중첩 금지.

**Storybook·검증:** 0개·긴 제목·이미지 실패

### CommunityPostItem

Avatar·제목·TagGroup으로 작성시각·댓글 수 표시.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| post | CommunityPostSummary | 필수 | 유형별 요약 |
| onSelect | (post: CommunityPostSummary) =&gt; void | 선택, 없음 | 상위 선택 이벤트 |

**내부 상태와 이벤트**

상태 없음. 공통 formatter로 표시 파생. API 상세 조회 안 함.

**예외·접근성·스타일**

0인 수치를 숨기지 않음. 만료는 텍스트도 제공. 제목 한 줄 clamp, 버튼 중첩 금지.

**Storybook·검증:** 0개·긴 제목·이미지 실패

### CompanionDetailContent

동행 성공 데이터 표시. 초기 로딩/실패는 상위 컨테이너.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| post | CompanionDetail | 필수 | 본문·출발/목적지·transport·canJoin/불가 이유 |
| headingLevel | 2 &#124; 3 | 선택, 2 | 제목 계층 |
| onJoin | () =&gt; Promise&lt;void&gt; | 필수 | 부모 참여 요청 |
| joinStatus | AsyncStatus | 선택, idle | 참여 요청 상태 |

**내부 상태와 이벤트**

내부 서버 상태 없음. !canJoin 또는 loading이면 참여 잠금. 성공을 추측해 인원 증가시키지 않는다. 부모가 성공 후 캐시 갱신·이동. 마감/만료 오류는 재조회 후 불가 이유 반영.

**예외·접근성·스타일**

긴 본문 줄바꿈, 사용자 HTML 직접 주입 금지. 삭제/권한 오류는 가짜 post로 렌더링 안 함.

**Storybook·검증:** 정상·마감·참여중·실패·긴 본문

### CommunityDetailContent

커뮤니티 본문과 댓글 슬롯. 성공 데이터 전용.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| post | CommunityDetail | 필수 | 본문·위치·작성자 |
| headingLevel | 2 &#124; 3 | 선택, 2 | 제목 계층 |
| commentsSlot | ReactNode | 필수 | CommentList 조회 컨테이너 |
| commentFormSlot | ReactNode | 필수 | CommentForm 또는 권한 안내 |

**내부 상태와 이벤트**

상태 없음. 댓글 조회/mutation은 슬롯 컨테이너 소유. 댓글 실패가 본문을 가리지 않음.

**예외·접근성·스타일**

공통 formatter와 텍스트 렌더링. 초기 로딩/오류는 부모 분기.

**Storybook·검증:** 긴 본문·댓글 로딩·권한 제한

### CommentList

댓글 cursor 목록.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| comments | CommentData[] | 필수 | 펼친 댓글 목록 |
| status | AsyncStatus | 필수 | 초기 조회 상태 |
| hasNextPage | boolean | 선택, false | 추가 댓글 |
| isFetchingNextPage | boolean | 선택, false | 추가 조회 중 |
| errorMessage | string | 선택, 없음 | 초기/갱신 오류 |
| nextPageError | string | 선택, 없음 | 다음 페이지 오류 |
| onRetry | () =&gt; void | 선택, 없음 | 조회 재시도 |
| onLoadMore | () =&gt; void | 선택, 없음 | 다음 댓글 요청 |

**내부 상태와 이벤트**

PostList의 데이터 유지·pagination 규칙 적용. 댓글을 내부 state에 복제하지 않는다. 대상 변경 시 이전 게시글 댓글을 placeholder로 보여주지 않는다.

**예외·접근성·스타일**

댓글 id key. empty와 오류 구분.

**Storybook·검증:** SSR 초기값·0개·추가 실패·등록 후 갱신·대상 변경

### CommentItem

댓글 작성자·내용·시각.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| comment | CommentData | 필수 | id/author/content/createdAt |

**내부 상태와 이벤트**

상태 없음. Avatar/Text 조합. 편집·삭제 기능은 새로 추가하지 않는다.

**예외·접근성·스타일**

time dateTime 제공. 긴 문자열 줄바꿈, HTML 주입 금지.

**Storybook·검증:** 긴 댓글·프로필 없음·시각

### CommentForm

댓글 RHF 상태·검증·제출.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| postRef | PostReference | 필수 | COMMUNITY만 허용; 대상 바뀌면 reset |
| onSubmit | (content: string) =&gt; Promise&lt;void&gt; | 필수 | 성공 resolve/실패 reject하는 mutation adapter |
| maxLength | number | 필수 | 합의한 길이. 원문의 300은 예시 |
| disabled | boolean | 선택, false | 권한/게시글 상태 잠금 |

**내부 상태와 이벤트**

RHF 값/errors/isSubmitting 소유. 최초 제출 후 수정 시 재검증. 성공 resolve에만 입력 reset, 실패는 유지. 제출 중 입력과 버튼 잠금. 대상 key 변경 시 이전 완료가 새 폼을 reset하지 않도록 key로 분리하거나 request target 검사.

**예외·접근성·스타일**

공백 검증은 도메인 schema. IME Enter 제출 방지. 서버 필드 오류는 setError, 일반 오류는 mutation adapter에서 Toast 한 번.

**Storybook·검증:** 공백·길이·성공 reset·실패 유지·IME·대상 전환

### CommentInput

댓글 InputField wrapper.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| value | string | 필수 | RHF 값 |
| onValueChange | (value: string) =&gt; void | 필수 | RHF onChange |
| onBlur | FocusEventHandler&lt;HTMLInputElement&gt; | 선택, 없음 | touched 처리 |
| ref | Ref&lt;HTMLInputElement&gt; | 선택, 없음 | RHF focus |
| errorMessage | ReactNode | 선택, 없음 | 필드 오류 |
| maxLength | number | 필수 | 댓글 상한 |
| disabled | boolean | 선택, false | 잠금 |

**내부 상태와 이벤트**

자체 value 없음. InputField에 댓글 label과 RHF 이벤트 전달.

**예외·접근성·스타일**

aria-invalid/describedby 연결. 제출은 form만 수행.

**Storybook·검증:** 오류·disabled·focus

### CommentSubmitButton

댓글 submit 버튼.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| loading | boolean | 선택, false | RHF isSubmitting |
| disabled | boolean | 선택, false | 권한 등 잠금 |

**내부 상태와 이벤트**

상태 없음. Button type=submit으로 단일 제출 경로.

**예외·접근성·스타일**

onClick에서 제출 함수를 중복 호출하지 않음. 초기 isValid만으로 항상 막지 않고 제출 검증에서 오류 설명.

**Storybook·검증:** 제출·중복 차단·지연 spinner

### Input

단일 행 입력 primitive. label/오류 layout은 InputField.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| value | string | 필수 | null 대신 빈 문자열 |
| onValueChange | (value: string) =&gt; void | 필수 | 변경 문자열 |
| size | 'sm' &#124; 'md' &#124; 'lg' | 선택, md | 시각 크기, native size와 구별 |
| name / id | string | 각각 선택, 없음 | 폼 이름/label ID |
| placeholder | string | 선택, 없음 | 힌트, label 대체 불가 |
| disabled | boolean | 선택, false | 입력/focus 차단 |
| readOnly | boolean | 선택, false | 수정만 금지 |
| maxLength | number | 선택, 없음 | 도메인 길이 상한 |
| onBlur | FocusEventHandler&lt;HTMLInputElement&gt; | 선택, 없음 | touched |
| ref | Ref&lt;HTMLInputElement&gt; | 선택, 없음 | RHF focus |
| 기타 native input Props | value/defaultValue/onChange/size/className 제외 | 선택 | type/required/autoComplete/aria-* 등 |

**내부 상태와 이벤트**

값은 부모 소유. focus/composition은 primitive/DOM 상태이며 값 복제 안 함. trim·금칙어·검증은 도메인 책임. 원문 여분 중괄호 교정.

**예외·접근성·스타일**

label 또는 aria-label 필수. 고정 높이/focus 스타일.

**Storybook·검증:** 빈 값·size·readOnly·disabled·IME·ref

### InputField

Base UI Field + Input.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| Input의 모든 Props | InputProps | Input과 동일 | value/onValueChange 필수. ref는 실제 input |
| label | ReactNode | 필수 | 접근성 이름 |
| description | ReactNode | 선택, 없음 | 안내 |
| errorMessage | ReactNode | 선택, 없음 | 오류, description보다 표시 우선 |
| inputClassName | string | 선택, 없음 | 실제 input 스타일 |

**내부 상태와 이벤트**

검증/value state 없음. errorMessage로 invalid 파생. description/error 동시 prop 전달은 허용하되 오류만 표시하고 해제 시 안내 복귀. 안정적 ID로 label·메시지 연결.

**예외·접근성·스타일**

className은 wrapper, inputClassName은 control. 원문의 동시 전달 예시와 금지 설명 충돌 해소.

**Storybook·검증:** 안내·오류·동시 전달·오류 해제·ref

### Textarea

여러 줄 입력. TextArea 이름 통일.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| value | string | 필수 | 현재 내용 |
| onValueChange | (value: string) =&gt; void | 필수 | 변경 문자열 |
| label | ReactNode | 필수 | 이름 |
| errorMessage | ReactNode | 선택, 없음 | 필드 오류 |
| rows | number | 선택, 5 | 최소 표시 줄 |
| maxLength | number | 선택, 없음 | 도메인 상한 |
| disabled | boolean | 선택, false | 잠금 |
| readOnly | boolean | 선택, false | 수정 금지 |
| placeholder | string | 선택, 없음 | 안내 |
| name / id | string | 각각 선택, 없음 | 폼 이름/label ID |
| onBlur | FocusEventHandler&lt;HTMLTextAreaElement&gt; | 선택, 없음 | touched |
| ref | Ref&lt;HTMLTextAreaElement&gt; | 선택, 없음 | focus |

**내부 상태와 이벤트**

값/오류 부모 소유. Enter는 줄바꿈. 문자 수는 값에서 파생.

**예외·접근성·스타일**

label/error 연결, 서버와 길이 단위 합의. 긴 URL 줄바꿈.

**Storybook·검증:** 줄바꿈·IME·경계·disabled·오류

### Select

폼 값 선택 Base UI wrapper.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| label | ReactNode | 필수 | 입력 이름 |
| options | SelectOption&lt;T&gt;[] | 필수 | 고유 value/label/disabled |
| value | T &#124; null | 필수 | 선택값, null은 미선택 |
| onValueChange | (value: T &#124; null) =&gt; void | 필수 | 부모/RHF 변경 |
| placeholder | ReactNode | 선택, 선택해 주세요 | 미선택 안내 |
| disabled | boolean | 선택, false | 전체 잠금 |
| name | string | 선택, 없음 | 폼 이름 |
| onBlur | () =&gt; void | 선택, 없음 | RHF touched |
| ref | Ref&lt;HTMLButtonElement&gt; | 선택, 없음 | trigger focus |
| errorMessage | ReactNode | 선택, 없음 | 필드 오류 |

**내부 상태와 이벤트**

value 외부 소유, open/highlight/focus는 Base UI. options 변경으로 현재 값이 사라지면 invalid/placeholder이며 첫 항목으로 몰래 바꾸지 않음.

**예외·접근성·스타일**

T는 string. 정원 옵션은 제출 시 검증 후 정수 변환. 빈 옵션 trigger 잠금. label/error 연결.

**Storybook·검증:** 선택·방향키·disabled option·options 변경·오류

### InputButton

선택기를 여는 공통 trigger.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| label | string | 필수 | 입력 이름 |
| valueText | string | 선택, 빈 문자열 | 확정값 표시 |
| placeholder | string | 선택, 선택해 주세요 | 미선택 문구 |
| onClick | () =&gt; void | 필수 | 선택기 열기 |
| disabled | boolean | 선택, false | 잠금 |
| expanded | boolean | 선택, false | 패널 열림 |
| controls | string | 선택, 없음 | 패널 ID |
| errorMessage | string | 선택, 없음 | 필드 오류 |

**내부 상태와 이벤트**

value/open 소유 안 함. 부모가 format하고 클릭은 panel owner로 전달.

**예외·접근성·스타일**

type=button, aria-expanded/controls, 오류 설명 연결.

**Storybook·검증:** 미선택·선택·열림·오류

### DateInputButton

날짜 선택기의 InputButton wrapper.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| InputButton 모든 Props | InputButtonProps | 동일 | label/valueText/onClick/expanded/controls/disabled/errorMessage 전달 |

**내부 상태와 이벤트**

내부 상태 없음. 선택값과 열림은 상위 선택기 소유.

**예외·접근성·스타일**

trigger는 하나만 렌더링. DatePicker/TimePicker 내부 trigger와 중복 배치 금지.

**Storybook·검증:** 미선택·선택·열림·disabled

### TimeInputButton

시간 선택기의 InputButton wrapper.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| InputButton 모든 Props | InputButtonProps | 동일 | label/valueText/onClick/expanded/controls/disabled/errorMessage 전달 |

**내부 상태와 이벤트**

내부 상태 없음. 선택값과 열림은 상위 선택기 소유.

**예외·접근성·스타일**

trigger는 하나만 렌더링. DatePicker/TimePicker 내부 trigger와 중복 배치 금지.

**Storybook·검증:** 미선택·선택·열림·disabled

### LocationInputButton

장소 선택기의 InputButton wrapper.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| InputButton 모든 Props | InputButtonProps | 동일 | label/valueText/onClick/expanded/controls/disabled/errorMessage 전달 |

**내부 상태와 이벤트**

내부 상태 없음. 선택값과 열림은 상위 선택기 소유.

**예외·접근성·스타일**

trigger는 하나만 렌더링. DatePicker/TimePicker 내부 trigger와 중복 배치 금지.

**Storybook·검증:** 미선택·선택·열림·disabled

### DatePicker

단일 날짜 선택. DateInputButton을 내부 trigger로 사용.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| value | DateValue &#124; null | 선택, 비제어 | 현재 날짜 |
| defaultValue | DateValue &#124; null | 선택, null | 비제어 초기 날짜 |
| onValueChange | (value: DateValue &#124; null) =&gt; void | 제어형 필수 | 유효 날짜 확정/비우기 |
| min / max | DateValue | 각각 선택, 없음 | 포함 최소/최대 날짜 |
| disabled | boolean | 선택, false | 선택 금지 |
| placeholder | string | 선택, 날짜를 선택해 주세요 | 안내 |
| locale | string | 선택, ko-KR | 표시 언어 |
| label | string | 선택, 출발 날짜 | 접근성 이름 |
| onBlur | () =&gt; void | 선택, 없음 | RHF touched |
| ref | Ref&lt;HTMLButtonElement&gt; | 선택, 없음 | trigger focus |
| errorMessage | string | 선택, 없음 | 폼 오류 |

**내부 상태와 이벤트**

내부 open=false, visibleMonth, focusedDate, viewMode(day/yearMonth). 선택값은 제어 여부에 따름. 최초 open은 유효한 선택 날짜의 월, 없으면 오늘을 범위에 보정한 월. 날짜 확정 시 callback 후 닫기. Escape는 선택 변경 없이 닫기. 년/월 클릭은 휠 화면으로 전환하며 탐색 월과 확정 날짜를 분리한다.

**예외·접근성·스타일**

실제 날짜·윤년·min<=max 검증. invalid prop은 오류 안내, 조용한 날짜 변경 금지. UTC 변환으로 날짜 밀림 방지. 방향키/월 이동/focus 복귀·휠의 키보드 대체.

**Storybook·검증:** 선택 월·오늘·윤년·범위·invalid·년월·controlled reset

### TimePicker

24시간 HH:mm 선택. TimeInputButton trigger.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| value | TimeValue &#124; null | 선택, 비제어 | 확정 시간 |
| defaultValue | TimeValue &#124; null | 선택, null | 비제어 초기값 |
| onValueChange | (value: TimeValue &#124; null) =&gt; void | 제어형 필수 | 유효 시간 확정 |
| min / max | TimeValue | 각각 선택, 00:00 / 23:59 | 포함 범위 |
| step | number | 선택, 30 | 분 간격, 1–1440 양의 정수 |
| disabled | boolean | 선택, false | 선택 금지 |
| placeholder | string | 선택, 시간을 선택해 주세요 | 안내 |
| label | string | 선택, 출발 시간 | 접근성 이름 |
| onBlur | () =&gt; void | 선택, 없음 | RHF touched |
| ref | Ref&lt;HTMLButtonElement&gt; | 선택, 없음 | trigger focus |
| errorMessage | string | 선택, 없음 | 폼 오류 |

**내부 상태와 이벤트**

내부 open/highlightedTime, 직접 입력이 있으면 inputText/parseError 소유. 00:00 기준 step 후보를 만들고 min/max로 필터. highlight 이동은 값 확정이 아님. 유효 선택/입력 확정만 callback. Escape는 임시 입력을 확정값으로 복구.

**예외·접근성·스타일**

24:00·분60·step=0/NaN·min>max 거부. 자정 넘는 범위 자동 해석 금지. step 불일치를 조용히 반올림하지 않음. 날짜 결합 후 과거 출발 검증은 부모 schema.

**Storybook·검증:** 15/30분·범위·invalid·step0·취소·날짜 변경

### CommunityButton

COMMUNITY 유형 선택 카드.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| selected | boolean | 필수 | 선택 여부 |
| onSelect | () =&gt; void | 필수 | 해당 유형 선택 요청 |
| disabled | boolean | 선택, false | 선택 금지 |

**내부 상태와 이벤트**

selected는 부모 단일 type에서 파생해 상호 배타적이다. 클릭은 임시 선택, 다음 버튼 확정 시 draft.setType 호출.

**예외·접근성·스타일**

라디오 그룹 의미/방향키 탐색 제공. 카드 안 버튼 중첩 금지.

**Storybook·검증:** 각 선택·상호 배타·키보드

### CompanionButton

COMPANION 유형 선택 카드.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| selected | boolean | 필수 | 선택 여부 |
| onSelect | () =&gt; void | 필수 | 해당 유형 선택 요청 |
| disabled | boolean | 선택, false | 선택 금지 |

**내부 상태와 이벤트**

selected는 부모 단일 type에서 파생해 상호 배타적이다. 클릭은 임시 선택, 다음 버튼 확정 시 draft.setType 호출.

**예외·접근성·스타일**

라디오 그룹 의미/방향키 탐색 제공. 카드 안 버튼 중첩 금지.

**Storybook·검증:** 각 선택·상호 배타·키보드

### CreatePostFloatingButton

작성 화면 이동 링크. 기존 이름 유지.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| href | string | 선택, /posts/write/location | 작성 진입 경로 |
| label | string | 선택, 게시글 작성 | 접근성 이름 |

**내부 상태와 이벤트**

내부 상태 없음. 실제 DOM은 Next Link. 로그인 요구는 라우트 guard.

**예외·접근성·스타일**

하단 nav/시트와 겹치지 않도록 위치 토큰과 safe area. 버튼/링크 중첩 금지.

**Storybook·검증:** 이동·키보드·모바일

### CommunityPostForm

COMMUNITY 작성 폼 컨테이너. 원문 페이지의 폼 책임을 명시한 보완 컴포넌트.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| initialDraft | PostDraft | 필수 | rehydration 완료 후 해당 유형 초안 |
| onSaveDraft | (draft: PostDraft) =&gt; void | 필수 | 입력 스냅샷 저장 |
| onSubmit | (draft: PostDraft) =&gt; Promise&lt;void&gt; | 필수 | 성공 resolve/실패 reject |
| rules | PostValidationRules | 필수 | 확정한 길이/인원/시각 정책 |
| onBack | () =&gt; void | 필수 | 초안 저장 후 유형 선택 이동 |

**내부 상태와 이벤트**

RHF가 values/errors/isSubmitting/dirtyFields 소유. 초기 복원은 한 번 reset. draft 저장 이벤트가 RHF reset을 다시 유발하지 않음. Controller로 입력 UI 연결. 값 변경/뒤로가기 전 마지막 스냅샷 저장. submit Promise를 await해 잠금 유지. 실패는 초안 유지·필드 오류 또는 일반 오류. 성공 후 캐시/초안 정리·이동은 부모.

**예외·접근성·스타일**

community는 제목/본문/location. companion은 본문/location/origin/destination/날짜/시간/transport/capacity. 동행 제목 정책은 확인 필요. 목적지 선택은 폼 내부 선택 패널에서 확정값만 RHF로 반영.

**Storybook·검증:** 복원·뒤로가기·성공·필드/통신 오류·유형 변경·목적지

### CompanionPostForm

COMPANION 작성 폼 컨테이너. 원문 페이지의 폼 책임을 명시한 보완 컴포넌트.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| initialDraft | PostDraft | 필수 | rehydration 완료 후 해당 유형 초안 |
| onSaveDraft | (draft: PostDraft) =&gt; void | 필수 | 입력 스냅샷 저장 |
| onSubmit | (draft: PostDraft) =&gt; Promise&lt;void&gt; | 필수 | 성공 resolve/실패 reject |
| rules | PostValidationRules | 필수 | 확정한 길이/인원/시각 정책 |
| onBack | () =&gt; void | 필수 | 초안 저장 후 유형 선택 이동 |

**내부 상태와 이벤트**

RHF가 values/errors/isSubmitting/dirtyFields 소유. 초기 복원은 한 번 reset. draft 저장 이벤트가 RHF reset을 다시 유발하지 않음. Controller로 입력 UI 연결. 값 변경/뒤로가기 전 마지막 스냅샷 저장. submit Promise를 await해 잠금 유지. 실패는 초안 유지·필드 오류 또는 일반 오류. 성공 후 캐시/초안 정리·이동은 부모.

**예외·접근성·스타일**

community는 제목/본문/location. companion은 본문/location/origin/destination/날짜/시간/transport/capacity. 동행 제목 정책은 확인 필요. 목적지 선택은 폼 내부 선택 패널에서 확정값만 RHF로 반영.

**Storybook·검증:** 복원·뒤로가기·성공·필드/통신 오류·유형 변경·목적지

### DataLoadError

영역 내 오류와 재시도.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| message | string | 필수 | 사용자 오류 메시지 |
| onRetry | () =&gt; void | 선택, 없음 | 재시도 가능 시 제공 |
| retrying | boolean | 선택, false | 재시도 진행 |
| retryLabel | string | 선택, 다시 시도 | 버튼 문구 |

**내부 상태와 이벤트**

요청 state 없음. 부모가 상태 제공. callback 없으면 재시도 버튼 생략.

**예외·접근성·스타일**

상황에 맞는 alert/live region. 전체 화면 가리지 않음. 서버 stack 원문 미노출.

**Storybook·검증:** 오류·재시도·재시도 없음·긴 문구

### RetryNotice

위치/지도/핀 오류의 비모달 안내.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| visible | boolean | 필수 | 해결 전 표시 유지 |
| status | 'error' &#124; 'retrying' | 필수 | 오류 또는 재시도 |
| onRetry | () =&gt; void &#124; Promise&lt;void&gt; | 필수 | 부모 재시도 |
| message | ReactNode | 필수 | 원인 안내 |
| retryLabel | string | 선택, 다시 시도 | 버튼 문구 |

**내부 상태와 이벤트**

완전 제어형. 최초 일반 loading에는 표시하지 않음. 이전 실패 후 재시도 동안만 retrying. 성공 시 부모 visible=false, 실패면 error와 최신 안내 유지. 닫기/Escape/backdrop 없음.

**예외·접근성·스타일**

화면 상단 안내. 권한과 통신 오류 구별. 재시도는 즉시 잠금. 원문의 error||loading 식은 사용하지 않음.

**Storybook·검증:** 오류·재시도·성공 숨김·실패 유지

### RetryIcon

재시도 장식 아이콘.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| size | number | 선택, 20 | px 크기 |

**내부 상태와 이벤트**

상태 없음. 실행 이벤트와 accessible name은 부모 버튼.

**예외·접근성·스타일**

SVG aria-hidden. 단독 클릭 요소로 만들지 않음.

**Storybook·검증:** 크기·버튼 조합

### Skeleton

콘텐츠 공간을 예약하는 placeholder.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| width / height | CSSProperties width / height | 각각 선택, CSS 토큰 | 예약 크기 |
| variant | 'text' &#124; 'rect' &#124; 'circle' | 선택, rect | 모양 |
| animated | boolean | 선택, true | 모션 사용 |

**내부 상태와 이벤트**

요청/타이머 없음. 1초 지연 판단은 부모 hook.

**예외·접근성·스타일**

aria-hidden, 상위 aria-busy. reduced motion이면 애니메이션 중단.

**Storybook·검증:** 모양·크기·reduced motion

### PostListSkeleton

게시글 목록 Skeleton 조합.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| count | number | 선택, 3 | 예약 항목 수, 양의 정수 |

**내부 상태와 이벤트**

요청 state 없음. 초기 데이터 없음+1초 초과일 때 부모가 렌더링. 실제 콘텐츠와 동일 주요 높이.

**예외·접근성·스타일**

중복 로딩 announcement 방지. 존재하는 캐시를 가리지 않음.

**Storybook·검증:** 실제 높이 비교·reduced motion

### CompanionDetailSkeleton

동행 상세 Skeleton 조합.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| 추가 전용 Props 없음 | — | — | 공통 className |

**내부 상태와 이벤트**

요청 state 없음. 초기 데이터 없음+1초 초과일 때 부모가 렌더링. 실제 콘텐츠와 동일 주요 높이.

**예외·접근성·스타일**

중복 로딩 announcement 방지. 존재하는 캐시를 가리지 않음.

**Storybook·검증:** 실제 높이 비교·reduced motion

### CommunityDetailSkeleton

커뮤니티 상세 Skeleton 조합.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| 추가 전용 Props 없음 | — | — | 공통 className |

**내부 상태와 이벤트**

요청 state 없음. 초기 데이터 없음+1초 초과일 때 부모가 렌더링. 실제 콘텐츠와 동일 주요 높이.

**예외·접근성·스타일**

중복 로딩 announcement 방지. 존재하는 캐시를 가리지 않음.

**Storybook·검증:** 실제 높이 비교·reduced motion

### LocationPermissionModal

위치 권한 설명 Base UI Dialog.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| open | boolean | 필수 | 안내 열림 |
| onOpenChange | (open: boolean) =&gt; void | 필수 | 닫기/나중에 하기 |
| onRequestPermission | () =&gt; void &#124; Promise&lt;void&gt; | 필수 | 사용자 클릭 후 권한 요청 |
| status | LocationPermissionStatus | 선택, prompt | 권한/사용 가능 상태 |
| errorMessage | string | 선택, 없음 | 환경/권한 안내 |

**내부 상태와 이벤트**

권한은 location hook 소유. prompt에서 클릭→requesting→granted/denied/unavailable. granted면 부모가 닫기. 위치 timeout은 granted를 denied로 바꾸지 않는다. 나중에 하기는 안내만 닫는다.

**예외·접근성·스타일**

mount 자동 요청 금지. denied는 설정 안내, unavailable은 미지원/HTTPS 안내. 중복 요청 잠금. 거부 후 자동 재노출 반복 금지. 제목/설명/focus 복귀.

**Storybook·검증:** 모든 status·나중에 하기·허용 후 좌표 실패

### Toast

root Provider/manager의 한 줄 피드백.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| id | string | 렌더링 시 필수 | manager 식별자; 호출자는 보통 지정 안 함 |
| content | string | 생성 시 필수 | 사용자 메시지 |
| variant | 'info' &#124; 'success' &#124; 'warning' &#124; 'error' | 선택, info | 의미 |
| duration | number | 선택, 4000 | 밀리초, 양수 |

**내부 상태와 이벤트**

Provider 하나가 배열과 생명주기 소유. 각 Toast의 open/timer 중복 생성 안 함. content를 manager description으로 매핑. 페이지 unmount와 무관하게 유지. 요청 hook에서 중복 메시지 방지.

**예외·접근성·스타일**

빈 내용 무시, 긴 오류 원문 금지. 시각은 한 줄 ellipsis여도 접근성 메시지는 유지. 필수 결정을 토스트만으로 전달 안 함.

**Storybook·검증:** variant·stack·자동 제거·빈/긴 값·이동

### Tooltip

hover/focus의 보조 설명.

| Prop | 타입 | 필수·기본값 | 설명 |
|---|---|---|---|
| content | ReactNode | 필수 | 설명 |
| children | ReactElement | 필수 | ref/이벤트 전달 가능한 단일 trigger |
| side | 'top' &#124; 'right' &#124; 'bottom' &#124; 'left' | 선택, top | 선호 방향 |
| sideOffset | number | 선택, 8 | px 거리 |
| delay | number | 선택, 300 | hover 후 열리기까지 ms |
| disabled | boolean | 선택, false | 표시 금지 |

**내부 상태와 이벤트**

Base UI가 open/focus/hover timer 소유. delay는 표시 지속 시간이 아니다. focus 이동/Escape 닫기를 primitive에 위임. 터치용 자동 닫힘 timer를 임의로 추가하지 않는다.

**예외·접근성·스타일**

빈 내용 생략. 버튼 이름 대체 아님. 모바일 필수 설명은 별도 도움말 Popover/상시 문구. [Base UI Tooltip](https://base-ui.com/react/components/tooltip)

**Storybook·검증:** hover·focus·Escape·방향·빈 내용·모바일

## 6. 상태 소유권과 전이

| 상태 | 소유자·초기값 | 전이·정리 |
|---|---|---|
| bottomSheet.open/snapPoint | bottomSheetStore, 홈 최초 true/240px | 홈 진입 초기화. close=false, 재열기 직전 snap. 유효값만 저장, 영속화 안 함 |
| postDetail.postRef | postDetailStore, null | 선택 시 type/id, 닫기 null. open은 postRef!==null 파생값으로 두 값 불일치 방지 |
| coordinate/accuracy/updatedAt | locationStore, null | 좌표 취득 성공 시 원자 갱신. Map center로 사용자 좌표 덮지 않음 |
| permissionStatus | locationStore, prompt | requesting 후 granted/denied/unavailable. 위치 오류와 권한 분리 |
| isLoading/errorMessage | locationStore, false/null | 요청 전 loading/clear, 성공·실패 후 false. request id로 늦은 응답 무시 |
| map viewport | 홈/위치 선택 컨테이너 | SDK idle로 갱신. 목록 전환 시 같은 검색 조건을 URL 또는 세션 조회 컨텍스트로 전달 |
| draft/hasHydrated | postDraftStore, 빈 초안/false | sessionStorage persist. 복원 전 빈 값으로 덮지 않음 |
| values/errors/isSubmitting | RHF | 입력·검증·제출. 성공 reset, 실패 유지 |
| 응답/cursor/fetchStatus | Query cache | key별 분리. mutation 후 무효화 |
| Menu/Picker open/focus | Base UI 또는 로컬 | 닫기/전환/unmount 정리 |
| Toast 목록 | root manager | 생성·갱신·만료. 페이지 로컬 중복 관리 금지 |

### 초안과 폼

```ts
type PostDraft = {
  type: PostType | null;
  location: Place | null;
  title: string; content: string;
  origin: Place | null; destination: Place | null;
  departureDate: DateValue | null; departureTime: TimeValue | null;
  capacity: string | null; transport: string | null;
};
type PostValidationRules = {
  titleMaxLength: number; contentMaxLength: number;
  minCapacity: number; maxCapacity: number; serviceTimeZone: string;
};
```

departureAt은 편집 중 날짜/시간으로 나눠 저장하고 제출 adapter에서 시간대를 적용해 합성한다. origin은 최초 위치를 기본값으로 받되 게시 위치 location과 구별한다. 출발/목적지 변경은 폼 내부 선택 패널에서 확정하고 다른 입력을 유지한다.

setField는 필드 하나, saveDraft는 RHF 전체 스냅샷 저장이다. setType은 다음 버튼 확정 시만 호출한다. **보완 정책:** 같은 유형이면 유지, 다른 유형이면 location만 유지하고 제목·본문·동행 전용 값을 초기화한다. 원문의 전체 초기화/동행 전용 초기화 혼용을 해소하는 제안이다. 성공·명시적 취소·로그아웃은 resetDraft. 단순 뒤로가기는 취소가 아니며 실패 시 초안을 삭제하지 않는다.

persist는 사용자 세션 범위를 구별하거나 로그아웃 시 삭제한다. 스토리지 사용 불가면 메모리로 유지하고 새로고침 보존이 안 됨을 안내한다. 저장 버전 차이는 migration/reset으로 처리. 서버 렌더에서 sessionStorage에 접근하지 않는다. 복원 완료 이후 RHF를 한 번 reset하고 이후 저장 이벤트로 다시 reset하지 않는다.

### 위치 취득

maximumAge:60000은 Geolocation이 기존 측정값을 재사용할 수 있는 최대 나이다. store TTL과 같은 의미가 아니므로 updatedAt으로 앱 재사용을 판단한다. 권한 요청은 사용자 동작 이후 수행한다. 단발 조회는 getCurrentPosition, 지속 추적이 필요한 화면에서만 watchPosition. watch ID는 hook ref에 저장하고 추적 중지/unmount 시 clearWatch. 권한 허용과 좌표 성공은 별개다.

## 7. API·캐시·오류 처리

| API | 호출 시점 | 처리 |
|---|---|---|
| `GET /nearby-posts?lat=…&lng=…&sw_lat=…&sw_lng=…&ne_lat=…&ne_lng=…&cursor=…` | 좌표·bounds 준비, 조건 변경, 다음 페이지 | cursor 누적. 원문 // 교정 |
| `GET /map-pins?sw_lat=…&sw_lng=…&ne_lat=…&ne_lng=…` | 최초 bounds 및 idle | 현재 viewport key로 표시 |
| `GET /companion-posts/{companion_id}` | 동행 핀/상세 | type에 따라 API 선택 |
| `GET /community-posts/{post_id}` | 커뮤니티 핀/상세 | 잘못된 companion_id 변수명 교정 |
| `GET /community-posts/{post_id}/comments?cursor=…` | 댓글 초기/추가 | SSR/모달 CSR 동일 key |
| `POST /community-posts/{post_id}/comments` | 댓글 제출 | 댓글·상세·목록 count 캐시 갱신, 성공 시 입력 reset |
| `POST /companion-posts` | 동행 제출 | 목록·핀 무효화, 초안 삭제, 홈 |
| `POST /community-posts` | 커뮤니티 제출 | 목록·핀 무효화, 초안 삭제, 홈 |
| 동행 참여 API | 참여 버튼 | 원문 endpoint 미기재. 채팅/BE 계약 확인. 성공 roomId로 이동 |

post_id는 경로 변수 이름 교정이며 실제 URL 구조 변경이 아니다. DTO/오류 코드는 별도 API 명세 대조가 필요하다. 참여 endpoint를 임의로 확정하지 않는다.

### Query key

```ts
const keys = {
  pins: (bounds: MapBounds) => ['map-pins', bounds] as const,
  nearby: (coordinate: MapCoordinate, bounds: MapBounds) =>
    ['nearby-posts', coordinate, bounds] as const,
  detail: (ref: PostReference) => ['post', ref.type, ref.id] as const,
  comments: (postId: number) => ['comments', 'COMMUNITY', postId] as const,
};
```

cursor는 useInfiniteQuery pageParam이며 매 페이지마다 기본 key에 추가하지 않는다. 좌표/bounds 변경은 새 key의 첫 페이지부터. 홈/목록은 같은 조건으로 캐시를 공유한다. 사용자별 결과에는 세션 범위를 key에 포함하고 로그아웃 시 제거한다.

보완 기본안은 staleTime 30초/gcTime 5분이며 측정 후 조정한다. fresh는 즉시 캐시, stale은 캐시 표시+백그라운드 재조회, 캐시 없음은 초기 요청. focus/reconnect에서도 stale일 때 갱신한다. 재조회 실패에도 기존 데이터 유지. 기존 ‘캐시가 있으면 항상 refetch’ 표현은 이 규칙으로 통일한다.

TanStack Query v5 status를 AsyncStatus에 그대로 전달하지 않는다. pending은 데이터 미확정, fetchStatus는 통신 상태다. enabled=false의 pending은 대기, isLoading은 초기 로딩, 데이터 있는 isFetching은 백그라운드 갱신이다. mutation.isPending은 UI loading으로 매핑한다. [v5 상태 이름 변경](https://github.com/TanStack/query/blob/main/docs/framework/react/guides/migrating-to-v5.md)

지도는 dragend뿐 아니라 zoom·프로그램 이동 후 idle에서도 조회 조건을 반영한다. 같은 bounds는 중복 제거. key는 실제 조회 bounds를 포함하며 반올림으로 경계 데이터를 빠뜨리지 않는다. debounce가 필요하면 부모 hook에서 timer를 정리한다.

### 요청 취소와 mutation

fetch에 queryFn의 AbortSignal을 전달한다. 핀 전환/모달 닫기로 더 이상 사용하지 않는 요청은 signal을 소비해 취소 가능하게 한다. 다른 화면이 같은 key를 관찰 중이면 전역 cancelQueries로 다른 소비자까지 취소하지 않는다. 이전 결과를 현재 postRef 화면에 반영하지 않는다. AbortError는 토스트로 알리지 않는다. [TanStack 요청 취소 원리](https://tanstack.com/query/v4/docs/react/guides/query-cancellation)

GET 네트워크/5xx는 제한 재시도(보완안 최대 2회), 4xx 자동 재시도 없음. POST는 기본 자동 재시도 없음. 성공 후 응답 유실로 발생하는 중복 등록은 서버 idempotency 계약이 필요하며 버튼 잠금만으로 해결했다고 보지 않는다.

fetch는 비정상 HTTP 응답을 명시적으로 error로 변환한다. 필드 오류는 RHF setError, 일반 POST 실패는 한 번의 Toast, GET 실패는 해당 영역 안내. 401은 앱 인증, 403 접근 제한, 404 없음, 409 모집 종료 같은 상태 충돌, 429 재시도 안내로 나누되 정확한 에러코드 의미는 API 명세를 따른다.

**1초 지연은 시각적 indicator만 적용한다.** 요청 상태·잠금·aria-busy는 즉시 적용한다. 초기 목록/상세 skeleton, 버튼 spinner, 지도는 이전 핀 유지 또는 생략. 완료/unmount에 timer 정리. 다른 게시글 본문을 새 게시글의 placeholder로 유지하지 않는다.

## 8. 폼 검증과 사용 예시

RHF mode:onSubmit, reValidateMode:onChange. 커스텀 제어 입력은 Controller의 value/onChange/onBlur/ref를 연결한다. Zod schema와 register 규칙이 상충하는 이중 검증을 피한다.

| 폼 | 검증 |
|---|---|
| 댓글 | trim 후 공백 아님, 합의한 길이 상한 |
| 커뮤니티 | location 존재, 제목/본문 필수 및 길이 |
| 동행 | 출발/목적지 좌표, 날짜·시간 유효성, 서비스 시간대의 미래 출발, transport enum, capacity 정수/범위 |

원문의 댓글 300자·본문 500자 미만은 예시여서 확정 정책으로 쓰지 않는다. 동행 제목 생성·정원 작성자 포함 여부도 확인한다. ‘중복된 쿠폰’ 예시는 도메인에 맞는 ‘지난 출발 시각·모집 인원 오류’로 교체한다.

```tsx
<Controller
  control={form.control}
  name="title"
  render={({ field, fieldState }) => (
    <InputField
      label="제목"
      name={field.name}
      value={field.value}
      onValueChange={field.onChange}
      onBlur={field.onBlur}
      ref={field.ref}
      description="게시글 제목을 입력해 주세요."
      errorMessage={fieldState.error?.message}
    />
  )}
/>
```

```tsx
<BottomSheet open={sheetOpen} onOpenChange={setSheetOpen}
  snapPoints={['240px', 1]} snapPoint={snapPoint}
  onSnapPointChange={setSnapPoint} modal={false}
  title="주변 게시글" showViewAllButton
  onViewAll={() => router.push('/posts')}>
  <PostList posts={posts} status={uiStatus}
    onPostSelect={handlePostSelect} />
</BottomSheet>
```

```tsx
<Map center={viewport.center} level={viewport.level}
  onViewportChange={setViewport} onError={setMapError}>
  <MyLocationMarker coordinate={location.coordinate}
    accuracy={location.accuracy} />
  <CompanionPin pin={pin} selected={isSelected}
    onSelect={openPostDetail} />
</Map>
```

위 예시의 상태·handler는 클라이언트 컨테이너가 제공한다. Map은 위치 권한/게시글 fetch를 직접 실행하지 않는다.

## 9. 컴포넌트 의존성 다이어그램

실선은 부모가 자식을 렌더링/조합하는 관계다. 점선은 데이터·상태 의존이다. 실제 repository import 분석 결과가 아닌 **이 보완 명세의 제안 구조**다. 자세한 leaf 조합은 컴포넌트 계약을 참고한다.

### 홈과 게시글 조회

```mermaid
flowchart TD
  home["HomePage 컨테이너"] --> map["Map"]
  map --> myMarker["MyLocationMarker"]
  map --> companionPin["CompanionPin"]
  map --> communityPin["CommunityPin"]
  home --> sheet["BottomSheet"]
  sheet --> list["PostList"]
  posts["PostsPage 컨테이너"] --> list
  list --> item["PostItem"]
  item --> companionItem["CompanionPostItem"]
  item --> communityItem["CommunityPostItem"]
  home --> modal["PostDetailModal"]
  modal --> detail["PostDetail 컨테이너"]
  detailPage["PostDetailPage"] --> detail
  detail --> companionDetail["CompanionDetailContent"]
  detail --> communityDetail["CommunityDetailContent"]
  communityDetail --> commentList["CommentList"]
  communityDetail --> commentForm["CommentForm"]
  commentList --> commentItem["CommentItem"]
  commentForm --> commentInput["CommentInput"]
  commentForm --> commentSubmit["CommentSubmitButton"]
```

### 작성 흐름과 폼 조합

```mermaid
flowchart TD
  locationPage["WriteLocationPage"] --> mapPicker["Map + LocationPickerPin"]
  locationPage --> search["SearchLocationInput"]
  locationPage --> locations["LocationList"]
  locations --> locationItem["LocationItem"]
  typePage["WriteTypePage"] --> communityButton["CommunityButton"]
  typePage --> companionButton["CompanionButton"]
  writePage["WritePage"] --> companionForm["CompanionPostForm"]
  writePage --> communityForm["CommunityPostForm"]
  companionForm --> date["DatePicker"]
  date --> dateButton["DateInputButton"]
  companionForm --> time["TimePicker"]
  time --> timeButton["TimeInputButton"]
  companionForm --> locationButton["LocationInputButton"]
  dateButton --> inputButton["InputButton"]
  timeButton --> inputButton
  locationButton --> inputButton
  companionForm --> select["Select"]
  companionForm --> textarea["Textarea"]
  communityForm --> textarea
  communityForm --> field["InputField"]
  field --> input["Input"]
```

### 데이터와 상태 의존

```mermaid
flowchart LR
  page["페이지 / feature 컨테이너"] --> ui["공통 UI / 도메인 UI"]
  page -.-> queries["Query hooks"]
  queries -.-> cache["TanStack Query cache"]
  queries -.-> adapter["API adapter / fetch"]
  page -.-> stores["Zustand UI / 위치 store"]
  form["작성 폼 컨테이너"] -.-> rhf["React Hook Form"]
  form -.-> draft["postDraftStore"]
  draft -.-> storage["sessionStorage"]
  form --> inputs["입력 UI"]
  map["Map / overlay adapter"] -.-> sdk["Kakao SDK"]
  page --> map
  page --> form
```

## 10. 검증과 관측

| 종류 | 도구 | 핵심 시나리오 |
|---|---|---|
| 단위 | Vitest | 좌표/시간 formatter, URL type 변환, query key, draft 타입 전환/reset, 원자 갱신 |
| 통합 | Vitest + RTL + MSW | 지연 indicator/즉시 잠금, 초기/추가 조회 실패, 취소, 댓글 성공 reset/실패 유지, fresh/stale |
| E2E | Playwright | 홈→핀→상세, A→B 경쟁, 직접 진입, 작성/새로고침 복원, 지도/시트 병행, 권한 복구 |
| 시각·접근성 | Storybook + 키보드 | 각 컴포넌트 variants, focus 복귀, 이름, safe area, 긴 문구, reduced motion |

지도 실패/cleanup은 adapter mock과 실제 SDK 브라우저 검증을 나눈다. 댓글 SSR 초기값이 hydration 직후 불필요하게 중복 요청되지 않는지, 요청별 QueryClient가 분리되는지 확인한다.

GA는 목록 진입·핀 선택·작성 단계/성공·참여 결과를 일관된 이름으로 기록한다. Sentry는 화면·오류 종류·요청 식별자 연결. 좌표 원문·입력 본문·세션 토큰을 로그에 넣지 않고 API 계층과 UI가 같은 오류를 중복 보고하지 않는다.

## 11. 수정 내역

| 원문 문제 | 반영 |
|---|---|
| Props 의미/기본값과 상태 설명 부족 | 59개 컴포넌트의 Props·소유권·전이·예외·검증 추가 |
| Map 대부분 공란 | 생성·동기화·idle·resize·cleanup·오류·예시 |
| 목록에만 있던 컴포넌트 | 핀·검색·댓글·Textarea·유형·폼 등 명세 |
| 명칭 혼용 | Companion/PostItem/RetryNotice/PostDetailModal/coordinate 통일 |
| 상세 URL에 type 없음 | type query 제안·direct-entry guard |
| 무조건 refetch vs fresh 캐시 | fresh/stale/없음 분리 |
| Query loading 그대로 전달 | v5 pending/fetchStatus와 UI 상태 매핑 |
| 로딩 지연과 중복 방지 충돌 | 잠금 즉시, indicator만 지연 |
| 서버 본문·댓글 갱신 불명확 | 서버 캐시와 Query·SSR hydration 분리 |
| 최초 loading에서 오류 안내 | 실패 후 재시도만 RetryNotice |
| 유형별 ID 충돌 | key에 type 포함 |
| open/postRef 불일치 | open 파생 |
| description/error 동시 규칙 충돌 | 전달 허용, 오류 표시 우선 |
| Tooltip delay 의미 혼용 | hover 지연, 모바일 도움말 분리 |
| Header rightSlot만 있으면 생략 | 모든 슬롯 빈 경우만 생략 |
| 홈 prefix가 모든 경로와 일치 | 정확 일치·명시적 그룹 |
| 시트가 지도 차단 | 비모달/모달 구분 |
| draft reset/RHF 동기화 불명확 | 초기화 정책·단방향 저장·복원 gate |
| TimePicker 예외 공란 | 형식/step/범위/날짜 결합 경계 |
| API //·변수명·코드 문법 오류 | 경로 표기·타입 코드 교정 |
| 빈 Open Questions/Glossary | 확인 항목과 용어 채움 |

## 12. 구현 전 확인 항목

| 항목 | 보완안·미확정 사항 | 담당 |
|---|---|---|
| 상세 ID | type query 제안, 전역 유일성 확인 | FE·BE |
| 글자 수 | rules 주입, 예시 숫자 확정 안 함 | 기획·BE |
| 동행 제목·정원 | 자동 생성·작성자 포함·운송별 제한 | 기획·BE |
| 참여 API | endpoint/roomId/중복 참여·409 | 채팅·BE |
| 위치 거부 탐색 | 중심 기반 탐색·lat/lng 필수 여부 | 기획·BE |
| timezone·좌표 범위 | 서비스 시간대·날짜변경선 지원 | 기획·BE |
| 본문 서버 캐시 | 공개 여부·백엔드 변경 통지 | FE·BE |
| type 전환 초기화 | 위치만 유지하는 보완안 | 기획·FE |
| 상세 패널 | 지도 병행 비모달 보완안 | 디자인·FE |
| cursor/정렬 | nextCursor·끝 판정·거리 기준 | BE |
| 라이브러리 버전 | Drawer 등 정확 API와 lock 대조 | FE |

## 13. 용어

| 용어 | 의미 |
|---|---|
| controlled/uncontrolled | 부모 소유/초기값 이후 컴포넌트 소유 |
| postRef | 유형과 ID 쌍 |
| viewport/bounds | 중심·확대·영역/남서·북동 경계 |
| draft | 서버 등록 전 편집 데이터 |
| hydration | 서버 HTML/데이터와 클라이언트 상호작용 연결 |
| staleTime/gcTime | fresh 기간/미사용 캐시 보존 기간 |
| invalidation | 캐시를 오래된 상태로 표시하거나 만료 |
| snap point | 바텀시트가 멈추는 높이 |
| adapter | API/SDK와 프로젝트 계약 사이 변환 |

## 14. 기존 참고 자료와 화면

원문의 링크와 화면을 보존했다. 외부 명세의 최신 내용까지 대조한 것은 아니다.

요구사항 분석 문서: [커뮤니티 도메인 요구사항 분석](https://app.notion.com/p/3d5d0d459fc9804a9913d0142a357085?pvs=21)

화면: [커뮤니티 도메인 Figma](https://www.figma.com/design/iE3aNkkCNl2OgCSQ0mOiZz/KTB-%ED%8C%80%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8---3%EC%A1%B0-%EB%AA%A8%EC%97%AC%ED%83%80?node-id=13502-10189&t=8SVKaGQW8bABrEtr-1)

백엔드 API 명세: [API 링크](https://docs.google.com/spreadsheets/d/1WLFU62fWcBZwKfZSKxbjSNSo9kyhKXRecp1C25Pqkh4/edit?usp=sharing) 

### 홈 1

<img width="620" height="634" alt="image" src="https://github.com/user-attachments/assets/ccbb0234-e484-40eb-abf9-dea880bca9f4" />

### 홈 2

<img  height="634" alt="image" src="https://github.com/user-attachments/assets/1a95feb6-e4a1-46f2-9159-f7204a391eee" />

### 홈 3

<img  height="634" alt="image" src="https://github.com/user-attachments/assets/ebb74e1d-e2d9-4b96-8cb1-d75e036d76ee" />

### 게시글 목록

<img height="634" alt="image" src="https://github.com/user-attachments/assets/2a784ba0-d3f1-416a-bfcd-3db8a1ba9256" />

### 게시글 상세

<img height="634" alt="image" src="https://github.com/user-attachments/assets/447e757b-b055-466d-b0b0-1ed23b6a5553" />

### 위치 선택

<img  height="634" alt="스크린샷 2026-09-10 오후 5 30 58" src="https://github.com/user-attachments/assets/83b13a5b-0853-4e8d-ba7c-9d5ea6b09c84" />

### 유형 선택

<img height="634" alt="image" src="https://github.com/user-attachments/assets/65ee2ca9-a143-4b63-a55d-f864da8afce6" />

### 동행 작성

<img  height="634" alt="image" src="https://github.com/user-attachments/assets/975d5e3d-f442-4e21-9837-cb860ed2174d" />

### 커뮤니티 작성

<img  height="634" alt="image" src="https://github.com/user-attachments/assets/9be84f74-eace-48af-a583-2b7f3d73abad" />

