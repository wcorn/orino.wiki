# 데이터 모델링: Study Planner (v1)

> **v1 범위**: 3개 테이블만 (`study_material`, `study_unit`, `review_schedule`).
> 카테고리, 목표, 고정일정, 루틴, 할일, 사용자 선호, 일간 스케줄, 스트릭 등은 v2 이후.

## 1. ERD

```
┌────────┐        ┌─────────────────┐        ┌──────────────┐        ┌──────────────────┐
│ member │──1:N──▶│  study_material │──1:N──▶│  study_unit  │──1:N──▶│ review_schedule  │
└────────┘        └─────────────────┘        └──────────────┘        └──────────────────┘
```

모든 테이블에 `member_id` FK가 포함된다 (멀티유저 확장 대비). `study_unit`, `review_schedule`은 부모 테이블을 통해 멤버를 추적하지만, 조회 성능을 위해 비정규화된 `member_id` 컬럼도 유지한다.

## 2. 테이블 정의

### 2.1 `study_material`

학습 자료 (책, 강의, 문제집 등).

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| title | VARCHAR(200) | NOT NULL | 자료 제목 |
| description | VARCHAR(500) | NOT NULL, DEFAULT '' | 자료 설명 (plain text, 줄바꿈 허용) |
| type | VARCHAR(10) | NOT NULL | BOOK / LECTURE / WORKBOOK / MOOC |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'ACTIVE' | ACTIVE / COMPLETED |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- 인덱스: `(member_id, status)` — 자료 목록 조회

### 2.2 `study_unit`

학습 단위 (챕터, 회차 등). `sort_order`로 진행 순서를 표현한다.

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 (비정규화) |
| material_id | BIGINT | FK → study_material, NOT NULL, ON DELETE CASCADE | 소속 자료 |
| title | VARCHAR(200) | NOT NULL | 단위 제목 |
| sort_order | INT | NOT NULL | 진행 순서 |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'PENDING' | PENDING / COMPLETED |
| completed_at | DATETIME | NULL | 완료 일시 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- 인덱스: `(material_id, sort_order)` — 단위 순서 조회
- 인덱스: `(material_id, status)` — 자료별 진행률 집계

### 2.3 `review_schedule`

복습 일정. SM-2 알고리즘으로 1건씩 순차 생성된다.

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 (비정규화) |
| study_unit_id | BIGINT | FK → study_unit, NOT NULL, ON DELETE CASCADE | 학습 단위 |
| sequence | INT | NOT NULL | 회차 (1, 2, 3, ...) |
| scheduled_date | DATE | NOT NULL | 예정일 |
| interval_days | INT | NOT NULL | 이번 회차의 간격 (일) |
| ease_factor | DECIMAL(4,2) | NOT NULL, DEFAULT 2.50 | E-Factor (SM-2). 최소 1.30 |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'PENDING' | PENDING / COMPLETED |
| rating | VARCHAR(10) | NULL | 평가 (AGAIN/HARD/GOOD/EASY). 완료 시 기록 |
| elapsed_days | INT | NULL | 실제 경과 일수 = completed - scheduled (FSRS 트레이닝용) |
| completed_at | DATETIME | NULL | 완료 일시 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- 인덱스: `(member_id, scheduled_date, status)` — 오늘 복습 조회 (`<= today AND PENDING`)
- 인덱스: `(study_unit_id, sequence)` — 단위별 복습 이력

## 3. 상태 전이

### 3.1 `study_material.status`

```
ACTIVE ──→ COMPLETED  (모든 단위 완료 시 — v1에서는 자동 전이 안 함, 수동만)
```

> v1에서는 자동 전이를 두지 않는다. 사용자가 화면에서 명시적으로 완료/보관 버튼을 누를 때만 변경.

### 3.2 `study_unit.status`

```
PENDING ──→ COMPLETED
```

- COMPLETED 시 `completed_at` 기록.
- COMPLETED 시 자동으로 첫 `review_schedule` 1건 생성 (sequence=1, interval=1, ease=2.50, scheduled_date=today+1).

### 3.3 `review_schedule.status`

```
PENDING ──→ COMPLETED  (사용자 평가 시)
```

- COMPLETED 시 SM-2 계산으로 다음 회차 `review_schedule` 1건 생성.

## 4. SM-2 파라미터

| 파라미터 | 값 | 설명 |
|---------|----|----|
| 초기 ease_factor | 2.50 | 신규 단위의 첫 복습 |
| 최소 ease_factor | 1.30 | SM-2 표준 하한 |
| 1차 복습 interval | 1일 | sequence=1 |
| 2차 복습 interval | 6일 | sequence=2, q ≥ 3 |
| 이후 interval | round(prev_interval × ease) | sequence ≥ 3, q ≥ 3 |
| AGAIN 시 interval | 1일 | q < 3 |
| AGAIN 시 ease 변화 | -0.20 | 최소 1.30으로 클램프 |

## 5. v1에서 도입하지 않은 항목

다음 항목은 **테이블/컬럼 수준에서 도입하지 않는다**. v2 이후 도입 시 마이그레이션으로 추가:

- 카테고리 (`category`)
- 목표/마일스톤 (`goal`, `milestone`)
- 고정 일정 (`fixed_schedule`)
- 루틴 (`routine`, `routine_check`, `routine_exception`)
- 할 일 (`todo`)
- 자료 추가 정보: `category_id`, `goal_id`, `deadline`, `deadline_mode`
- 단위 추가 정보: `estimated_minutes`, `difficulty`
- 사용자 선호 (`user_preference`, `priority_rule`)
- 일간 스케줄 (`daily_schedule`, `schedule_block`)
- 시간 할당 (`material_allocation`, `material_daily_override`)
- 복습 설정 오버라이드 (`review_config`)
- 동기부여 (`streak`, `daily_reflection`)
- 분산 락 (`shedlock`) — 배치 서비스 없음

## 6. 마이그레이션 전략

[DB 마이그레이션](DB-Migration) 가이드에 따라 Liquibase changeset으로 관리한다.

v1 진입 시점:
1. 기존 changeset 002~014의 모든 테이블을 drop (롤백 changeset)
2. v1 신규 changeset으로 위 3개 테이블 생성
3. `001-create-member`(인증 모듈)는 그대로 유지

향후 v2/v3에서 카테고리·목표 등을 추가할 때는 신규 마이그레이션으로 점진 도입한다.
