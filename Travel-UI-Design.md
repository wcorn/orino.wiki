# 화면 설계: 여행 (Travel)

> [확정 명세 v2.0](Travel-Spec-v2) · [유스케이스](Travel-Usecase) · [아키텍처](Travel-Architecture) · [API 설계](Travel-API-Spec) · [결정 기록](Travel-Open-Items)
>
> 이 페이지는 **디자인 핸드오프(2026-08-07, high-fidelity 프로토타입 `Orino Travel.dc.html`)의 명세를 흡수한 것**이다. 프로토타입 파일은 로컬 산출물이라 여기에 옮겨 보존한다. 수치는 전부 기존 Tailwind 유틸리티/토큰으로 표현 가능한 값이며, **새로 만들 CSS·색·간격은 없다.**

## 0. 구현 원칙

- 프로토타입은 **레퍼런스**다. 인라인 스타일을 그대로 옮기지 않는다. 마크업은 `src/components/ui`의 컴포넌트로 조립하고, 픽셀만 프로토타입에 맞춘다.
- **새 디자인 토큰 없음.** 전부 `fe/src/index.css`의 `@theme`/`:root`/`.dark`에 이미 있다. **임의 hex 금지**(`FlowMap`의 `#8b00ff`는 예외적 레거시 — 따라하지 않는다).
- 아이콘은 `lucide-react`만. 프로토타입의 `l-icon` 커스텀 엘리먼트·`lucide-icon.js`는 디자인 파일 전용 셔틀이므로 구현에 쓰지 않는다.
- 로고는 `components/brand/Logo.tsx`(`Logo`/`BrandMark`/`Wordmark`) 그대로. 좌표·색 변경 금지, 어두운 배경은 `tone="inverse"`.
- 뷰포트는 기존 `AppLayout` 반응형. 모바일 프레임을 따로 만들지 않는다.

## 1. 앱 셸

`AppLayout.tsx`는 **변경 없다.**

- 헤더: `flex items-center justify-between border-b px-6 py-3`
  - 좌: (md 미만만) `Button variant=ghost size=icon-sm` + `Menu` 16 → `<Logo size={22} />`
  - 우: 테마 토글 `Button ghost icon-sm`(Sun/Moon 16), `Button ghost size=sm` + `LogOut` 14 + "로그아웃"
- 본문: `flex flex-1` → `Sidebar` + `main.min-w-0.flex-1.p-4.md:p-6`

### 1.1 사이드바 — 워크스페이스 스위처 (변경)

기존: `w-56 shrink-0 border-r`, 모바일은 `fixed inset-y-0 left-0 z-50` + `-translate-x-full`, 스크림 `bg-foreground/40 z-40`.

**추가** (`<ul>` 위, `p-2 pb-0`):

- 컨테이너: `flex gap-0.5 rounded-lg bg-muted p-1`
- 버튼 2개: `flex-1 h-7 rounded-md text-[13px] font-medium inline-flex items-center justify-center gap-1.5`
  - 활성 `bg-background text-foreground shadow-sm` / 비활성 `text-muted-foreground`
  - 여행 = `Plane` 14 · 일상 = `LayoutGrid` 14
- 클릭 시 이동: 여행 → `/travel`(진행 중 여행 있으면 그 보드), 일상 → `/home`. 모바일은 시트가 닫힌다.

**NAV_ITEMS 분기** — `pathname.startsWith("/travel")`이면 여행 목록, 아니면 기존 일상 목록.

| 워크스페이스 | 항목 (icon) |
|---|---|
| 일상 | 홈(Home) · 학습 자료(BookOpen) · 노트(FileText) · 일상기록(Camera) · 복습(CheckSquare, 배지) · 플래너(CalendarDays) · 연동 설정(Settings) |
| 여행 | 홈(Home) · 여행 목록(Plane) · 일정 보드(CalendarDays) · 도구(Wrench) · 설정(Settings) |

항목 스타일은 기존 그대로: `h-9 rounded-md px-3 text-sm font-medium`, 활성 `bg-primary/10 text-primary`, 비활성 `text-foreground/70 hover:bg-muted hover:text-foreground`. 여행의 `activePaths` — 일정 보드는 `/travel/trips/:id/board|map`과 상세(`/travel/activities/:id`)까지 활성으로 본다.

---

## 2. 화면

### 2.0 로그인 (`/login`) — 변경 최소

기존 화면 그대로. `navigate("/select")`만 바뀐다. (Card `w-full max-w-[360px]`, CardHeader `text-center` + `Logo size={32}`, Label `text-xs`, Input, Button `mt-1 w-full`)

### 2.1 페이지 선택 (`/select`) — 신규

- 자체 헤더(AppLayout 헤더와 동일 마크업: Logo 22 + 테마 토글 + 로그아웃). **사이드바 없음.**
- 본문: `flex-1 grid place-items-center px-4 pt-8 pb-16` → `w-full max-w-[680px] flex flex-col gap-6`
- 제목 `text-title font-semibold` "어디로 갈까요" + 설명 `text-sm text-muted-foreground` "사이드바 맨 위에서 언제든 바꿀 수 있어요."
- 카드 2개: `flex flex-wrap gap-4`, 각 `flex-1 basis-[260px]`
  - `Card`를 버튼으로: `rounded-xl bg-card p-5 ring-1 ring-foreground/10 text-left flex flex-col gap-3.5`
  - hover: `ring-primary` + `-translate-y-px` (transition 150ms)
  - 상단 행: 아이콘 타일 `size-10 rounded-lg grid place-items-center` (여행 `bg-accent text-accent-foreground` + `Plane` 20 / 일상 `bg-muted` + `LayoutGrid` 20) + 우측 `Badge variant=secondary`
  - 제목 `text-heading font-medium` / 설명 `text-[13px] text-muted-foreground` / 하단 메타 `text-[13px]` + 아이콘 14

| 카드 | 배지 | 설명 | 메타 |
|---|---|---|---|
| 여행 | `D-78` (다음 여행 D-day, 진행 중이면 `진행 중`) | 일정 보드, 지도, 알림, 환율·날씨 | `CalendarDays` + "도쿄 3박 4일 · 10.24 – 10.27" |
| 일상 | `복습 3` (미완료 복습 건수) | 학습 자료, 노트, 일상기록, 복습, 플래너 | `Camera` + "어제 기록 2개 · 오늘 루틴 5개" |

> 배지·메타는 **실데이터**다. 여행은 `GET /api/travel/summary`, 일상은 `useReviewSummary().counts.now` + 오늘 루틴 수. 데이터가 없으면 배지 없이 "여행 만들기" 문구, 메타 줄은 **숨긴다**(더미 텍스트 금지).
> 여행 카드를 누르면 진행 중 여행이 있을 때 `/travel/trips/:id/board`, 없으면 `/travel`(§1.9).

### 2.2 S-01 여행 홈 (`/travel`)

- `max-w-[720px] flex flex-col gap-6`
- `PageHeader title="여행" description="진행 중인 여행이 없어요. 다음 여행까지 78일."` (진행 중이면 description에 진행 중 여행 제목)
- **다음 여행 Card**
  - Header: `Badge variant=info`(예정)/`success`(진행 중), 제목 `text-heading font-medium`, `text-sm text-muted-foreground` "10월 24일 – 10월 27일 · 일정 13개"
  - 우측: D-day `text-display font-semibold tabular-nums text-primary` + `text-caption text-muted-foreground` "Asia/Tokyo · JPY"
  - Content: 일자 칩 가로 스크롤 — `min-w-[84px] rounded-lg border px-2.5 py-2`, 1행 `text-caption text-muted-foreground` "1일차 · 금", 2행 아이콘 13 + `15/8°`. 예보 범위 밖이면 `예보 밖`
  - Footer: `Button`(CalendarDays) "일정 보드 열기" + `Button variant=outline`(Plus) "여행 만들기"
- **최근 완료**: `text-caption font-semibold text-muted-foreground` "최근 완료" + 카드 행(제목 `text-[15px]`, 메타 `text-[13px]`, 우측 `ChevronRight` 16) → 완료 여행 보드(기록 모드)
- **여행 없음**: `EmptyState` + "여행 만들기" 단일 버튼

### 2.3 S-02 여행 목록 (`/travel/trips`)

- `PageHeader title="여행 목록" actions={<Button><Plus/>여행 만들기</Button>}`
- 탭: `Tabs` (`예정`/`진행 중`/`완료`) — 각 라벨 뒤 건수 `opacity-60 tabular-nums`
- 정렬 안내 `text-caption text-muted-foreground`: 예정·진행 중 "시작일 오름차순", 완료 "종료일 내림차순"
- 카드 행: `rounded-xl bg-card p-4 ring-1 ring-foreground/10`, 제목 `text-[15px] font-medium`, 메타 한 줄 `text-[13px] text-muted-foreground` = `"{목적지} · {기간} · 일정 {n}개"` (**한 문자열로 만들어 "6 / 개" 줄바꿈 방지**), 우측 `ChevronRight`
- 빈 탭: `EmptyState` + "여행 만들기"

### 2.4 S-03 여행 생성·수정 (`/travel/trips/new`, `/…/edit`)

`max-w-[520px]`, 헤더는 `Button ghost icon-sm`(ArrowLeft) + `text-heading font-semibold`. 입력 순서는 명세 고정: **목적지 → 제목 → 기간 → 자동 지정 확인**

1. **목적지 도시** `FormField` — `Search` 16 + `Input`을 `flex items-center gap-2`로 나란히(아이콘을 input 안에 겹치지 않게). 입력 시 추천 목록 `rounded-lg border bg-popover`, 항목 `px-3 py-2.5 text-sm hover:bg-accent` + `MapPin` 14
2. **제목** `Input` — placeholder = 선택한 목적지 이름(미입력 시 목적지 이름으로 저장)
3. **시작일 / 종료일** `Input type="date"` 2개 `flex gap-3` (각 `flex-1`)
4. 목적지 선택 후 `Alert variant="info"` + `Info` 16 — 제목 "타임존과 통화가 자동 지정됐어요", 설명 "Asia/Tokyo · JPY — 여행 중에는 이 타임존의 벽시계 시각으로 일정이 표시됩니다."
5. **기본 알림 시점** `Select` (5/10/15/30분 전, 1시간 전 — 기본 15)
6. 하단 우측: `Button ghost` 취소 + `Button` 만들기

**기간 단축 확인** — 종료일을 앞으로 당기면 `ConfirmDialog`
- title "기간을 줄이면 일정이 이동합니다" / description "잘리는 날짜의 일정 {n}개가 미배정 보관함으로 이동합니다." / confirmLabel "이동하고 저장" (**destructive 아님** — 일정은 사라지지 않는다)

> **1단계 대체 UI**: 목적지 검색(Places)이 2단계이므로, 1단계에서는 1번을 `Input`(도시명 직접 입력) + 타임존·통화 `Select`로 둔다. 화면 순서와 4번 Alert는 그대로 유지하고, 2단계에서 입력 수단만 검색으로 교체한다.

### 2.5 S-04 일정 보드 (`/travel/trips/:id/board`) — 주 화면

`max-w-[720px] flex flex-col gap-3`

**헤더**
- 좌: `ArrowLeft` ghost icon-sm + (제목 `text-heading font-semibold truncate`, 아래 `text-caption text-muted-foreground` `현지 09:42 · Asia/Tokyo`)
  - 기기 타임존과 여행 타임존의 **오프셋이 0이면 둘째 줄을 숨긴다**
  - 완료 여행(기록 모드)이면 `기록 모드 · Asia/Tokyo`
- 우: ghost icon-sm 3개 — `Map` 16(지도 토글, 오프라인 시 disabled) · `Wrench` 16(도구) · `MoreVertical` 16(`Menu` 트리거 — 여행 수정 / 알림 설정 / 여행 삭제(destructive))

**오프라인 배너** (헤더 바로 아래): `flex items-center gap-2 rounded-lg bg-muted px-3 py-2 text-[13px] text-muted-foreground` + `WifiOff` 14 + "오프라인 · 일정 조회만 가능합니다"

**날짜 탭** — `flex gap-1.5 overflow-x-auto`
- 칩: `min-w-[78px] rounded-lg px-2.5 py-2 flex flex-col gap-0.5 items-start`
  - 활성 `bg-accent text-accent-foreground border border-primary` / 비활성 `bg-card border border-border`
  - 1행 `text-[13px] font-semibold` (보관함 칩은 앞에 `Archive` 13)
  - 2행 `text-[11px] text-muted-foreground` = `10.24 금` (보관함은 `3개`)
  - 3행 `text-[11px] tabular-nums` 날씨 아이콘 12 + `15/8°`
    - **강수확률 60% 이상이면 아이콘을 `Umbrella`로 바꾸고 `text-warning`**
    - 예보 없으면 3행 비움
- 진행 중 여행은 오늘 탭이 기본 선택. **마지막 탭은 항상 보관함**

**일정 행** — `grid grid-cols-[52px_1fr_auto] items-start gap-2 rounded-lg px-2 py-2.5 hover:bg-muted`
- 시각 `text-sm tabular-nums pt-px`, 없으면 `──` + `text-muted-foreground`
- 본문: 제목 `text-[15px] leading-[1.4]`, 장소 있으면 아래 `text-xs text-muted-foreground` + `MapPin` 11
- 우측: 알림 설정 시 `Bell` 14 `text-primary`, 기록 있으면 `Star` 14 muted, 그리고 액션 `Button ghost icon-sm` — `Archive` 15(보관함으로) / `Trash2` 15(삭제)
  - 모바일 스와이프(좌=삭제, 우=보관함)와 **같은 동작**을 데스크톱에 노출한 것. 터치에서는 스와이프도 함께 지원
  - 오프라인이면 액션 숨김

**이동 시간 행** — 장소가 있는 **연속된 두 일정 사이에만**. `ml-[52px] flex items-center gap-1.5 rounded-md px-2 py-0.5 text-xs text-muted-foreground hover:bg-muted`
- `Footprints`/`Car` 13 + `12분` + `ChevronRight` 12
- 직선거리 1.5km 이하 도보, 초과 자동차 / 계산 실패 시 `약 N.Nkm`
- 오프라인이면 캐시값 `opacity-60`, 클릭 비활성
- 사이에 장소 없는 일정이 끼면 건너뛰고 계산

**추가 버튼** — 리스트 아래 `flex justify-center py-2 pb-6`, `Button variant=outline size=icon-lg` + `Plus` 18. 오프라인·드래그 모드에서는 숨김

**드래그 모드** — 행을 **400ms 길게 누르면** 진입(+ `navigator.vibrate(10)`)
- 진입 시 각 행 우측이 `ChevronUp`/`ChevronDown`/`GripVertical`로 교체
- 드래그 중인 행: `bg-card ring-2 ring-primary shadow-lg scale-[1.01]`
- 하단 안내 바: `rounded-lg border border-dashed border-primary px-3 py-2 text-[13px] text-primary` "드래그 모드 · 순서를 바꾸면 이동시간과 알림을 다시 계산해요" + `Button ghost sm` 완료
- 순서 변경·날짜 이동 후 스낵바 "순서 변경 · 이동시간과 알림을 다시 계산했어요"
- ⚠️ **실기기 터치 검증이 1단계 최대 리스크다.** dnd 라이브러리를 새로 넣기 전에 pointer 이벤트로 먼저 검증한다

**빈 상태** — `EmptyState className="min-h-[30svh]"` + `Button variant=outline`(Search) "장소 검색"
- 일정 없는 날짜: "일정이 없어요" / 빈 보관함: "가고 싶은 곳을 미리 담아두세요"

### 2.6 S-05 지도 뷰 (`/travel/trips/:id/map`)

**구현은 `features/lifelog/flow/FlowMap.tsx`와 같은 방식**(react-leaflet + OSM 타일). 프로토타입의 정적 타일 모자이크는 그림일 뿐이다.

- 헤더: ArrowLeft + (`{n}일차 동선` / `장소가 있는 일정 3개 · 직선 연결`) + 우측 `List` 16(리스트 전환)
- 지도 컨테이너: `w-full aspect-[8/5] rounded-lg border overflow-hidden`
- 마커: `size-[26px] rounded-full bg-primary text-primary-foreground border-2 border-card text-xs font-semibold grid place-items-center` + `shadow`
  - 번호는 **지도 표시 순서 기준 1부터** 다시 매긴다(리스트 순번과 다를 수 있음)
  - 선택된 마커 `scale-125`
  - 핀 색은 `var(--primary)` 토큰
- 연결선: `Polyline` 직선, `stroke var(--primary)`, weight 3, `vector-effect: non-scaling-stroke`
- 자동 줌: `fitBounds`, 여백 10%
- 마커 탭 → 하단 카드: `rounded-xl border bg-card px-3.5 py-3 flex items-center gap-3` — 번호 뱃지 + (시각 `text-xs tabular-nums muted` / 제목 `text-[15px] font-medium` / 주소 `text-xs muted`) + `Button variant=outline size=sm` "일정 열기"
- 오프라인: `EmptyState` + `WifiOff` 24 + "오프라인에서는 지도를 볼 수 없어요." + `Button variant=outline`(List) "리스트로 전환"
- 표시 범위는 **선택한 날짜만**. 타일 attribution `© OpenStreetMap` **필수**(우하단 `text-[10px]`)

### 2.7 S-06 장소 검색 (`/travel/trips/:id/places`)

- 헤더: ArrowLeft + `Search` 16 + `Input` placeholder "도쿄 주변 장소 검색"
- 최근 검색어 5개(쿼리 비었을 때만): 칩 `rounded-full border bg-card px-2.5 py-1 text-[13px]` + `Clock` 12
- 결과 카드(20개): `flex items-center gap-3 rounded-xl border bg-card p-2.5`
  - 사진 `size-16 rounded-lg` — 로딩 전/없음은 `bg-muted` + `ImageIcon` 18 (`FlowTimeline`과 같은 패턴)
  - 이름 `text-[15px] font-medium` (+ 이전 여행 평점 4 이상이면 `Badge variant=warning` + `Star` 11 "좋았던 곳")
  - `text-xs muted`: `{카테고리} · ★ {평점}` / 주소 `truncate`
  - 우측 `Button variant=outline size=sm` "담기" → **날짜 선택 시트**
- 결과 없음: `EmptyState` "검색 결과가 없어요." + `Button variant=outline`(Pencil) "직접 입력"

### 2.8 S-07 일정 상세·편집 (`/travel/activities/:id`)

`max-w-[560px] flex flex-col gap-5`. 헤더: ArrowLeft + 제목 `truncate` + 우측 `Trash2` 15 ghost icon-sm.

**계획** (섹션 제목 `text-caption font-semibold text-muted-foreground` "계획")
- 제목 `FormField` + `Input`
- 날짜 `Select`(1일차~N일차 + `보관함 (미배정)`) / 시작 시각 `Input type="time"` — `flex gap-3`, 각 `flex-1`
- 장소 블록(장소 있을 때): `rounded-xl border bg-card p-3 flex flex-col gap-2.5`
  - `MapPin` 15 `text-primary` + 이름 `text-[15px] font-medium` / 주소 `text-xs muted` / `Clock` 11 + 영업시간 / `Phone` 11 + 전화번호
  - 지도 미리보기 `h-[120px] rounded-lg` + 중앙 핀 + attribution
  - `Button variant=outline size=sm w-full` + `Navigation` 14 "구글 지도에서 길찾기 (대중교통)"
- 메모 `Textarea rows=3` (최대 1000자) / URL `Input`

**알림** — 시각이 없으면 섹션 전체 `opacity-55` + 컨트롤 disabled + `text-[13px] muted` "시각을 입력하면 알림을 설정할 수 있어요."
- 일정 알림 행: 라벨 `text-sm font-medium` + 보조 `text-xs muted` "시작 15분 전" / 우측 `Select`(시점) + `Switch`. 행 아래 `border-b pb-3`
- 출발 알림 행: 보조 "시작시각 − 이동시간 − 5분" (시각+이전 장소 없으면 "시각과 이전 장소가 필요해요", disabled)

**기록** — **여행 시작일 이후에만 노출** (`border-t pt-5`)
- 평점: `Star` 22 버튼 5개, 채워짐 `text-warning strokeWidth 2.4` / 빈 것 `text-muted-foreground strokeWidth 1.6`, 뒤에 `text-[13px] muted` "4 / 5"
- 메모 `Textarea rows=3` placeholder "이 일정은 어땠나요" (최대 2000자)
- 사진: `grid grid-cols-4 gap-1.5`, 각 `aspect-square rounded-lg bg-muted` 썸네일, 마지막에 추가 버튼 `border border-dashed` + `Plus` 16 + `{n}/10`
  - 탭 → 전체화면 뷰어: `fixed inset-0 z-[80] bg-black/92`, 닫기/좌우 버튼 `size-9 rounded-full bg-white/12`, 하단 `1 / 3` 카운터, 좌우 스와이프
  - 업로드: 파일 선택기로만, 최대 10장·15MB, JPEG/PNG/WebP/HEIC, **EXIF 제거**, 썸네일 생성, **실패한 파일만 표시 + 재시도**
- 오프라인: 기록 영역 비활성 + `text-xs muted` "연결 후 업로드 가능"

### 2.9 S-08 도구 (`/travel/tools`)

`Card` 3개.

**환율** — 헤더 "환율"(`text-heading font-medium`) + 오프라인 시 `Badge variant=secondary` "최신 아님"
- JPY / KRW 양방향 `Input` (`inputmode="numeric"`, 천단위 콤마, 통화 변경 가능) 사이에 `ArrowRightLeft` 16
- 프리셋 칩 `rounded-full border px-3 py-1 text-[13px] tabular-nums`: `¥1,000` `¥5,000` `¥10,000`
- 하단 `text-xs muted`: "ECB 기준 · 2026-08-07 · 실제 결제 환율과 다를 수 있습니다" (오프라인이면 기준일 회색 + "(오프라인 캐시)")

**날씨**
- 일자 행: `w-[74px] text-[13px]` 날짜 + 아이콘 16 + `15° / 8°` + 우측 강수확률 `text-xs tabular-nums`
  - **60% 이상이면 아이콘 `Umbrella` + 행의 아이콘·확률 `text-warning`**
  - 선택 행 `bg-muted`
- 시간대별: `border-t pt-2.5 flex gap-1.5 overflow-x-auto`, 항목 `min-w-[52px]` (시각 `text-[11px] muted` / 아이콘 15 / `14°`)
- 예보 범위 밖이면 `text-[13px] muted` "예보 범위 밖"
- 하단 출처 `text-xs muted` "Open-Meteo · CC BY 4.0" (**필수**)

**번역** — 설명 `text-[13px] muted` "한국어 → 일본어로 구글 번역을 엽니다. 앱이 없으면 웹으로 열려요." + `Button variant=outline` + `Languages` 16 "구글 번역 열기" → `https://translate.google.com/?sl=ko&tl={목적지 언어}`

### 2.10 S-09 설정 (`/travel/settings`)

섹션 3개, 각 제목 `text-caption font-semibold text-muted-foreground`, 섹션 사이 `border-t pt-5`.

- **알림**: 권한 행(라벨 + 보조 "서버 푸시로 일정·출발 알림을 보냅니다" / 우측 `Badge` `success`=허용됨 · `warning`=요청 필요 + `Button variant=outline size=sm` "권한 요청") · 기본 알림 시점 `Select` · 아침 요약 알림 `Switch`(보조 "여행 기간 중 매일 현지 08:00")
- **오프라인**: 저장된 데이터 "진행 중 · 예정 여행 24.6MB" + `Button variant=outline size=sm` "초기화" → `ConfirmDialog`(destructive, "오프라인 데이터를 초기화할까요")
- **정보**: 앱 버전, "날씨 Open-Meteo (CC BY 4.0) · 환율 ECB · 장소 Google Places · 지도 © OpenStreetMap"

---

## 3. 인터랙션

| 트리거 | 동작 |
|---|---|
| 로그인 성공 | `/select`로 **replace** 이동 |
| 선택 화면 여행 카드 | 진행 중 여행 있으면 보드, 없으면 `/travel` |
| 사이드바 스위처 | 워크스페이스 전환(모바일은 시트 닫힘) |
| 일정 행 탭 | 상세로 이동 (드래그 모드에서는 이동 없음) |
| 행 400ms 롱프레스 | 드래그 모드 + 햅틱 |
| 순서 변경 / 날짜 이동 | 이동시간 재조회 → 알림 재예약 → 스낵바 |
| 좌 스와이프 / `Trash2` | 삭제 + **5초 실행취소 스낵바** |
| 우 스와이프 / `Archive` | 보관함으로 이동(실행취소 동일) |
| 이동시간 행 탭 | 이동수단 시트 (도보 / 자동차 / 구글 지도에서 길찾기 — 딥링크는 **항상 대중교통**, 좌표 전달) |
| ＋ 탭 | 추가 시트 (장소 검색 / 직접 입력 / 보관함에서 가져오기) |
| 담기 | 날짜 선택 시트 (1일차~N일차 / 보관함) |
| 알림 탭(푸시) | 해당 일정 상세로 이동 |
| 오프라인 진입 | 편집 UI 전부 비활성 + 배너, 온라인 복귀 시 즉시 해제 |

**모션** — 시트 `translateY(100%)→0` 180ms ease-out, 스크림/오버레이 fade 150ms, 스낵바 fade+`translateY(10px)` 200ms, 시트 상단 핸들 `w-9 h-1 rounded-full bg-border`. **이 이상의 커스텀 모션은 없다.**

## 4. 상태 관리

기존 스택 그대로 — 서버 상태는 TanStack Query(`features/travel/queryKeys.ts` 신설), 화면 로컬 상태만 `useState`.

- **URL이 소유**: 선택 날짜(`?day=`), 보드/지도 모드(경로), 도구 탭(`?tab=`)
- **컴포넌트 로컬**: 시트 open, 드래그 모드/드래그 중 id, 스낵바(실행취소 payload + 5초 타이머), 사진 뷰어 인덱스, 환율 입력값
- **낙관적 업데이트**: 순서 변경·삭제·보관함 이동은 낙관적 반영 + 실패 시 롤백. 실행취소는 **서버 반영 전 취소**가 우선(요청 자체를 보류)

## 5. 디자인 토큰 (신규 없음)

| 용도 | 토큰 / 클래스 | 값(라이트) |
|---|---|---|
| 브랜드·주요 액션·포커스 | `--primary` = `--brand` = `--ring` | `oklch(0.55 0.22 297.5)` (다크 `0.58`) |
| 배경 / 카드 / 뮤티드 | `--background` `--card` `--muted` | `oklch(0.985 0 0)` / `oklch(1 0 0)` / `oklch(0.97 0 0)` |
| 본문 / 보조 텍스트 | `--foreground` `--muted-foreground` | `oklch(0.12 0 0)` / `oklch(0.45 0 0)` |
| 강조 표면(선택 탭) | `--accent` / `--accent-foreground` | `oklch(0.95 0.03 297.5)` / `oklch(0.3 0.12 297.5)` |
| 경고(강수 60%↑, 평점 별) | `--warning` | `oklch(0.75 0.15 75)` |
| 정보 / 성공 / 위험 | `--info` `--success` `--destructive` | `oklch(0.58 0.15 250)` / `oklch(0.6 0.15 150)` / `oklch(0.577 0.245 27.325)` |
| 경계선 | `--border` `--input` | `oklch(0.925 0 0)` |
| 반경 | `--radius` 0.5rem → `rounded-md` 6.4 / `rounded-lg` 8 / `rounded-xl` 11.2 | |
| 타이포 | `text-display` 36 · `text-title` 24 · `text-heading` 18 · `text-body` 15 · `text-label` 14 · `text-caption` 12 | |
| 폰트 | Pretendard Variable | `--font-sans` |

다크 모드는 루트 `.dark` 클래스 — 기존 `shared/lib/theme.ts` 그대로.

## 6. 신규 컴포넌트

| 컴포넌트 | 위치 | 비고 |
|---|---|---|
| `bottom-sheet.tsx` | `components/ui/` | base-ui `Dialog` + 하단 정렬. `AddSheet`/`TransportSheet`/`DatePickSheet` 공유 |
| Toaster 실행취소 확장 | `components/Toaster.tsx`, `shared/lib/toast.ts` | 액션 버튼 + 5초 타이머 지원 |

## 7. 아이콘

`lucide-react`에서 — `Home BookOpen FileText Camera CheckSquare CalendarDays Settings Menu Sun Moon LogOut Plus Layers MapPin MoreHorizontal MoreVertical ArrowLeft ArrowRightLeft ChevronRight ChevronLeft ChevronUp ChevronDown Bell Footprints Car X Search Star Clock Wrench Umbrella Cloud CloudRain WifiOff Map List Archive Navigation Trash2 Pencil GripVertical ImageIcon Languages Plane LayoutGrid Info Phone`

## 8. 데모 데이터 주의

프로토타입의 숫자·문장은 명세 예시를 채운 **데모**다. 실데이터로 대체할 것 — 환율 9.42 KRW/JPY, D-78, 도쿄 3박 4일 13개 일정, 오사카 완료 여행, 날씨 15/8°·강수 70%, 오프라인 저장 24.6MB, 앱 버전 0.1.0.
