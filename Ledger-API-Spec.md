# API 설계: 가계부 (Ledger)

> [확정 명세](Ledger-Spec) · [데이터 모델](Ledger-Data-Model) · [아키텍처](Ledger-Architecture) · [화면 설계](Ledger-UI-Design)
>
> 전 구간 **JWT 필수**. 링크(`s.orino.dev`)와 달리 비인증 공개 표면이 없다.
> 응답 봉투·에러 규약은 [BE 에러 처리 컨벤션](BE-Error-Convention)을 따른다. 금액은 전부 **원 단위 정수(`long`)**.

## 0. 에러 코드 (`LDG-ERR-XXX`)

| 코드 | 상황 | HTTP |
|---|---|---|
| `LDG-ERR-001` | 존재하지 않는 자산 | 404 |
| `LDG-ERR-002` | 자산 없는 거래는 만들 수 없다 | 400 |
| `LDG-ERR-003` | 이체의 출금·입금 자산이 같다 | 400 |
| `LDG-ERR-004` | 이체인데 대상 자산이 없다 | 400 |
| `LDG-ERR-005` | 카테고리 흐름(수입/지출/이체)이 거래 유형과 다르다 | 400 |
| `LDG-ERR-006` | 존재하지 않는 거래 | 404 |
| `LDG-ERR-007` | 존재하지 않는 청구서 | 404 |
| `LDG-ERR-008` | 이미 납부 완료된 청구서 | 409 |
| `LDG-ERR-009` | 결제 금액이 청구액을 넘는다 | 400 |
| `LDG-ERR-010` | 신용카드가 아닌 자산에 청구서를 요청했다 | 400 |
| `LDG-ERR-011` | 존재하지 않는 정기 항목 | 404 |
| `LDG-ERR-012` | 주기 규칙이 유효하지 않다 | 400 |
| `LDG-ERR-013` | 이미 확정된 회차는 예정 조작을 할 수 없다 | 409 |
| `LDG-ERR-014` | 카테고리 순환 참조(대분류를 자기 하위로) | 400 |
| `LDG-ERR-015` | 3단 이상 카테고리 | 400 |
| `LDG-ERR-016` | 할부 개월 수가 범위 밖 | 400 |
| `LDG-ERR-017` | 이미 되돌린 가져오기 배치 | 409 |
| `LDG-ERR-018` | 가져오기 파일 형식·매핑 오류 | 400 |
| `LDG-ERR-019` | 체크카드에 연결 계좌가 없다 | 400 |
| `LDG-ERR-020` | ECB 고시에 없는 통화 | 400 |
| `LDG-ERR-021` | 외화 3필드 중 일부만 왔다 (`fx_currency`·`fx_amount`·`fx_rate`) | 400 |
| `LDG-ERR-022` | 존재하지 않는 카테고리 | 404 |
| `LDG-ERR-034` | 이미 쓰인 자산을 삭제하려 했다 (해지로 안내) | 409 |
| `LDG-ERR-035` | 암호가 걸린 파일인데 비밀번호가 없다 | 400 |
| `LDG-ERR-036` | 파일 비밀번호가 틀렸다 | 400 |
| `LDG-ERR-039` | 대출에 이체가 아닌 거래를 붙이려 했다 | 400 |
| `LDG-ERR-040` | 청약 종류·기준값을 예·적금이 아닌 자산에 붙이려 했다 | 400 |
| `LDG-ERR-041` | 대출 속성이 유효하지 않다 (만기 ≤ 실행일 · 출금 계좌가 잔액을 갖지 않음 · 금리 없음) | 400 |
| `LDG-ERR-042` | 이미 처리한 상환·이자 회차 | 409 |
| `LDG-ERR-043` | 한도를 입출금이 아닌 자산에 붙이려 했다 | 400 |
| `LDG-ERR-044` | 그 날짜는 이 대출·통장의 회차가 아니다 | 400 |
| `LDG-ERR-045` | 기준값이 유효하지 않다 (셋 중 일부만 · 음수 · 미래 월/일) — 청약 기준값·대출 기준 원금 공용 | 400 |
| `LDG-ERR-046` | 대출로 들어가거나 대출에서 나가는 정기 항목을 만들려 했다 (#1400) | 400 |

> `037`·`038`은 가져오기(§8)가 쓴다. `039`~`046`은 청약·대출(§10).
> `046`은 설계 때 비어 있던 자리다. 카드 대금(`013`)과 같은 이유로 막는다 — 원리금은 달마다 비율이 바뀌어 금액 하나로 반복할 수 없고, 정기 이체로도 적게 두면 상환 처리와 겹쳐 원금이 두 번 빠진다([D-17](Ledger-Open-Items)).

> `022`는 구현(#1259)에서 드러난 빈자리다. 자산에는 「존재하지 않는다」(`001`)가 있는데 카테고리에는 없어서, 없는 카테고리를 붙이면 흐름 불일치(`005`)로 둘러대야 했다 — **원인을 감추는 코드**다.

## 1. 요약 — `/select` 카드와 대시보드

### `GET /api/ledger/summary`

`/select` 4번째 카드와 대시보드 상단이 함께 쓴다.

```json
{
  "monthEstimate": 1420000,
  "monthSpent": 1240000,
  "monthScheduled": 180000,
  "monthBudget": 1500000,
  "monthEndBalance": 438000,
  "remainingOutflow": 1062000,
  "overdueCount": 1,
  "uncategorizedCount": 3,
  "period": { "start": "2026-08-01", "end": "2026-08-31" }
}
```

> **요약을 못 받으면 카드의 메타 줄을 그리지 않는다.** `0`과 「모른다」는 다르다 — `WorkspaceSelectPage`의 기존 규칙이다.
> `monthEndBalance`·`remainingOutflow`·`overdueCount`는 **v1.5부터** 채워진다. v1에서는 `null`이고 화면은 그 줄을 비운다([확정 명세 §15.1](Ledger-Spec)).

### `GET /api/ledger/dashboard`

[확정 명세 §8.2](Ledger-Spec)의 2축 요약 + 다가오는 결제 5건 + 자산 요약 + 정리할 것.

```json
{
  "spending": {
    "spent": 1240000, "scheduled": 180000, "scheduledCount": 6,
    "estimate": 1420000, "budget": 1500000,
    "confirmedRatio": 0.827, "scheduledRatio": 0.12, "remaining": 80000
  },
  "cashflow": {
    "remainingOutflow": 1062000,
    "breakdown": [
      { "kind": "CARD_PAYMENT", "label": "카드 대금", "amount": 842000, "date": "2026-09-14", "assetName": "국민은행 급여통장" },
      { "kind": "RECURRING_TRANSFER", "label": "자동이체", "amount": 220000, "count": 3 }
    ],
    "currentBalance": 1500000,
    "monthEndBalance": 438000
  },
  "upcoming": [ /* D-day 순 5건 */ ],
  "netWorth": { "totalAssets": 6410300, "liabilities": -1700500, "netWorth": 4709800 },
  "income": { "amount": 3850000, "note": "급여 3,850,000 · 8월 25일 입금 확정" },
  "todo": { "uncategorized": 3, "overdue": 1 }
}
```

> `spending`과 `cashflow`를 **한 객체로 합치지 않는다.** 다른 질문에 답하고 카드 대금·이체가 서로 다르게 들어간다([확정 명세 §8.2](Ledger-Spec)).

## 2. 자산

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/api/ledger/assets` | 그룹별 자산 + 그룹 합계 + 총자산·부채·순자산 + 숨긴 자산 |
| POST | `/api/ledger/assets` | 생성 |
| PATCH | `/api/ledger/assets/{id}` | 수정 (숨김·순서 포함) |
| GET | `/api/ledger/assets/{id}` | 상세 — 잔액·추이(`range=day\|month\|year`)·카테고리 분포 + `deletable`·`deleteBlockers` |
| GET | `/api/ledger/assets/{id}/transactions` | 그 자산의 내역 (**running balance 포함**) |
| DELETE | `/api/ledger/assets/{id}` | 삭제 — **아직 아무것도 붙지 않은 자산만**(→ `LDG-ERR-034`) |

> ⚠️ **연결 계좌의 내역에는 그 계좌를 물고 있는 체크카드의 거래가 함께 들어간다.** 카드로 쓴 돈은 카드에 붙지만 실제로 빠지는 곳은 이 계좌다([D-4](Ledger-Open-Items)) — 빼고 그리면 **자산 목록의 잔액과 상세의 running balance가 어긋난다**(#1259에서 실제로 12,000원 갈렸다). 추이와 카테고리 분포도 같은 집합을 본다.
> 저장된 잔액을 두지 않기로 한 이유가 그 어긋남인데([D-8](Ledger-Open-Items)), 화면 둘이 다른 값을 말하면 같은 문제가 자리만 옮긴 것이다.
| POST | `/api/ledger/assets/{id}/reconcile` | **잔액 맞추기** — 실제 잔액 → 조정 거래 생성 |
| GET/POST/PATCH | `/api/ledger/asset-groups` | 그룹 |

> ⚠️ **삭제와 해지는 다르다.** `PATCH {hidden: true}`는 목록에서만 내리고 과거 내역을 그대로 둔다 —
> 자산을 없애면 그 내역이 가리킬 곳을 잃기 때문에, **한 번이라도 쓴 자산에는 해지만 열려 있다**.
> `DELETE`는 거래(지운 것 포함)·정기 항목·템플릿·다른 자산의 연결이 **하나도 없을 때만** 통하고,
> 아니면 `409 LDG-ERR-034`로 거부한다. 잘못 만든 줄 하나를 되돌릴 길이 없으면 「숨긴 자산」에 쓰레기가 쌓인다.
> 기본 자산(`settings.defaultAssetId`)으로 걸려 있으면 그 설정만 풀고 지운다.
> **유형(`type`)은 수정 대상이 아니다** — 통장이 신용카드가 되면 쌓인 거래의 의미가 잔액에서 청구액으로 바뀐다.

> **청구서는 막는 근거가 아니다**(#1316). 사이클을 등록한 카드에는 거래가 없어도 청구서 자리표가 생길 수 있는데,
> 그걸 「이미 쓰였다」로 세면 아무것도 적지 않은 카드가 영영 지워지지 않는다. 청구서는 **파생**이라 카드와 함께 지운다
> — 납부·할부는 결국 거래로 남으므로 거래 검사에서 걸린다.
>
> **막은 이유는 이름으로 돌려준다.** 상세가 `deletable: false`와 함께
> `deleteBlockers: ["TRANSACTION" | "DELETED_TRANSACTION" | "RECURRING" | "TEMPLATE" | "LINKED_ASSET"]`를 준다.
> 화면은 이걸로 버튼을 열지 말지 정하고 이유를 적는다 — 특히 `DELETED_TRANSACTION`(지운 거래가 행으로 남아 있다)은
> 말해 주지 않으면 사용자가 알 길이 없다: **「아무것도 안 적었는데 왜 안 지워지지」**의 답이 이것이다.

`POST /assets/{id}/reconcile`

```json
{ "actualBalance": 1487000, "occurredOn": "2026-08-28", "memo": "ATM 확인" }
→ 201 { "adjustmentTransactionId": 8812, "difference": -13000 }
```

> 차액이 0이면 거래를 만들지 않고 `204`. **어긋남을 감추지 않되, 없는 거래를 만들지도 않는다.**

## 3. 거래

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/api/ledger/transactions` | 내역. **확정 + 예정 통합** |
| POST | `/api/ledger/transactions` | 입력 |
| PATCH | `/api/ledger/transactions/{id}` | 수정 |
| DELETE | `/api/ledger/transactions/{id}` | 소프트 삭제 (되돌리기 가능) |
| POST | `/api/ledger/transactions/{id}/refund` | **상쇄 거래 생성** (전액·부분) |
| POST | `/api/ledger/transactions/bulk` | 일괄 편집·삭제. **여행에 붙이는 길은 여기 없다** → [여행 API](Travel-API-Spec) |
| GET | `/api/ledger/transactions/suggest?q=` | 내용 자동완성 → 과거의 카테고리·자산 제안 |
| GET | `/api/ledger/transactions/calendar?month=` | 일별 합계 (과거=실제, 미래=예정) |

`GET /transactions` 파라미터

| 이름 | 값 | 설명 |
|---|---|---|
| `from` / `to` | date | 기본: 이번 달 1일 ~ **오늘+30일** |
| `filter` | `all` · `confirmed` · `scheduled` | 기본 `all` |
| `assetId` `categoryId` `tag` `q` | | |
| `minAmount` `maxAmount` | long | |
| `tripId` | long | **그 여행에 붙은 거래만** (여행 v2.2). 여행 경비 화면이 쓰는 파라미터다 |
| `excludeTrip` | bool | 여행 제외 — 평상시 지출만 본다 (여행 v2.2) |

응답은 **날짜 그룹 + 오늘 기준선**이 그려지도록 정렬해 내려준다.

```json
{
  "todayLine": "2026-08-28",
  "monthTotals": { "income": 3850000, "expense": 1240000, "transfer": 168000,
                   "scheduledExpense": 180000, "scheduledCount": 6 },
  "groups": [
    { "date": "2026-08-28", "income": 0, "expense": 13500, "items": [ … ] }
  ],
  "scheduled": [
    { "kind": "RECURRING", "recurringId": 12, "occurrenceDate": "2026-08-31",
      "dday": 3, "title": "넷플릭스 프리미엄", "amount": 17000,
      "categoryName": "구독", "assetName": "신한 Deep Dream",
      "type": "EXPENSE", "estimated": false, "overdue": false }
  ]
}
```

> **`scheduled`를 별도 배열로 내려도 화면은 한 스크롤로 그린다.** 배열을 나눈 것은 기준선을 서버가 정하기 위함이지 화면을 나누라는 뜻이 아니다([확정 명세 §8.3](Ledger-Spec)).

`POST /transactions`

```json
{
  "type": "EXPENSE", "amount": 4500, "occurredOn": "2026-08-28",
  "assetId": 3, "categoryId": 21, "title": "스타벅스 역삼",
  "memo": null, "tags": ["회사"],
  "installment": { "months": 6, "interestFree": true },
  "fx": null, "tripId": null
}
```

- `occurredOn`이 **미래면 `status='SCHEDULED'`로 저장**하고 응답에 `"savedAs": "SCHEDULED"`를 담는다. 화면은 그 사실을 알려준다
- `categoryId`는 **생략 가능**(미분류)
- `type='TRANSFER'`면 `counterAssetId` 필수
- **`tripId`**(여행 v2.2) — 여행 경비의 빠른 입력 시트가 이 필드를 채워 보낸다. 여행 모듈은 **자기 지출 엔드포인트를 갖지 않는다**(원장은 하나 — §11.2). 없는 여행·남의 여행이면 404

**외화 거래** — `amount`를 보내지 않고 `fx`를 보낸다. 서버가 `round(fx.amount × rate)`로 `amount`를 확정한다.

```json
{ "type": "EXPENSE", "occurredOn": "2026-10-25", "assetId": 3, "categoryId": 21,
  "title": "이치란 라멘",
  "fx": { "currency": "JPY", "amount": 1280.00, "rate": null } }
→ 201 { "amount": 12160, "fx": { "currency": "JPY", "amount": 1280.00, "rate": 9.5000 } }
```

- `fx.rate`가 `null`이면 **ECB 고시로 서버가 채우고, 그 값을 거래에 고정한다.** 조회 시점으로 재계산하지 않는다 — 재계산하면 과거 지출액이 매일 바뀐다
  - ⚠️ **과거 날짜의 고시는 가져올 수 없다.** `EcbRatesClient`는 최신 고시표 한 벌만 준다(#1259). 그래서 `on`은 어떤 거래인지 알리는 값일 뿐이고 실제로 쓰는 것은 최신 고시(그 `referenceDate`를 응답에 담는다)다. 원장이 상하지는 않는다 — **무엇을 썼든 저장하는 순간 고정**되기 때문이다
- **조회(`GET /fx/rate`)도 실패를 에러로 올리지 않는다.** ECB에 닿지 못하면 `rate: null`이 오고, 화면은 그때 직접 입력 칸을 연다. 500을 내면 외화 입력 자체가 막힌다
- **환율을 못 가져와도 400을 내지 않는다.** `fx.rate`를 직접 보내면 그대로 쓰고, 그것도 없으면 `amount`만 보내 원화 거래로 적는다. 기록을 막느니 근거가 약한 채로 남긴다
- 수정 시 `fx`를 바꾸면 `amount`가 다시 계산된다. 카드사가 실제 적용한 환율이 청구서에 찍힌 뒤 고치는 정상 경로다
- 응답의 `fx`는 **표시용**이다. 통계·예산·잔액은 전부 `amount`로만 집계한다

### 3.1 환율 조회

`GET /api/ledger/fx/rate?currency=JPY&on=2026-10-25` → `{ "currency": "JPY", "rate": 9.5000, "referenceDate": "2026-10-24", "source": "ECB" }`

기존 `ExchangeRateService`(`planner/travel/tools`)를 조회 용도로 참조한다. **새 외부 API를 들이지 않는다**([D-3](Ledger-Open-Items)).

## 4. 예정

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/api/ledger/upcoming?days=30` | **4출처 UNION** + 종류별 집계 + 최저 예상 잔액 |
| GET | `/api/ledger/upcoming/balance-curve?days=30` | 일자별 예상 잔액 (v2) |
| PATCH | `/api/ledger/upcoming/occurrence` | 회차 조작 — 금액·건너뛰기·날짜·미납 |
| POST | `/api/ledger/upcoming/occurrence/confirm` | 미납 건을 **실제 출금일로 확정** |
| POST | `/api/ledger/upcoming/{txId}/promote` | 직접 예약 → 정기 항목 승격 (v2) |

`PATCH /upcoming/occurrence`

```json
{ "recurringId": 12, "occurrenceDate": "2026-09-02",
  "action": "UNPAID", "amount": null, "movedTo": null, "note": "카드 정지" }
```

`action`: `AMOUNT` · `SKIP` · `MOVE` · `UNPAID` · `REVERTED`

> **`UNPAID`는 응답에서 사라지지 않는다.** 미납 건은 `overdue: true`로 예정 목록에 계속 나오고 예상 잔액에 계속 반영된다. **「무시」에 해당하는 action은 없다** — 의도적으로 넣지 않았다([확정 명세 §6.4](Ledger-Spec)).

`GET /upcoming` 응답 발췌

```json
{
  "from": "2026-08-29", "to": "2026-09-28", "days": 30,
  "stats": { "outflow": 1159300, "income": 3850000,
             "currentBalance": 3000000, "expectedBalance": 5690700,
             "minBalance": { "amount": 340700, "date": "2026-09-25",
                             "reason": "청약 이체" },
             "count": 14,
             "byKind": { "RECURRING": 9, "ONE_OFF": 2, "CARD_PAYMENT": 2, "INSTALLMENT": 1 } },
  "items": [
    { "kind": "CARD_PAYMENT", "statementId": 7, "date": "2026-09-14", "dday": 17,
      "title": "카드 대금 · 신한 Deep Dream", "amount": 842000, "flow": "TRANSFER",
      "isTransfer": true, "overdue": false, "estimated": false,
      "categoryId": null, "assetId": 3, "assetName": "국민은행 급여통장" }
  ]
}
```

> **`currentBalance`·`expectedBalance`·`minBalance`는 「쓸 수 있는 돈」 기준이고 저축을 뺀다.**
> [확정 명세 §8.4](Ledger-Spec)의 산식이 이체를 빼는 이유가 여기 있다 — 청약으로 옮긴 돈은
> 총자산에 남지만 이번 달 쓸 수 있는 돈은 아니다. 저축까지 넣으면 계좌 간 이체가 늘 상쇄돼
> 「청약 이체 직후 바닥」이 영원히 보이지 않는다.
>
> **집계 중(`COLLECTING`) 청구서도 카드 결제 예정에 들어간다.** 마감된 것만 세면
> 「이번 달 카드값」이 통째로 빠진다.
>
> **카드로 나가는 정기 회차는 예상 잔액을 줄이지 않는다.** 그 돈은 결제일에 카드 대금으로
> 한 번에 빠진다 — 여기서도 빼면 같은 돈이 두 번 나간다. 같은 이유로 이미 청구서에 붙은
> 할부 회차는 「할부 잔여」에서 빠진다.

`GET /transactions/calendar?month=2026-08` (`LDG-021`)

```json
{ "month": "2026-08", "todayLine": "2026-08-29",
  "days": [ { "date": "2026-08-29", "income": 0, "expense": 480000,
              "scheduledIncome": 0, "scheduledExpense": 0, "scheduledTransfer": 0 } ] }
```

**과거는 확정, 미래는 예정**을 따로 담는다 — 한 칸에 합치면 화면이 연하게 그릴 수 없다.
예정 쪽은 `GET /upcoming`과 **같은 4출처**에서 온다: 직접 예약만 세면 예정 목록에는 있는
카드 대금이 캘린더에는 없게 되고, **두 화면이 서로 다른 말을 하는 것**이 이 모듈에서 가장
나쁜 종류의 버그다. 구간은 달력 그대로이고 월 시작일 설정을 적용하지 않는다.

**지난 회차는 예정으로 그리지 않는다.** 지난 회차는 셋 중 하나다 — 적혔으면 원장에 있고,
안 적혔으면 건너뛰었거나 되돌렸거나 미납이다. 앞의 둘은 안 보여야 하고 미납만 따로 붙는다.

## 5. 카드 · 청구서

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/api/ledger/cards` | 보유 카드 목록 + 결제 예정액 + 실적 진행률(v2) |
| GET | `/api/ledger/cards/{assetId}/statements` | 청구서 목록 + 현재 사이클 |
| GET | `/api/ledger/cards/{assetId}/statements/{id}` | **산식 브레이크다운** |
| GET | `/api/ledger/statements/{id}/transactions` | 그 청구서에 편입된 사용 건 |
| POST | `/api/ledger/statements/{id}/pay` | **결제 처리** |
| POST | `/api/ledger/statements/{id}/adjust` | 차액 조정 |
| GET | `/api/ledger/cards/{assetId}/installments` | 할부 잔여 |

`GET /statements/{id}` — [확정 명세 §7.4](Ledger-Spec) 산식을 **항목 그대로** 내려준다

```json
{
  "id": 7, "status": "CONFIRMED",
  "cycle": { "start": "2026-08-01", "end": "2026-08-31" },
  "paymentDate": "2026-09-14",
  "breakdown": {
    "usage": { "amount": 782000, "count": 34 },
    "installment": { "amount": 90000, "count": 2 },
    "carriedOver": 0,
    "interestFee": 0,
    "refund": -30000,
    "discount": 0,
    "adjustment": 0
  },
  "total": 842000
}
```

`POST /statements/{id}/pay`

```json
{ "mode": "PARTIAL", "amount": 400000, "paymentAssetId": 1, "paidOn": "2026-09-14" }
```

```json
→ 200 {
  "status": "PARTIAL",
  "paidAmount": 400000,
  "carriedOver": 442000,
  "carriedToStatementId": 8,
  "transferTransactionId": 9014,
  "notice": "남은 442,000은 부채로 계속 잡히고 다음 청구서에 별도 항목으로 편입됩니다."
}
```

- 생성되는 거래는 **반드시 `type='TRANSFER'` · `source='CARD_PAYMENT'`** 다. 지출 합계에 들어가지 않는다
- `mode: "FULL"`이면 `amount`를 무시하고 청구액 전액으로 처리한다
- 리볼빙 수수료는 **다음 청구서의 `interestFee`** 로 들어가고, 그때 「이자/수수료」 카테고리 **지출 거래**가 하나 생긴다

## 6. 정기 항목

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/api/ledger/recurring` | 목록 + 스탯(월 고정비·연 환산·구독 수) + **점검 신호 4종** |
| POST | `/api/ledger/recurring` | 생성 |
| PATCH | `/api/ledger/recurring/{id}` | 수정 — **이후 예정에 즉시 반영, 과거 내역 불변** |
| POST | `/api/ledger/recurring/{id}/pause` | 일시 정지 (기간) |
| POST | `/api/ledger/recurring/{id}/end` | 해지 (**소급 해지 시 일괄 되돌리기 여부를 묻는다**) |
| POST | `/api/ledger/recurring/{id}/resume` | 재개 |
| GET | `/api/ledger/recurring/{id}/history` | 금액 변경 이력 + 미발생 이력 |

`POST /recurring/{id}/end`

```json
{ "endedOn": "2026-07-01", "revertPostedAfter": true }
→ 200 { "reverted": 2, "message": "7월 1일 이후 자동 기록된 2건을 되돌렸습니다." }
```

> `revertPostedAfter`를 **기본값 없이 명시적으로 받는다.** 소급 해지는 이미 원장에 들어간 것을 지우는 유일한 경로라 사람이 매번 답해야 한다.

점검 신호(`signals`) — [확정 명세 §6.6](Ledger-Spec)

```json
"signals": {
  "priceIncreased": [ { "recurringId": 12, "from": 12000, "to": 17000, "changedOn": "2026-03-01" } ],
  "trialEnding":    [ { "recurringId": 30, "endsOn": "2026-08-30", "amount": 4990 } ],
  "longUnchanged":  [ 13, 14, 22 ],
  "noEndDate":      [ 11, 12, 13, 18, 20 ]
}
```

`trialEnding`은 **아직 한 번도 안 나갔는데 곧 처음 나가는** 항목이다(`endsOn` = `start_date`).
별도 컬럼을 두지 않는다 — 「무료 체험 중」은 저장할 상태가 아니라 두 사실에서 나오는 판정이다.

같은 응답의 `overdue[]`가 **미납 회차**를 담는다. 대시보드 상시 경고가 이 배열을 읽고,
확정하거나 건너뛰어야만 사라진다([확정 명세 §6.4](Ledger-Spec)).

```json
"overdue": [ { "recurringId": 12, "name": "실손보험", "occurrenceDate": "2026-08-20",
               "amount": 42000, "daysOverdue": 9, "note": "잔고 부족" } ]
```

`POST /upcoming/occurrence/confirm`은 **`UNPAID`로 표시된 회차에서만** 동작한다(아니면 `LDG-ERR-012`).
손대지 않은 회차는 스케줄러가 적는다 — 여기로 들어오면 같은 회차가 두 경로로 적히는 문이 열린다.
확정은 새 거래를 넣지 않고 **그 회차의 행을 되살려 날짜를 옮긴다**: 안 빠진 게 아니라 늦게 빠진 것이고,
`UNIQUE(recurring_id, occurrence_date)`가 그 자리를 이미 잡고 있다.

## 7. 예산 · 통계 · 설정

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET/PUT | `/api/ledger/budget?period=2026-08` | 월·카테고리 예산 + 진행률 + 하루 사용 가능액 |

| GET | `/api/ledger/stats?period=&perspective=&excludeTrip=` | 카테고리·자산별·고정/변동·연간 |
| GET | `/api/ledger/stats/search` | 복합 검색 (기간·금액 범위·태그·내용) |
| GET | `/api/ledger/export?from=&to=&format=csv\|xlsx` | 내보내기 — **재가져오기 가능한 형식** |
| POST | `/api/ledger/import/analyze` | 1단계 — 머리글·표본·프리셋 |
| POST | `/api/ledger/import/preview` | 2단계 — 중복 후보(원장 · 앞 파일) · 형식 오류 · 자동 분류 결과 |
| POST | `/api/ledger/import/execute` | 3단계 — 넣을 줄 번호를 받아 실행 (파일마다 배치 하나) |
| GET | `/api/ledger/import/batches` | 가져오기 이력 (되돌린 것 포함) |
| POST | `/api/ledger/import/batches/{id}/revert` | 배치 되돌리기 |
| GET/POST/DELETE | `/api/ledger/import/presets` | 매핑 프리셋 (동봉 프리셋은 수정·삭제 불가) |
| GET/PATCH | `/api/ledger/settings` | 월 시작일·기본 자산·기본 관점 |
| GET/POST/PATCH/DELETE | `/api/ledger/categories` | 카테고리 (통합 포함) |
| GET/POST/DELETE | `/api/ledger/auto-rules` | 자동 분류 규칙 (v2) |
| GET/POST | `/api/ledger/points` | 포인트 (v2) |

**여행에 붙이기는 가계부 API가 아니다** (여행 v2.2 · #1327에서 자리를 옮겼다)

`POST /api/travel/trips/{tripId}/expenses/attach` — [여행 API §11](Travel-API-Spec)에 있다.

「어느 여행의 지출인가」를 정하는 것은 **여행이 아는 일**이다. 가계부의 일괄 편집에 두면 가계부가 여행의 존재와 소유권을 알아야 하고, 그때부터 의존이 양방향이 된다. 가계부가 여행에 대해 아는 것은 **`trip_id` 한 칸과 그것으로 거르는 방법**까지다.

가계부에 남는 것은 둘뿐이다.

- `POST /transactions`의 **`tripId`** — 빠른 입력 시트가 적으면서 붙이는 경로(§10.3). 없는 여행·남의 여행이면 404
- `GET /transactions?tripId=` · **`?excludeTrip=true`** — 목록과 **상단 합계에 같은 필터가 함께 걸린다.** 목록만 걸면 「13건」 위에 320만이 적히고 어느 쪽이 맞는지 알 수 없다

`GET /budget` 응답 발췌

```json
{ "period": "2026-08", "periodStart": "2026-08-01", "periodEnd": "2026-08-31",
  "totalAmount": 2000000, "fixedCostTotal": 17000, "spendable": 1983000,
  "spent": 480000, "scheduled": 120000, "remaining": 1400000,
  "daysLeft": 3, "dailyAllowance": 466666, "tripExpense": 410000,
  "categories": [ { "categoryId": 4, "name": "식비", "amount": 800000,
                    "spent": 480000, "scheduled": 0 } ] }
```

`tripExpense`(여행 v2.2)는 그 기간의 **여행 연결 지출 합**이다. **게이지에도 `spent`에도 들어가지 않는다** — 화면은 게이지 아래 「이 달 여행으로 41만 / 월 예산에는 세지 않음」 한 줄로만 쓴다(§9 · [여행 v2.2 §5.2](Travel-Spec-v2-2)). 합계에 넣으면 여행 간 달은 항상 예산 초과가 되고, 아예 안 알리면 합계가 안 맞는 것으로 보인다.

**게이지는 2단이다**([확정 명세 §8.2](Ledger-Spec)) — `spent`가 진한 부분, `scheduled`가 연한 부분.
`scheduled`는 **`GET /upcoming`과 같은 4출처**에서 오되 **지출만** 센다: 직접 예약만 세면 정기
항목이 통째로 빠지고, 카드 대금·할부는 이체라 소비 축에 들어가지 않는다.

`PUT`은 **통째로 갈아 끼운다** — 보낸 카테고리 목록이 곧 그 달의 전부다. 「보낸 것만 바꾼다」로
두면 화면에서 지운 한도가 남아 사람이 고칠 수 없는 값이 된다.

`period`를 생략하면 오늘이 속한 구간이다. 예산을 세우지 않은 달도 200을 주고 `totalAmount: 0`에
쓴 돈만 채워 내린다 — 「예산이 없다」가 조회 실패일 이유가 없다.

`GET /stats` — 관점 전환 시 **차이 금액을 서버가 계산해 내려준다**

```json
{
  "perspective": "SPEND",
  "excludeTrip": false,
  "total": 1022000,
  "perspectiveDiff": { "other": "BILLING", "otherTotal": 542000, "diff": -480000,
                       "reason": "할부와 카드 사이클 경계 때문" },
  "byCategory": [ … ], "byAsset": [ … ],
  "fixedVsVariable": { "fixed": 542000, "variable": 180000, "unclassified": 300000 },
  "monthly": [ { "month": "2026-08", "expense": 1022000, "income": 3000000,
                 "fixed": 542000, "variable": 180000, "unclassified": 300000,
                 "netWorth": null } ],
  "settlement": { "year": 2026, "income": 3000000, "expense": 522000,
                  "savingRate": 0.826, "highestMonth": "2026-08", "lowestMonth": "2026-08" }
}
```

- **`total`과 그것을 나눠 갖는 목록은 모두 같은 관점이다** — `byCategory`·`byAsset`·
  `fixedVsVariable`. 하나만 소비 기준으로 두면 합계에 없는 돈이 비율을 차지한다
- `reason`은 벌어지지 않으면 `null`이다. **원인이 둘이면 둘 다 적는다**
- `monthly[].unclassified`를 **빼지 않는다**: `fixed + variable + unclassified = expense`.
  빼면 화면 막대가 그 달 지출보다 짧아지고 왜 짧은지는 응답 어디에도 없다
- `monthly`·`settlement`는 **관점을 따르지 않는다**(항상 쓴 날 기준) — 달마다 카드 사이클로
  흔들리면 습관이 안 보인다
- **`excludeTrip`은 반대로 화면 전체에 걸린다** — `byCategory`·`byAsset`·`fixedVsVariable`은
  물론 `monthly`·`settlement`·`comparison`까지. 관점과 달리 이건 「무엇을 세는가」를 바꾸는
  필터라, 이번 달만 거르고 추이를 그대로 두면 막대 열두 개 중 하나만 다른 규칙으로 그려진다.
  할부로 산 여행 지출은 **회차까지 함께** 빠진다 — 원 거래만 빼면 여행을 반만 뺀 셈이다
- 응답이 `excludeTrip`을 **되돌려 준다**. 화면이 제 요청만 믿고 라벨을 달지 않게 하려는 것으로,
  `perspective`를 되돌려 주는 것과 같은 이유다
- **기본은 꺼짐이다**(§11.2) — 통계는 여행도 섞어 세는 것이 기본이고, 여행은 걷어 낼 수 있는
  렌즈다. 여행 지출을 아예 안 세는 곳은 월 예산 게이지 하나뿐이다
- `savingRate`는 수입이 없으면 `null`이다. 0은 「하나도 못 모았다」로 읽힌다
- `netWorth`는 **원장에서 파생한다**(D-8) — 월말 스냅샷 테이블을 두지 않는다. 갈라지는 순간이
  생기면 어느 쪽이 맞는지 알 방법이 없다. 진행 중인 달은 **오늘까지** 센다
- `netWorth`는 아직 오지 않은 달에 `null`이다. 0으로 채우면 「자산이 0원이었다」가 된다

> **청구서·예정·예상 잔액 API는 `perspective` 파라미터를 받지 않는다.** 항상 청구 기준이다([확정 명세 §10.1](Ledger-Spec)).

**가져오기에는 `merge`가 없다.** 중복 후보는 `preview`가 `duplicateOf`로 알려줄 뿐이고,
처리 방법은 `execute`의 `rowNumbers`에서 그 줄을 빼는 것 하나뿐이다([확정 명세 §10.3](Ledger-Spec) · `LDG-092`).

- `preview`는 줄마다 `assetId`·`assetName`을 함께 내린다 — 매핑에 자산 열이 있으면 그 이름으로
  찾고, 못 찾으면 화면에서 고른 기본 자산이 받는다. **백업을 되돌릴 때 계좌가 뭉치지 않게 하는 것**이
  이 열의 목적이다
- `execute`는 중복이라고 거르지 않는다. 미리보기에서 본 것과 결과가 달라지면 미리보기가 거짓말이 된다
- 파일은 단계마다 다시 올린다. 서버에 임시 저장하지 않는다

`PATCH /categories/{id}/merge`

```json
{ "targetCategoryId": 30 }
→ 200 { "movedTransactions": 142 }
```

내역이 함께 따라간다. 원본은 `archived`로 남고 **거래는 지워지지 않는다.**

## 8. 가져오기 (v2)

| 메서드 | 경로 | 설명 |
|---|---|---|
| POST | `/api/ledger/import/analyze` | 파일 **한 장** → 시트·헤더 인식 (+ `password` · `headerRow`) |
| POST | `/api/ledger/import/preview` | 파일 **여러 장** + 파일별 매핑 → **중복 후보·미분류·형식 오류** |
| POST | `/api/ledger/import/execute` | 파일마다 배치 하나 (한 트랜잭션) |
| GET | `/api/ledger/import/batches` | 이력 |
| POST | `/api/ledger/import/batches/{id}/revert` | **배치 통째 되돌리기** |
| GET/POST/DELETE | `/api/ledger/import/presets` | 매핑 프리셋 |

### 은행 파일을 받은 그대로(#1318)

**암호가 걸린 xlsx를 그대로 받는다.** 은행 거래내역은 비밀번호를 걸어 내려주는 것이 기본이라,
받지 않으면 사람이 엑셀로 열어 암호를 풀고 다시 저장하는 단계를 매번 거쳐야 한다.
세 단계(`analyze`·`preview`·`execute`) 모두 `password`를 함께 받는다 — 파일을 서버에 두지 않고
단계마다 다시 올리므로 비밀번호도 그때마다 온다. **저장하지 않는다.**

- 암호가 걸렸는데 비밀번호가 없으면 `400 LDG-ERR-035`, 틀리면 `400 LDG-ERR-036`
- 「형식이 틀렸다」(`LDG-ERR-023`)로 뭉뚱그리지 않는다 — **.xlsx가 맞는데** 형식 탓을 하면
  사람은 무엇을 고쳐야 할지 알 수 없다

**머리글 줄을 찾아 준다.** 카카오뱅크 파일은 앞 10줄이 제목·성명·계좌번호·주의사항이고 11행이
머리글이다. `analyze`가 `headerRow`(0부터)를 함께 주고, `headers`·`sample`·`totalRows`도 그 줄을
기준으로 센다. 화면의 「건너뛸 머리글 줄 수」는 `headerRow + 1`로 채운다.
찾는 방법은 **모양이 이어지는가**다 — 머리글은 그 아래로 같은 칸들이 채워진 줄이 죽 이어지고,
안내문은 한두 줄 뒤 끊긴다. 못 찾으면 `0`이라 머리글 없는 파일도 지금까지처럼 동작한다.

- **날짜가 든 줄은 머리글 후보가 아니다**(#1381). 국민은행은 머리글이 10칸인데 첫 거래가 ATM 출금처럼
  보낸분·메모가 빈 줄이면 조건에 못 미쳐 연속이 끊기고, 칸이 적은 **첫 거래 줄이 머리글로 잡혀
  그 거래가 조용히 빠졌다**(실제 파일 9장 중 3장)
- 날짜는 있는데 칸이 덜 찬 줄은 **세지 않되 연속을 끊지도 않는다** — 거래이기 때문이다
- 통째로 빈 행도 **자리를 지킨다.** 시트 반복자가 빈 행을 건너뛰면 그 아래 줄 번호가 당겨져,
  사람이 엑셀을 보고 적은 「건너뛸 줄 수」가 한 줄 밀린다

### 구형 .xls(#1381)

**국민은행은 거래내역을 구형 `.xls`(BIFF8)로 내려준다.** `.xlsx`와 같은 흐름으로 받는다 — 읽는 HSSF는
이미 쓰는 `poi` jar에 들어 있어 의존성이 늘지 않는다. `LDG-ERR-023`은 「CSV 또는 엑셀(.xlsx·.xls)」이다.

- KB 거래내역조회 파일 모양: 조회기간·계좌번호·예금종류 3줄 → 빈 행 → **5행 머리글**
  `거래일시·적요·보낸분/받는분·송금메모·출금액·입금액·잔액·거래점·구분·메모` → 거래 → 끝의 `합계` 수식 줄.
  출금·입금 두 열(`outflow`·`inflow`)로 맞추고, 쓰지 않은 쪽은 `0`이다
- 끝의 `합계` 줄은 날짜가 없어 **형식 오류로 보이고** 기본 선택에서 빠진다(조용히 버리지 않는다)
- 암호 걸린 `.xls`도 `password`로 푼다. 없음·틀림은 `.xlsx`와 같은 `LDG-ERR-035`·`036`
- POI는 `.xls` 비밀번호를 **스레드에 붙여 둔다** — 열고 나면 반드시 비운다. 남기면 같은 스레드의
  다음 요청이 앞사람 비밀번호로 파일을 연다

### 파일 여러 장(#1320)

`preview`·`execute`는 **파일 목록**을 받는다. `files` 파트를 파일 수만큼 붙이고, `request`의
`files` 배열이 **같은 순서로** 짝을 짓는다. 수가 어긋나면 짐작하지 않고 `400 LDG-ERR-038`으로
거부한다 — 짝이 밀린 채로 읽으면 은행 파일이 카드 매핑으로 해석되고, 그 결과는 「오류」가 아니라
**그럴듯하게 틀린 줄**이라 사람이 찾지 못한다.

`analyze`는 그대로 **파일 한 장씩** 묻는다. 파일마다 머리글이 다를 수 있고, 화면도 고른 즉시
한 장씩 읽어 상태를 보여준다.

**설정은 파일마다 따로 온다** — `{assetId, mapping, skipRows, dateFormat, password}`. 은행 내역과
카드 명세서를 함께 올릴 수 있어야 하고, 그 둘은 열 구성도 들어갈 자산도 다르다.

**한 요청에 다 오는 것이 파일끼리 겹치는 줄을 보기 위한 조건이다.** 파일마다 따로 물으면 두 번째
파일을 볼 때 첫 파일은 아직 원장에도 없어서 중복으로 걸리지 않는다.

한도: 파일 **20장**(`LDG-ERR-037`) · 줄 수는 **합계** 20,000줄(`LDG-ERR-025`). 파일마다 따로 세면
스무 장으로 상한의 스무 배가 들어오고, 줄 수만 막으면 스무 줄짜리 파일 천 장이 같은 곳에 닿는다.

`POST /import/preview` 요청

```
multipart/form-data
  files   = 2026-01.csv
  files   = 2026-02.csv
  request = {"files": [
              {"assetId": 3, "skipRows": 1, "mapping": {"date": 0, "title": 1, "amount": 2}},
              {"assetId": 3, "skipRows": 1, "mapping": {"date": 0, "title": 1, "amount": 2}}]}
```

`POST /import/preview` 응답 — **파일 경계를 살리고 합계를 위에 둔다**

```json
{
  "files": [
    { "fileIndex": 0, "fileName": "2026-01.csv", "totalRows": 41,
      "duplicateCount": 1, "errorCount": 0,
      "rows": [ { "rowNumber": 12, "duplicateOf": 8801,
                  "duplicateOfTransaction": { "id": 8801, "occurredOn": "2026-01-09",
                    "type": "EXPENSE", "amount": 5500, "title": "스타벅스 역삼",
                    "assetName": "급여통장" },
                  "duplicateOfRow": null } ] },
    { "fileIndex": 1, "fileName": "2026-02.csv", "totalRows": 38,
      "duplicateCount": 1, "errorCount": 0,
      "rows": [ { "rowNumber": 3, "duplicateOf": null,
                  "duplicateOfRow": { "fileIndex": 0, "rowNumber": 12 } } ] }
  ],
  "totalRows": 79, "duplicateCount": 2, "errorCount": 0
}
```

**같아 보이는 거래는 id만이 아니라 내용까지 온다**(#1385). `duplicateOfTransaction`은 견줄 때 쓴 값
(날짜·유형·금액·내용·자산)이다 — id만 주면 사람은 그 거래를 따로 열어 봐야 판단할 수 있다.
`duplicateOf`가 없으면 비어 있다. 앞 파일 줄(`duplicateOfRow`)은 같은 응답 안에 그 줄이 이미 있어
따로 싣지 않는다 — 화면이 `files[fileIndex].rows`에서 찾아 쓴다.

줄 번호는 **파일 안에서** 센다 — 합쳐 놓으면 3번 줄이 여러 개가 되어 어느 파일의 3번인지 말할 수
없다. 넣을 줄을 고르는 것도 `(파일, 줄)`이다.

**중복 후보는 두 곳을 견준다.**

- `duplicateOf` — 이미 원장에 있는 거래의 id
- `duplicateOfRow` — **같은 실행 안 앞 파일의 줄**. 아직 아무 데도 없어서 id가 아니라 자리로
  가리킨다. 기간이 겹치게 내려받은 파일을 함께 올렸을 때 걸린다

둘 다면 `duplicateOf`가 이긴다 — 원장에 있는 거래가 더 구체적이고, 사람이 열어 확인할 수 있다.
견주는 규칙은 양쪽이 **같다**(**같은 날짜** · 금액 · 자산 · 내용). 다르면 「원장에 있으면 걸리는데 앞
파일에 있으면 안 걸린다」는 설명할 수 없는 차이가 생긴다.

- **날짜에 여유를 두지 않는다**(#1387). 하루 다르면 다른 거래다. 처음엔 ±1일을 같게 봤는데 근거가 된
  실제 사례가 없었고, 국민은행 파일에서 하루 전의 다른 거래(잔액도 달랐다)가 후보로 꺼졌다.
  날짜가 틀리게 적힌 내역은 그 내역을 고칠 일이지 판정을 느슨하게 해 덮을 일이 아니다
- **한 파일 안에서 상대 하나는 한 줄의 후보로만** 쓴다. 같은 날 같은 거래가 파일에 두 줄이면 실제로
  두 번 일어난 일이라, 둘 다 같은 상대를 가리키게 두면 진짜 거래 하나가 꺼진 채로 빠진다.
  다른 파일끼리는 같은 거래의 사본이라 같은 상대를 가리켜도 된다

**같은 파일 안의 줄끼리는 견주지 않는다.** 한 파일은 은행이 준 그대로이고, 그 안에 같은 줄이 두 번
있으면 실제로 두 번 일어난 거래다. 겹침은 「같은 기간을 두 번 내려받았을 때」 생기고, 그것은 파일
경계에서 생긴다.

`POST /import/execute` 응답 — **배치는 파일마다 하나**

```json
{
  "batches": [ { "batchId": 11, "fileName": "2026-01.csv", "inserted": 34, "skipped": 7 },
               { "batchId": 12, "fileName": "2026-02.csv", "inserted": 37, "skipped": 1 } ],
  "inserted": 71, "skipped": 8
}
```

되돌리기가 **파일 단위**로 남는다 — 아홉 장 중 한 장만 잘못 넣었을 때 나머지 여덟 장이 살아야
한다. 그러면서 **한 트랜잭션**이라, 넣는 도중 한 장이 실패하면 그때까지 만든 배치까지 전부
사라진다. 절반만 들어간 상태로 끝나면 무엇을 다시 올려야 하는지 알 수 없다. 넣기 전에 모든 파일을
읽어 두는 것이 이 보장의 실체다.

> **중복 후보는 후보일 뿐이다. 병합 API가 없다.** 사용자가 행을 체크 해제하는 것이 유일한 처리다 — 자동 병합의 불투명함이 원장 신뢰를 깨뜨린다는 벤치마크 교훈([확정 명세 §12](Ledger-Spec)).

## 9. 화면 ↔ API 대응

| 화면 | 주 호출 |
|---|---|
| `/select` 카드 | `GET /summary` |
| `/ledger` | `GET /dashboard` |
| `/ledger/transactions` | `GET /transactions` · `GET /transactions/calendar` |
| `/ledger/upcoming` | `GET /upcoming` · `GET /upcoming/balance-curve` |
| `/ledger/assets` | `GET /assets` |
| `/ledger/assets/:id` | `GET /assets/{id}` · `GET /assets/{id}/transactions` |
| `/ledger/cards` | `GET /cards` |
| `/ledger/cards/:id/statements` | `GET /cards/{id}/statements` · `POST /statements/{id}/pay` |
| `/ledger/recurring` | `GET /recurring` |
| `/ledger/budget` | `GET /budget` |
| `/ledger/stats` | `GET /stats` |
| `/ledger/import` | `POST /import/*` |
| `/ledger/settings` | `GET /settings` · `GET /categories` · `GET /auto-rules` |
| 입력 모달 | `POST /transactions` · `GET /transactions/suggest` |
| `/ledger/assets/:id` (청약) | `GET /assets/{id}/subscription` · `PUT /assets/{id}/subscription/baseline` |
| `/ledger/assets/:id` (대출) | `GET /loans/{id}` · `POST /loans/{id}/settlements` · `PUT /loans/{id}/baseline` · `POST /rates` |
| `/ledger/assets/:id` (마통) | `GET /overdrafts/{id}` · `POST /overdrafts/{id}/settlements` |

## 10. 청약 · 대출 · 마이너스통장

> [덧붙인 명세](Ledger-Spec-Savings-Loan) · [데이터 모델 §7](Ledger-Data-Model)

### 10.1 자산 생성·수정에 붙는 것

`POST /assets` · `PATCH /assets/{id}`에 유형별 블록이 붙는다. **블록은 유형과 맞아야 한다**(`040`·`041`·`043`).

```json
// 청약 — 예·적금 + 종류. PATCH로 기존 예·적금에 붙일 수 있다
{ "type": "SAVINGS", "name": "주택청약", "savingsKind": "HOUSING_SUBSCRIPTION" }

// 대출 — 생성 시 금리 첫 행과 기준값이 함께 생긴다
{ "type": "LOAN", "name": "전세자금대출",
  "loan": { "repaymentMethod": "EQUAL_PAYMENT", "paymentAssetId": 1, "paymentDay": 25,
            "businessDayPolicy": "NEXT", "startedOn": "2025-03-25", "maturityDate": "2027-03-25",
            "originalPrincipal": 150000000, "annualRate": 3.850,
            "baselinePrincipal": 98200000, "baselineAsOf": "2026-09-13" } }

// 마이너스통장 — 입출금 + 한도. PATCH로 기존 입출금에 붙이고 떼는 것(null)이 된다
{ "type": "CHECKING", "name": "마이너스통장",
  "overdraft": { "limitAmount": 10000000, "interestDay": 99, "annualRate": 6.200 } }
```

- **종류를 떼는 것**은 `PATCH {"clearSavingsKind": true}`다 — `clearGroup`과 같은 방식이다. `savingsKind: null`은 「안 보냄」과 구분되지 않는다. 떼어도 적어 둔 청약홈 기준값은 남아, 다시 청약으로 돌리면 그대로 이어진다
- 자산 한 줄(`AssetView`)에 **`savingsKind`**와 **`subscriptionCount`**(인정 회차 추정)가 붙는다(#1389). 목록 부제 `40회 인정 (추정)`이 자산마다 인정 현황을 따로 부르지 않게 한다. 청약이 아니거나 기준값이 없으면 `null` — **0회와 「모른다」는 다르다**
- `GET /assets`의 요약에 부채 브레이크다운이 붙는다: **`liabilities`는 숫자 그대로 두고 `liabilityBreakdown: { card, loan }`를 따로 준다**(#1400). `liabilities`를 객체로 바꾸면 화면과 설치된 옛 번들이 숫자로 읽다 깨진다. 할부 잔여는 카드 화면(`GET /cards`)이 이미 주고, 마통 음수분(`overdraft`)은 #1393에서 더한다. **음수 마통은 `totalAssets`에 0으로 들어간다**
- 대출 블록이 틀리면 `041`, 기준 원금이 음수이거나 기준일이 미래면 `045`. **거부되면 자산도 남지 않는다**(한 트랜잭션). 기준일을 안 보내면 오늘, 영업일 보정을 안 보내면 `AS_IS`
- 대출 자산의 추이(`trend`)는 빈 목록, 내역의 `runningBalance`는 `null`이다 — 원장을 처음부터 더하면 기준 원금이 빠진 선이 된다
- `deleteBlockers`에 `"SETTLEMENT"`가 추가된다 — 처리 기록이 있는 대출·마통은 해지만 열린다
- `LOAN` 자산의 `balance`는 `null`, 대신 `principalRemaining`을 준다. **0과 「해당 없음」은 다르다**(`LedgerBalances` 규칙)

### 10.2 청약

`GET /assets/{id}/subscription`

```json
{
  "assetId": 5,
  "baseline": { "count": 38, "amount": 5300000, "throughMonth": "2026-06" },
  "estimate": { "count": 40, "amount": 5800000, "isEstimate": true },
  "months": [
    { "month": "2026-07", "deposited": 250000, "recognized": 250000, "flag": null },
    { "month": "2026-08", "deposited": 500000, "recognized": 250000, "flag": "OVER_CAP" },
    { "month": "2026-09", "deposited": 0,      "recognized": 0,      "flag": "NO_DEPOSIT" }
  ],
  "monthlyCap": 250000
}
```

- 기준값이 없으면 `baseline: null` · `estimate: null` · `months: []`. **가입일부터 세서 채우지 않는다**
- `NO_DEPOSIT`은 **이번 달이 끝나기 전에는 붙이지 않는다** — 약정일이 아직 안 왔을 수 있다

`PUT /assets/{id}/subscription/baseline`

```json
{ "count": 41, "amount": 6050000, "throughMonth": "2026-09" }
→ 200 { "before": { "count": 40, "amount": 5800000 }, "after": { "count": 41, "amount": 6050000 } }
```

> `before`는 **바꾸기 직전의 추정값**이다. 화면은 이 차이를 한 번 보여준다 — 기준값을 조용히 덮으면 추정이 틀렸다는 사실도 함께 사라진다.
> **처음 적을 때는 `before: null`**이다. 비교할 추정이 없었으므로 차이 Alert도 없다. `after`는 새 기준값에 기준 월 이후 원장을 더해 다시 센 추정이다(기준 월이 이번 달이면 기준값 그대로).

- `months`는 **오래된 달이 앞**이다. 입금이 없는 이번 달은 `flag: null`로 행만 있다
- 월 입금은 **확정 이체**만 센다(`type=TRANSFER` · `counterAssetId=청약` · `CONFIRMED` · 지우지 않은 것). 이자 수입·조정 거래·예정 이체는 빠진다
- 일반 예·적금 · 다른 유형에 이 두 API를 부르면 `400 LDG-ERR-040`

### 10.3 대출

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/api/ledger/loans/{assetId}` | 잔여 원금 · 다음 상환 · **앞으로 12회 추정 상환표** · 금리 이력 · 올해 낸 이자 |
| POST | `/api/ledger/loans/{assetId}/settlements` | **상환 처리** |
| DELETE | `/api/ledger/loans/{assetId}/settlements/{dueDate}` | 처리 되돌리기 (두 거래 소프트 삭제 + 기록 삭제) |
| PUT | `/api/ledger/loans/{assetId}/baseline` | 기준 원금 다시 맞추기 |
| POST | `/api/ledger/rates` | 금리 변경 `{ assetId, effectiveFrom, annualRate }` — 대출·마통 공용 |

`GET /loans/{assetId}` 발췌

```json
{
  "principalRemaining": 96870400,
  "nextPayment": { "dueDate": "2026-09-25", "date": "2026-09-25", "principal": 4205100, "interest": 310800,
                   "rate": 3.850, "isEstimate": true, "overdue": false },
  "schedule": [ { "dueDate": "2026-10-25", "date": "2026-10-26", "principal": 4218600, "interest": 297300, "remainingAfter": 88446700 } ],
  "interestPaidThisYear": 2511200
}
```

> #1400이 여는 응답은 `assetId` · `name` · `principalRemaining` · 상환 방식·출금 계좌(`paymentAssetName` 포함)·상환일·영업일 보정·실행일·만기·약정 원금 · `baseline { principal, asOf }` · `currentRate` · `rates[]`(최신이 위)까지다. `nextPayment` · `schedule` · `interestPaidThisYear`는 #1401이 더한다.
> 대출이 아닌 자산·남의 자산은 `404 LDG-ERR-001`이다.

- `PUT /loans/{assetId}/baseline` `{ principal, asOf? }` → `{ before, after }` — `before`는 바꾸기 직전 **원장 추정** 잔여 원금. 거래를 만들지 않는다
- `POST /rates` — **같은 적용일을 다시 보내면 그 행의 금리를 고친다**(행을 늘리지 않는다). 응답은 최신이 위인 금리 이력. 금리는 소수 셋째 자리로 반올림해 저장한다

> **`dueDate`는 영업일 보정 전 약정일(처리 기록의 키), `date`는 보정 후 실제 예정일(화면에 그리는 날짜)이다.** 10/25가 일요일이라 26일로 밀렸다. 처리·되돌리기 API는 `dueDate`를 받는다.

`POST /loans/{assetId}/settlements`

```json
{ "dueDate": "2026-09-25", "principal": 4205100, "interest": 311240,
  "paymentAssetId": 1, "paidOn": "2026-09-25" }
→ 201 { "principalTransactionId": 9120, "interestTransactionId": 9121 }
```

- 이체(`source='LOAN_PAYMENT'`) + 지출(「이자/수수료」, `source='LOAN_PAYMENT'`) + 처리 기록을 **한 트랜잭션**으로 쓴다([아키텍처 §6](Ledger-Architecture))
- `dueDate`가 이 대출의 회차가 아니면 `400 LDG-ERR-044`, 이미 처리했으면 `409 LDG-ERR-042`
- **중도상환은 이 API가 아니다.** 일반 이체(`POST /transactions`, 출금 계좌 → 대출)로 적는다 — 회차가 없는 돈이다

### 10.4 마이너스통장

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/api/ledger/overdrafts/{assetId}` | 잔액 · 한도 여유 · 다음 이자일 · **예상 이자와 그 근거(음수였던 날 수·평균 음수 잔액)** |
| POST | `/api/ledger/overdrafts/{assetId}/settlements` | 이자 확정 `{ dueDate, interest, paidOn }` → 그 통장의 지출 1건 |
| DELETE | `/api/ledger/overdrafts/{assetId}/settlements/{dueDate}` | 확정 되돌리기 |

### 10.5 예정·요약에 들어가는 것

`GET /upcoming`의 `items[].kind`에 `LOAN_PAYMENT` · `OVERDRAFT_INTEREST`가 추가된다(`byKind`도).

```json
{ "kind": "LOAN_PAYMENT", "assetId": 9, "date": "2026-09-25", "dday": 12,
  "title": "대출 상환 · 전세자금대출", "amount": 4515900,
  "breakdown": { "principal": 4205100, "interest": 310800 },
  "flow": "MIXED", "isTransfer": false, "estimated": true, "overdue": false,
  "paymentAssetId": 1, "assetName": "국민은행 급여통장" }
```

- **`flow: "MIXED"`** — 원금은 이체, 이자는 지출이다. 한 줄로 그리되 2축에는 나눠 넣는다([명세 §6](Ledger-Spec-Savings-Loan)): `spending.scheduled`에는 `interest`만, `cashflow.remainingOutflow`에는 `amount` 전액
- `minBalance`는 한도 있는 통장에서 **`−limitAmount` 아래로 내려갈 때만** 경고한다
- 미처리 회차는 `overdue: true` · `todo.overdue`에 합산된다. **「무시」 action은 없다**
