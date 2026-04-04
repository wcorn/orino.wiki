# 데이터 모델링: Study Planner

## 1. ERD

```
┌──────────────┐
│   category   │──────────────────────────────────────────────────┐
└──────┬───────┘                                                  │
       │1:N                                                       │1:N
       ├────────────────┬────────────────┬────────────────┐       │
       ▼                ▼                ▼                ▼       │
┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────────┴──┐
│     goal     │ │fixed_schedule│ │   routine    │ │     todo       │
└──────┬───────┘ └──────────────┘ └──────┬───────┘ └────────────────┘
       │1:N                              │1:N
       ▼                          ┌──────┼──────┐
┌──────────────┐                  ▼      ▼      ▼
│  milestone   │           ┌────────┐┌────────┐┌──────────────────┐
└──────────────┘           │routine ││routine ││     streak       │
                           │_check  ││_except ││ (type=ROUTINE)   │
       │1:N                └────────┘└────────┘└──────────────────┘
       ▼
┌──────────────────┐
│  study_material   │───────────────────────────────┐
└──────┬───────────┘                                │
       │1:N                                         │1:1
       ▼                                            ▼
┌──────────────┐                            ┌──────────────────┐
│  study_unit  │                            │material_allocation│
└──────┬───────┘                            └──────────────────┘
       │                                            │
       │1:N                                         │1:N
       ▼                                            ▼
┌──────────────────┐                        ┌──────────────────────┐
│ review_schedule  │                        │material_daily_override│
└──────────────────┘                        └──────────────────────┘

┌──────────────────┐     ┌──────────────────┐
│ daily_schedule   │────▶│  schedule_block   │
└──────────────────┘1:N  └──────────────────┘

┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ user_preference  │  │ daily_reflection │  │  priority_rule   │
└──────────────────┘  └──────────────────┘  └──────────────────┘

┌──────────────────┐
│  review_config   │  (study_material별 복습 주기 오버라이드)
└──────────────────┘

┌──────────────────┐
│     streak       │  (type=OVERALL, routine_id=NULL)
└──────────────────┘

┌──────────────────┐
│   shedlock       │  (ShedLock 분산 락 테이블)
└──────────────────┘
```

모든 테이블에 member_id FK가 포함된다 (멀티유저 확장 대비).

## 2. 테이블 정의

### 2.1 기초 데이터

#### category

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| name | VARCHAR(50) | NOT NULL | 카테고리명 |
| color | VARCHAR(7) | NOT NULL | HEX 색상 (#FF5733) |
| icon | VARCHAR(50) | | 아이콘 식별자 |
| sort_order | INT | NOT NULL, DEFAULT 0 | 정렬 순서 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

#### user_preference

단일 사용자이므로 항상 1개 레코드만 존재한다.

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, UNIQUE, NOT NULL | 소유자 |
| wake_time | TIME | NOT NULL, DEFAULT '07:00' | 기상 시각 |
| sleep_time | TIME | NOT NULL, DEFAULT '24:00' | 취침 시각 |
| daily_study_minutes | INT | NOT NULL, DEFAULT 240 | 하루 총 학습 목표 시간 (분) |
| study_time_preference | VARCHAR(10) | NOT NULL, DEFAULT 'MORNING' | MORNING / EVENING |
| focus_minutes | INT | NOT NULL, DEFAULT 50 | 최대 집중 시간 (분) |
| break_minutes | INT | NOT NULL, DEFAULT 10 | 휴식 시간 (분) |
| rest_days | VARCHAR(30) | | 휴식 요일 (e.g., "SUN") |
| skip_holidays | BOOLEAN | NOT NULL, DEFAULT FALSE | 공휴일 스킵 |
| default_review_intervals | VARCHAR(50) | NOT NULL, DEFAULT '1,2,3,7,15,30' | 기본 복습 주기 (일) |
| default_missed_policy | VARCHAR(10) | NOT NULL, DEFAULT 'IMMEDIATE' | IMMEDIATE / RESET / SKIP |
| streak_freeze_per_month | INT | NOT NULL, DEFAULT 2 | 월별 스트릭 프리즈 횟수 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

#### priority_rule

스케줄링 배치 우선순위. 기본 6개 레코드.

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| item_type | VARCHAR(20) | NOT NULL | OVERDUE_REVIEW, TODAY_REVIEW, URGENT_TODO, DEADLINE_STUDY, NEW_STUDY, NO_DEADLINE_TODO |
| sort_order | INT | NOT NULL | 우선순위 (1이 가장 높음) |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- UNIQUE(member_id, item_type)

---

### 2.2 목표

#### goal

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| category_id | BIGINT | FK → category | 카테고리 |
| title | VARCHAR(100) | NOT NULL | 목표 제목 |
| description | TEXT | | 목표 설명 |
| period_type | VARCHAR(15) | NOT NULL | YEAR / HALF_YEAR / QUARTER |
| start_date | DATE | NOT NULL | 시작일 |
| deadline | DATE | | 목표 마감일 |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'ACTIVE' | ACTIVE / COMPLETED / ARCHIVED |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

#### milestone

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| goal_id | BIGINT | FK → goal, NOT NULL | 소속 목표 |
| title | VARCHAR(100) | NOT NULL | 마일스톤 제목 |
| deadline | DATE | | 마감일 |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'PENDING' | PENDING / COMPLETED |
| sort_order | INT | NOT NULL, DEFAULT 0 | 정렬 순서 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

---

### 2.3 고정 일정

#### fixed_schedule

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| title | VARCHAR(100) | NOT NULL | 일정 제목 |
| category_id | BIGINT | FK → category | 카테고리 |
| start_time | TIME | NOT NULL | 시작 시각 |
| end_time | TIME | NOT NULL | 종료 시각 |
| schedule_date | DATE | | 단발성 일정 날짜 (반복이면 NULL) |
| recurrence_type | VARCHAR(20) | NOT NULL, DEFAULT 'NONE' | NONE / DAILY / EVERY_N_DAYS / WEEKLY / MONTHLY_DATE / MONTHLY_NTH_DAY |
| recurrence_interval | INT | | EVERY_N_DAYS일 때 간격 (e.g., 2=격일) |
| recurrence_days | VARCHAR(50) | | WEEKLY: "MON,WED,FRI" / MONTHLY_DATE: "1,15" / MONTHLY_NTH_DAY: "1-MON" |
| recurrence_start | DATE | | 반복 시작일 |
| recurrence_end | DATE | | 반복 종료일 (NULL=무기한) |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

반복 패턴은 런타임에 계산한다. 반복 규칙만 저장하고, 특정 날짜 조회 시 해당 날짜에 적용되는지 계산한다.

---

### 2.4 루틴/습관

#### routine

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| title | VARCHAR(100) | NOT NULL | 루틴 제목 |
| category_id | BIGINT | FK → category | 카테고리 |
| duration_minutes | INT | NOT NULL | 소요 시간 (분) |
| preferred_time | TIME | | 선호 시간대 |
| recurrence_type | VARCHAR(20) | NOT NULL | DAILY / EVERY_N_DAYS / WEEKLY / MONTHLY_DATE / MONTHLY_NTH_DAY |
| recurrence_interval | INT | | EVERY_N_DAYS일 때 간격 |
| recurrence_days | VARCHAR(50) | | WEEKLY: "MON,WED,FRI" 등 |
| start_date | DATE | NOT NULL | 시작일 |
| end_date | DATE | | 종료일 (NULL=무기한) |
| skip_holidays | BOOLEAN | NOT NULL, DEFAULT FALSE | 공휴일 스킵 |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'ACTIVE' | ACTIVE / PAUSED / ARCHIVED |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

#### routine_check

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| routine_id | BIGINT | FK → routine, NOT NULL | 루틴 |
| check_date | DATE | NOT NULL | 체크 날짜 |
| completed | BOOLEAN | NOT NULL, DEFAULT FALSE | 완료 여부 |
| created_at | DATETIME | NOT NULL | 생성일시 |

- UNIQUE(routine_id, check_date)

#### routine_exception

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| routine_id | BIGINT | FK → routine, NOT NULL | 루틴 |
| exception_date | DATE | NOT NULL | 예외 날짜 |
| created_at | DATETIME | NOT NULL | 생성일시 |

- UNIQUE(routine_id, exception_date)

---

### 2.5 할 일

#### todo

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| title | VARCHAR(200) | NOT NULL | 할 일 제목 |
| description | TEXT | | 상세 설명 |
| category_id | BIGINT | FK → category | 카테고리 |
| goal_id | BIGINT | FK → goal | 연결된 목표 |
| priority | VARCHAR(10) | NOT NULL, DEFAULT 'MEDIUM' | HIGH / MEDIUM / LOW |
| deadline | DATE | | 마감일 (NULL=기한 없음) |
| estimated_minutes | INT | | 예상 소요 시간 (분) |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'PENDING' | PENDING / COMPLETED |
| completed_at | DATETIME | | 완료 일시 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

---

### 2.6 학습 자료

#### study_material

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| title | VARCHAR(200) | NOT NULL | 자료 제목 |
| type | VARCHAR(10) | NOT NULL | BOOK / LECTURE / WORKBOOK / MOOC |
| category_id | BIGINT | FK → category | 카테고리 |
| goal_id | BIGINT | FK → goal | 연결된 목표 |
| deadline | DATE | | 마감일 |
| deadline_mode | VARCHAR(10) | NOT NULL, DEFAULT 'FREE' | FREE / DEADLINE |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'ACTIVE' | ACTIVE / PAUSED / COMPLETED |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

#### study_unit

학습 단위는 sort_order 순서대로만 진행한다 (의존성 기능 없음).

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| material_id | BIGINT | FK → study_material, NOT NULL | 소속 학습 자료 |
| title | VARCHAR(200) | NOT NULL | 단위 제목 (e.g., "챕터 3") |
| sort_order | INT | NOT NULL | 정렬 순서 |
| estimated_minutes | INT | NOT NULL, DEFAULT 30 | 예상 소요 시간 (분) |
| difficulty | VARCHAR(10) | | EASY / MEDIUM / HARD |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'PENDING' | PENDING / COMPLETED |
| completed_at | DATETIME | | 완료 일시 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

#### material_allocation

학습 자료별 기본 할당 시간. 시간 기반 할당 (3계층 중 2계층: 과목별 기본 시간).

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| material_id | BIGINT | FK → study_material, UNIQUE, NOT NULL | 학습 자료 |
| default_minutes | INT | NOT NULL | 하루 기본 할당 시간 (분) |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

#### material_daily_override

특정 날짜에 특정 과목의 할당 시간을 오버라이드한다 (3계층 중 3계층: 일별 오버라이드).

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| material_id | BIGINT | FK → study_material, NOT NULL | 학습 자료 |
| override_date | DATE | NOT NULL | 오버라이드 날짜 |
| minutes | INT | NOT NULL | 할당 시간 (분) |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- UNIQUE(material_id, override_date)

시간 기반 할당 3계층:
1. 전체 기본 시간: `user_preference.daily_study_minutes`
2. 과목별 기본 시간: `material_allocation.default_minutes`
3. 일별 오버라이드: `material_daily_override.minutes`

과목별 시간 합계가 자유시간을 초과하면 알림을 표시한다. 조정하지 않으면 우선순위 규칙에 따라 높은 항목부터 채우고 나머지는 다음 날로 이월한다.

#### review_config

학습 자료별 복습 주기 오버라이드. 없으면 user_preference의 기본값 사용.

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| material_id | BIGINT | FK → study_material, UNIQUE, NOT NULL | 학습 자료 |
| intervals | VARCHAR(50) | NOT NULL | 복습 주기 (e.g., "1,3,7,14,30") |
| missed_policy | VARCHAR(10) | NOT NULL | IMMEDIATE / RESET / SKIP |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

---

### 2.7 복습

#### review_schedule

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| study_unit_id | BIGINT | FK → study_unit, NOT NULL | 학습 단위 |
| sequence | INT | NOT NULL | 복습 회차 (1, 2, 3, ...) |
| scheduled_date | DATE | NOT NULL | 예정일 |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'PENDING' | PENDING / COMPLETED / OVERDUE / SKIPPED |
| difficulty_feedback | VARCHAR(10) | | EASY / NORMAL / HARD |
| completed_at | DATETIME | | 완료 일시 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- INDEX(scheduled_date, status)

---

### 2.8 스케줄

#### daily_schedule

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| schedule_date | DATE | NOT NULL | 날짜 |
| is_dirty | BOOLEAN | NOT NULL, DEFAULT TRUE | 재생성 필요 여부 |
| generated_at | DATETIME | | 마지막 생성 시각 |
| total_blocks | INT | NOT NULL, DEFAULT 0 | 전체 블록 수 |
| completed_blocks | INT | NOT NULL, DEFAULT 0 | 완료 블록 수 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- UNIQUE(member_id, schedule_date)

#### schedule_block

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| daily_schedule_id | BIGINT | FK → daily_schedule, NOT NULL | 소속 일간 스케줄 |
| block_type | VARCHAR(15) | NOT NULL | FIXED / ROUTINE / TODO / STUDY / REVIEW |
| reference_id | BIGINT | NOT NULL | 참조 엔티티 ID (block_type에 따라 다른 테이블) |
| start_time | TIME | NOT NULL | 시작 시각 |
| end_time | TIME | NOT NULL | 종료 시각 |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'SCHEDULED' | SCHEDULED / COMPLETED |
| is_pinned | BOOLEAN | NOT NULL, DEFAULT FALSE | 수동 배치 고정 여부 (사용자가 같은 날 내에서 순서/시간 변경 시 TRUE) |
| completed_at | DATETIME | | 완료 일시 |
| sort_order | INT | NOT NULL | 정렬 순서 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- INDEX(daily_schedule_id, sort_order)

재생성 시 `status = COMPLETED` 또는 `is_pinned = TRUE`인 블록은 고정 유지한다.

---

### 2.9 동기부여

#### streak

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| streak_type | VARCHAR(10) | NOT NULL | OVERALL / ROUTINE |
| routine_id | BIGINT | FK → routine | ROUTINE 타입일 때만. OVERALL이면 NULL |
| current_count | INT | NOT NULL, DEFAULT 0 | 현재 연속일 |
| longest_count | INT | NOT NULL, DEFAULT 0 | 최장 연속일 |
| last_achieved_date | DATE | | 마지막 달성일 |
| freeze_used_this_month | INT | NOT NULL, DEFAULT 0 | 이번 달 프리즈 사용 횟수 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- OVERALL 스트릭: 1개 레코드 (routine_id=NULL)
- ROUTINE 스트릭: 루틴당 1개 레코드
- 달성 기준: 전체 블록 100% 완료
- 정산 시점: 매일 오전 9시 (KST)
- 프리즈: 스트릭 끊길 때 잔여 있으면 자동 사용
- 프리즈 리셋: 매월 1일

#### daily_reflection

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| reflection_date | DATE | NOT NULL | 날짜 |
| memo | TEXT | | 회고 메모 |
| mood | INT | NOT NULL | 기분 (1~5) |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- UNIQUE(member_id, reflection_date)

---

### 2.10 ShedLock

#### shedlock

배치 잡 분산 락 테이블. ShedLock 라이브러리가 사용한다.

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| name | VARCHAR(64) | PK | 잡 이름 |
| lock_until | TIMESTAMP(3) | NOT NULL | 락 유지 시각 |
| locked_at | TIMESTAMP(3) | NOT NULL | 락 획득 시각 |
| locked_by | VARCHAR(255) | NOT NULL | 락 획득 인스턴스 |

## 3. 반복 패턴 규칙

fixed_schedule과 routine에서 공통으로 사용하는 반복 패턴. **런타임에 계산**한다 (반복 규칙만 저장, 조회 시 해당 날짜에 적용되는지 계산).

| recurrence_type | recurrence_interval | recurrence_days | 예시 |
|-----------------|--------------------|-----------------|----|
| NONE | - | - | 단발성 |
| DAILY | - | - | 매일 |
| EVERY_N_DAYS | 2 | - | 격일 |
| WEEKLY | - | MON,WED,FRI | 매주 월수금 |
| MONTHLY_DATE | - | 1,15 | 매월 1일, 15일 |
| MONTHLY_NTH_DAY | - | 1-MON | 매월 첫째 월요일 |

## 4. 엔티티 상태 전이

### study_material.status

```
ACTIVE ──→ PAUSED ──→ ACTIVE (재개)
  │                      │
  └──────────────────────┴──→ COMPLETED
```

### review_schedule.status

```
PENDING ──→ COMPLETED (정상 완료)
   │
   └──→ OVERDUE (예정일 지남, 오전 9시 배치에서 전환)
   │        │
   │        └──→ COMPLETED (뒤늦게 완료)
   │
   └──→ SKIPPED (스킵 정책)
```

### schedule_block.status

```
SCHEDULED ──→ COMPLETED
```

## 5. 인덱스 전략

| 테이블 | 인덱스 | 용도 |
|--------|--------|------|
| fixed_schedule | (member_id, schedule_date) | 단발성 일정 날짜 조회 |
| fixed_schedule | (member_id, recurrence_type) | 반복 일정 필터링 |
| routine_check | (routine_id, check_date) UNIQUE | 루틴 체크 중복 방지 |
| study_unit | (material_id, sort_order) | 학습 단위 순서 조회 |
| review_schedule | (scheduled_date, status) | 날짜별 복습 조회 |
| review_schedule | (study_unit_id) | 단위별 복습 이력 조회 |
| daily_schedule | (member_id, schedule_date) UNIQUE | 날짜별 스케줄 조회 |
| schedule_block | (daily_schedule_id, sort_order) | 블록 순서 조회 |
| streak | (member_id, streak_type, routine_id) | 스트릭 조회 |
| material_daily_override | (material_id, override_date) UNIQUE | 일별 오버라이드 조회 |
