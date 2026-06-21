# 데이터 모델링: 데일리 플랜 (Day Plan)

> **범위**: Routine과 달리 **orino가 진실**이므로 플랜 정의를 로컬 테이블에 저장한다. 신규 테이블 2개(`day_plan`, `day_plan_block`) + `google_account` 컬럼 2개(미러용). 미러 매핑은 별도 테이블 없이 블록 행의 `google_event_id`로 보관한다.
>
> **상태**: 기획 완료 — 구현 대기. 결정 근거는 [결정 기록](Day-Plan-Open-Items) 참고.

## 1. 개요

```
member (1) ──< (N) day_plan (1) ──< (N) day_plan_block
                  │                         │
                  └ RRULE(반복 규칙) 보관      └ start/end 시간 · 라벨 · 차임 · google_event_id(미러 매핑)

google_account                                # Planner 그대로 + 컬럼 2개(plan_calendar_id, plan_mirror_enabled)
[보조 캘린더 "orino 플랜" 반복 이벤트]            # 차임 투영(orino 외부, 단방향)
```

- 플랜의 제목·반복 규칙·블록은 **모두 orino DB**가 진실. Google은 차임 알림 투영본만 보관.
- 미러 ON 블록은 보조 캘린더 반복 이벤트와 1:1로 매핑되며, 그 이벤트 id를 `day_plan_block.google_event_id`에 보관(404 시 재생성=self-heal).

## 2. `day_plan` 테이블

반복되는 하루 템플릿. 플랜 1개 = 블록 묶음 + 반복 규칙.

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| `id` | BIGINT | PK, AUTO_INCREMENT | |
| `member_id` | BIGINT | NOT NULL, FK→`member(id)` | 소유자 |
| `name` | VARCHAR(100) | NOT NULL | 플랜 이름("평일 공부") |
| `color` | VARCHAR(20) | NULL | 배경 띠 색(디자인 토큰 키 또는 hex) |
| `freq` | VARCHAR(10) | NOT NULL | `DAILY` \| `WEEKLY` \| `MONTHLY` |
| `interval_val` | INT | NOT NULL DEFAULT 1 | N일/N주 간격 |
| `by_day` | VARCHAR(40) | NULL | WEEKLY 요일 CSV(`MO,WE,FR`) |
| `by_month_day` | VARCHAR(80) | NULL | MONTHLY 일자 CSV(`1,15`) |
| `starts_on` | DATE | NOT NULL | DTSTART(첫 적용 날짜) |
| `until` | DATE | NULL | 종료일(포함). NULL=무기한 |
| `enabled` | BIT(1) | NOT NULL DEFAULT 1 | 플랜 활성(끄면 펼침·미러 제외) |
| `created_at` | DATETIME(6) | NOT NULL | JPA Auditing |
| `updated_at` | DATETIME(6) | NOT NULL | JPA Auditing |

- **INDEX**: `(member_id, enabled)` — 활성 플랜 일괄 조회 후 기간 펼침.
- 반복 규칙은 컬럼으로 분해 저장(역파싱 불필요·쿼리 용이). `RecurrenceRule` VO와 1:1 매핑.
- BOOLEAN은 `BIT(1)`로 — Hibernate `validate` 호환([DB 마이그레이션](DB-Migration), [Liquibase boolean=BIT(1)]).

## 3. `day_plan_block` 테이블

플랜 안의 시간 블록. 하루 일과의 한 칸.

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| `id` | BIGINT | PK, AUTO_INCREMENT | |
| `plan_id` | BIGINT | NOT NULL, FK→`day_plan(id)` | 소속 플랜 |
| `start_time` | TIME | NOT NULL | 시작(벽시계, 예: 08:00) |
| `end_time` | TIME | NULL | 종료. NULL=시점 블록(기상 등) |
| `label` | VARCHAR(100) | NOT NULL | 블록 라벨("개인 프로젝트") |
| `chime` | BIT(1) | NOT NULL DEFAULT 0 | 차임(보조 캘린더 미러 + 시작 알림) 여부 |
| `sort_order` | INT | NOT NULL DEFAULT 0 | 표시 정렬(보통 start_time 순) |
| `google_event_id` | VARCHAR(255) | NULL | 미러 반복 이벤트 id(미러 OFF/비차임이면 NULL) |
| `created_at` | DATETIME(6) | NOT NULL | JPA Auditing |
| `updated_at` | DATETIME(6) | NOT NULL | JPA Auditing |

- **INDEX**: `(plan_id, sort_order)` — 플랜별 블록 정렬 로드.
- `end_time` NULL = "시점" 블록(예: 08:00 기상) — 배경 띠 대신 마커로 표시 가능. 미러 시 짧은(예: 0~5분) 이벤트로 push.
- `google_event_id`는 **미러 매핑**. 차임 ON & 미러 ON일 때만 채워진다. 별도 매핑 테이블을 두지 않는다(블록과 1:1).
- 플랜 삭제 시 블록 cascade. member 삭제 시 cascade(기존 관례).

## 4. `google_account` 컬럼 추가 (미러용)

복습 미러의 `review_calendar_id`/`review_mirror_enabled`와 **동일 패턴**의 별도 컬럼.

| 컬럼 | 타입 | 설명 |
|------|------|------|
| `plan_calendar_id` | VARCHAR(255) NULL | 보조 "orino 플랜" 캘린더 id(최초 ON 시 생성·저장) |
| `plan_mirror_enabled` | BIT(1) NOT NULL DEFAULT 0 | 데일리 플랜 미러 토글 상태 |

- "orino 복습"과 **별도 캘린더**(색·토글 분리). OFF 시 이벤트·매핑은 정리하되 빈 보조 캘린더는 보존(재 ON 즉시).

## 5. 엔티티 (JPA)

`ds.project.orino.domain.planner.dayplan.entity.DayPlan` / `DayPlanBlock`
- `created_at`/`updated_at`은 `@CreatedDate`/`@LastModifiedDate`.
- `DayPlan` 1 : N `DayPlanBlock` (cascade ALL, orphanRemoval). 블록은 플랜에 종속.
- `freq`는 enum 매핑, `by_day`/`by_month_day`는 CSV ↔ `List`/`Set` 변환(컨버터).

## 6. Liquibase

- 마이그레이션 파일(최신 changelog 다음 번호 부여 — 현재 최신 `024-create-routine-check`, 복습 미러 적용 시 그다음):
  - `0NN-create-day-plan.yaml` — `day_plan` + `day_plan_block`(FK→`day_plan`).
  - `0NN-add-google-account-plan-mirror.yaml` — `google_account`에 컬럼 2개.
- 관례 준수: `tableExists`/`columnExists`/`not …` preCondition 가드, `member(id)`·`day_plan(id)` FK, `DATETIME(6)`, `BIT(1)`. 상세는 [DB 마이그레이션](DB-Migration).

## 7. Redis 키

신규 키 없음. Planner의 `google:cal-cache:*`(통합 피드 단기 캐시)를 공유한다. 배경 레이어 펼침은 캐시 대상 아님(저렴). 미러 push 후 영향 기간 캐시는 무효화하지 않아도 무방(보조 캘린더는 피드에 안 보임).

## 8. 비목표

- 펼침(인스턴스) 결과 저장 테이블 — 요청 시 계산(소수 플랜)
- 인스턴스 예외("이 날짜만") 테이블 — v1 제외(차후 `day_plan_exception` 후보)
- 블록 완료/실제 시간 추적 테이블 — v1 제외
- 미러 매핑 전용 테이블 — 블록 행 `google_event_id`로 충분
