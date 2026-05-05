# 시스템 아키텍처: Study Planner (v1)

> **v1 범위**: 학습 자료 + 단위 + SM-2 기반 복습 사이클. 자동 스케줄링 엔진, 캘린더 블록 뷰, 배치 서비스는 v1 범위 외.

## 1. 전체 구조

```
┌──────────────────┐      ┌──────────────────────────────┐      ┌─────────┐
│    Frontend      │      │          Backend             │      │  MySQL  │
│    (React)       │─────▶│       (Spring Boot API)       │─────▶│         │
│                  │◀─────│                              │◀─────│         │
└──────────────────┘      │  ┌────────────────────────┐  │      └─────────┘
                          │  │  ReviewSchedulerService │  │
                          │  │  (SM-2 알고리즘)         │  │      ┌─────────┐
                          │  └────────────────────────┘  │─────▶│  Redis   │
                          └──────────────────────────────┘      │ (인증만)  │
                                                                 └─────────┘
```

기존 인증 모듈과 동일한 인프라(MySQL, Redis, K8s)를 공유한다.

**v1에는 배치 서비스(orino-app-batch)가 없다.** 향후 v3 자동 스케줄링이 부활할 때 다시 도입한다.

## 2. 백엔드 모듈 구조

멀티모듈 구조는 [BE 코드 아키텍처](BE-Architecture)를 따른다.

```
be/
├── orino-app-api/          # API 서버
├── orino-domain-rdb/       # 공유 도메인 (엔티티, 리포지토리)
├── orino-domain-redis/     # 인증 토큰
├── orino-core-web/         # 공통 웹 설정
└── orino-common/           # 공유 유틸
```

### 백엔드 패키지 구조

**orino-domain-rdb** (`ds.project.orino.domain.planner/`):

```
planner/
├── material/    # study_material, study_unit
└── review/      # review_schedule
```

**orino-app-api** (`ds.project.orino.planner/`):

```
planner/
├── material/    # controller, service, dto (자료/단위 CRUD)
└── review/      # controller, service, dto (오늘 복습, 평가)
    └── sm2/     # SM-2 알고리즘 구현 (도메인 서비스)
```

## 3. 복습 시스템 (SM-2)

서비스의 핵심 비즈니스 로직이다. **단위 완료 시 첫 복습 1건만 생성**, **복습 평가 시 다음 복습 1건 생성**.

### 3.1 첫 복습 생성

```
학습 단위 완료 (POST /api/planner/units/{id}/complete)
     │
     ▼
새 review_schedule 생성:
  - study_unit_id = unit.id
  - sequence = 1
  - scheduled_date = today + 1
  - interval_days = 1
  - ease_factor = 2.50
  - status = PENDING
```

### 3.2 SM-2 알고리즘

**입력 평가 → SM-2 q-score 매핑**:

| 평가 | q | 의미 |
|------|---|------|
| AGAIN | 0 | 다시 (실패) |
| HARD  | 3 | 어려움 |
| GOOD  | 4 | 보통 (정답) |
| EASY  | 5 | 쉬움 |

**다음 간격 계산**:

```
if q < 3 (AGAIN):
    next_interval = 1
    new_ease = max(prev_ease - 0.20, 1.30)
else:
    if sequence == 1: next_interval = 1
    elif sequence == 2: next_interval = 6
    else: next_interval = round(prev_interval * prev_ease)
    
    new_ease = prev_ease + (0.1 - (5 - q) * (0.08 + (5 - q) * 0.02))
    new_ease = max(new_ease, 1.30)
```

> 첫 회차의 next_interval = 1, 둘째 회차 = 6은 SM-2 원본 정의를 따른다.

### 3.3 다음 복습 생성

```
복습 평가 (POST /api/planner/reviews/{id}/complete, body: {rating})
     │
     ▼
현재 복습 업데이트:
  - status = COMPLETED
  - rating = AGAIN | HARD | GOOD | EASY
  - completed_at = now()
  - elapsed_days = today - scheduled_date  (FSRS 트레이닝용)
     │
     ▼
SM-2로 다음 interval, ease 계산
     │
     ▼
새 review_schedule 생성:
  - study_unit_id = 기존과 동일
  - sequence = prev_sequence + 1
  - scheduled_date = today + next_interval
  - interval_days = next_interval
  - ease_factor = new_ease
  - status = PENDING
```

> "오늘 + next_interval"이지 "scheduled_date + next_interval"이 아니다. 놓친 복습이 뒤늦게 완료되어도 다음 복습이 과거에 잡히지 않는다.

### 3.4 놓친 복습

별도 OVERDUE 상태를 두지 않는다. **`scheduled_date <= today AND status = PENDING`** 을 동적으로 "오늘 할 복습"으로 표시한다.

- 오늘 복습 화면 = 위 조건의 모든 review_schedule (지연 일수 라벨 표시)
- 뒤늦게 완료해도 정상 흐름과 동일하게 처리

## 4. FSRS 마이그레이션 호환성

v1 데이터 모델은 향후 FSRS로 마이그레이션할 때 그대로 사용 가능하도록 설계되었다.

| 필드 | 용도 |
|------|------|
| `rating` (AGAIN/HARD/GOOD/EASY) | FSRS 4단계 평가와 동일 |
| `interval_days` | 회차별 간격 기록 |
| `ease_factor` | SM-2 시절 기록 (FSRS에서는 미사용이나 보존) |
| `elapsed_days` | scheduled_date 대비 실제 경과일 (FSRS 트레이닝 입력) |
| `scheduled_date`, `completed_at` | 회차별 timestamp |

**마이그레이션 트리거**: 누적 리뷰 수 1,000건 이상 (단일 사용자 기준 약 6~12개월). FSRS Optimizer (Python)로 사용자별 파라미터를 학습 후 BE에 적용.

## 5. 프론트엔드 구조

폴더 구조는 [FE 코드 아키텍처](FE-Architecture)를 따른다. v1에서 추가하는 feature 모듈:

```
features/
├── material/    # 학습 자료 + 단위
└── review/      # 오늘 복습 + SM-2 평가 UI
```

### 화면 렌더링 흐름

```
오늘 복습 화면:
  1. GET /api/planner/reviews/today
  2. 응답: 복습 항목 목록 (자료/단위 정보 + 다음 간격 미리보기)
  3. 항목별 4지선다 버튼 렌더링
  4. 버튼 클릭 → POST /api/planner/reviews/{id}/complete { rating }
  5. 응답: { nextReview: { scheduledDate, intervalDays } } → UI에서 항목 제거 + 토스트
```

### 빈 상태

각 페이지에서 데이터가 없을 때 빈 상태 메시지만 표시한다 (온보딩 가이드 없음).

## 6. 주요 API 흐름

### 6.1 단위 완료

```
Client                         Backend
  │                               │
  │  POST /api/planner/units      │
  │  /{id}/complete                │
  │──────────────────────────────▶│
  │                               │  unit.status = COMPLETED
  │                               │  첫 복습 생성
  │                               │  (sequence=1, interval=1, ease=2.50)
  │                               │
  │  { unit, firstReview }        │
  │◀──────────────────────────────│
```

### 6.2 복습 평가

```
Client                         Backend
  │                               │
  │  POST /api/planner/reviews    │
  │  /{id}/complete                │
  │  { rating: "GOOD" }           │
  │──────────────────────────────▶│
  │                               │  현재 review COMPLETED
  │                               │  SM-2로 다음 interval/ease 계산
  │                               │  다음 review 생성
  │                               │
  │  { completed, nextReview }    │
  │◀──────────────────────────────│
```

## 7. 기술 결정사항

| 결정 | 선택 | 이유 |
|------|------|------|
| 복습 알고리즘 | SM-2 (Anki 4단계 평가) | 검증된 표준, FSRS와 입력 포맷 동일하여 마이그레이션 용이 |
| 첫 복습 생성 시점 | 단위 완료 시 1건만 | SM-2는 평가 결과로 다음 간격이 결정됨. 미리 6개를 생성할 수 없음 |
| OVERDUE 상태 | 별도 컬럼 없이 동적 판단 | scheduled_date ≤ today AND status=PENDING. 단순 |
| 놓침 정책 | 단순 누적 표시 (지연 라벨) | 즉시보충/리셋/스킵 분기 제거. 완료 시 다음 복습은 today 기준 |
| 배치 서비스 | 도입 안 함 | v1에 주기 잡 없음. v3 스케줄링 부활 시 재도입 |
| Redis 용도 | 인증 토큰만 | [인증 모듈](Auth-Architecture) 참조. 단일 사용자, 캐싱 불필요 |
| member_id | 전 테이블에 포함 | 멀티유저 확장 대비 |
| 단위 의존성 | 없음 (sort_order만) | 책/강의 순서대로 진행이 일반적. 단순화 |

## 8. 향후 확장 (v2 이후 예고)

- **v2**: 카테고리, 목표/마일스톤. 학습 자료를 목표에 연결
- **v3**: 자동 스케줄링 엔진, 캘린더 시간블록 뷰 (일/주/월), 리스케줄링, 고정 일정/루틴/할일, 배치 서비스(`orino-app-batch`) 부활
- **v4**: 알림/푸시, Google Calendar 연동, OCR/URL 학습 자료 입력, PWA, 일일 회고/스트릭/히트맵
- **v∞**: FSRS 마이그레이션 (누적 리뷰 1,000건 시점)
