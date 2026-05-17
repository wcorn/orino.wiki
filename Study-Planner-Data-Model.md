# 데이터 모델링: Study Planner (v2)

> **v2 범위**: 4개 테이블 (`study_material`, `note`, `flashcard`, `review_schedule`).
> 카테고리, 목표, 단원(study_unit) 등은 범위 외.

## 1. ERD

```
┌────────┐        ┌─────────────────┐        ┌──────────────┐        ┌──────────────────┐
│ member │──1:N──▶│  study_material │──1:N──▶│  flashcard   │──1:N──▶│ review_schedule  │
└────────┘        └─────────────────┘        └──────────────┘        └──────────────────┘
                          │
                          └──1:1──▶┌────────┐
                                   │  note  │
                                   └────────┘
```

모든 테이블에 `member_id` FK가 포함된다 (멀티유저 확장 대비). `note`, `flashcard`, `review_schedule`은 부모를 통해 멤버를 추적하지만, 조회 성능을 위해 비정규화된 `member_id` 컬럼도 유지한다.

## 2. 테이블 정의

### 2.1 `study_material`

학습 자료 (책, 강의, 문제집 등). 노트 1개와 카드 N개를 묶는 그릇.

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 |
| title | VARCHAR(200) | NOT NULL | 자료 제목 |
| type | VARCHAR(10) | NOT NULL | BOOK / LECTURE / WORKBOOK / MOOC |
| status | VARCHAR(10) | NOT NULL, DEFAULT 'ACTIVE' | ACTIVE / COMPLETED |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- 인덱스: `(member_id, status)` — 자료 목록 조회

> v1의 `description VARCHAR(500)`은 노트로 대체되어 제거된다.

### 2.2 `note`

자료별 학습 노트. Tiptap 블록 에디터의 JSON content를 저장.

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 (비정규화) |
| material_id | BIGINT | FK → study_material, NOT NULL, ON DELETE CASCADE, UNIQUE | 소속 자료 (1:1) |
| content | JSON | NOT NULL | Tiptap JSON content. 기본값 빈 doc `{"type":"doc","content":[]}` |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 마지막 자동 저장 시각 |

- 제약: `material_id` UNIQUE — 1자료당 노트 1개 보장
- 인덱스: PK / UNIQUE만으로 충분 (조회 항상 material_id 기준)
- 저장 형식: MySQL `JSON` 타입 사용 → Spring `JsonNode` / `String`으로 다루기 용이

### 2.3 `flashcard`

플래시카드 (앞/뒷면).

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 (비정규화) |
| material_id | BIGINT | FK → study_material, NOT NULL, ON DELETE CASCADE | 소속 자료 |
| front | VARCHAR(1000) | NOT NULL | 카드 앞면 (질문). 줄바꿈 허용 |
| back | VARCHAR(1000) | NOT NULL | 카드 뒷면 (답). 줄바꿈 허용 |
| created_at | DATETIME | NOT NULL | 생성일시 |
| updated_at | DATETIME | NOT NULL | 수정일시 |

- 인덱스: `(material_id, id)` — 카드 목록 조회 (생성순, 안정 정렬)
- v2에는 `sort_order`, `tag`, `deck`, `cloze` 등 도입하지 않음

### 2.4 `review_schedule`

카드별 복습 일정. SM-2 알고리즘으로 1건씩 순차 생성.

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| member_id | BIGINT | FK → member, NOT NULL | 소유자 (비정규화) |
| flashcard_id | BIGINT | FK → flashcard, NOT NULL, ON DELETE CASCADE | 학습 카드 |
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
- 인덱스: `(flashcard_id, sequence)` — 카드별 복습 이력

## 3. 상태 전이

### 3.1 `study_material.status`

```
ACTIVE ──→ COMPLETED  (사용자가 수동으로 변경)
```

> v2에서도 자동 전이는 두지 않는다. 사용자가 명시적으로 완료/보관 버튼을 누를 때만.

### 3.2 `flashcard`

- 생성 시 첫 `review_schedule` 1건 자동 생성 (sequence=1, interval=1, ease=2.50, scheduled_date=today+1, status=PENDING)
- 카드 자체에는 상태 없음 (PENDING/COMPLETED는 `review_schedule`에 있음)

### 3.3 `review_schedule.status`

```
PENDING ──→ COMPLETED  (사용자 평가 시)
```

- COMPLETED 시 SM-2 계산으로 다음 회차 `review_schedule` 1건 생성

## 4. SM-2 파라미터

| 파라미터 | 값 | 설명 |
|---------|----|----|
| 초기 ease_factor | 2.50 | 신규 카드의 첫 복습 |
| 최소 ease_factor | 1.30 | SM-2 표준 하한 |
| 1차 복습 interval | 1일 | sequence=1 |
| 2차 복습 interval | 6일 | sequence=2, q ≥ 3 |
| 이후 interval | round(prev_interval × ease) | sequence ≥ 3, q ≥ 3 |
| AGAIN 시 interval | 1일 | q < 3 |
| AGAIN 시 ease 변화 | -0.20 | 최소 1.30으로 클램프 |

## 5. v2에서 도입하지 않은 항목

다음 항목은 **테이블/컬럼 수준에서 도입하지 않는다**. 차기 이후 도입 시 마이그레이션으로 추가:

- **학습 단위(`study_unit`)** — v1에 있었으나 v2에서 폐기. 카드가 학습 단위
- 카테고리 (`category`)
- 목표/마일스톤 (`goal`, `milestone`)
- 카드 태그, 덱, sort_order
- 카드 멀티미디어 (이미지/오디오)
- 카드 클로즈(빈칸) 타입
- 노트 ↔ 카드 인라인 연결 (Tiptap 커스텀 노드)
- 고정 일정 (`fixed_schedule`)
- 루틴 (`routine`, `routine_check`, `routine_exception`)
- 할 일 (`todo`)
- 자료 추가 정보: `category_id`, `goal_id`, `deadline`, `deadline_mode`
- 사용자 선호 (`user_preference`, `priority_rule`)
- 일간 스케줄 (`daily_schedule`, `schedule_block`)
- 시간 할당 (`material_allocation`, `material_daily_override`)
- 복습 설정 오버라이드 (`review_config`)
- 동기부여 (`streak`, `daily_reflection`)
- 분산 락 (`shedlock`) — 배치 서비스 없음

## 6. 마이그레이션 전략

[DB 마이그레이션](DB-Migration) 가이드에 따라 Liquibase changeset으로 관리한다.

v1 → v2 진입 시점:

1. v1 changeset의 `study_unit`, `review_schedule`(v1, `study_unit_id` 기반) drop
2. `study_material`에서 v1에 추가된 `description` 컬럼 drop (롤백 이슈에서 함께)
3. v2 신규 changeset으로 `note`, `flashcard`, `review_schedule`(v2, `flashcard_id` 기반) 생성
4. `001-create-member`(인증 모듈)는 그대로 유지

v1 데이터는 사용 기간이 짧아 마이그레이션 없이 **drop & recreate**. 별도 백업 불필요.

향후 카테고리·목표·태그 등은 신규 마이그레이션으로 점진 도입.
