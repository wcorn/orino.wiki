# 시스템 아키텍처: Study Planner (v2)

> **v2 범위**: 학습 자료 + Tiptap 노트(1:1) + 플래시카드(1:N) + SM-2 카드별 복습 사이클. 자동 스케줄링, 캘린더, 배치 서비스는 범위 외.

## 1. 전체 구조

```
┌──────────────────┐      ┌──────────────────────────────┐      ┌─────────┐
│    Frontend      │      │          Backend             │      │  MySQL  │
│  (React + Tiptap)│─────▶│       (Spring Boot API)       │─────▶│         │
│                  │◀─────│                              │◀─────│         │
└──────────────────┘      │  ┌────────────────────────┐  │      └─────────┘
                          │  │  ReviewSchedulerService │  │
                          │  │  (SM-2 알고리즘)         │  │      ┌─────────┐
                          │  └────────────────────────┘  │─────▶│  Redis   │
                          └──────────────────────────────┘      │ (인증만)  │
                                                                 └─────────┘
```

인증 모듈과 동일한 인프라(MySQL, Redis, K8s)를 공유한다.

**배치 서비스 없음.** SM-2는 평가 시점에 동기 계산.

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
├── material/    # study_material
├── note/        # note
├── flashcard/   # flashcard
└── review/      # review_schedule
```

**orino-app-api** (`ds.project.orino.planner/`):

```
planner/
├── material/    # controller, service, dto (자료 CRUD)
├── note/        # controller, service, dto (노트 GET/PUT)
├── flashcard/   # controller, service, dto (카드 CRUD)
└── review/      # controller, service, dto (오늘 복습, 평가)
    └── sm2/     # SM-2 알고리즘 구현 (도메인 서비스)
```

## 3. 도메인 모델

### 3.1 학습 자료 (study_material)

자료는 책/강의/문제집/MOOC 등 학습의 단위.

- **노트와 1:1**: 자료 생성 시 빈 노트 1건 자동 생성. 자료 삭제 시 노트도 cascade
- **카드와 1:N**: 자료 안에 카드를 자유롭게 추가. 자료 삭제 시 카드도 cascade

### 3.2 노트 (note)

자료에서 학습한 내용을 자유 형식으로 정리.

- Tiptap 블록 에디터의 JSON `content` 그대로 저장
- 1자료 = 1노트 (단순화)
- 자동 저장: FE에서 2초 debounce 후 PUT
- PUT idempotent: 항상 동일 endpoint에 최신 content 덮어쓰기

### 3.3 플래시카드 (flashcard)

자료 안에서 사용자가 직접 만든 복습 카드.

- 앞면/뒷면 plain text (각 1000자)
- 생성 시점에 첫 `review_schedule` 1건 자동 생성 (sequence=1, scheduled_date=today+1, ease=2.50)
- 노트와 분리 — 노트 ↔ 카드 매핑은 사용자가 수동으로 (현재 v2 범위)

### 3.4 복습 일정 (review_schedule)

카드별 SM-2 상태 + 회차별 기록.

- 카드와 1:N. 카드 하나당 PENDING 1건 + COMPLETED N건 누적
- 회차(sequence)별로 timestamp/rating/interval 보존 (FSRS 마이그레이션용)

## 4. 복습 시스템 (SM-2)

### 4.1 카드 생성 → 첫 복습

```
POST /api/planner/materials/{materialId}/flashcards
     │
     ▼
flashcard 1건 생성 (front, back)
     │
     ▼
첫 review_schedule 자동 생성:
  - flashcard_id = card.id
  - sequence = 1
  - scheduled_date = today + 1
  - interval_days = 1
  - ease_factor = 2.50
  - status = PENDING
```

### 4.2 SM-2 알고리즘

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

> 첫 회차 next_interval = 1, 둘째 회차 = 6은 SM-2 원본 정의를 따른다.

### 4.3 복습 평가 → 다음 복습 생성

```
POST /api/planner/reviews/{id}/complete   body: { rating }
     │
     ▼
현재 review_schedule 업데이트:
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
  - flashcard_id = 기존과 동일
  - sequence = prev_sequence + 1
  - scheduled_date = today + next_interval   (※ scheduled_date + interval 아님)
  - interval_days = next_interval
  - ease_factor = new_ease
  - status = PENDING
```

> 놓친 복습이 뒤늦게 완료되어도 다음 복습이 과거에 잡히지 않도록 **today 기준**으로 계산.

### 4.4 놓친 복습

별도 OVERDUE 상태를 두지 않는다. **`scheduled_date <= today AND status = PENDING`** 을 동적으로 "오늘 할 복습"으로 표시.

- 오늘 복습 화면 = 위 조건의 모든 review_schedule (지연 일수 라벨 표시)
- 뒤늦게 완료해도 정상 흐름과 동일하게 처리

## 5. FSRS 마이그레이션 호환성 (v∞)

v2 데이터 모델은 향후 FSRS로 마이그레이션할 때 그대로 사용 가능하도록 설계.

| 필드 | 용도 |
|------|------|
| `rating` (AGAIN/HARD/GOOD/EASY) | FSRS 4단계 평가와 동일 |
| `interval_days` | 회차별 간격 기록 |
| `ease_factor` | SM-2 시절 기록 (FSRS에서는 미사용이나 보존) |
| `elapsed_days` | scheduled_date 대비 실제 경과일 (FSRS 트레이닝 입력) |
| `scheduled_date`, `completed_at` | 회차별 timestamp |

**마이그레이션 트리거**: 누적 리뷰 1,000건 이상.

## 6. 프론트엔드 구조

폴더 구조는 [FE 코드 아키텍처](FE-Architecture)를 따른다. v2 feature 모듈:

```
features/
├── material/    # 학습 자료 CRUD (목록, 상세)
├── note/        # Tiptap 에디터 통합 + 자동 저장 훅
├── flashcard/   # 카드 목록 + 추가/편집 다이얼로그
└── review/      # 오늘 복습 (앞면 → 답 공개 → 4지선다)
```

### 6.1 Tiptap 통합

- 패키지: `@tiptap/react`, `@tiptap/starter-kit`, `@tiptap/extension-task-list`, `@tiptap/extension-task-item`
- 시작 익스텐션: heading, paragraph, bullet/ordered list, blockquote, code, codeBlock, horizontalRule, task-list
- 저장 형식: `editor.getJSON()` 결과(JSON Object)를 그대로 백엔드 PUT body로 전송
- 자동 저장: `useDebouncedCallback` 으로 2초 debounce 후 PUT
- 저장 상태 표시: 우상단 `저장됨 · 12:34` / `저장 중...` / `저장 실패 (재시도)`

### 6.2 화면 렌더링 흐름

**자료 상세 [노트 탭]**
```
1. GET /api/planner/materials/{id}/note → { content: TiptapJSON }
2. Tiptap 에디터 초기화
3. 입력 → 2초 debounce → PUT /api/planner/materials/{id}/note { content }
```

**자료 상세 [카드 탭]**
```
1. GET /api/planner/materials/{id}/flashcards
2. 카드 목록 렌더링 (앞/뒤 + 다음 복습일)
3. [+ 카드 추가] → 다이얼로그 → POST → 카드 + 첫 review 응답
4. 카드 [편집] → 다이얼로그 → PATCH
5. 카드 [삭제] → 확인 → DELETE (cascade)
```

**오늘 복습**
```
1. GET /api/planner/reviews/today
2. 카드 1장씩 표시 (앞면만)
3. [답 보기] or Space → 뒷면 공개 + 4지선다 버튼 활성화
4. [Again/Hard/Good/Easy] or 1/2/3/4 → POST /reviews/{id}/complete { rating }
5. 응답 → 토스트 + 다음 카드로
```

### 6.3 빈 상태

각 페이지에서 데이터가 없을 때 빈 상태 메시지만 표시 (온보딩 가이드 없음).

## 7. 주요 API 흐름

### 7.1 자료 생성 (노트 자동 생성)

```
Client                         Backend
  │                               │
  │  POST /api/planner/materials  │
  │  { title, type }              │
  │──────────────────────────────▶│
  │                               │  study_material 생성
  │                               │  note 1건 자동 생성 (빈 content)
  │                               │
  │  { material, note }           │
  │◀──────────────────────────────│
```

### 7.2 노트 자동 저장

```
Client                         Backend
  │ (입력 이벤트, 2초 debounce)   │
  │                               │
  │  PUT /api/planner/materials   │
  │  /{id}/note                   │
  │  { content: TiptapJSON }      │
  │──────────────────────────────▶│
  │                               │  note 업데이트 (idempotent)
  │                               │
  │  { updatedAt }                │
  │◀──────────────────────────────│
  │  UI: "저장됨 · 12:34"          │
```

### 7.3 카드 생성 → 첫 복습

```
Client                         Backend
  │                               │
  │  POST /api/planner/materials  │
  │  /{materialId}/flashcards     │
  │  { front, back }              │
  │──────────────────────────────▶│
  │                               │  flashcard 생성
  │                               │  첫 review_schedule 생성
  │                               │  (sequence=1, interval=1, ease=2.50)
  │                               │
  │  { flashcard, firstReview }   │
  │◀──────────────────────────────│
```

### 7.4 복습 평가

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

## 8. 기술 결정사항

| 결정 | 선택 | 이유 |
|------|------|------|
| 복습 알고리즘 | SM-2 (Anki 4단계) | 검증된 표준, FSRS와 입력 포맷 동일 |
| 카드 단위 | 자료별 카드 (덱/태그 없음) | v2 단순화. 자료가 곧 덱 |
| 노트 ↔ 카드 | 분리 (동일 자료 안에서만 그룹화) | 구현 단순. 인라인 카드 블록은 차기 |
| 노트 에디터 | Tiptap (블록 에디터) | React 친화 OSS. JSON 저장, 확장 용이 |
| 노트 저장 형식 | JSON (Tiptap content) | 구조화된 블록. 향후 검색/변환 용이 |
| 노트 ↔ 자료 | 1:1, 자료 생성 시 자동 생성 | "노트 없는 자료" 상태 제거 |
| 노트 저장 방식 | PUT idempotent + 2초 debounce | 자동 저장. 충돌 가능성 낮음 (단일 유저) |
| 첫 복습 생성 시점 | 카드 생성 시 자동 1건 | SM-2는 평가 결과로 다음 간격 결정 → 미리 여러 개 못 생성 |
| OVERDUE 상태 | 별도 컬럼 없이 동적 판단 | `scheduled_date ≤ today AND status=PENDING` |
| 놓침 정책 | 단순 누적 표시 (지연 라벨) | 즉시보충/리셋/스킵 분기 제거. 완료 시 다음 복습은 today 기준 |
| 배치 서비스 | 도입 안 함 | 평가 시점 동기 계산으로 충분 |
| Redis 용도 | 인증 토큰만 | 단일 사용자, 캐싱 불필요 |
| member_id | 전 테이블에 포함 | 멀티유저 확장 대비 |

## 9. 향후 확장

- **차기**: 카테고리, 목표 도입
- **그 후**: 노트 ↔ 카드 통합 (Tiptap 인라인 card 블록), 태그/덱, 카드 일괄 입력(CSV/Anki 임포트), 카드 멀티미디어
- **장기**: 자동 스케줄링, 캘린더, 고정 일정/루틴/할일, 배치 서비스 부활
- **v∞**: FSRS 마이그레이션 (누적 리뷰 1,000건 시점)
