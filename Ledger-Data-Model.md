# 데이터 모델: 가계부 (Ledger)

> [확정 명세](Ledger-Spec) · [아키텍처](Ledger-Architecture) · [API 설계](Ledger-API-Spec) · [결정 기록](Ledger-Open-Items)
>
> Liquibase: `057-create-ledger-core.yaml`(v1, **외화 컬럼 포함**) · `058-create-ledger-card-recurring.yaml`(v1.5) · `059-create-ledger-import-point.yaml`(v2). 현행 최신은 `056-create-shortlink-visit-tables.yaml`.
> 컨벤션: 불리언은 **`BIT(1)`**, 상태값은 `VARCHAR` enum, 시각은 엔티티 `Instant` / DB `DATETIME(6)`, 날짜는 `LocalDate` / `DATE`. 긴 텍스트는 `@JdbcTypeCode(LONGVARCHAR)`(`@Lob` 금지 — [DB 마이그레이션](DB-Migration)). 단일 사용자지만 기존 도메인대로 **`member_id` 스코프를 포함**한다.

## 0. 금액 타입 — 원 단위 `BIGINT`

**모든 원화 금액은 `BIGINT`(원 단위 정수)다.** `DECIMAL`도 `DOUBLE`도 쓰지 않는다.

- 원화에 소수점이 없다. 부동소수는 합계를 반복하면 1원씩 어긋나는데, [확정 명세 §14](Ledger-Spec)의 「정합성 최우선」이 그걸 허용하지 않는다
- 외화만 예외 — `fx_amount DECIMAL(18,2)` · `fx_rate DECIMAL(18,6)`. **원장에 남는 값은 언제나 원화 환산액(`amount`)이고**, 외화는 그 근거로 함께 보관한다([확정 명세 §11.1](Ledger-Spec))
- **집계는 `amount`만 읽는다.** `fx_*`를 읽는 통계·예산·잔액 질의는 하나도 없다 — 있으면 설계가 틀어진 신호다

## 1. ERD

```
member 1 ──< ledger_settings          (1:1)
       1 ──< ledger_asset_group 1 ──< ledger_asset
       1 ──< ledger_category (self 2단)
       1 ──< ledger_tag
       1 ──< ledger_transaction ──< ledger_transaction_tag
       1 ──< ledger_recurring  1 ──< ledger_recurring_override
                               1 ──< ledger_recurring_amount_history
       1 ──< ledger_budget     1 ──< ledger_budget_category
       1 ──< ledger_point                       (v2)
       1 ──< ledger_auto_rule                   (v2)
       1 ──< ledger_import_batch                (v2)
       1 ──< ledger_import_preset               (v2)

ledger_asset(신용카드) 1 ──< ledger_statement ──< (편입된 ledger_transaction)
ledger_transaction 1 ──< ledger_installment 1 ──< ledger_installment_round ──> ledger_statement
ledger_transaction 1 ──< ledger_transaction (refund_of / adjustment_of 자기참조)
```

### 1.1 슬라이스별 테이블

| 슬라이스 | 테이블 |
|---|---|
| **v1** (7) | `ledger_settings` · `ledger_asset_group` · `ledger_asset` · `ledger_category` · `ledger_tag` · `ledger_transaction` · `ledger_transaction_tag` |
| **v1.5** (9) | `ledger_statement` · `ledger_installment` · `ledger_installment_round` · `ledger_recurring` · `ledger_recurring_override` · `ledger_recurring_amount_history` · `ledger_budget` · `ledger_budget_category` · `ledger_transaction_template` |
| **v2** (5) | `ledger_point` · `ledger_auto_rule` · `ledger_import_batch` · `ledger_import_preset` · `ledger_transaction_receipt` |
| **청약·대출** (5) | `ledger_housing_subscription` · `ledger_loan` · `ledger_overdraft` · `ledger_rate_history` · `ledger_obligation_settlement` — §7 |

총 **26개 테이블**(청약·대출 전 21개). 링크 모듈(5개)과 규모가 다르다.

## 2. 핵심 설계 결정 셋

### 2.1 잔액은 컬럼이 아니다 — 원장에서 파생한다

`ledger_asset`에 `balance` 컬럼을 **두지 않는다.**

저장한 잔액과 원장이 어긋나는 순간 [확정 명세 §14](Ledger-Spec)의 「정합성 최우선」이 깨지고, 그게 수동 가계부가 신뢰를 잃는 전형적 경로다. 어긋남을 감추는 컬럼보다, 어긋남이 드러나는 합계 질의가 낫다.

```sql
-- 입출금·저축·현금·간편결제 잔액
SELECT
  COALESCE(SUM(CASE WHEN type='INCOME'   AND asset_id=:id THEN amount END),0)
- COALESCE(SUM(CASE WHEN type='EXPENSE'  AND asset_id=:id THEN amount END),0)
- COALESCE(SUM(CASE WHEN type='TRANSFER' AND asset_id=:id THEN amount END),0)
+ COALESCE(SUM(CASE WHEN type='TRANSFER' AND counter_asset_id=:id THEN amount END),0)
FROM ledger_transaction
WHERE member_id=:m AND status='CONFIRMED' AND deleted_at IS NULL;
```

성능이 문제가 되면 **월 단위 스냅샷 테이블**을 추가한다. 진실은 언제나 원장에 둔다 → [D-8](Ledger-Open-Items)

### 2.2 예정은 「손댄 것만」 저장한다

[확정 명세 §6.5](Ledger-Spec)는 상충하는 두 요구를 동시에 건다.

- `LDG-055` 규칙을 고치면 **앞으로의 예정이 전부** 새 규칙대로 바뀐다
- `LDG-056` 그런데 **이번 회차만** 금액을 고칠 수 있다

전부 실체화하면 ①이 대량 UPDATE가 되고, 전부 파생 계산하면 ②를 저장할 곳이 없다. **그래서 하이브리드다.**

| 예정 종류 | 저장 방식 |
|---|---|
| 정기 회차 | **규칙에서 파생 계산.** 사람이 손댄 회차만 `ledger_recurring_override` 1행 |
| 직접 예약 | `ledger_transaction` (`status='SCHEDULED'`) — 규칙이 없으므로 실체가 있어야 한다 |
| 카드 결제 예정 | `ledger_statement`에서 파생 |
| 할부 잔여 | `ledger_installment_round`에서 파생 |

「예정 목록」은 이 **네 출처의 UNION 조회**다([아키텍처 §4](Ledger-Architecture)).

### 2.3 자동 기록 중복은 UNIQUE로 막는다

`ledger_transaction`의 **`uk_ledger_tx_recurring_occurrence (recurring_id, occurrence_date)`** 가 [확정 명세 §3.1](Ledger-Spec)의 집행 지점이다.

스케줄러가 두 번 돌아도, 재기동으로 밀린 회차를 따라잡아도, 같은 회차는 **DB가 두 번째 INSERT를 거부한다.** 애플리케이션 락이나 「replica 1 전제」에 기대지 않는다 → [D-2](Ledger-Open-Items)

## 3. 테이블 (v1)

### 3.1 ledger_settings

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| member_id | BIGINT | **PK** | 1:1 |
| month_start_day | TINYINT | NOT NULL, DEFAULT 1 | 1~28 또는 99(말일). 급여일 기준이면 25 |
| month_start_weekend_policy | VARCHAR(20) | NOT NULL, DEFAULT `AS_IS` | `AS_IS` · `PREV_BUSINESS_DAY` |
| default_asset_id | BIGINT | NULL | 입력 모달 기본 자산 |
| default_perspective | VARCHAR(20) | NOT NULL, DEFAULT `SPEND` | `SPEND`(소비 기준) · `BILLING`(청구 기준) |
| created_at / updated_at | DATETIME(6) | NOT NULL | |

> `month_start_day`는 **예산 기간에만** 쓴다. 카드 사이클(`ledger_asset.cycle_*`)과 정기 주기는 여기에 영향받지 않는다([확정 명세 §9](Ledger-Spec)).

### 3.2 ledger_asset_group

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| member_id | BIGINT | NOT NULL | |
| name | VARCHAR(60) | NOT NULL | `국민은행` · `신한카드` · `그 외` |
| kind | VARCHAR(20) | NOT NULL | `BANK` · `CARD_ISSUER` · `ETC` |
| display_order | INT | NOT NULL, DEFAULT 0 | |
| collapsed | BIT(1) | NOT NULL, DEFAULT 0 | 접힘 상태(서버 보관 — 기기 바뀌어도 유지) |

### 3.3 ledger_asset

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| member_id | BIGINT | NOT NULL | |
| group_id | BIGINT | NULL | FK. NULL이면 「그 외」 |
| name | VARCHAR(60) | NOT NULL | `급여통장` · `Deep Dream` |
| type | VARCHAR(20) | NOT NULL | `CASH` · `CHECKING` · `SAVINGS` · `DEBIT_CARD` · `CREDIT_CARD` · `PREPAID` · `LOAN`(§7) |
| savings_kind | VARCHAR(20) | NULL | `HOUSING_SUBSCRIPTION`(청약). **`SAVINGS`일 때만.** NULL = 일반 예·적금. 유형과 달리 **바꿀 수 있다**(§7) |
| account_last4 | VARCHAR(4) | NULL | 표시용 뒷자리 |
| display_order | INT | NOT NULL, DEFAULT 0 | |
| hidden | BIT(1) | NOT NULL, DEFAULT 0 | 해지·닫음. **삭제하지 않는다**(과거 내역 보존) |
| closed_reason | VARCHAR(30) | NULL | `CLOSED` · `EXPIRED` 등 배지 문구 |
| **저축** | | | |
| maturity_date | DATE | NULL | 만기 |
| target_amount | BIGINT | NULL | 목표 금액 |
| **체크카드** | | | |
| linked_asset_id | BIGINT | NULL | **체크카드는 필수.** 잔액 전가 대상(§4.4) |
| **신용카드** (v1.5) | | | |
| payment_asset_id | BIGINT | NULL | 결제 계좌 |
| cycle_start_day | TINYINT | NULL | 정산 시작일 (1~28, 99=말일) |
| cycle_close_day | TINYINT | NULL | 정산 마감일 |
| payment_day | TINYINT | NULL | 결제일 |
| credit_limit | BIGINT | NULL | 한도 |
| **실적** (v2) | | | |
| usage_goal_amount | BIGINT | NULL | 월 실적 조건 |
| usage_goal_basis | VARCHAR(20) | NULL | `APPROVAL`(승인) · `BILLING`(청구). **카드 속성이지 전역 설정이 아니다**([확정 명세 §7.6](Ledger-Spec)) |

인덱스: `idx_ledger_asset_member_group (member_id, group_id, display_order)`

> **체크카드는 잔액을 갖지 않는다.** 거래의 `asset_id`는 체크카드로 두되(그래야 "이 카드로 얼마 썼나"가 나온다) 잔액 계산에서만 `linked_asset_id`로 전가한다 → [D-4](Ledger-Open-Items)

### 3.4 ledger_category

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| member_id | BIGINT | NOT NULL | |
| parent_id | BIGINT | NULL | NULL이면 대분류. **2단까지만** |
| flow | VARCHAR(20) | NOT NULL | `EXPENSE` · `INCOME` · `TRANSFER`. **세트가 분리된다** |
| name | VARCHAR(40) | NOT NULL | |
| color | VARCHAR(20) | NULL | 토큰 이름 또는 램프 단계 |
| icon | VARCHAR(40) | NULL | lucide 아이콘명 |
| cost_type | VARCHAR(20) | NULL | `FIXED`(고정비) · `VARIABLE`(변동비). v2 |
| exclude_from_card_goal | BIT(1) | NOT NULL, DEFAULT 0 | 카드 실적 제외. v2 |
| exclude_from_settlement | BIT(1) | NOT NULL, DEFAULT 0 | 결산 제외(자산 이동성). v2 |
| display_order | INT | NOT NULL, DEFAULT 0 | |
| archived | BIT(1) | NOT NULL, DEFAULT 0 | |

인덱스: `uk_ledger_category (member_id, flow, parent_id, name)` UNIQUE

> **통합·이름 변경 시 내역이 함께 따라간다.** 통합은 `ledger_transaction.category_id`를 일괄 UPDATE하고 원본을 `archived`로 남기는 방식이다 — 거래를 지우지 않는다.
>
> 기본 프리셋(식비·카페/간식·교통·주거/통신·의료·문화·의류/미용·경조사·교육·보험·구독·**이자/수수료**·기타)은 **회원 생성 시가 아니라 가계부 최초 진입 시** 심는다. 기존 회원이 이미 있기 때문이다.

### 3.5 ledger_transaction — 원장

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| member_id | BIGINT | NOT NULL | |
| type | VARCHAR(20) | NOT NULL | `EXPENSE` · `INCOME` · `TRANSFER` |
| status | VARCHAR(20) | NOT NULL | `CONFIRMED` · `SCHEDULED` |
| occurred_on | DATE | NOT NULL | **소비/발생 일자.** 통계·타임라인의 기준 |
| occurred_at | DATETIME(6) | NULL | 시각까지 적었을 때만 |
| amount | BIGINT | NOT NULL | 원 단위. **항상 양수.** 부호는 `type`이 정한다 |
| asset_id | BIGINT | NOT NULL | **NULL 불가**([확정 명세 §3-1](Ledger-Spec)) |
| counter_asset_id | BIGINT | NULL | 이체 대상. `type='TRANSFER'`면 NOT NULL |
| category_id | BIGINT | NULL | **NULL = 미분류.** 허용한다 |
| title | VARCHAR(120) | NULL | 가맹점·적요 |
| memo | VARCHAR(500) | NULL | |
| source | VARCHAR(20) | NOT NULL | `MANUAL` · `RECURRING` · `SCHEDULED_ONE_OFF` · `CARD_PAYMENT` · `INSTALLMENT` · `ADJUSTMENT` · **`REFUND`** · `IMPORT` |
| estimated | BIT(1) | NOT NULL, DEFAULT 0 | 「예상 금액」 표시. 확정 시 실제 금액으로 고쳐야 함을 알린다 |
| recurring_id | BIGINT | NULL | 자동 기록 출처 |
| occurrence_date | DATE | NULL | 그 회차의 예정일 |
| statement_id | BIGINT | NULL | 편입된 청구서(카드 사용 건) |
| installment_id | BIGINT | NULL | 할부 원 거래 |
| refund_of_id | BIGINT | NULL | 상쇄 대상 원 거래(§4.3) |
| import_batch_id | BIGINT | NULL | 가져오기 배치 |
| trip_id | BIGINT | NULL | 여행 연결. **FK→trip(id), ON DELETE SET NULL** — 여행을 지워도 지출은 남고 연결만 끊긴다. `064`~`065`(여행 v2.2)에서 실제로 추가된다 → [여행 D-27](Travel-Open-Items) |
| fx_currency | CHAR(3) | NULL | 통화 코드. NULL이면 원화 거래 |
| fx_amount | DECIMAL(18,2) | NULL | 외화 금액 |
| fx_rate | DECIMAL(18,6) | NULL | **거래 시점에 고정된 환율.** 조회 시점으로 재계산하지 않는다 |
| created_at / updated_at | DATETIME(6) | NOT NULL | |
| deleted_at | DATETIME(6) | NULL | 소프트 삭제(되돌리기용) |

인덱스:
- **`uk_ledger_tx_recurring_occurrence (recurring_id, occurrence_date)` UNIQUE** — §2.3의 집행 지점. `recurring_id`가 NULL인 행은 MySQL에서 UNIQUE 대상이 아니므로 수동 입력과 충돌하지 않는다
- `idx_ledger_tx_member_date (member_id, occurred_on DESC, id DESC)` — 내역 타임라인
- `idx_ledger_tx_asset_date (asset_id, occurred_on DESC)` — 자산 상세·잔액
- `idx_ledger_tx_statement (statement_id)` — 청구서 집계
- `idx_ledger_tx_category_date (member_id, category_id, occurred_on)` — 통계·예산
- `idx_ledger_tx_uncategorized (member_id, category_id, occurred_on)` — 미분류 정리는 위 인덱스로 커버
- **`idx_ledger_tx_trip (trip_id, occurred_on)`** — 여행 경비 화면이 읽는 유일한 경로(여행 v2.2, `065`)

**불변 조건 (애플리케이션에서 강제)**
1. `type='TRANSFER'` ⟺ `counter_asset_id IS NOT NULL` 이고 `asset_id <> counter_asset_id`
2. `type='TRANSFER'`는 **지출·수입 합계에 절대 포함되지 않는다** ([확정 명세 §3-2](Ledger-Spec))
3. `status='SCHEDULED'`는 **잔액에 반영되지 않는다.** 예상 잔액에만 들어간다
4. `occurred_on > 오늘` 이면 저장 시 `status='SCHEDULED'`로 강제한다([확정 명세 §4.2](Ledger-Spec))
5. `source='CARD_PAYMENT'`는 반드시 `type='TRANSFER'`다 — 카드 대금이 지출로 새는 유일한 구멍을 여기서 막는다
6. `fx_currency`가 있으면 `fx_amount`·`fx_rate`도 **셋 다 NOT NULL**이다. 셋 중 하나만 있는 상태를 만들지 않는다 — 환산 근거가 반쪽이면 나중에 검증할 수 없다
7. `amount`는 저장 시 `round(fx_amount × fx_rate)`로 계산하되 **저장 후에는 독립적인 값이다.** 거래를 수정하면 다시 계산하지만, 환율이 나중에 갱신돼도 과거 거래는 그대로다
8. `source='REFUND'`인 행은 **원 거래의 카테고리를 물려받는다.** 지출을 상쇄하는 줄은 유형상 수입이지만 「그 카테고리의 지출이 줄었다」로 읽혀야 하기 때문이다 — 이 한 줄만은 카테고리 흐름 검사(`LDG-ERR-005`)를 지나간다. 사람이 고른 값이 아니라 원 거래에서 따라온 값이다
9. `month_start_day`는 DB가 `TINYINT`다. 엔티티의 `int`를 그대로 두면 Hibernate가 `INTEGER`로 매핑해 **`validate`가 기동 시점에 깨진다** — `@JdbcTypeCode(SqlTypes.TINYINT)`를 붙인다(#1259에서 실제로 겪었다)

### 3.6 ledger_tag · ledger_transaction_tag

| ledger_tag | 타입 | 설명 |
|---|---|---|
| id / member_id / name | | `uk (member_id, name)` |

| ledger_transaction_tag | 타입 | 설명 |
|---|---|---|
| transaction_id / tag_id | BIGINT | 복합 PK |

## 4. 테이블 (v1.5)

### 4.1 ledger_statement — 청구서

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| member_id | BIGINT | NOT NULL | |
| card_asset_id | BIGINT | NOT NULL | 신용카드 |
| cycle_start / cycle_end | DATE | NOT NULL | 정산 구간 |
| payment_date | DATE | NOT NULL | 결제 예정일(영업일 보정 후) |
| status | VARCHAR(20) | NOT NULL | `COLLECTING` · `CONFIRMED` · `PARTIAL` · `PAID` |
| carried_over_amount | BIGINT | NOT NULL, DEFAULT 0 | **이월 잔액 — 별도 항목.** 사용액과 섞이지 않는다 |
| interest_fee_amount | BIGINT | NOT NULL, DEFAULT 0 | 이자·수수료 |
| adjustment_amount | BIGINT | NOT NULL, DEFAULT 0 | 차액 조정(±) |
| adjustment_category_id | BIGINT | NULL | 차액의 **원인 카테고리** |
| discount_amount | BIGINT | NOT NULL, DEFAULT 0 | 청구 할인 |
| paid_amount | BIGINT | NOT NULL, DEFAULT 0 | 실제 납부액 |
| paid_on | DATE | NULL | 실제 출금일 |
| payment_transaction_id | BIGINT | NULL | 생성된 이체 거래 |
| carried_to_statement_id | BIGINT | NULL | 잔액이 이월된 다음 청구서 |

인덱스: `uk_ledger_statement_cycle (card_asset_id, cycle_start)` UNIQUE

**산식** ([확정 명세 §7.4](Ledger-Spec)) — 저장하지 않고 조회 시 계산한다:

```
청구액 = Σ(사이클 내 사용 건)          -- ledger_transaction WHERE statement_id
       + Σ(할부 회차분)                 -- ledger_installment_round WHERE statement_id
       + carried_over_amount
       + interest_fee_amount
       + adjustment_amount
       − Σ(환불)                        -- refund_of_id 로 연결된 상쇄 거래
       − discount_amount
```

> **`carried_over_amount`는 지출이 아니다.** 청구액에는 들어가지만 통계의 지출 합계에는 절대 들어가지 않는다 — 이미 쓸 때 잡혔다([확정 명세 §7.5](Ledger-Spec)). `interest_fee_amount`만 「이자/수수료」 카테고리의 새 지출 거래로 만든다.

### 4.2 ledger_installment · ledger_installment_round

| ledger_installment | 타입 | 설명 |
|---|---|---|
| id / member_id | BIGINT | |
| transaction_id | BIGINT | 원 거래(결제 시점 전액) |
| months | TINYINT | 개월 수 |
| interest_free | BIT(1) | 무이자 여부 |
| principal | BIGINT | 원금 |
| status | VARCHAR(20) | `ACTIVE` · `SETTLED` · `CANCELED` |

| ledger_installment_round | 타입 | 설명 |
|---|---|---|
| id / installment_id | BIGINT | |
| round_no | TINYINT | 회차 (1..months) |
| billing_month | CHAR(7) | `2026-09` |
| amount | BIGINT | 회차 금액 |
| statement_id | BIGINT NULL | 편입된 청구서 |
| settled | BIT(1) | |

`uk (installment_id, round_no)` UNIQUE

> **소비 관점**은 원 거래(`transaction_id`)의 전액을 결제일 달에, **청구 관점**은 회차 금액을 각 청구월에 잡는다. 두 관점의 차이가 가장 크게 벌어지는 곳이 여기다([확정 명세 §10.1](Ledger-Spec)).
> **부채는 잔여 원금 전액**이다 — 아직 청구되지 않은 회차 포함, 무이자 여부 무관.

### 4.3 ledger_recurring — 정기 항목

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id / member_id | BIGINT | | |
| name | VARCHAR(80) | NOT NULL | |
| kind | VARCHAR(20) | NOT NULL | `SUBSCRIPTION` · `FIXED_COST` · `INSURANCE` · `TRANSFER` · `INCOME`. **표시·필터용 라벨이다. 동작은 전부 동일** |
| tx_type | VARCHAR(20) | NOT NULL | `EXPENSE` · `INCOME` · `TRANSFER` |
| amount | BIGINT | NOT NULL | 고정이면 실제, 변동이면 예상액 |
| amount_type | VARCHAR(20) | NOT NULL | `FIXED` · `VARIABLE`(공과금) |
| asset_id / counter_asset_id | BIGINT | | 결제 수단. **카드면 자동으로 그 카드 청구서에 편입** |
| category_id | BIGINT | NULL | |
| freq_type | VARCHAR(30) | NOT NULL | `WEEKLY` · `MONTHLY_DAY` · `MONTHLY_LAST` · `EVERY_N_MONTHS` · `YEARLY` · `EVERY_N_DAYS` |
| freq_interval | SMALLINT | NULL | N개월·N일의 N |
| freq_day | TINYINT | NULL | 일자 또는 요일(1~7) |
| freq_month | TINYINT | NULL | 매년 M월 |
| business_day_policy | VARCHAR(20) | NOT NULL, DEFAULT `AS_IS` | `AS_IS` · `PREV` · `NEXT`. **한국 공휴일 기준** |
| start_date / end_date | DATE | | `end_date` NULL = 무기한(점검 신호 ④) |
| posting_from | DATE | NOT NULL | **자동 기록의 하한.** 등록 시점에 `max(start_date, 오늘)`로 박는다 |
| paused_from / paused_to | DATE | NULL | 일시 정지 구간 |
| status | VARCHAR(20) | NOT NULL | `ACTIVE` · `PAUSED` · `ENDED` |
| ended_on | DATE | NULL | 해지일. **소급 해지 가능** |
| cancel_url | VARCHAR(500) | NULL | 해지 방법·고객센터 |
| memo | VARCHAR(500) | NULL | |
| **보험 속성** (v2) | | | |
| insurer / product_name / policy_no | VARCHAR | NULL | |
| insured_person | VARCHAR(40) | NULL | |
| coverage_until / payment_until | DATE | NULL | 납입 종료가 예정에 반영된다 |
| renewal_cycle_months | SMALLINT | NULL | 갱신형이면 인상 예상 표시 |
| insurance_kind | VARCHAR(20) | NULL | 실손·종신·정기·자동차·연금·기타 |

인덱스: `idx_ledger_recurring_member_status (member_id, status)`

> `posting_from`을 **`created_at`으로 갈음하지 않는다.** 감사 메타데이터는 시간대·감사 설정이
> 바뀌면 함께 흔들리는데, 「언제부터 적기 시작하는가」는 그런 값에 기대선 안 되는 도메인 값이다.
> `start_date`는 「언제부터 쓰던 구독인가」이고 `posting_from`은 「언제부터 우리가 적는가」다 —
> 과거 시작일로 새 항목을 만들었다고 지난 여섯 달치가 쏟아지면 원장이 오염된다([확정 명세 §6.3](Ledger-Spec)).
> 보험 속성은 v2다. 값이 생기기 전에 컬럼을 세워 두면 아무것도 말해 주지 않는다.

### 4.4 ledger_recurring_override — 손댄 회차만

**이 테이블이 §2.2의 하이브리드를 성립시킨다.** 사람이 건드리지 않은 회차는 행이 없다.

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| recurring_id | BIGINT | NOT NULL | |
| occurrence_date | DATE | NOT NULL | **규칙이 계산한 원래 예정일**(이동해도 이 값이 키다) |
| action | VARCHAR(20) | NOT NULL | `AMOUNT` · `SKIP` · `MOVE` · `UNPAID` · `REVERTED` |
| amount | BIGINT | NULL | `AMOUNT`일 때 |
| moved_to | DATE | NULL | `MOVE`·`UNPAID` 확정 시 실제 출금일 |
| note | VARCHAR(200) | NULL | |
| created_at | DATETIME(6) | NOT NULL | |

`uk_ledger_override (recurring_id, occurrence_date)` UNIQUE

| action | 의미 | 예정 목록 | 예상 잔액 |
|---|---|---|---|
| `AMOUNT` | 이번 회차만 금액 수정 (규칙 유지) | 수정된 금액으로 보임 | 반영 |
| `SKIP` | 이번 회차만 없던 일로 | **안 보임** | 미반영 |
| `MOVE` | 날짜 변경 | 옮긴 날짜에 보임 | 반영 |
| `UNPAID` | **미납.** 장부에서 빼고 예정에 남긴다 | **미납 표시로 계속 보임** | **계속 반영** |
| `REVERTED` | 자동 기록을 되돌림 | 안 보임 | 미반영 |

> **`UNPAID`와 `SKIP`을 절대 같은 값으로 합치지 않는다.** 미납은 삭제가 아니다 — 안 낸 돈은 여전히 내야 할 돈이므로 예정에 남고 예상 잔액에 계속 반영된다([확정 명세 §6.4](Ledger-Spec)). 이 구분이 무너지면 미납 상시 경고가 무의미해진다.
>
> `REVERTED`는 장부에서 빠져도 행이 남는다 — **「몇 달째 되돌리고 있는지」가 보여야 규칙을 정리할 마음이 생긴다.** 연속 정정 감지(`LDG-048`)가 이 행을 센다.

### 4.5 ledger_recurring_amount_history

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id / recurring_id | BIGINT | |
| effective_from | DATE | 적용 시작일 |
| amount | BIGINT | |
| changed_at | DATETIME(6) | |

"2026-03 12,000 → 17,000 (+41%)" 인상 이력. 점검 신호 ①·②가 이 표를 읽는다.

### 4.6 ledger_budget · ledger_budget_category

| ledger_budget | 타입 | 설명 |
|---|---|---|
| id / member_id | BIGINT | |
| period | CHAR(7) | `2026-08`. **`month_start_day` 기준 기간의 라벨** |
| period_start / period_end | DATE | 실제 구간(급여일 기준이면 7/25~8/24) |
| total_amount | BIGINT | 월 예산 |

`uk (member_id, period)` UNIQUE

| ledger_budget_category | 타입 | 설명 |
|---|---|---|
| budget_id / category_id | BIGINT | 복합 UNIQUE |
| amount | BIGINT | 카테고리 한도 |

> `period_start`/`period_end`를 **저장한다.** `month_start_day`를 나중에 바꾸면 과거 예산의 구간이 소급해서 달라지는데, 그러면 "지난달 같은 시점 대비"가 거짓말이 된다.

### 4.7 ledger_transaction_template — 빠른 입력 (`LDG-013`)

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id / member_id | BIGINT | |
| name | VARCHAR(60) | `출근 커피` |
| tx_type / amount / asset_id / category_id | | 기록할 값 |
| use_count | INT | 많이 쓴 순으로 대시보드 칩에 노출 |
| display_order | INT | |

대시보드의 「빠른 입력」 칩이 이 표를 읽는다. **한 번 눌러 오늘 날짜로 기록**한다.

## 5. 테이블 (v2)

### 5.1 ledger_point — 자산이 아니다

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id / member_id | BIGINT | |
| issuer | VARCHAR(60) | 마이신한포인트 · 스카이패스 |
| balance | BIGINT | 보유량 |
| unit | VARCHAR(20) | `POINT` · `MILE` |
| expires_on | DATE NULL | 소멸 예정일 → 임박 시 배지 |
| memo | VARCHAR(200) | |

> **총자산·순자산·통계 어디에도 들어가지 않는다.** 이 테이블은 원장과 조인되지 않는다 — 조인할 이유가 생기면 그건 설계가 틀어진 신호다([확정 명세 §5.4](Ledger-Spec)).

### 5.2 ledger_auto_rule

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id / member_id | BIGINT | |
| match_type | VARCHAR(20) | `CONTAINS`(v2는 이것만) |
| pattern | VARCHAR(120) | `스타벅스` |
| category_id | BIGINT | 적용 카테고리 |
| priority | INT | 낮을수록 먼저 |
| enabled | BIT(1) | |

가져오기와 **수동 입력 양쪽에** 적용한다.

### 5.3 ledger_import_batch · ledger_import_preset

| ledger_import_batch | 타입 | 설명 |
|---|---|---|
| id / member_id | BIGINT | |
| source_name / file_name | VARCHAR(200) | |
| target_asset_id | BIGINT | |
| row_count / imported_count | INT | |
| reverted_at | DATETIME(6) NULL | **배치 통째 되돌리기** |

되돌리기는 `ledger_transaction.import_batch_id`로 묶인 행을 소프트 삭제한다.

| ledger_import_preset | 타입 | 설명 |
|---|---|---|
| id / member_id / name | | `신한카드 명세서` |
| mapping_json | TEXT | `@JdbcTypeCode(LONGVARCHAR)` — **`@Lob` 금지** |
| sign_rule / date_format / thousand_sep | VARCHAR | 부호 규칙·날짜 형식·천 단위 |

### 5.4 ledger_transaction_receipt — 영수증 첨부 (`LDG-016`)

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id / transaction_id | BIGINT | 거래 1건에 다중 첨부 |
| object_key | VARCHAR(255) | MinIO 오브젝트 키 |
| content_type / byte_size | VARCHAR / BIGINT | |
| display_order | INT | |
| created_at | DATETIME(6) | |

**일상기록(Lifelog)의 MinIO 업로드 경로를 그대로 재사용한다.** 새 저장소를 만들지 않는다.

> 거래를 소프트 삭제해도 오브젝트는 즉시 지우지 않는다 — 되돌리기가 가능해야 하기 때문이다([확정 명세 §14](Ledger-Spec)). 정리는 보존 배치가 맡는다(`VisitRetentionScheduler` 선례).

`LedgerReceiptRetentionScheduler`(#1275)가 그 몫이다. **고아의 정의는 하나다** — 이 테이블의
어느 행도 가리키지 않는 `ledger/receipts/**` 키. 소프트 삭제된 거래의 영수증은 **행이 남아
있으므로 고아가 아니고**, 그래서 되돌린 거래에서 영수증만 사라지는 일은 구조적으로 없다.

**유예 기간(30일)은 「막 올렸는데 아직 안 붙은」 오브젝트를 지킨다.** 브라우저가 presigned URL로
PUT을 끝냈지만 첨부 요청이 아직 안 온 창이 실재하고, 유예 없이 지우면 그 창이 사고가 된다.
반대로 오래 붙어 있다가 어제 뗀 첨부는 오브젝트의 `lastModified`가 이미 오래됐으므로 **다음
실행에 회수된다** — 뗀 시각을 따로 적어 두지 않기 때문이다. 떼는 것을 되돌릴 수 있게 하려면
첨부 행을 소프트 삭제로 바꿔야 하고, 그건 이 배치가 아니라 첨부 API의 결정이다.

## 6. 마이그레이션 순서와 롤백

| 파일 | 슬라이스 | 내용 |
|---|---|---|
| `057-create-ledger-core.yaml` | v1 | 7개 테이블 + 기본 카테고리 프리셋 seed |
| `058-create-ledger-card-recurring.yaml` | v1.5 | 9개 테이블 + `ledger_asset` 신용카드 컬럼 |
| `059-create-ledger-import-point.yaml` | v2 | 5개 테이블 + `ledger_category` 속성 컬럼 |

- **v1 changeset에 신용카드 컬럼을 미리 넣지 않는다.** Hibernate `validate`가 통과하는 최소 집합만 각 단계에 넣는다
- `ledger_transaction`의 `fx_currency`·`fx_amount`·`fx_rate`는 **`057`에 함께 넣는다**([D-9](Ledger-Open-Items) 결정). `trip_id`만 차기 changeset으로 미룬다 — 컬럼만 서 있고 값이 없는 상태를 만들지 않는다
- FK는 걸되 `ON DELETE`를 쓰지 않는다 — 원장은 지우지 않고 상쇄하기 때문에 캐스케이드가 발동할 일이 없어야 한다
- 청약(§7.1)은 **`068-add-ledger-housing-subscription.yaml`**이다(#1389) — `ledger_asset.savings_kind` 컬럼 + `ledger_housing_subscription`. 대출·마이너스통장(§7.2~§7.6)은 **다음 번호로 따로** 온다 — **`069-create-ledger-loan.yaml`**(#1400)은 `ledger_loan` + `ledger_rate_history`까지다. 처리 기록(§7.5)·`LOAN_PAYMENT` 출처는 상환 처리(#1401)가 쓰기 시작할 때 들인다. 위의 「각 단계에 validate가 통과하는 최소 집합만」 원칙대로, 값이 생기기 전의 표를 청약 PR에서 먼저 세우지 않았다
- `ledger_housing_subscription.asset_id`에는 FK를 건다. 그래서 **기준값만 적은 청약을 지울 때는 기준값 행을 먼저 지운다** — 기준값은 원장이 아니라 외부 조회 값이라(D-18) 삭제를 막는 근거(`deleteBlockers`)가 아니다

## 7. 테이블 (청약 · 대출 · 마이너스통장)

> [덧붙인 명세](Ledger-Spec-Savings-Loan). 유형별 속성을 `ledger_asset` 컬럼으로 늘리지 않고 **1:1 표로 가른다** → [D-20](Ledger-Open-Items)

### 7.1 ledger_housing_subscription — 청약 기준값 (`LDG-007`)

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| asset_id | BIGINT | **PK**, FK | `type='SAVINGS'` · `savings_kind='HOUSING_SUBSCRIPTION'`인 자산 |
| baseline_count | INT | NULL | 청약홈 **인정 회차** |
| baseline_amount | BIGINT | NULL | 청약홈 **인정 금액** |
| baseline_through_month | CHAR(7) | NULL | 기준값이 **몇 월분까지인지** (`2026-08`). 이 다음 달부터 원장에서 센다 |
| baseline_updated_at | DATETIME(6) | NULL | |
| created_at / updated_at | DATETIME(6) | NOT NULL | |

- 세 기준값은 **셋 다 있거나 셋 다 없다.** 없으면 추정을 그리지 않는다([명세 §3.4](Ledger-Spec-Savings-Loan))
- **기준일이 아니라 기준 월이다.** 「9/13 조회」로 받으면 9월 약정일(예: 25일)이 지났는지 알 수 없어 그 달을 두 번 세거나 빠뜨린다 — 청약홈이 보여주는 「몇 월분까지 인정」을 그대로 받는다
- 인정 회차·금액은 **저장하지 않는다.** 조회 시 기준값 + 원장으로 계산한다([D-8](Ledger-Open-Items)과 같은 원칙)

```
월 상한(m) = m ≤ '2024-10' ? 100,000 : 250,000
이후 달들  = baseline_through_month < m ≤ 이번 달
입금(m)    = Σ amount FROM ledger_transaction
             WHERE type='TRANSFER' AND counter_asset_id=:청약 AND status='CONFIRMED'
               AND deleted_at IS NULL AND occurred_on의 월 = m
인정 회차  = baseline_count  + |{ m : 입금(m) > 0 }|
인정 금액  = baseline_amount + Σ min(입금(m), 월 상한(m))
```

### 7.2 ledger_loan — 대출 (`LDG-008`)

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| asset_id | BIGINT | **PK**, FK | `type='LOAN'` |
| repayment_method | VARCHAR(30) | NOT NULL | `EQUAL_PAYMENT`(원리금균등) · `EQUAL_PRINCIPAL`(원금균등) · `BULLET`(만기일시) |
| payment_asset_id | BIGINT | NOT NULL | 출금 계좌. **잔액을 갖는 자산만**(`holdsBalance`) |
| payment_day | TINYINT | NOT NULL | 1~28, 99=말일 |
| business_day_policy | VARCHAR(20) | NOT NULL, DEFAULT `AS_IS` | `AS_IS` · `PREV` · `NEXT` |
| started_on | DATE | NOT NULL | 대출 실행일 |
| maturity_date | DATE | NOT NULL | 만기일 |
| original_principal | BIGINT | NULL | 약정 원금 — **표시용**. 계산은 읽지 않는다 |
| baseline_principal | BIGINT | NOT NULL, DEFAULT 0 | 기준 원금. 새로 받는 대출은 0 |
| baseline_as_of | DATE | NOT NULL | 기준일. **이 날까지의 상환·실행은 기준 원금에 들어 있다** |
| created_at / updated_at | DATETIME(6) | NOT NULL | |

잔여 원금 — 조회 시 계산([명세 §4.2](Ledger-Spec-Savings-Loan)):

```sql
SELECT :baseline_principal
     + COALESCE(SUM(CASE WHEN asset_id=:loan         THEN amount END),0)  -- 실행
     - COALESCE(SUM(CASE WHEN counter_asset_id=:loan THEN amount END),0)  -- 상환·중도상환
FROM ledger_transaction
WHERE type='TRANSFER' AND status='CONFIRMED' AND deleted_at IS NULL
  AND occurred_on > :baseline_as_of
  AND (asset_id=:loan OR counter_asset_id=:loan);
```

**불변 조건 (애플리케이션에서 강제)**
1. `asset_id` 또는 `counter_asset_id`가 `LOAN`인 거래는 **`type='TRANSFER'`만** 허용한다(`LDG-ERR-039`)
2. 상환 이자 지출은 `asset_id = 출금 계좌`다. **대출 자산에 붙지 않는다** — 잔여 원금을 움직이지 않기 때문이다. 대출과의 연결은 §7.5가 갖는다
3. `LedgerBalances`는 `LOAN`을 잔액에도 미결제 사용액에도 넣지 않고 **세 번째 묶음(잔여 원금)**으로 모아 부채에 더한다

### 7.3 ledger_overdraft — 마이너스통장 한도 (`LDG-00A`)

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| asset_id | BIGINT | **PK**, FK | `type='CHECKING'`만 |
| limit_amount | BIGINT | NOT NULL | 한도(양수) |
| interest_day | TINYINT | NOT NULL | 이자일. 1~28, 99=말일 |
| business_day_policy | VARCHAR(20) | NOT NULL, DEFAULT `AS_IS` | |
| created_at / updated_at | DATETIME(6) | NOT NULL | |

- **행이 있으면 마이너스통장이다.** 유형은 여전히 `CHECKING`이라 기존 잔액 계산이 그대로 돈다. 한도를 떼면(행 삭제) 일반 입출금으로 돌아간다
- 순자산에서 `balance < 0`인 이 자산은 총자산 0 · 부채 `−balance`로 잡는다([명세 §5.2](Ledger-Spec-Savings-Loan))

### 7.4 ledger_rate_history — 금리 이력 (대출 · 마이너스통장 공용)

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| asset_id | BIGINT | NOT NULL | `ledger_loan` 또는 `ledger_overdraft`의 자산 |
| effective_from | DATE | NOT NULL | 적용 시작일 |
| annual_rate | DECIMAL(6,3) | NOT NULL | 연 %, 예: `4.250` |
| created_at | DATETIME(6) | NOT NULL | |

`uk_ledger_rate (asset_id, effective_from)` UNIQUE

- 회차 날짜 `d`의 금리 = `effective_from ≤ d`인 행 중 가장 늦은 것. **대출·한도를 만들 때 첫 행이 반드시 함께 생긴다**
- **금리는 `DECIMAL`이다.** 금액이 아니므로 §0의 `BIGINT` 규칙 대상이 아니고, 이자 금액만 원 단위로 반올림해 `BIGINT`가 된다

### 7.5 ledger_obligation_settlement — 상환·이자 처리 기록

대출 상환과 마통 이자는 **파생 예정**이다([§2.2](#22-예정은-손댄-것만-저장한다)). 사람이 처리한 회차만 한 행이 생긴다 — 정기 항목 override와 같은 「손댄 것만」 구조.

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| member_id | BIGINT | NOT NULL | |
| asset_id | BIGINT | NOT NULL | 대출 또는 마이너스통장 |
| kind | VARCHAR(20) | NOT NULL | `LOAN_PAYMENT` · `OVERDRAFT_INTEREST` |
| due_date | DATE | NOT NULL | **규칙이 계산한 약정일 — 영업일 보정 전.** 공휴일 데이터가 바뀌어도 키가 흔들리지 않는다(override `occurrence_date`와 같은 이유) |
| principal_amount | BIGINT | NOT NULL, DEFAULT 0 | 실제 원금(마통 이자는 0) |
| interest_amount | BIGINT | NOT NULL, DEFAULT 0 | 실제 이자 |
| estimated_principal / estimated_interest | BIGINT | NOT NULL | **처리 시점의 추정값.** 완료 판정 3(오차 3%)이 이것을 읽는다 |
| paid_on | DATE | NOT NULL | 실제 출금일 |
| principal_transaction_id | BIGINT | NULL | 이체 거래. 원금 0이면 NULL |
| interest_transaction_id | BIGINT | NULL | 지출 거래. 이자 0이면 NULL |
| created_at | DATETIME(6) | NOT NULL | |

**`uk_ledger_settlement (asset_id, kind, due_date)` UNIQUE** — 같은 회차를 두 번 처리하면 DB가 거부한다([§2.3](#23-자동-기록-중복은-unique로-막는다)과 같은 집행 방식). 사람이 두 번 누르는 것도, 두 탭에서 동시에 누르는 것도 여기서 끝난다.

- 처리를 **되돌리면** 두 거래를 소프트 삭제하고 이 행을 **지운다** — 회차가 다시 미처리(미납)로 돌아와야 하기 때문이다
- 추정값을 함께 남기는 이유: 실제 금액만 남기면 「추정이 얼마나 맞았나」를 나중에 알 길이 없다

### 7.6 ledger_transaction.source 추가

`LOAN_PAYMENT`(상환 원금 이체 · 상환 이자 지출) · `OVERDRAFT_INTEREST`(마통 이자 지출). 불변 조건 5와 같은 자리에서 **`LOAN_PAYMENT` 이체가 지출로 새지 않게** 막는다.
