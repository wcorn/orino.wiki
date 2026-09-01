# 화면 설계: 가계부 (Ledger)

> [확정 명세](Ledger-Spec) · [유스케이스](Ledger-Usecase) · [API](Ledger-API-Spec) · [결정 기록](Ledger-Open-Items)
>
> **2026-08-28 디자인 핸드오프(`design_handoff_ledger`)를 흡수했다.** 화면 14개(워크스페이스 선택 + 여행/일상/링크 홈 + 가계부 11개) + 모달 2개가 hifi로 왔고, 색·타이포·간격·반경은 전부 `fe/src/index.css`와 `components/ui/*`에서 읽어온 실제 값이다. **새로 추가할 토큰은 없다.**
> 핸드오프가 인용한 `PRD §N`의 대응은 [확정 명세 §0](Ledger-Spec)에 있다.

## 0. 핸드오프를 그대로 옮기지 않는 것

- 프로토타입은 스트리밍 프리뷰 제약으로 **인라인 스타일**과 **`<l-icon>` 커스텀 엘리먼트**를 쓴다. 구현은 **Tailwind 유틸리티 + `lucide-react`** 다 (`receipt-text` → `ReceiptText`)
- `Alert`만 프로토타입에서 손으로 조립했다 — `alert.tsx`가 아이콘 열을 `has-[>svg]`로 잡는데 커스텀 엘리먼트는 직계 `svg`가 아니라 열이 무너졌다. **구현에서는 `<Alert>`+`<AlertTitle>`+`<AlertDescription>`에 lucide 아이콘을 직계 자식으로 넣으면 된다**
- `_ds/` 번들은 값 확인용이다. 진실은 레포의 `index.css`다

## 1. 표기 규칙 — 이 모듈 전용

| 항목 | 규칙 |
|---|---|
| 금액 | **전부 `tabular-nums`.** 원 단위, 천 단위 콤마 |
| 음수 | **U+2212(−).** 하이픈(-) 아님 |
| 수입 | `text-success` + `+` 접두 |
| 지출 | **기본 `text-foreground`.** 전부 빨갛게 칠하지 않는다 |
| 부채·초과·미납 | `text-destructive` |
| 상태색 | `success · warning · info · destructive` **시맨틱 토큰만.** 임의 green/amber/red 금지 |
| 차트 다단 색 | `color-mix(in oklab, var(--primary) N%, var(--muted))` **모노크롬 primary 램프.** 새 hue를 만들지 않는다 |
| 캘린더 요일 | 일요일·공휴일 `--destructive`, 토요일 `--info` (도메인 색 예외) |
| 큰 금액 | `text-[28px]/[1.1] tracking-[-0.02em]` (2축 요약·청구서 합계) · `text-[32px]/[1.1]` (자산 상세 잔액) |
| fr 트랙 | **`minmax(0,1fr)`을 쓴다.** 그냥 `1fr`이면 자식의 `min-content`가 트랙을 밀어 컬럼이 무너진다(프로토타입에서 실제로 겪은 버그) |

> ⚠️ **`--warning-foreground`는 `--warning` 배경 위에서만 쓴다**(Badge 페어링). `bg-warning/10` 틴트 위 텍스트 색으로 쓰면 다크모드에서 대비가 1:1까지 떨어져 사실상 안 보인다. 본문은 `text-foreground`, 아이콘은 `text-warning`.

## 2. 진입 동선 (기존 파일 수정)

### 2.1 `/select` — 4카드

`WorkspaceSelectPage.tsx`

- 컨테이너 `max-w-[680px]` → **`max-w-[880px]`**. 근거는 파일 안 주석 그대로다: `basis-[200px]` 카드 4장 + `gap-4` 3개 = **848px**
- 4번째 카드: 제목 `가계부` / 설명 `내역, 카드 청구서, 정기 항목, 예산` / 아이콘 `Wallet`
- **아이콘 톤은 `bg-muted`다.** 브랜드 톤(`bg-accent`)은 여행 전용이다 — 가계부는 일상·링크와 같은 중립 톤
- 배지: 미납이 있으면 `미납 N` (`destructive`) → **`WorkspaceCard`의 `badgeVariant` 유니온에 `"destructive"`를 추가해야 한다**(현재 `"secondary" | "success"`)
- 메타: `이번 달 예상 1,420,000 · 월말 438,000`. **요약을 못 받았으면 줄 자체를 그리지 않는다** — `0`과 「모른다」는 다르다(파일의 기존 규칙)
- 카드 설명·메타에 **`word-break: keep-all`** 을 넣는다. 200px 폭에서 한글이 단어 중간에 잘린다("예 / 산")

### 2.2 사이드바 스위처 — 세그먼트 → 드롭다운

`Sidebar.tsx`. **224px 폭에 4칸을 넣으면 아이콘과 라벨이 눌린다**(3칸에서 이미 gap을 6→5px로 줄인 주석이 있다).

- 트리거: `flex w-full items-center gap-2 h-9 rounded-lg bg-muted pl-2.5 pr-2 text-[13px] font-medium` + 현재 워크스페이스 아이콘·라벨 + `ChevronsUpDown`(size-3.5). `aria-haspopup`/`aria-expanded`는 base-ui가 붙인다
- **트리거의 접근성 이름이 「지금 어디인지」를 말한다**: `워크스페이스 전환 — 현재 가계부`. 세그먼트 시절의 `aria-current`는 버튼이 하나로 줄면서 사라졌다 — 라벨만 읽으면 그게 현재 위치인지 이동 대상인지 알 수 없다
- 팝오버는 기존 `ui/menu.tsx`를 쓴다. 항목 4개 + 구분선 + 「선택 화면으로」(`/select`). 현재 워크스페이스에 `Check`(size-3.5)
  - `Menu`에 `align`·`popupClassName` 선택 prop과 `MenuSeparator`가 더해졌다(기본값 유지 — 기존 사용처는 그대로). 팝업 폭 `w-52`는 사이드바 `w-56`에서 패딩 `p-2`를 뺀 값이라 트리거와 정확히 맞는다
- 판정은 **경로 하나로만**: `isLedgerWorkspace(pathname)` = `/ledger` 또는 `/ledger/` 시작
- `goToLedger()`는 기존 `goToTravel/goToDaily/goToLinks`와 같은 형태

**`LEDGER_NAV_ITEMS`** — 스타일은 기존 nav와 **100% 동일**(`h-9 rounded-md px-3 text-sm`, active `bg-primary/10 text-primary`, 아이콘 `size-4`).

| 라벨 | 경로 | 아이콘 | 우측 |
|---|---|---|---|
| 홈 | `/ledger` | `Home` | — (`end` 필요) |
| 내역 | `/ledger/transactions` | `ReceiptText` | 미분류 건수 (`text-xs tabular-nums opacity-70`) |
| 예정 | `/ledger/upcoming` | `CalendarClock` | **미납 건수 — `bg-destructive text-white` 원형 배지**. 복습 배지(`bg-primary`)와 같은 형태, 색만 다르다 |
| 자산 | `/ledger/assets` | `Wallet` | — (`activePaths`로 `/assets/:id` 대표) |
| 카드 청구서 | `/ledger/cards` | `CreditCard` | — (`matchPath`로 `/cards/\d+/statements` 판정) |
| 정기 항목 | `/ledger/recurring` | `Repeat` | 항목 수 |
| 예산 | `/ledger/budget` | `Target` | — |
| 통계 | `/ledger/stats` | `ChartColumn` | — |
| 가져오기 | `/ledger/import` | `Upload` | — |
| 설정 | `/ledger/settings` | `Settings` | — |

> **이 두 파일은 여행·일상·링크가 모두 지나간다.** 한 PR로 묶어 통째로 되돌릴 수 있게 두고, 가계부 화면 구현과 섞지 않는다 → [D-10](Ledger-Open-Items)

## 3. 라우트

`router.tsx`의 `<PrivateRoute>` → `<AppLayout>` 안, 기존 `/travel`·`/links` 블록과 같은 방식(`lazy()` + `<Suspense fallback={<RouteFallback />}>`). `routeImports.ts`에 `importLedger*` 추가. 아직 없는 하위 경로는 `<Route path="/ledger/*" element={<Navigate to="/ledger" replace />} />`로 받는다(여행 선례).

> ⚠️ **폴백만 두면 안 된다 — `/ledger` 자체에 착지점이 있어야 한다.** React Router의 splat은 부모 경로 자신도 잡으므로(`/ledger/*`가 `/ledger`에 매칭), `/ledger` 라우트가 없으면 **같은 경로로 되돌리는 리다이렉트가 반복된다**. 여행에는 `/travel`(`TravelHomePage`)이 이미 있어 드러나지 않았다.
> 그래서 진입 동선(#1258)에서 `/ledger` 껍데기(`LedgerDashboardPage`)를 함께 세웠다 — 링크 진입 동선(#1250)이 `LinkListPage` 껍데기를 세운 것과 같은 처리다. 본문은 #1259~#1261에서 이 자리에 붙는다.

| 화면 | 경로 | 슬라이스 |
|---|---|---|
| 대시보드 | `/ledger` | v1 (2축 요약은 v1.5) |
| 내역 | `/ledger/transactions` | v1 (통합 타임라인 v1.5) |
| 예정 | `/ledger/upcoming` | v1.5 |
| 자산 | `/ledger/assets` | v1 |
| 자산 상세 | `/ledger/assets/:id` | v1 |
| **카드 목록** | `/ledger/cards` | v1.5 — **PRD에 없던 경로. 사이드바가 가리킬 곳이 필요하다**([D-11](Ledger-Open-Items)) |
| 카드 청구서 | `/ledger/cards/:id/statements` | v1.5 |
| 정기 항목 | `/ledger/recurring` | v1.5 |
| 예산 | `/ledger/budget` | v1.5 |
| 통계 | `/ledger/stats` | v1 (자산별 v1.5 · 관점 v2) |
| 가져오기 | `/ledger/import` | v2 |
| 설정 | `/ledger/settings` | v1 (자동 분류·관점 v2) |
| 거래 입력 | 모달 — 어디서든 `N` | v1 |

## 4. 대시보드 `/ledger`

`flex flex-col gap-6`.

**a. PageHeader** — `가계부` / `2026년 8월 · 월 시작일 1일 · 오늘 8월 28일` / actions `내역 보기`(outline) + `입력 N`

**b. 미납 경고** — `<Alert variant="destructive">` + `TriangleAlert`
「미납 1건 — 실손보험 42,300원이 8월 2일에 빠지지 않았어요」 / 「확정(실제 출금일로 이동)하거나 건너뛰기로 정리해야 사라집니다. 무시할 수 없어요.」
액션 `확정`(outline) `건너뛰기`(ghost)

> ★ **dismiss 버튼을 만들지 마라.** 눈에 거슬리는 게 목적이다([확정 명세 §6.4](Ledger-Spec)).

**c. 2축 요약 — 이 모듈에서 가장 중요한 블록** (`grid md:grid-cols-2 gap-4`)

*좌 「이번 달 소비」* (캡션 `쓴 날 기준 · 카드 대금 제외`)

| 행 | 값 |
|---|---|
| 이미 쓴 돈 | 1,240,000 |
| 앞으로 쓸 돈 | 180,000 (값도 muted, 라벨 옆 `예정 지출 6건`) |
| — 구분선 — | |
| 이번 달 예상 | **1,420,000** / 1,500,000 |

**2단 예산 게이지**: `flex h-2.5 rounded-full bg-muted` 안에 확정분 `w-[82.7%] bg-primary` + 예정분 `w-[12%] bg-[color-mix(in_oklab,var(--primary)_32%,var(--muted))]`. legend `● 확정 83%` `● 예정 12%` + 우측 `남은 예산 80,000`.

*우 「통장에서 나갈 돈」* (캡션 `출금 시점 기준 · 이체 포함`)
`남은 예정 출금 1,062,000` → 들여쓴 내역(`border-l-2 pl-2.5`) `카드 대금 9/14 842,000` / `자동이체 3건 220,000` → 구분선 → `월말 예상 잔액` **438,000**
각주: `현재 급여통장 1,500,000 − 남은 예정 출금 1,062,000. 예정 거래는 잔액을 바꾸지 않습니다.`

> **두 카드를 섞지 마라.** 다른 질문에 답한다([확정 명세 §8.2](Ledger-Spec)).

**d. 하단 2열** (`grid md:grid-cols-[1.35fr_1fr] gap-4 items-start`)

*좌 「다가오는 결제」* — D-day 순 5건. 행 `grid-cols-[56px_minmax(0,1fr)_auto]`. 1열 `D-3`/`8/31`, 2열 이름 + 부제(`구독 · 신한 Deep Dream`), 3열 금액. **이체 성격(카드 대금·정기 송금)에는 `<Badge variant="outline">이체</Badge>`**

*우 카드 4장*
1. **자산 요약 — 3줄.** 총자산 6,410,300 / 부채 −1,700,500(`destructive`) / 순자산 **4,709,800**. 각주 `카드 미결제 1,160,500 + 할부 잔여 540,000을 부채로 반영합니다.` **순자산만 크게 보여주지 않는다**
2. 이번 달 수입 3,850,000 (`text-success`)
3. **정리할 것** — `미분류 3건`(secondary) / `미납 1건`(destructive)
4. 빠른 입력 칩 3개 — `출근 커피 4,500` `점심 9,000` `지하철 1,550`

> **v1에서는 b·c·d-좌가 비어 있다.** 예정 거래가 v1.5이기 때문이다. 알고 만든다([확정 명세 §15.1](Ledger-Spec) · [D-7](Ledger-Open-Items)).

## 5. 내역 `/ledger/transactions`

**핵심: 오늘 기준선 하나를 두고 과거와 예정이 한 스크롤로 이어진다. 절대 두 목록으로 나누지 않는다.**

- **툴바**: 월 네비게이터(`ChevronLeft` / `2026년 8월` / `ChevronRight`) · `<Tabs>` 리스트/캘린더 · 필터 칩 `전체 · 확정만 · 예정만`(`aria-pressed`, **`LinkListPage.tsx`의 `STATUS_CHIPS` 패턴 그대로**) · 검색 `<Input className="pl-7">`
- **월 합계 바**: `rounded-lg bg-muted px-4 py-3 tabular-nums` — `수입 3,850,000`(success) · `지출 1,240,000` · `이체 168,000` · `예정 지출 180,000 · 6건`(muted)
- **날짜 그룹 헤더**: `bg-muted px-4 py-2.5 text-[13px]` — 좌 `8월 25일 화`, 우 `+3,850,000 · −68,000`
- **확정 행**: `grid-cols-[minmax(0,1fr)_132px_108px]` — 이름(+배지) / `카테고리 · 자산` / 금액. 배지 `자동`(outline) · `이체`(outline) · `미분류`(warning)
- **오늘 기준선**: `border-y bg-[color-mix(in_oklab,var(--primary)_5%,var(--card))]`, 양쪽 `h-px`, 가운데 `text-primary text-caption font-semibold tracking-[0.04em]` + `ArrowDown` = **`오늘 · 아래는 예정`**
- **예정 행**: `bg-muted` + 이름/금액 `text-muted-foreground` + `<Badge variant="secondary">예정</Badge>` + D-day. `grid-cols-[60px_minmax(0,1fr)_132px_108px]`. 직접 예약 건은 `<Badge variant="outline">직접 예약</Badge>`. **hover 시 인라인 액션** `금액 수정` `건너뛰기` `날짜 변경` (`opacity-0 → 1`)
- **필터 동작**: `확정만`은 기준선과 예정을 숨기고, `예정만`은 확정 그룹과 기준선을 숨긴다. **기준선은 `전체`일 때만 그린다**
- 기본 범위 **이번 달 말까지 + 다음 30일**, 푸터 `더 보기 — 최대 12개월`

**캘린더 뷰** — 7열, `grid-auto-rows: minmax(84px,auto)`. 요일 헤더 일=`text-destructive`, 토=`text-info`. 오늘 `shadow-[inset_0_0_0_2px_var(--primary)]`. **과거는 실제 지출, 미래는 예정을 연하게**(`예정 55,000`). 25일 급여와 14일 카드 대금 뭉텅이가 달력만 봐도 보여야 한다. 미납 칩은 `bg-warning text-warning-foreground`.

## 6. 예정 `/ledger/upcoming`

- 미납 `<Alert variant="destructive">` + 액션 `실제 출금일로` `건너뛰기`
- 스탯 4장 (`grid-cols-[repeat(auto-fit,minmax(180px,1fr))]`): 예정 출금(30일) **1,159,300** / 예정 수입 **3,850,000**(success) / 최저 예상 잔액 **340,700** / 예정 건수 **14**
- **예상 잔액 곡선**(v2) — SVG line + gradient fill(`--primary` 0.22→0). 9/14 카드 대금에서 꺾이고 9/25 급여에서 튀어오른다. 최저점 `--warning` 마커
- 최저점 `<Alert variant="warning">`: 「9월 25일 잔액이 340,700까지 내려갑니다」
- 종류 필터 칩 `전체 14 · 정기 9 · 직접 예약 2 · 카드 대금 2 · 할부 1`
- 타임라인 — 월 그룹 + `grid-cols-[72px_minmax(0,1fr)_150px_116px_132px]`, 5열은 hover 인라인 액션(직접 예약은 `정기로`, 카드 대금은 `청구서`)

## 7. 자산 `/ledger/assets` · `/ledger/assets/:id`

- 헤더 버튼은 **`자산 추가`**다. 거래 입력은 `N`이 어느 화면에서든 열기 때문에, 이 화면의 버튼은 **여기서만 할 수 있는 일**을 맡는다(#1312)
- 상단 2열: **자산 요약 3줄 + 부채 브레이크다운** / **순자산 추이** area chart
- **자산 그룹** — 기본 축은 은행/카드사. 헤더 `bg-muted` + `ChevronDown` + 기관 아이콘(`Landmark`/`CreditCard`/`Banknote`) + 그룹 합계. 행 전체가 상세로 가는 `<button>`
- 체크카드는 `잔액 없음`(muted), 신용카드는 `−842,000`(`destructive`)
- **포인트·마일리지**(v2)는 자산 목록에 섞지 않고 별도 섹션 — `총자산·순자산·통계 어디에도 포함하지 않습니다`
- **숨긴 자산**은 `opacity-60` + `<Badge variant="outline">해지</Badge>` + `과거 내역은 그대로 보존됩니다`

**상세**: 잔액 `text-[32px]/[1.1]` + `<Tabs>` 일/월/연 + 추이 차트 / 우측 **이 자산의 카테고리 분포**(막대 4개, primary 램프) / 하단 내역의 **마지막 열이 running balance**. 각주 `카드 대금 이체는 지출이 아니라 분포에서 빠집니다.`

**만들기 · 고치기 · 해지 · 삭제**(#1312) — 생성은 자산 목록의 헤더 버튼, 나머지는 **상세의 `수정`** 한 자리에 모은다.

- **자산 추가** 모달: 이름 · 유형 · (체크카드면) 연결 계좌 · 그룹 · 계좌 끝 4자리. **체크카드는 연결 계좌를 고르기 전엔 저장 버튼이 꺼져 있다** — 서버도 `LDG-ERR-019`로 막지만, 누른 뒤에 듣는 것과 고르는 동안 아는 것은 다르다. 유형을 체크카드에서 되돌리면 골라 둔 연결 계좌는 보내지 않는다
- **잔액 칸을 두지 않는다.** 잔액은 원장에서 파생하는 값이고([D-8](Ledger-Open-Items)), 시작 잔액은 상세의 **잔액 맞추기**가 조정 거래로 남긴다 — 두 길을 두면 하나는 원장을 거치지 않는 길이 된다
- **수정** 모달: 이름 · 연결 계좌 · 그룹 · 끝 4자리. **유형은 바꾸지 않는다**(잔액이던 것이 청구액이 된다)
- 되돌리기 어려운 일은 폼 밖 구분선 아래에 둔다 — **해지**(사유 입력 + `해지하기`, 되살릴 땐 `되살리기`)와 **삭제**(`삭제` → `지웁니다` 2단 확인)
- **지울 수 없는 자산에는 삭제 버튼을 아예 그리지 않는다**(#1316). 상세의 `deletable`·`deleteBlockers`로 판정하고, 그 자리에 이유를 적는다 — `적힌 거래가 있어요` / `삭제한 거래가 남아 있어요 — 되돌릴 수 있게 기록을 지우지 않기 때문이에요` / `이 자산을 쓰는 정기 항목이 있어요` / `…템플릿이 있어요` / `이 자산을 연결 계좌·결제 계좌로 쓰는 카드가 있어요`
- 뒤에 붙는 안내는 **해지 여부로 갈린다**: 아직 살아 있으면 `쓰지 않는 자산이면 위에서 해지하세요`, 이미 해지했으면 `해지한 채로 두면 과거 내역은 그대로 보존됩니다`. 해지한 자산에게 「해지해 주세요」라고 말하면 방금 한 일을 다시 하라는 말이 된다

## 8. 카드 청구서 `/ledger/cards/:id/statements` — 심장

- PageHeader 부제에 사이클 전부: `정산 매월 1일 ~ 말일 · 결제일 매월 14일 · 결제 계좌 국민은행 급여통장 · 한도 5,000,000`
- **[확정 명세 §7.7](Ledger-Spec)의 질문 6개에 답하는 스탯 스트립**: 이번 달 이 카드로 / 9/14 빠질 돈 / 남은 할부 / 이월 잔액 / 주로 쓰는 곳
- **상태 스테퍼 4단계** — `집계 중 → 확정 → 부분 납부 → 납부 완료`. 현재 단계만 `text-primary font-semibold`
- **금액 브레이크다운을 산식 그대로 보여준다**([확정 명세 §7.4](Ledger-Spec)). 합계 행은 `bg-muted` + `text-2xl font-semibold`

**결제 처리 모달** (`<Modal size="lg">`)

- **왜 자동이 아닌지 설명하는 `<Alert>`** + `Hand`: 「카드 대금은 자동으로 적지 않습니다. 잔고 부족·리볼빙·선결제·연회비 때문에 실제 출금액이 예상과 다른 일이 잦아서요. **모르는 걸 아는 척 적어두면 원장이 조용히 틀어집니다.**」
- 방식 라디오 2장(전액 / 일부 — 실제 출금된 금액만) · 결제 금액 · 출금 계좌 · **결제일(실제 출금일)**
- 일부 선택 시 `<Alert variant="warning">`: 「442,000이 다음 청구서로 이월됩니다 — 이월 자체는 지출이 아니고, 리볼빙 수수료만 새 지출입니다.」
- 각주 `결제 시 생성되는 이체는 지출로 계상하지 않습니다.`

**결과 표시**: 전액 → `success` Alert / 일부 → `warning` Alert (남은 금액이 부채로 계속 잡힘을 명시)

**실적 카드**(v2) — `<Badge variant="outline">승인 기준</Badge>`. **전역 설정이 아니라 카드 속성이다.** 하단 `실적 제외 (세금·보험료) 186,400`

**할부 잔여** — 회차/총회차·무이자·잔여. 합계 행 `잔여 원금 전액 (부채 반영)`

## 9. 정기 항목 `/ledger/recurring` — 목록이 아니라 점검 도구

- 스탯 4장: 월 고정비 **486,600** / 연 환산 **5,839,200**(`연간 구독은 ÷12로 정규화`) / 구독 개수 **6** / 정기 수입 **3,850,000**
- **점검 신호 4장** (`grid-cols-[repeat(auto-fit,minmax(280px,1fr))]`): `warning`+`TrendingUp` 최근 인상 / `destructive`+`Hourglass` 무료 체험 종료 D-2 / `info`+`Clock` 장기 미변동 / default+`Infinity` 무기한 항목
- `<Tabs>` 리스트 / 결제 수단별 / 캘린더 + 유형 칩
- **테이블은 `<Table>`을 쓴다** — `ui/table.tsx`가 이미 `overflow-x-auto` 래퍼를 가져 좁은 폭에서 컬럼이 무너지지 않는다
- 변동 금액은 `~152,000`(muted) 표기. 행 메뉴: `건너뛰기` `일시 정지` `해지` `금액 이력` `되돌리기`
- 해지 항목은 `opacity-55` + `종료됨`(outline)으로 **남는다**. 각주 `해지한 항목은 목록에서 사라지지 않고 「종료됨」으로 남습니다 — 연간 고정비 회고에 필요합니다.`

## 10. 예산 · 통계 · 가져오기 · 설정

**예산** — 좌: 월 예산 진행(2단 게이지) + `하루 사용 가능액 20,000`(`남은 80,000 ÷ 4일`) + `지난달 같은 시점 1,336,000`. 우: **고정비 자동 반영** `월 예산 1,500,000 − 정기 항목 486,600 = 쓸 수 있는 돈 1,013,400`. `<Alert variant="info">` 「여행 경비 예산은 월 예산과 분리됩니다」. 카테고리 막대 — 초과는 `bg-destructive` + `초과` 배지.

**통계** — `<Tabs>` **소비 기준 / 청구 기준** + `여행 제외` + `내보내기`. 고른 관점은 **URL이 갖는다**(`?perspective=BILLING`) — 새로고침해도 보던 기준이 그대로고 링크로 넘길 수 있다. **관점 전환 시 차이 금액을 한 줄로 알려준다**(`청구 기준으로 보면 −480,000 달라집니다(할부와 카드 사이클 경계 때문)`). **차이가 0이면 그 줄을 그리지 않는다** — 할부가 없는 달에 「0원 달라집니다」는 매달 뜨는 잡음이다. 도넛은 SVG `r=15.9155`(둘레 100) + `stroke-dasharray`. 자산별 지출(설명 문구가 관점을 따라간다) · 고정 vs 변동 + 6개월 추이(고정·변동·**안 정함** 3단 누적) · 연간 결산.

**연간 결산** — 월별 막대 열둘. 색이 곧 문장이다: 최고 `destructive` · 최저 `success` · 지금 보는 달 `primary` · **미래는 `muted` 스텁**(0짜리 막대는 「한 푼도 안 썼다」로 읽힌다). 어느 달이 최고·최저인지는 **서버가 정한 값**을 쓴다 — 결산 제외를 뺀 기준이라 화면의 `expense`만 보고 다시 고르면 다른 달이 뽑힌다.

**순자산 추이** — 선 + 0선(카드 빚으로 마이너스가 될 수 있고, 경계가 안 보이면 「줄었다」와 「넘어갔다」를 구분할 수 없다). **기록이 시작되기 전의 달은 앞에서 잘라 낸다** — 남겨 두면 선이 언제나 바닥에서 출발하고 「N월 이후 +전액」이라는 아무 말도 아닌 문장이 나온다. 값이 하나뿐이면 그리지 않는다.

**이 달에 쓴 게 없어도 추이·결산·검색은 남는다.** 비어 있는 건 카테고리 몫뿐이고, 한 달 쉬었다고 지난 열두 달까지 감출 이유가 없다.

**예상 잔액 곡선**(`/ledger/upcoming`) — 선 + `--primary` 0.22→0 그라데이션, 최저점에 `--warning` 마커. **0선을 언제나 그린다**: 마이너스가 되는 달에만 그리면 기준이 어디인지가 그 달에만 보이고, 그때는 이미 늦다. 바닥이 언제·왜인지는 **바로 아래 최저 지점 카드가 갖는다** — 곡선이 같은 말을 또 하면 둘이 어긋나는 날 어느 쪽이 맞는지 알 수 없다. 마이너스 경고만 곡선에 남는다(「얼마까지 내려간다」와 「0을 넘어간다」는 손쓸 방법이 다르다).

**카드 실적**(`/ledger/cards`) — `승인 기준` / `청구 기준` 배지 + 게이지. **조건을 안 걸어 둔 카드에는 게이지 자체가 없다**: 0%로 그리면 「하나도 못 채웠다」로 읽히는데 사실은 「조건이 없다」다.

**가져오기**(`/ledger/import`) — 4단계 스테퍼 `파일 → 열 맞추기 → 확인 → 완료`. 각 단계가 무언가를 **보여준 뒤** 넘어간다.

- 열 맞추기에서는 **파일 표본을 옆에 둔다.** 열 번호만 보고 맞추라고 하면 파일을 따로 열어 세어야 하고, 그러다 한 칸씩 밀린다
- 확인 단계의 중복 후보는 **경고 Alert + 꺼진 체크박스**다(`LDG-092`). **합치는 버튼이 화면에 없다** — 켜고 끄는 것이 유일한 처리다
- 못 읽은 줄은 **파일에 적힌 내용과 사유**를 함께 보여주고 체크를 잠근다. 금액은 `0`이 아니라 `—`다(「0원짜리 줄」과 구별돼야 한다)
- 이력에서 되돌린 배치는 「되돌림」 배지가 붙고 **버튼이 사라진다** — 두 번째 되돌리기는 서버가 거부하는데, 그 거부를 화면에서 만나는 것보다 누를 수 없는 편이 낫다

**설정 — 자동 분류 규칙** — 목록이 가져오기 화면이 아니라 **설정**에 있다. 가져오기 안에 두면 「파일로 넣을 때만 걸린다」로 읽히는데, 실제로는 손으로 적을 때도 걸린다. 화면에도 그렇게 적는다. 끄기와 지우기를 나눠 둔다 — 지우면 왜 그런 분류였는지도 사라진다.

**자산 — 포인트·마일리지**(`/ledger/assets`) — 자산 목록 **밖**의 별도 섹션. 합계를 내지 않는다(「포인트」와 「마일」은 서로 더할 수 없다). 소멸 D-day 배지는 **서버가 센 값**을 쓴다.

**설정 — 카테고리 속성** — 비용 성격(고정/변동/**안 정함**) · 실적 제외 · 결산 제외를 카테고리마다 정한다. **지출 카테고리에만 칸을 둔다** — 수입·이체에 「고정비」를 정할 수 있으면 어딘가에서 그 값이 지출로 세어진다. 통계 기본 관점도 여기서 고르되, 청구서·예정·잔액 곡선은 이 값과 무관하다는 것을 화면에 적는다.

**가져오기**(v2) — 4단계 스테퍼. **1단계에 「파일 비밀번호」 칸**이 파일 칸 위에 있다(#1318) —
은행 거래내역은 암호가 걸린 채로 내려오고, 파일을 고르는 순간 분석이 시작되므로 그 전에 적을 수 있어야 한다.
암호 때문에 막히면 `암호가 걸린 파일이에요. 비밀번호를 적고 파일을 다시 골라 주세요.`라고 말하고,
**고른 파일을 놓지 않은 채 `이 파일 다시 읽기`를 띄운다** — 같은 파일을 다시 고르는 것으로는
브라우저가 아무 일도 하지 않는다(값이 그대로라 `change`가 뜨지 않는다).
2단계의 「건너뛸 머리글 줄 수」는 서버가 찾은 `headerRow + 1`로 **자동으로 채워진다**. `<Alert variant="warning">` + `Copy`: **「중복 후보 5건 — 자동으로 병합하지 않습니다」** / 「날짜 + 금액 + 내용 + 자산이 같은 건을 찾아 보여줄 뿐입니다. 병합 여부는 사람이 정합니다.」 ★ **절대 자동 병합 기능을 넣지 마라.** 이력 행에 `되돌리기`.

**설정** — 기간·기본값(월 시작일 `<Select>` · 주말 보정 `<Switch>` · 기본 자산 · 통계 기본 관점 + `청구서·예정 화면은 항상 청구 기준`) / 자동 분류 규칙 / 카테고리 `<Table>`(대분류·소분류·속성·실적 제외·결산 제외).

## 11. 거래 입력 모달 — 어디서든 `N`

`<Modal size="lg" title="거래 입력" description="숫자 입력 → Tab 이동 → Enter 저장. 마우스 없이 완결됩니다.">`

- `<Tabs>` 지출 / 수입 / 이체 (`TabsList className="w-full"`, 트리거 `flex-1`)
- **금액** 큰 입력(`text-[28px] font-semibold tabular-nums`) + 계산기 행 `+ − × ÷`
- **통화** — 금액 입력 우측의 통화 버튼(기본 `원`). 누르면 `JPY · USD`가 먼저 뜨고 나머지는 검색. 외화를 고르면 **아래에 원화 환산액이 회색으로 따라 붙는다**(`≈ 12,160원 · 9.50 KRW/JPY · ECB 전일 고시`)
  - 환율은 **수정 가능한 입력**이다. 카드사가 실제 적용한 환율이 다르면 나중에 고친다
  - **환율을 못 가져와도 저장을 막지 않는다** — 환율 칸이 비면 안내만 띄우고 원화 금액을 직접 받는다
- 날짜·시각 / 자산(기본 = 최근 사용) / 대분류 / 소분류 — `grid grid-cols-2 gap-3`
- **내용** 자동완성 — 항목마다 과거 입력의 `카테고리 · 자산`을 우측에 표시
- 태그 / ~~여행 연결~~(차기 — [D-9](Ledger-Open-Items). **핸드오프에 그려져 있지만 이번 범위가 아니다**)
- 부가 칩: `Split 할부` `Paperclip 영수증` `NotebookPen 메모` `Bookmark 템플릿으로 저장`
- 각주: `금액만 적고 저장해도 됩니다 — 미분류 건은 대시보드에 「정리할 내역」으로 남습니다. 날짜를 미래로 잡으면 자동으로 예정으로 저장됩니다.`
- Footer 좌측 `<Checkbox> 저장 후 계속 입력`

## 12. 인터랙션

| 인터랙션 | 동작 |
|---|---|
| `N` 키 | 어디서든 입력 모달. **`INPUT`/`TEXTAREA` 포커스 중이면 무시** |
| `Tab` → `Enter` | 키보드 완결 (`LDG-018`) |
| 내역 필터 | 확정 그룹 / 예정 행 / 기준선을 각각 토글. **기준선은 `전체`일 때만** |
| 예정 행 hover | 인라인 액션 `opacity-0 → 1` (`transition-opacity`) |
| 결제 처리 | 모달 → 전액/일부 → `결제 기록` → 상태 전이 + 결과 Alert |
| 통계 관점 토글 | 안내 문구가 바뀌고 **차이 금액**을 한 줄로 |
| **미납 경고** | **dismiss 불가.** 확정 또는 건너뛰기로만 사라진다 |

전환은 전부 `transition-colors`/`transition-all` + `duration-150`. 워크스페이스 카드 hover `hover:ring-primary hover:-translate-y-px`(기존 코드 그대로), 모달 `data-[starting-style]:scale-95`(`ui/modal.tsx` 그대로).

**반응형**: `md` 기준. 2열은 `grid-cols-1 md:grid-cols-2`. 사이드바는 `md` 아래 드로어(`AppLayout`의 기존 `mobileMenuOpen`). 데이터 테이블은 `<Table>`의 `overflow-x-auto`.

## 13. 아이콘 (`lucide-react`)

`Home ReceiptText CalendarClock Wallet CreditCard Repeat Target ChartColumn Upload Settings ChevronsUpDown Check Search List Plus Copy Ellipsis ArrowRight ArrowDown TrendingUp TrendingDown TriangleAlert CircleAlert CircleCheck CircleHelp Info Clock Hourglass Infinity Landmark Banknote FileSpreadsheet Split Paperclip NotebookPen Bookmark Hand CalendarDays CalendarCheck Grid2x2`

폰트·로고·이미지는 추가 작업 없음. **이 모듈에는 사진·일러스트가 들어가지 않는다.**
