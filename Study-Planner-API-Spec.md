# API 설계: Study Planner (v2)

> **v2 범위**: 학습 자료 CRUD + 노트(1:1) + 플래시카드 CRUD + 복습 사이클.
> 카테고리, 목표, 캘린더, 알림 등은 범위 외.

Base URL: `/api`

모든 API는 인증 필요 (`Authorization: Bearer {accessToken}`).

## 1. 공통 응답 형식

응답/에러 형식은 [BE 에러 처리 컨벤션](BE-Error-Convention)을 따른다.

## 2. 에러 코드

| 코드 | HTTP | 메시지 |
|------|------|--------|
| SP-ERR-001 | 404 | 존재하지 않는 리소스입니다 |
| SP-ERR-002 | 400 | 유효하지 않은 요청입니다 |
| SP-ERR-003 | 409 | 현재 상태에서 수행할 수 없는 작업입니다 |

추가 에러 코드는 구현 과정에서 필요 시 추가한다.

## 3. 엔드포인트 목록

| Method | Path | 설명 |
|--------|------|------|
| GET    | `/api/planner/materials` | 학습 자료 목록 |
| POST   | `/api/planner/materials` | 학습 자료 생성 (+ 빈 노트 자동 생성) |
| GET    | `/api/planner/materials/{id}` | 학습 자료 상세 (카드 수 + 오늘 복습 수) |
| PATCH  | `/api/planner/materials/{id}` | 학습 자료 수정 |
| DELETE | `/api/planner/materials/{id}` | 학습 자료 삭제 (cascade) |
| GET    | `/api/planner/materials/{id}/note` | 노트 조회 |
| PUT    | `/api/planner/materials/{id}/note` | 노트 저장 (idempotent) |
| GET    | `/api/planner/materials/{id}/flashcards` | 카드 목록 |
| POST   | `/api/planner/materials/{id}/flashcards` | 카드 생성 + 첫 복습 자동 생성 |
| PATCH  | `/api/planner/flashcards/{id}` | 카드 수정 (front/back) |
| DELETE | `/api/planner/flashcards/{id}` | 카드 삭제 (cascade) |
| GET    | `/api/planner/reviews/today` | 오늘 + 밀린 복습 조회 |
| POST   | `/api/planner/reviews/{id}/complete` | 복습 평가 → 다음 복습 자동 생성 |

---

## 4. 학습 자료

### 4.1 자료 목록

```
GET /api/planner/materials?status=ACTIVE
```

**Query**: `status` (선택, ACTIVE/COMPLETED)

**Response 200**:
```json
{
  "code": "SUCCESS",
  "data": {
    "materials": [
      {
        "id": 1,
        "title": "이펙티브 자바",
        "type": "BOOK",
        "status": "ACTIVE",
        "flashcardCount": 24,
        "dueReviewCount": 3,
        "createdAt": "2026-05-17T10:00:00",
        "updatedAt": "2026-05-17T12:30:00"
      }
    ]
  }
}
```

- `flashcardCount`: 자료의 전체 카드 수
- `dueReviewCount`: `scheduled_date <= today AND status = PENDING` 인 review 수

### 4.2 자료 생성

```
POST /api/planner/materials
{
  "title": "이펙티브 자바",
  "type": "BOOK"
}
```

자료 생성과 동시에 빈 노트 1건이 자동 생성된다.

**Response 201**:
```json
{
  "code": "SUCCESS",
  "data": {
    "material": {
      "id": 1,
      "title": "이펙티브 자바",
      "type": "BOOK",
      "status": "ACTIVE",
      "flashcardCount": 0,
      "dueReviewCount": 0,
      "createdAt": "2026-05-17T10:00:00",
      "updatedAt": "2026-05-17T10:00:00"
    },
    "note": {
      "id": 101,
      "materialId": 1,
      "content": { "type": "doc", "content": [] },
      "updatedAt": "2026-05-17T10:00:00"
    }
  }
}
```

**제약**:
- `title`: 필수, 1~200자
- `type`: 필수, BOOK/LECTURE/WORKBOOK/MOOC

### 4.3 자료 상세

```
GET /api/planner/materials/{id}
```

**Response 200**:
```json
{
  "code": "SUCCESS",
  "data": {
    "id": 1,
    "title": "이펙티브 자바",
    "type": "BOOK",
    "status": "ACTIVE",
    "flashcardCount": 24,
    "dueReviewCount": 3,
    "createdAt": "2026-05-17T10:00:00",
    "updatedAt": "2026-05-17T12:30:00"
  }
}
```

> 노트와 카드는 별도 API로 조회 (탭 전환 시 호출).

### 4.4 자료 수정

```
PATCH /api/planner/materials/{id}
{
  "title": "이펙티브 자바 3rd",
  "status": "COMPLETED"
}
```

전송한 필드만 부분 업데이트.

### 4.5 자료 삭제

```
DELETE /api/planner/materials/{id}
```

자료, 노트, 카드, 복습 일정 모두 cascade 삭제.

**Response 204**: No Content

---

## 5. 노트

### 5.1 노트 조회

```
GET /api/planner/materials/{materialId}/note
```

**Response 200**:
```json
{
  "code": "SUCCESS",
  "data": {
    "id": 101,
    "materialId": 1,
    "content": {
      "type": "doc",
      "content": [
        { "type": "heading", "attrs": { "level": 2 }, "content": [{ "type": "text", "text": "1장 객체 생성" }] },
        { "type": "paragraph", "content": [{ "type": "text", "text": "정적 팩토리 메서드 ..." }] }
      ]
    },
    "updatedAt": "2026-05-17T12:30:00"
  }
}
```

자료에 노트가 없는 경우는 일반적으로 발생하지 않지만(자료 생성 시 자동 생성), 만약 없다면 `404 SP-ERR-001`.

### 5.2 노트 저장 (idempotent)

```
PUT /api/planner/materials/{materialId}/note
{
  "content": { "type": "doc", "content": [...] }
}
```

FE에서 2초 debounce 후 자동 호출. 항상 최신 content로 덮어쓴다.

**Response 200**:
```json
{
  "code": "SUCCESS",
  "data": {
    "id": 101,
    "materialId": 1,
    "updatedAt": "2026-05-17T12:31:02"
  }
}
```

**제약**:
- `content`: 필수, Tiptap doc 형식 JSON
- 직렬화된 크기 1MB 이하 (서버 측 제한). 초과 시 `400 SP-ERR-002`

---

## 6. 플래시카드

### 6.1 카드 목록

```
GET /api/planner/materials/{materialId}/flashcards
```

**Response 200**:
```json
{
  "code": "SUCCESS",
  "data": {
    "flashcards": [
      {
        "id": 11,
        "materialId": 1,
        "front": "정적 팩토리 메서드의 장점 4가지는?",
        "back": "이름을 가질 수 있다 / 인스턴스 통제 / 반환 타입 다형성 / 매번 새 인스턴스 X",
        "nextReview": {
          "id": 95,
          "scheduledDate": "2026-05-23",
          "intervalDays": 6,
          "easeFactor": 2.50,
          "sequence": 2
        },
        "createdAt": "2026-05-17T10:30:00"
      }
    ]
  }
}
```

- 정렬: 생성순 (`id` ASC)
- `nextReview`: 가장 가까운 PENDING review (없으면 `null` — 모든 회차 완료된 카드는 v2 시점엔 발생 안 함)

### 6.2 카드 생성 → 첫 복습 자동 생성

```
POST /api/planner/materials/{materialId}/flashcards
{
  "front": "정적 팩토리 메서드의 장점 4가지는?",
  "back": "이름을 가질 수 있다 / 인스턴스 통제 / 반환 타입 다형성 / 매번 새 인스턴스 X"
}
```

**Response 201**:
```json
{
  "code": "SUCCESS",
  "data": {
    "flashcard": {
      "id": 11,
      "materialId": 1,
      "front": "정적 팩토리 메서드의 장점 4가지는?",
      "back": "이름을 가질 수 있다 / 인스턴스 통제 / 반환 타입 다형성 / 매번 새 인스턴스 X",
      "createdAt": "2026-05-17T10:30:00"
    },
    "firstReview": {
      "id": 90,
      "flashcardId": 11,
      "sequence": 1,
      "scheduledDate": "2026-05-18",
      "intervalDays": 1,
      "easeFactor": 2.50,
      "status": "PENDING"
    }
  }
}
```

**제약**:
- `front`: 필수, 1~1000자 (줄바꿈 허용)
- `back`: 필수, 1~1000자 (줄바꿈 허용)

### 6.3 카드 수정

```
PATCH /api/planner/flashcards/{id}
{
  "front": "수정된 앞면",
  "back": "수정된 뒷면"
}
```

복습 일정은 영향 없음. 콘텐츠만 변경.

### 6.4 카드 삭제

```
DELETE /api/planner/flashcards/{id}
```

연결된 모든 `review_schedule`도 cascade 삭제.

**Response 204**

---

## 7. 복습

### 7.1 오늘 복습 조회

```
GET /api/planner/reviews/today
```

조건: `member_id = me AND scheduled_date <= today AND status = PENDING`. 정렬: scheduled_date ASC, id ASC.

**Response 200**:
```json
{
  "code": "SUCCESS",
  "data": {
    "today": "2026-05-17",
    "reviews": [
      {
        "id": 95,
        "scheduledDate": "2026-05-15",
        "delayDays": 2,
        "sequence": 2,
        "intervalDays": 6,
        "easeFactor": 2.50,
        "flashcard": {
          "id": 11,
          "front": "정적 팩토리 메서드의 장점 4가지는?",
          "back": "이름을 가질 수 있다 / 인스턴스 통제 / 반환 타입 다형성 / 매번 새 인스턴스 X",
          "material": { "id": 1, "title": "이펙티브 자바", "type": "BOOK" }
        },
        "preview": {
          "again": 1,
          "hard": 4,
          "good": 6,
          "easy": 8
        }
      }
    ]
  }
}
```

- `delayDays`: today - scheduled_date (0이면 정확히 오늘)
- `preview`: 각 평가 시 다음 복습까지의 일수. 클라이언트가 버튼 위에 미리보기 표시
- 응답에는 `back`도 포함되어 클라이언트에서 답 공개 시 즉시 표시 (추가 API 호출 없음)

### 7.2 복습 평가 → 다음 복습 생성

```
POST /api/planner/reviews/{id}/complete
{
  "rating": "GOOD"
}
```

**Body**: `rating` ∈ `AGAIN | HARD | GOOD | EASY`

이미 COMPLETED 복습에 호출하면 `409 SP-ERR-003`.

**Response 200**:
```json
{
  "code": "SUCCESS",
  "data": {
    "completed": {
      "id": 95,
      "status": "COMPLETED",
      "rating": "GOOD",
      "elapsedDays": 2,
      "completedAt": "2026-05-17T22:00:00"
    },
    "nextReview": {
      "id": 102,
      "flashcardId": 11,
      "sequence": 3,
      "scheduledDate": "2026-05-23",
      "intervalDays": 6,
      "easeFactor": 2.50,
      "status": "PENDING"
    }
  }
}
```

`scheduledDate = today + intervalDays` (놓친 복습 정책 [Architecture §4.4](Study-Planner-Architecture#44-놓친-복습) 참조).

---

## 8. 검증 규칙

| 항목 | 규칙 |
|------|------|
| 자료 `title` | 1~200자, 비어있지 않음 |
| 자료 `type` | BOOK / LECTURE / WORKBOOK / MOOC |
| 노트 `content` | Tiptap doc JSON, 직렬화 크기 1MB 이하 |
| 카드 `front` / `back` | 각 1~1000자, 비어있지 않음. 줄바꿈 허용 |
| `rating` | 4값 중 하나만 |
| 자료/카드 삭제 | 소프트 삭제 안 함. 물리 삭제 + cascade |
| 동시성 | 복습 평가는 멱등성 보장: 이미 COMPLETED 면 `409 SP-ERR-003` |
| 노트 저장 | PUT idempotent. 마지막 호출이 이김 (단일 사용자, 충돌 가능성 낮음) |

## 9. v2에 없는 API (차기 이후)

- 카테고리, 목표/마일스톤 CRUD
- 카드 태그/덱, sort_order 변경
- 카드 일괄 입력 (CSV, Anki `.apkg`)
- 카드 멀티미디어 업로드
- 노트 검색 / 풀텍스트 인덱싱
- 고정 일정, 루틴, 할 일 CRUD
- 자료 일시정지/재개 (`pause`/`resume`) — 현재는 status 직접 수정으로 대체
- 자료별 복습 주기 오버라이드, 시간 할당, 일별 오버라이드
- 캘린더 (일/주/월) 조회
- 대시보드, 스트릭, 일일 회고
- 알림, 외부 캘린더 연동
