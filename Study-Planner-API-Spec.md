# API 설계: Study Planner (v1)

> **v1 범위**: 학습 자료/단위 CRUD + 복습 사이클 (생성, 평가).
> 카테고리, 목표, 캘린더, 알림 등은 v2 이후.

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
| POST   | `/api/planner/materials` | 학습 자료 생성 |
| GET    | `/api/planner/materials/{id}` | 학습 자료 상세 (단위 + 진행률) |
| PATCH  | `/api/planner/materials/{id}` | 학습 자료 수정 |
| DELETE | `/api/planner/materials/{id}` | 학습 자료 삭제 (cascade) |
| POST   | `/api/planner/materials/{id}/units` | 학습 단위 추가 (단건/배열) |
| PATCH  | `/api/planner/units/{id}` | 학습 단위 수정 (제목, sort_order) |
| DELETE | `/api/planner/units/{id}` | 학습 단위 삭제 |
| POST   | `/api/planner/units/{id}/complete` | 학습 단위 완료 → 첫 복습 자동 생성 |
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
        "description": "3판 / 인사이트 / 2018년\n핵심: 객체 생성, 제네릭, enum, 람다",
        "type": "BOOK",
        "status": "ACTIVE",
        "totalUnits": 90,
        "completedUnits": 12,
        "createdAt": "2026-05-01T10:00:00",
        "updatedAt": "2026-05-06T08:30:00"
      }
    ]
  }
}
```

### 4.2 자료 생성

```
POST /api/planner/materials
{
  "title": "이펙티브 자바",
  "description": "3판 / 인사이트 / 2018년\n핵심: 객체 생성, 제네릭, enum, 람다",
  "type": "BOOK"
}
```

**Response 201**:
```json
{
  "code": "SUCCESS",
  "data": {
    "id": 1,
    "title": "이펙티브 자바",
    "description": "3판 / 인사이트 / 2018년\n핵심: 객체 생성, 제네릭, enum, 람다",
    "type": "BOOK",
    "status": "ACTIVE",
    "totalUnits": 0,
    "completedUnits": 0,
    "createdAt": "2026-05-06T10:00:00",
    "updatedAt": "2026-05-06T10:00:00"
  }
}
```

**제약**:
- `title`: 필수, 1~200자
- `description`: 필수, 1~500자 (줄바꿈 포함). 기존 자료 마이그레이션 시 빈 문자열로 backfill.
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
    "description": "3판 / 인사이트 / 2018년\n핵심: 객체 생성, 제네릭, enum, 람다",
    "type": "BOOK",
    "status": "ACTIVE",
    "totalUnits": 3,
    "completedUnits": 1,
    "units": [
      { "id": 11, "title": "아이템 1", "sortOrder": 1, "status": "COMPLETED", "completedAt": "2026-05-05T22:30:00" },
      { "id": 12, "title": "아이템 2", "sortOrder": 2, "status": "PENDING", "completedAt": null },
      { "id": 13, "title": "아이템 3", "sortOrder": 3, "status": "PENDING", "completedAt": null }
    ]
  }
}
```

### 4.4 자료 수정

```
PATCH /api/planner/materials/{id}
{
  "title": "이펙티브 자바 3rd",
  "description": "수정된 설명",
  "status": "COMPLETED"
}
```

전송한 필드만 부분 업데이트.

### 4.5 자료 삭제

```
DELETE /api/planner/materials/{id}
```

자료, 단위, 복습 일정 모두 cascade 삭제.

**Response 204**: No Content

---

## 5. 학습 단위

### 5.1 단위 추가 (단건/배열 모두 지원)

```
POST /api/planner/materials/{materialId}/units
{
  "units": [
    { "title": "아이템 1" },
    { "title": "아이템 2" },
    { "title": "아이템 3" }
  ]
}
```

`sort_order`는 서버가 자동 부여 (현재 max + 1부터 순차).

**Response 201**:
```json
{
  "code": "SUCCESS",
  "data": {
    "units": [
      { "id": 11, "materialId": 1, "title": "아이템 1", "sortOrder": 1, "status": "PENDING", "completedAt": null },
      { "id": 12, "materialId": 1, "title": "아이템 2", "sortOrder": 2, "status": "PENDING", "completedAt": null },
      { "id": 13, "materialId": 1, "title": "아이템 3", "sortOrder": 3, "status": "PENDING", "completedAt": null }
    ]
  }
}
```

### 5.2 단위 수정

```
PATCH /api/planner/units/{id}
{
  "title": "아이템 1 (수정)",
  "sortOrder": 5
}
```

### 5.3 단위 삭제

```
DELETE /api/planner/units/{id}
```

연결된 모든 `review_schedule`도 cascade 삭제.

**Response 204**

### 5.4 단위 완료 → 첫 복습 생성

```
POST /api/planner/units/{id}/complete
```

이미 COMPLETED 단위에 호출하면 `409 SP-ERR-003` 응답.

**Response 200**:
```json
{
  "code": "SUCCESS",
  "data": {
    "unit": {
      "id": 11,
      "title": "아이템 1",
      "status": "COMPLETED",
      "completedAt": "2026-05-06T22:30:00"
    },
    "firstReview": {
      "id": 101,
      "studyUnitId": 11,
      "sequence": 1,
      "scheduledDate": "2026-05-07",
      "intervalDays": 1,
      "easeFactor": 2.50,
      "status": "PENDING"
    }
  }
}
```

---

## 6. 복습

### 6.1 오늘 복습 조회

```
GET /api/planner/reviews/today
```

조건: `member_id = me AND scheduled_date <= today AND status = PENDING`. 정렬: scheduled_date ASC, id ASC.

**Response 200**:
```json
{
  "code": "SUCCESS",
  "data": {
    "today": "2026-05-06",
    "reviews": [
      {
        "id": 95,
        "scheduledDate": "2026-05-04",
        "delayDays": 2,
        "sequence": 2,
        "intervalDays": 6,
        "easeFactor": 2.50,
        "unit": {
          "id": 11,
          "title": "아이템 1",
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

`preview`: 각 평가 시 다음 복습까지의 일수. 클라이언트가 버튼 위에 미리보기 표시용.

### 6.2 복습 평가 → 다음 복습 생성

```
POST /api/planner/reviews/{id}/complete
{
  "rating": "GOOD"
}
```

**Body**: `rating` ∈ `AGAIN | HARD | GOOD | EASY`

이미 COMPLETED 복습에 호출하면 `409 SP-ERR-003` 응답.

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
      "completedAt": "2026-05-06T22:00:00"
    },
    "nextReview": {
      "id": 102,
      "studyUnitId": 11,
      "sequence": 3,
      "scheduledDate": "2026-05-12",
      "intervalDays": 6,
      "easeFactor": 2.50,
      "status": "PENDING"
    }
  }
}
```

`scheduledDate = today + intervalDays` (놓친 복습 정책 §3.4 [Architecture](Study-Planner-Architecture) 참조).

---

## 7. 검증 규칙

| 항목 | 규칙 |
|------|------|
| 자료 `title` | 1~200자, 비어있지 않음 |
| 자료 `description` | 1~500자, 비어있지 않음. 줄바꿈 포함 가능 (`\n`). XSS 방지를 위해 클라이언트는 plain text로만 렌더 |
| 단위 `title` | 1~200자, 비어있지 않음 |
| 단위 `sortOrder` | 1 이상 정수. 같은 자료 내 중복 허용 (정렬 안정성은 id ASC fallback) |
| `rating` | 4값 중 하나만 |
| 자료/단위 삭제 | 소프트 삭제 안 함. 물리 삭제 + cascade |
| 동시성 | 단위 완료, 복습 평가는 멱등성 보장: 이미 COMPLETED 면 409 |

## 8. v1에 없는 API (v2 이후)

- 카테고리, 목표/마일스톤 CRUD
- 고정 일정, 루틴, 할 일 CRUD
- 자료 일시정지/재개 (`pause`/`resume`) — v1에서는 status 직접 수정으로 대체
- 자료별 복습 주기 오버라이드, 시간 할당, 일별 오버라이드
- 캘린더 (일/주/월) 조회
- 대시보드, 스트릭, 일일 회고
- 알림, 외부 캘린더 연동
- 학습 단위 일괄 입력 (텍스트 파싱/OCR/URL)

향후 단순 일괄 추가는 §5.1에서 배열로 받고 있어 충분히 대응 가능.
