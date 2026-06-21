# 시스템 아키텍처: 데일리 플랜 (Day Plan)

> **범위**: 반복되는 하루 템플릿(플랜=블록 묶음+RRULE)을 **orino DB에 진실로 저장**하고, 일/주 타임라인에 **배경 레이어**로 펼친다. 차임이 필요한 블록만 보조 캘린더 "orino 플랜"에 **단방향 미러**(반복 이벤트)한다.
>
> **상태**: 기획 완료 — 구현 대기. Planner(Google 연동) 위에 올라간다.
> **핵심 가치**: 단일 사용자 / 유지보수 최소화 / 장기 운영 → "단순한 쪽"을 택하고, Routine의 RRULE 엔진과 복습 미러의 보조 캘린더·reminders 자산을 최대한 재사용한다. 결정 근거는 [결정 기록](Day-Plan-Open-Items) 참고.

## 1. 전체 구조

```
┌──────────────┐  JWT   ┌────────────────────────────────────┐  REST  ┌──────────────┐
│   Frontend   │───────▶│              orino BE               │───────▶│   Google     │
│ 플랜 편집     │◀───────│                                     │◀───────│  Calendar    │
│ 배경 레이어   │        │  ┌────────────────────────────────┐ │   (차임 미러 전용)  │
│ 미러 토글     │        │  │ DayPlanService (진실 보관·CRUD) │ │        └──────────────┘
└──────────────┘        │  │  ├ RecurrenceRuleFactory (재사용)│ │
                        │  │  └ PlanExpander (RRULE→날짜 펼침) │ │  단방향 push
                        │  ├────────────────────────────────┤ │  ┌─────────┐
                        │  │ PlanMirrorService               │─┼─▶│  MySQL  │ day_plan
                        │  │  reconcile(plan): 블록→반복이벤트 │ │  │         │ day_plan_block
                        │  │  upsert/delete · self-heal      │ │  └─────────┘
                        │  ├────────────────────────────────┤ │  ┌─────────┐
                        │  │ GoogleCalendarClient(확장 재사용)│─┼─▶│  Redis  │ cal-cache
                        │  └────────────────────────────────┘ │  └─────────┘
                        └────────────────────────────────────┘
```

- **플랜 = orino DB**. Google이 아니라 **orino가 진실**(Routine과 정반대 기조 — 결정 §0.2 참고). 시각화는 orino 내부에서 RRULE을 펼쳐 그린다.
- **차임 미러만** Google으로 단방향 push. 보조 캘린더 "orino 플랜"에 블록을 **반복 이벤트(RRULE)** 로 넣어 Google이 매일 펼치고 알림을 울린다.
- Planner의 `GoogleTokenProvider`·`RestClient`·OAuth·캐시 무효화를 그대로 재사용. 신규 외부 의존성·신규 인증 모델 없음.

## 2. 백엔드 패키지 구조

[BE 코드 아키텍처](BE-Architecture)를 따른다. Planner `planner/` 하위에 추가한다.

**orino-domain-rdb** (`ds.project.orino.domain.planner/`):
```
planner/
├── google/                          # 기존 (google_account — 컬럼 추가)
├── routine/                         # 기존 (routine_check)
└── dayplan/                         # 신규
    ├── entity/DayPlan.java
    ├── entity/DayPlanBlock.java
    └── repository/DayPlanRepository.java, DayPlanBlockRepository.java
```

**orino-app-api** (`ds.project.orino.planner/`):
```
planner/
├── google/
│   ├── recurrence/                  # 기존 재사용: RecurrenceRule, RecurrenceRuleFactory
│   └── client/GoogleCalendarClient  # 기존 확장 재사용 (calendarId 파라미터화·calendars.insert·reminders)
└── dayplan/                         # 신규
    ├── DayPlanController.java        (CRUD + instances + 미러 토글)
    ├── DayPlanService.java           (플랜·블록 진실 관리)
    ├── PlanExpander.java             (RRULE → 기간 내 날짜 펼침)
    ├── PlanMirrorService.java        (보조 캘린더 단방향 동기화)
    └── dto/...
```

## 3. 진실 = orino, 시각화 = 로컬 펼침

Routine은 Google이 진실이라 `singleEvents=true`로 Google이 인스턴스를 펼쳤지만, 데일리 플랜은 **orino가 진실**이므로 BE가 직접 펼친다.

- `PlanExpander.expand(plans, from, to)` : 각 플랜의 RRULE을 `[from,to]` 기간에 대해 평가해 **날짜 → 블록 목록**으로 펼친다(요일/일자/간격 매칭은 순수 로컬 계산).
- 일/주 타임라인은 이 펼침 결과를 **배경 레이어**로 받는다(전경=Google 통합 피드).
- 펼침 결과는 저장하지 않는다(요청 시 계산). 단일 사용자·소수 플랜이라 비용 무시 가능.

## 4. RRULE 재사용: `RecurrenceRuleFactory`

Routine이 만든 `RecurrenceRule`(VO)·`RecurrenceRuleFactory`(작성/역파싱)를 **그대로 재사용**한다([Routine 아키텍처](Routine-Architecture) §4).

- orino 저장: `RecurrenceRule`을 컬럼으로 분해(freq/interval/byDay/byMonthDay/until)하거나 RRULE 문자열로 보관(데이터 모델 §2 참고).
- 미러 push 시: 동일 `RecurrenceRule` → RRULE 문자열로 직렬화해 Google 반복 이벤트에 싣는다.
- 로컬 펼침(`PlanExpander`)도 같은 VO를 평가한다 → **작성·미러·펼침이 한 규칙 모델 공유**.

## 5. 차임 미러: `PlanMirrorService` (단방향·멱등·self-heal)

복습 미러와 같은 철학(orino=진실, Google=투영, 순수 단방향)이되, **반복은 Google에 위임**하므로 날짜별 reconcile이 아니라 **플랜 단위 reconcile**이라 더 단순하다.

```
플랜 생성/수정/삭제, 미러 토글 ON(백필)
        ▼
PlanMirrorService.reconcile(memberId, planId, zone)     ← 멱등
   for each block (chime=ON):
     ├ event 없음 → 보조 캘린더에 반복 이벤트 insert
     │   (timed, DTSTART=startsOn+startTime@tz, RRULE=플랜 규칙, reminders=popup at start)
     │   → block.google_event_id 저장
     ├ event 있음 → 시간/라벨/RRULE 변경분 patch
     └ 404(사용자가 지움) → 재생성 (self-heal)
   for each removed/disabled block:
     └ Google delete + google_event_id null
```

- **차임 ON 블록만** 미러한다(알림 없는 블록은 내부 배경 레이어로만 존재 → 보조 캘린더 도배 방지).
- 미러 이벤트는 **시간 이벤트**(종일 아님)다. 블록 시작에 reminder(popup) → 그게 차임.
- 반복 펼침은 Google이 수행하므로 미러는 **블록당 반복 이벤트 1개**(복습 미러처럼 날짜마다 만들지 않음).
- **이중 표시 없음**: orino 통합 피드는 `calendars/primary/events`만 읽으므로 보조 캘린더의 미러 이벤트는 orino 안에서 다시 안 보인다(외부 폰/워치 전용). orino 내부엔 배경 레이어가 별도로 존재.

## 6. 보조 캘린더 / `GoogleCalendarClient` 확장 (의존성)

보조 캘린더 생성·`calendarId` 파라미터화·`reminders` 오버라이드는 **복습 미러 RM0(#584)** 와 동일한 클라이언트 확장을 쓴다.

| 필요 | 복습 미러 | 데일리 플랜 |
|------|----------|------------|
| `calendars.insert` 보조 캘린더 | "orino 복습" | **"orino 플랜"**(별도) |
| `calendarId` 파라미터화 | 필요 | 동일 필요 |
| `reminders` 오버라이드 | useDefault | **popup at start**(차임) |
| 이벤트 형태 | 종일 묶음 | **시간 반복 이벤트** |

> ⚠️ **의존성**: 차임 미러(DP3)는 **#584의 `GoogleCalendarClient` 확장**(calendarId·calendars.insert·reminders)에 의존한다. #584 머지 후 진행하거나, 미구현 시 DP3에서 해당 확장을 함께 처리한다. 플랜 CRUD·배경 레이어(DP0~DP2)는 Google 없이 독립 진행 가능.

## 7. 시간대 처리

- 블록 시간은 **벽시계(wall-clock) TIME**로 저장(예: 08:00). 시간대 비종속(플랜은 "그 지역에서 아침 8시"라는 의도).
- 미러 push 시 `DTSTART`를 사용자 `X-Timezone` 기준 `startsOn`+`startTime`으로 구성, `RRULE`의 `UNTIL`은 UTC 직렬화(Routine과 동일 규칙).
- 로컬 펼침은 사용자 시간대 날짜 기준으로 요일/일자를 매칭.

## 8. 보안 / 실패 처리

Planner와 동일 인프라·정책을 상속한다.

| 상황 | 처리 |
|------|------|
| 플랜 CRUD | 인증만 필요(Google 무관) |
| 미러 토글 ON · 미연동 | 409 (PLN-ERR-003 재사용) |
| access 만료 | refresh 1회 자동 재시도 |
| `invalid_grant` | revoked 마킹 → 재연동 |
| Google 502/429 | 짧은 백오프 후 실패 토스트, 미러는 다음 reconcile에서 self-heal |
| 미러 이벤트 사용자 삭제 | 다음 reconcile이 재생성(단방향) |

## 9. 명시적 비목표 (아키텍처)

- primary 캘린더 push (배경 틀이므로 절대 안 함)
- 양방향 동기화 / Google 측 편집 반영(순수 단방향)
- 인스턴스 예외("이 날짜만 다르게"), 블록 완료 체크·실제 시간 추적(v1 제외)
- 배치 동기화 서비스(이벤트 기반 reconcile로 충분)
- 미러 이벤트를 orino 통합 피드에 재표시(보조 캘린더는 외부 전용)
- 자동 스케줄링/플랜 추천 엔진
