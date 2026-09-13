# 시스템 아키텍처: 가계부 (Ledger)

> [확정 명세](Ledger-Spec) · [데이터 모델](Ledger-Data-Model) · [API 설계](Ledger-API-Spec) · [화면 설계](Ledger-UI-Design) · [결정 기록](Ledger-Open-Items)

## 1. 늘어나는 것 / 늘어나지 않는 것

**신규 배포 대상은 없다.** 링크 모듈과 같다.

| | 늘어나는 것 |
|---|---|
| BE | 패키지 1 (`planner/ledger`) · 테이블 **21** · 스케줄러 **3** |
| FE | `features/ledger` · `pages/ledger` 11화면 · 라우트 12 |
| Infra | **없음.** 새 Deployment·Service·Secret·외부 API 없음 |

**늘어나지 않는 것이 더 중요하다.**

- **외부 유료 API 0.** 공휴일은 `HolidayQueryService`(플래너), 환율은 `ExchangeRateService`·`EcbRatesClient`(여행/도구)를 그대로 쓴다 — ECB 고시는 무료다. [비용 관리 Epic #1148](https://github.com/wcorn/orino/issues/1148)이 세운 하드캡에 새 항목이 붙지 않는다
- **비인증 공개 표면 0.** 링크(`s.orino.dev`)와 달리 가계부는 전부 JWT 뒤에 있다. [보안 위협 모델](Security-Model)에 새 표면을 추가하지 않는다
- **파일 저장소 0** — v1~v1.5 기준. 영수증 첨부(`LDG-016`, v2)에서만 MinIO를 쓰고, 일상기록의 업로드 경로를 그대로 재사용한다

## 2. 패키지 구조

```
be/orino-app-api/.../planner/ledger/
├── asset/         자산·그룹·잔액 파생·잔액 맞추기
├── category/      카테고리 2단·프리셋 seed
├── transaction/   원장 CRUD·상쇄·일괄 편집·미분류
├── statement/     카드 사이클·청구서 산식·결제 처리·할부
├── recurring/     정기 항목·주기 전개·override·자동 기록
├── upcoming/      예정 4출처 UNION·예상 잔액
├── budget/        월·카테고리 예산·기간 계산
├── stats/         카테고리·자산별·관점 전환
├── imports/       가져오기·프리셋·배치 되돌리기 (v2)
├── scheduler/     RecurringPostingScheduler · StatementCycleScheduler · OverdueScanScheduler
├── controller/ dto/ config/
```

`planner/shortlink`·`planner/travel`과 같은 층위다. 다른 모듈의 서비스를 직접 부르지 않고 **`HolidayQueryService`·`ExchangeRateService`만 조회 용도로 참조**한다.

FE:

```
fe/src/features/ledger/{api,hooks,lib,components,queryKeys.ts}
fe/src/pages/ledger/*.tsx     11개
```

`lib/`에 도메인 계산이 모인다 — `money.ts`(표기·외화 환산 표시) · `period.ts`(월 시작일·영업일) · `recurrence.ts`(주기 전개) · `statement.ts`(산식) · `balance.ts`(예상 잔액).

> **외화 환산액은 서버가 확정한다.** FE는 입력 중 미리보기(`≈ 12,160원`)만 그리고, 저장 후 표시는 응답의 `amount`를 쓴다([D-13](Ledger-Open-Items)).

> **`recurrence`·`statement`·`balance`는 BE에도 같은 계산이 있다.** FE는 **표시용 재계산**만 하고 **판정은 BE 값을 쓴다** — 두 구현이 어긋나면 화면과 원장이 다른 말을 한다 → [D-13](Ledger-Open-Items)

## 3. 스케줄러 3종 — 원장에 쓰는 유일한 자동 경로

기존 선례는 `HolidayScheduler`(기동 시 1회 + 주기) · `VisitRetentionScheduler`(보존 정리) · `NotificationScheduler`(30초 폴링)다. 가계부는 여기에 셋을 더한다.

| 스케줄러 | 주기 | 하는 일 | 실패해도 되는가 |
|---|---|---|---|
| `RecurringPostingScheduler` | 매시 정각 | 예정일이 지난 정기 회차를 원장에 기록 | **누락은 안 되고 중복은 절대 안 된다** |
| `StatementCycleScheduler` | 매일 04:10 | 마감일 지난 청구서 `집계 중`→`확정`, 다음 사이클 개시 | 지연은 허용(다음 날 따라잡음) |
| `OverdueScanScheduler` | 매일 04:20 | 결제일 지난 미처리 청구서·미납 회차를 경고 대상으로 표시 | 지연 허용 |

### 3.1 중복 기록은 DB가 막는다 — 「replica 1 전제」에 기대지 않는다

`NotificationScheduler`는 주석에 **「replica 1 전제다. 여러 인스턴스가 돌면 같은 알림을 중복 발송한다」**고 적어두고 락을 넣지 않았다. 알림은 두 번 와도 사용자가 알아채고 끝난다.

**원장은 다르다.** 같은 회차가 두 번 적히면 잔액·통계·청구서·예산이 전부 틀어지고, 그걸 사람이 눈치채는 건 월말 대사에서다.

그래서 애플리케이션 락이 아니라 **`UNIQUE(recurring_id, occurrence_date)`** 로 막는다([데이터 모델 §2.3](Ledger-Data-Model)).

```
for (회차 : 지난 예정일들) {
    try   { INSERT INTO ledger_transaction (... recurring_id, occurrence_date ...) }
    catch (DuplicateKey) { continue; }     // 이미 적혔다. 정상 경로다
}
```

- 재기동 후 밀린 회차를 따라잡아도 안전하다 (`start_date`부터 오늘까지 전개 → 이미 있는 것은 거부됨)
- `helm/be/values.yaml`은 지금 `replicas: 1`이지만 **그 값에 의존하지 않는다.** 나중에 2로 올려도 원장은 깨지지 않는다
- **되돌린 회차(`REVERTED`)가 다시 적히면 안 된다** — 전개 단계에서 `ledger_recurring_override`를 먼저 읽어 `SKIP`·`REVERTED`·`UNPAID` 회차를 제외한다

### 3.2 놓친 기간을 어떻게 따라잡나

서비스가 며칠 꺼져 있었으면 그 사이 회차가 밀린다. **밀린 것은 전부 적는다** — 예정일을 그대로 `occurred_on`으로 쓰고, 「자동」 표시가 붙는다.

다만 **최초 등록 시 소급 생성은 하지 않는다.** `start_date`가 과거인 정기 항목을 새로 만들었다고 지난 6개월치가 쏟아지면 원장이 오염된다. 전개 하한은 `max(start_date, 정기 항목 생성 시각의 날짜)`다.

## 4. 예정 목록은 네 출처의 UNION

「예정」은 한 테이블에 있지 않다([데이터 모델 §2.2](Ledger-Data-Model)).

```
GET /api/ledger/upcoming?days=30
   ├─ 정기 회차     : ledger_recurring 규칙 전개 − override(SKIP/REVERTED) + override(AMOUNT/MOVE/UNPAID)
   ├─ 직접 예약     : ledger_transaction WHERE status='SCHEDULED'
   ├─ 카드 결제 예정 : ledger_statement WHERE status IN ('COLLECTING','CONFIRMED') AND payment_date <= 끝
   └─ 할부 잔여     : ledger_installment_round WHERE settled=0
   → 날짜순 병합 → D-day 계산 → 종류 배지
```

**규칙 전개는 순수 함수다.** DB 상태를 바꾸지 않으므로 몇 번을 불러도 같은 답이 나오고, 테스트에서 고정 시각(`Clock`)만 주면 검증된다. 여행 모듈이 `Clock`을 주입해 쓰는 방식을 그대로 따른다.

**상한**: 기본 30일, 최대 12개월. 12개월 × 정기 항목 20개 ≈ 240행 수준이라 캐시하지 않는다.

## 5. 합계 질의 — 잔액을 저장하지 않는 대가

[데이터 모델 §2.1](Ledger-Data-Model)에 따라 잔액·순자산·통계는 전부 집계 질의다.

| 화면 | 질의 |
|---|---|
| 자산 목록 | 자산 수(≈10) × 합계 1회 → **GROUP BY 한 방**으로 묶는다 |
| 대시보드 2축 요약 | 이번 달 지출 합계 + 예정 UNION + 계좌 잔액 |
| 통계 | 기간 × 카테고리 GROUP BY |

규모 가늠: 하루 5건 × 365일 = **연 1,800행**. 10년을 써도 2만 행이다. **인덱스만 맞으면 캐시가 필요 없다.**

경계 감시는 넣는다 — 대시보드 응답 p99가 300ms를 넘으면 [SLO 대시보드](Observability)에 보인다. 넘어가면 그때 월 스냅샷을 도입한다([D-8](Ledger-Open-Items)).

## 6. 트랜잭션 경계 — 한 사건은 한 트랜잭션

원장이 조용히 틀어지는 자리는 **여러 행을 함께 써야 하는 사건**이다.

| 사건 | 함께 써야 하는 것 |
|---|---|
| 카드 대금 결제 처리 | 이체 거래 INSERT + 청구서 `status`·`paid_amount`·`paid_on` UPDATE + (부분 납부면) 다음 청구서 `carried_over_amount` UPDATE |
| 할부 입력 | 원 거래 INSERT + `ledger_installment` + 회차 N행 |
| 환불 | 상쇄 거래 INSERT + 청구서 재계산 |
| 가져오기 실행 | 배치 INSERT + 거래 N행 |
| 잔액 맞추기 | 조정 거래 INSERT |

전부 **하나의 `@Transactional`** 안에서 처리한다. 이 중 어느 하나라도 부분 성공하면 §14의 정합성이 깨진다.

## 7. FE 상태

TanStack Query + `features/ledger/queryKeys.ts` (`features/travel/queryKeys.ts`와 같은 형태).

| 훅 | 용도 |
|---|---|
| `useLedgerSummary()` | `/select` 카드 + 대시보드 상단 |
| `useTransactions({from,to,filter,...})` | 내역 (확정 + 예정 통합) |
| `useUpcoming({days})` | 예정 + 예상 잔액 |
| `useAssets()` / `useAsset(id)` | 자산 / 상세 |
| `useStatements(cardId)` | 청구서 |
| `useRecurring()` | 정기 항목 + 점검 신호 |
| `useBudget(period)` / `useLedgerStats({...})` | 예산 / 통계 |
| `useLedgerMutations()` | 뮤테이션 묶음 (`useLinkMutations` 형태) |

- **필터·월 커서·관점은 URL 쿼리에 둔다.** 링크 워크스페이스의 선례 — 새로고침·뒤로가기에서 화면과 사이드바가 어긋나지 않는다
- **입력 모달 상태만 전역**이다. `N` 키가 어디서든 열어야 한다
- **되돌리기 토스트**: 삭제·일괄 편집·가져오기는 `shared/lib/toast.ts`에 undo를 붙인다([확정 명세 §14](Ledger-Spec))

## 8. 진입 동선 변경 — 공용 화면을 건드린다

```
로그인 → /select (여행 · 일상 · 링크 · 가계부)
              └ 사이드바 스위처: 3칸 세그먼트 → 드롭다운 (224px에 4칸이 안 들어간다)
```

- `WorkspaceSelectPage.tsx`: `max-w-[680px]` → `[880px]` (200px 카드 4장 + gap 3개 = 848px)
- `Sidebar.tsx`: `WorkspaceButton` 3개 → `Menu` 드롭다운, `LEDGER_NAV_ITEMS` · `isLedgerWorkspace()` 추가
- 워크스페이스 판정은 **경로 하나로만** 한다(기존 `isTravelWorkspace`·`isLinkWorkspace` 원칙)

> **이 두 파일은 여행·일상·링크가 모두 지나간다.** 한 PR에 묶어 통째로 되돌릴 수 있게 두고, 가계부 화면 구현과 섞지 않는다 → [D-10](Ledger-Open-Items)

## 9. 테스트

[테스트 전략](Test-Strategy)을 따른다. 이 모듈에서 특히 중요한 것:

| 대상 | 방식 |
|---|---|
| 청구서 산식 · 이월 · 할부 회차 | 단위 테스트. **숫자가 맞는지가 전부다** |
| 주기 전개 (말일·윤년·영업일 보정) | 단위 테스트 + 고정 `Clock` |
| **자동 기록 중복** | 통합 테스트 — 스케줄러를 **두 번 연속 실행**하고 행이 1개인지 본다 |
| 카드 대금이 지출 합계에 안 들어감 | 통합 테스트. `type='TRANSFER'` 불변 조건 |
| 잔액 파생 | 통합 테스트 — 거래 시나리오 후 합계 검증 |
| 미납이 예정에 남고 예상 잔액에 반영됨 | 통합 테스트 |
| 통합 타임라인 · 오늘 기준선 | RTL + MSW |
| 입력 모달 키보드 완결 | E2E (Playwright) — `Tab`→`Enter` |

> **BE 테스트 컨텍스트 주의**: 스텁 설정을 새로 만들면 스프링 컨텍스트가 늘어 TestContainers 커넥션이 고갈된다. 기존 `StubExternalsConfig` 하나를 공유한다(전체 실행에서만 재현되는 함정이다).

## 10. 청약 · 대출 · 마이너스통장

> [덧붙인 명세](Ledger-Spec-Savings-Loan) · [데이터 모델 §7](Ledger-Data-Model) · [API §10](Ledger-API-Spec)

### 10.1 늘어나는 것

| | 늘어나는 것 |
|---|---|
| BE | 패키지 1 (`planner/ledger/liability/` — 대출·마통·금리·처리 기록, 청약은 `subscription/`(#1389 — `card/`·`recurring/`처럼 기능별 형제 패키지)) · 테이블 **5** · 컬럼 1 · **스케줄러 0** |
| FE | 화면 0 · 라우트 0 — 자산 상세가 유형·종류로 본문을 바꾼다. `lib/amortization.ts` · `lib/subscription.ts` |
| Infra | **없음** |

**스케줄러를 늘리지 않는다.** 원장에 자동으로 쓰는 경로가 없기 때문이다([D-17](Ledger-Open-Items)). 미납 표시도 `OverdueScanScheduler`가 아니라 **조회 시 파생**(`due_date < 오늘` 이고 처리 기록이 없음)이다 — 대출 회차는 규칙에서 나오므로 스캔해서 표시해 둘 상태가 없다.

### 10.2 예정 목록은 여섯 출처의 UNION

§4에 둘을 더한다.

```
   ├─ 대출 상환     : ledger_loan × 회차 전개(baseline_as_of < d ≤ 끝) − 처리 기록
   │                  각 회차의 원금·이자 = amortize(잔여 원금, 금리(d), 남은 회차)  ← 순수 함수
   └─ 마통 이자     : ledger_overdraft × 이자일 전개 − 처리 기록
                      예상 이자 = Σ_일 max(−잔액(일), 0) × 금리(일) / 365          ← 일별 잔액이 입력
```

- **회차 전개는 앞 회차의 결과를 다음 회차의 P로 넘긴다.** 12회 상환표를 그릴 때 매 회차 원금만큼 P를 줄여 가며 계산한다. 이미 지난 미처리 회차(미납)도 **추정 원금이 빠진 것으로 보고** 다음 회차를 계산한다 — 안 빼면 미납 한 번에 이후 12회의 이자가 모두 커져 보인다
- **마통 예상 이자는 과거 기간만 본다.** 이자일이 오늘보다 뒤면 「오늘까지 음수 일수 × 오늘 잔액이 이자일까지 이어진다」로 채운다. 예정 거래로 잔액이 바뀌는 것까지 넣지 않는다 — 추정의 추정이 된다
- 영업일 보정은 §3의 `HolidayQueryService`를 그대로 쓴다. **처리 기록의 키는 보정 전 약정일이다** — 공휴일 데이터가 갱신돼 보정 날짜가 하루 밀려도 처리한 회차가 미처리로 되살아나지 않는다(override의 `occurrence_date`와 같은 이유)

### 10.3 잔액 파생 — `LedgerBalances`에 묶음 하나

| 묶음 | 자산 | 들어가는 곳 |
|---|---|---|
| 잔액 | 현금·입출금·저축·간편결제 | 총자산. **단, 한도 있는 입출금의 음수분은 부채로** |
| 미결제 사용액 | 신용카드 | 부채 |
| **잔여 원금** (새) | 대출 | 부채. `baseline_principal` + 기준일 이후 이체 |

- 잔여 원금만 **기준일 필터(`occurred_on > baseline_as_of`)**가 붙는다. 다른 묶음과 한 질의로 합치면 필터가 새거나 빠진다 — **질의를 따로 둔다**
- `holdsBalance()`는 `LOAN`에 `false`다. 거래 입력 모달의 자산 목록에 대출은 **이체 대상으로만** 나온다

### 10.4 트랜잭션 경계 (§6에 추가)

| 사건 | 함께 써야 하는 것 |
|---|---|
| 대출 상환 처리 | 이체 INSERT(원금 > 0) + 지출 INSERT(이자 > 0) + 처리 기록 INSERT |
| 상환 처리 되돌리기 | 두 거래 소프트 삭제 + 처리 기록 DELETE |
| 대출 생성 | 자산 INSERT + `ledger_loan` + 금리 첫 행 |
| 기준값 다시 맞추기 | 직전 추정 계산(응답의 `before`) + 기준값 UPDATE — **같은 트랜잭션에서 읽고 쓴다** |

처리 기록의 `UNIQUE`가 위반되면 트랜잭션 전체가 롤백돼 **거래만 두 번 적히는 일이 없다** — 거래를 먼저 쓰고 기록을 나중에 써도 같은 트랜잭션이므로 안전하다.

### 10.5 테스트 (§9에 추가)

| 대상 | 방식 |
|---|---|
| 원리금균등·원금균등·만기일시 회차 계산 · 마지막 회차 잔차 흡수 | 단위 테스트. **은행 상환표 한 장을 픽스처로** 숫자를 대조한다 |
| 금리 변경일 전후 회차 | 단위 테스트 + 고정 `Clock` |
| 청약 월 상한 경계(2024-10 ↔ 2024-11) · 같은 달 두 번 입금 · 기준 월 다음 달부터 | 단위 테스트 |
| **같은 회차 두 번 처리** | 통합 테스트 — 두 번째가 `409`이고 거래가 **2건 그대로**인지 |
| 상환 원금이 지출 합계에 안 들어감 | 통합 테스트 |
| 마통 음수 → 총자산 불변 · 부채 증가 | 통합 테스트 |
| 대출에 지출 붙이기 거부 | 통합 테스트(`LDG-ERR-039`) |
| 상환 처리 모달 · 청약 기준값 빈 상태 | RTL + MSW |
