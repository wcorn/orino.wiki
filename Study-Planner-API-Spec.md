# API 설계: Study Planner

Base URL: `/api`

모든 API는 인증 필요 (Authorization: Bearer {accessToken}).

## 1. 공통 응답 형식

응답/에러 형식은 [BE 에러 처리 컨벤션](BE-Error-Convention)을 따른다.

## 2. 에러 코드

| 코드 | HTTP | 메시지 |
|------|------|--------|
| SP-ERR-001 | 404 | 존재하지 않는 리소스입니다 |
| SP-ERR-002 | 400 | 유효하지 않은 요청입니다 |
| SP-ERR-003 | 409 | 참조하는 데이터가 존재하여 삭제할 수 없습니다 |
| SP-ERR-004 | 409 | 현재 상태에서 수행할 수 없는 작업입니다 |

추가 에러 코드는 구현 과정에서 필요 시 추가한다.

## 3. 엔드포인트 목록

### 3.1 카테고리

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/categories` | 카테고리 목록 |
| POST | `/api/categories` | 카테고리 생성 |
| PUT | `/api/categories/{id}` | 카테고리 수정 |
| DELETE | `/api/categories/{id}` | 카테고리 삭제 |

### 3.2 목표

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/goals` | 목표 목록 |
| POST | `/api/goals` | 목표 생성 |
| GET | `/api/goals/{id}` | 목표 상세 (마일스톤, 연결된 자료/할일 포함) |
| PUT | `/api/goals/{id}` | 목표 수정 |
| DELETE | `/api/goals/{id}` | 목표 삭제 |
| PATCH | `/api/goals/{id}/status` | 목표 상태 변경 |
| POST | `/api/goals/{id}/milestones` | 마일스톤 추가 |
| PUT | `/api/goals/{goalId}/milestones/{id}` | 마일스톤 수정 |
| DELETE | `/api/goals/{goalId}/milestones/{id}` | 마일스톤 삭제 |
| PATCH | `/api/goals/{goalId}/milestones/{id}/complete` | 마일스톤 완료 |

### 3.3 고정 일정

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/fixed-schedules` | 고정 일정 목록 |
| POST | `/api/fixed-schedules` | 고정 일정 생성 |
| PUT | `/api/fixed-schedules/{id}` | 고정 일정 수정 |
| DELETE | `/api/fixed-schedules/{id}` | 고정 일정 삭제 |

### 3.4 루틴

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/routines` | 루틴 목록 |
| POST | `/api/routines` | 루틴 생성 |
| GET | `/api/routines/{id}` | 루틴 상세 (스트릭 포함) |
| PUT | `/api/routines/{id}` | 루틴 수정 |
| DELETE | `/api/routines/{id}` | 루틴 삭제 |
| PATCH | `/api/routines/{id}/status` | 루틴 상태 변경 |
| POST | `/api/routines/{id}/check` | 루틴 체크 |
| DELETE | `/api/routines/{id}/check` | 루틴 체크 취소 |
| POST | `/api/routines/{id}/exceptions` | 예외일 추가 |
| DELETE | `/api/routines/{id}/exceptions/{exceptionId}` | 예외일 삭제 |

### 3.5 할 일

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/todos` | 할 일 목록 (필터: status, priority, categoryId, hasDeadline) |
| POST | `/api/todos` | 할 일 생성 |
| PUT | `/api/todos/{id}` | 할 일 수정 |
| DELETE | `/api/todos/{id}` | 할 일 삭제 |
| PATCH | `/api/todos/{id}/complete` | 할 일 완료 |

### 3.6 학습 자료

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/materials` | 학습 자료 목록 |
| POST | `/api/materials` | 학습 자료 생성 |
| GET | `/api/materials/{id}` | 학습 자료 상세 (학습 단위, 진행률 포함) |
| PUT | `/api/materials/{id}` | 학습 자료 수정 |
| DELETE | `/api/materials/{id}` | 학습 자료 삭제 |
| PATCH | `/api/materials/{id}/pause` | 일시정지 |
| PATCH | `/api/materials/{id}/resume` | 재개 |
| POST | `/api/materials/{id}/units` | 학습 단위 추가 |
| POST | `/api/materials/{id}/units/batch` | 학습 단위 일괄 등록 |
| PUT | `/api/materials/{materialId}/units/{id}` | 학습 단위 수정 |
| DELETE | `/api/materials/{materialId}/units/{id}` | 학습 단위 삭제 |
| PUT | `/api/materials/{id}/allocation` | 시간 할당 설정 |
| PUT | `/api/materials/{id}/review-config` | 복습 설정 오버라이드 |
| GET | `/api/materials/{id}/daily-overrides` | 일별 오버라이드 목록 |
| PUT | `/api/materials/{id}/daily-overrides/{date}` | 일별 오버라이드 설정 |
| DELETE | `/api/materials/{id}/daily-overrides/{date}` | 일별 오버라이드 삭제 |

### 3.7 캘린더

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/calendar/daily` | 일간 스케줄 조회 |
| GET | `/api/calendar/weekly` | 주간 스케줄 조회 (7일분 전체 블록) |
| GET | `/api/calendar/monthly` | 월간 요약 조회 (도트 + 달성률) |
| PATCH | `/api/calendar/blocks/{blockId}/complete` | 블록 완료 |
| PUT | `/api/calendar/blocks/{blockId}/reorder` | 블록 수동 재배치 (같은 날 내) |
| POST | `/api/calendar/blocks/{blockId}/postpone` | 블록 미루기 |

### 3.8 복습

| Method | Path | 설명 |
|--------|------|------|
| POST | `/api/reviews/{id}/feedback` | 복습 피드백 제출 |

### 3.9 리스케줄링

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/rescheduling/options` | 리스케줄링 선택지 조회 |
| POST | `/api/rescheduling/apply` | 리스케줄링 적용 |

### 3.10 대시보드

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/dashboard/summary` | 대시보드 요약 (목표·이번 주·스트릭·오늘 진행) |
| GET | `/api/dashboard/heatmap` | 히트맵 데이터 |
| GET | `/api/dashboard/statistics` | 기간별 통계 |

### 3.11 일일 회고

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/reflections` | 회고 조회 |
| POST | `/api/reflections` | 회고 작성 |
| PUT | `/api/reflections/{id}` | 회고 수정 |

### 3.12 설정

| Method | Path | 설명 |
|--------|------|------|
| GET | `/api/preferences` | 설정 조회 |
| PUT | `/api/preferences` | 설정 수정 |
| GET | `/api/preferences/priority-rules` | 우선순위 규칙 조회 |
| PUT | `/api/preferences/priority-rules` | 우선순위 규칙 수정 |

---

## 4. API 상세

### 4.1 카테고리

#### POST /api/categories

**Request**
```json
{
  "name": "프로그래밍",
  "color": "#FF9800",
  "icon": "code",
  "sortOrder": 1
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| name | string | Y | 카테고리명 (최대 50자) |
| color | string | Y | HEX 색상 (e.g., #FF9800) |
| icon | string | N | 아이콘 식별자 |
| sortOrder | int | N | 정렬 순서 (기본 0) |

**Response 201**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 1,
    "name": "프로그래밍",
    "color": "#FF9800",
    "icon": "code",
    "sortOrder": 1
  }
}
```

#### PUT /api/categories/{id}

Request/Response는 POST와 동일한 구조. Response 200.

#### GET /api/categories

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": [
    {
      "id": 1,
      "name": "프로그래밍",
      "color": "#FF9800",
      "icon": "code",
      "sortOrder": 1
    },
    {
      "id": 2,
      "name": "알고리즘",
      "color": "#9C27B0",
      "icon": "puzzle",
      "sortOrder": 2
    }
  ]
}
```

#### DELETE /api/categories/{id}

**Response 200** — 데이터 없음. 참조하는 자료/목표가 있으면 `SP-ERR-003` 반환.

---

### 4.2 목표

#### POST /api/goals

**Request**
```json
{
  "title": "백엔드 취업 준비",
  "description": "스프링 부트 + JPA 마스터",
  "categoryId": 1,
  "periodType": "HALF_YEAR",
  "startDate": "2026-04-01",
  "deadline": "2026-09-30"
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| title | string | Y | 목표 제목 (최대 100자) |
| description | string | N | 목표 설명 |
| categoryId | long | N | 카테고리 ID |
| periodType | string | Y | `YEAR` / `HALF_YEAR` / `QUARTER` |
| startDate | string | Y | 시작일 (YYYY-MM-DD) |
| deadline | string | N | 마감일 (YYYY-MM-DD) |

**Response 201**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 1,
    "title": "백엔드 취업 준비",
    "description": "스프링 부트 + JPA 마스터",
    "categoryId": 1,
    "categoryName": "프로그래밍",
    "periodType": "HALF_YEAR",
    "startDate": "2026-04-01",
    "deadline": "2026-09-30",
    "status": "ACTIVE"
  }
}
```

#### PUT /api/goals/{id}

Request는 POST와 동일. Response 200.

#### GET /api/goals

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": [
    {
      "id": 1,
      "title": "백엔드 취업 준비",
      "categoryId": 1,
      "categoryName": "프로그래밍",
      "periodType": "HALF_YEAR",
      "startDate": "2026-04-01",
      "deadline": "2026-09-30",
      "status": "ACTIVE",
      "milestoneCount": 3,
      "completedMilestoneCount": 1
    }
  ]
}
```

#### GET /api/goals/{id}

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 1,
    "title": "백엔드 취업 준비",
    "description": "스프링 부트 + JPA 마스터",
    "categoryId": 1,
    "categoryName": "프로그래밍",
    "periodType": "HALF_YEAR",
    "startDate": "2026-04-01",
    "deadline": "2026-09-30",
    "status": "ACTIVE",
    "milestones": [
      {
        "id": 1,
        "title": "스프링 핵심 원리 완독",
        "deadline": "2026-05-15",
        "status": "COMPLETED",
        "sortOrder": 1
      },
      {
        "id": 2,
        "title": "JPA 프로젝트 완성",
        "deadline": "2026-07-01",
        "status": "PENDING",
        "sortOrder": 2
      }
    ],
    "materials": [
      { "id": 1, "title": "이펙티브 자바", "type": "BOOK", "status": "ACTIVE" }
    ],
    "todos": [
      { "id": 5, "title": "이력서 작성", "priority": "HIGH", "status": "PENDING" }
    ]
  }
}
```

#### PATCH /api/goals/{id}/status

**Request**
```json
{
  "status": "COMPLETED"
}
```
- status: `ACTIVE` / `COMPLETED` / `ARCHIVED`

**Response 200** — 변경된 목표 객체 반환.

#### POST /api/goals/{id}/milestones

**Request**
```json
{
  "title": "스프링 핵심 원리 완독",
  "deadline": "2026-05-15",
  "sortOrder": 1
}
```

**Response 201**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 1,
    "title": "스프링 핵심 원리 완독",
    "deadline": "2026-05-15",
    "status": "PENDING",
    "sortOrder": 1
  }
}
```

#### PUT /api/goals/{goalId}/milestones/{id}

Request는 POST와 동일. Response 200.

#### PATCH /api/goals/{goalId}/milestones/{id}/complete

Request body 없음. **Response 200** — 완료된 마일스톤 객체 반환 (status: "COMPLETED").

---

### 4.3 고정 일정

#### POST /api/fixed-schedules

**Request (단발성)**
```json
{
  "title": "병원 예약",
  "categoryId": null,
  "startTime": "14:00",
  "endTime": "15:00",
  "scheduleDate": "2026-04-10",
  "recurrenceType": "NONE"
}
```

**Request (매주 반복)**
```json
{
  "title": "영어 학원",
  "categoryId": 3,
  "startTime": "18:00",
  "endTime": "20:00",
  "recurrenceType": "WEEKLY",
  "recurrenceDays": "MON,WED,FRI",
  "recurrenceStart": "2026-04-01",
  "recurrenceEnd": null
}
```

**Request (격일 반복)**
```json
{
  "title": "PT",
  "categoryId": 4,
  "startTime": "07:00",
  "endTime": "08:00",
  "recurrenceType": "EVERY_N_DAYS",
  "recurrenceInterval": 2,
  "recurrenceStart": "2026-04-01",
  "recurrenceEnd": "2026-06-30"
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| title | string | Y | 일정 제목 (최대 100자) |
| categoryId | long | N | 카테고리 ID |
| startTime | string | Y | 시작 시각 (HH:mm) |
| endTime | string | Y | 종료 시각 (HH:mm) |
| scheduleDate | string | 조건부 | 단발성(NONE)일 때 필수 |
| recurrenceType | string | Y | `NONE` / `DAILY` / `EVERY_N_DAYS` / `WEEKLY` / `MONTHLY_DATE` / `MONTHLY_NTH_DAY` |
| recurrenceInterval | int | 조건부 | EVERY_N_DAYS일 때 필수 (간격) |
| recurrenceDays | string | 조건부 | WEEKLY: "MON,WED" / MONTHLY_DATE: "1,15" / MONTHLY_NTH_DAY: "1-MON" |
| recurrenceStart | string | 조건부 | 반복일 때 필수 (YYYY-MM-DD) |
| recurrenceEnd | string | N | 반복 종료일 (NULL=무기한) |

**recurrenceType별 필수 필드 조합**

| recurrenceType | scheduleDate | recurrenceInterval | recurrenceDays | recurrenceStart |
|----------------|-------------|-------------------|----------------|-----------------|
| NONE | O | - | - | - |
| DAILY | - | - | - | O |
| EVERY_N_DAYS | - | O | - | O |
| WEEKLY | - | - | O | O |
| MONTHLY_DATE | - | - | O | O |
| MONTHLY_NTH_DAY | - | - | O | O |

**Response 201**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 1,
    "title": "영어 학원",
    "categoryId": 3,
    "categoryName": "영어",
    "startTime": "18:00",
    "endTime": "20:00",
    "scheduleDate": null,
    "recurrenceType": "WEEKLY",
    "recurrenceInterval": null,
    "recurrenceDays": "MON,WED,FRI",
    "recurrenceStart": "2026-04-01",
    "recurrenceEnd": null
  }
}
```

#### PUT /api/fixed-schedules/{id}

Request는 POST와 동일. Response 200.

#### GET /api/fixed-schedules

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": [
    {
      "id": 1,
      "title": "영어 학원",
      "categoryId": 3,
      "categoryName": "영어",
      "startTime": "18:00",
      "endTime": "20:00",
      "scheduleDate": null,
      "recurrenceType": "WEEKLY",
      "recurrenceInterval": null,
      "recurrenceDays": "MON,WED,FRI",
      "recurrenceStart": "2026-04-01",
      "recurrenceEnd": null
    }
  ]
}
```

---

### 4.4 루틴

#### POST /api/routines

**Request**
```json
{
  "title": "헬스",
  "categoryId": 4,
  "durationMinutes": 90,
  "preferredTime": "07:00",
  "recurrenceType": "WEEKLY",
  "recurrenceDays": "MON,WED,FRI",
  "startDate": "2026-04-01",
  "endDate": null,
  "skipHolidays": false
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| title | string | Y | 루틴 제목 (최대 100자) |
| categoryId | long | N | 카테고리 ID |
| durationMinutes | int | Y | 소요 시간 (분) |
| preferredTime | string | N | 선호 시간 (HH:mm) |
| recurrenceType | string | Y | `DAILY` / `EVERY_N_DAYS` / `WEEKLY` / `MONTHLY_DATE` / `MONTHLY_NTH_DAY` |
| recurrenceInterval | int | 조건부 | EVERY_N_DAYS일 때 필수 |
| recurrenceDays | string | 조건부 | WEEKLY/MONTHLY 계열일 때 필수 |
| startDate | string | Y | 시작일 (YYYY-MM-DD) |
| endDate | string | N | 종료일 (NULL=무기한) |
| skipHolidays | boolean | N | 공휴일 스킵 (기본 false) |

루틴은 NONE 불가. 반드시 반복이 있어야 한다.

**Response 201**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 1,
    "title": "헬스",
    "categoryId": 4,
    "categoryName": "건강",
    "durationMinutes": 90,
    "preferredTime": "07:00",
    "recurrenceType": "WEEKLY",
    "recurrenceInterval": null,
    "recurrenceDays": "MON,WED,FRI",
    "startDate": "2026-04-01",
    "endDate": null,
    "skipHolidays": false,
    "status": "ACTIVE"
  }
}
```

#### PUT /api/routines/{id}

Request는 POST와 동일. Response 200.

#### GET /api/routines

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": [
    {
      "id": 1,
      "title": "헬스",
      "categoryId": 4,
      "categoryName": "건강",
      "durationMinutes": 90,
      "recurrenceType": "WEEKLY",
      "recurrenceDays": "MON,WED,FRI",
      "status": "ACTIVE",
      "streak": {
        "currentCount": 15,
        "longestCount": 23
      }
    }
  ]
}
```

#### GET /api/routines/{id}

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 1,
    "title": "헬스",
    "categoryId": 4,
    "categoryName": "건강",
    "durationMinutes": 90,
    "preferredTime": "07:00",
    "recurrenceType": "WEEKLY",
    "recurrenceInterval": null,
    "recurrenceDays": "MON,WED,FRI",
    "startDate": "2026-04-01",
    "endDate": null,
    "skipHolidays": false,
    "status": "ACTIVE",
    "streak": {
      "currentCount": 15,
      "longestCount": 23
    }
  }
}
```

#### PATCH /api/routines/{id}/status

**Request**
```json
{
  "status": "PAUSED"
}
```
- status: `ACTIVE` / `PAUSED` / `ARCHIVED`

**Response 200** — 변경된 루틴 객체 반환.

#### POST /api/routines/{id}/check

특정 날짜의 루틴을 완료 체크한다.

**Request**
```json
{
  "checkDate": "2026-04-03"
}
```

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 10,
    "routineId": 1,
    "checkDate": "2026-04-03",
    "completed": true
  }
}
```

#### DELETE /api/routines/{id}/check

체크를 취소한다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| checkDate | string (YYYY-MM-DD) | Y | 취소할 날짜 |

**Response 200** — 데이터 없음.

#### POST /api/routines/{id}/exceptions

특정 날짜를 예외일로 등록한다 (해당 날짜에 루틴을 수행하지 않음).

**Request**
```json
{
  "exceptionDate": "2026-04-10"
}
```

**Response 201**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 5,
    "routineId": 1,
    "exceptionDate": "2026-04-10"
  }
}
```

#### DELETE /api/routines/{id}/exceptions/{exceptionId}

**Response 200** — 데이터 없음.

---

### 4.5 할 일

#### POST /api/todos

**Request**
```json
{
  "title": "이력서 작성",
  "description": "자소서 3개 기업 맞춤",
  "categoryId": 1,
  "goalId": 1,
  "priority": "HIGH",
  "deadline": "2026-04-15",
  "estimatedMinutes": 120
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| title | string | Y | 할 일 제목 (최대 200자) |
| description | string | N | 상세 설명 |
| categoryId | long | N | 카테고리 ID |
| goalId | long | N | 연결된 목표 ID |
| priority | string | N | `HIGH` / `MEDIUM` / `LOW` (기본 MEDIUM) |
| deadline | string | N | 마감일 (YYYY-MM-DD, NULL=기한 없음) |
| estimatedMinutes | int | N | 예상 소요 시간 (분) |

**Response 201**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 5,
    "title": "이력서 작성",
    "description": "자소서 3개 기업 맞춤",
    "categoryId": 1,
    "categoryName": "프로그래밍",
    "goalId": 1,
    "goalTitle": "백엔드 취업 준비",
    "priority": "HIGH",
    "deadline": "2026-04-15",
    "estimatedMinutes": 120,
    "status": "PENDING"
  }
}
```

#### PUT /api/todos/{id}

Request는 POST와 동일. Response 200.

#### GET /api/todos

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| status | string | N | `PENDING` / `COMPLETED` (기본: 전체) |
| priority | string | N | `HIGH` / `MEDIUM` / `LOW` |
| categoryId | long | N | 카테고리 필터 |
| hasDeadline | boolean | N | true=마감일 있는 것만, false=없는 것만 |

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": [
    {
      "id": 5,
      "title": "이력서 작성",
      "categoryId": 1,
      "categoryName": "프로그래밍",
      "goalId": 1,
      "goalTitle": "백엔드 취업 준비",
      "priority": "HIGH",
      "deadline": "2026-04-15",
      "estimatedMinutes": 120,
      "status": "PENDING"
    }
  ]
}
```

#### PATCH /api/todos/{id}/complete

Request body 없음. **Response 200** — 완료된 할 일 객체 반환 (status: "COMPLETED", completedAt 포함).

---

### 4.6 설정

#### GET /api/preferences

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "wakeTime": "07:00",
    "sleepTime": "24:00",
    "dailyStudyMinutes": 240,
    "studyTimePreference": "MORNING",
    "focusMinutes": 50,
    "breakMinutes": 10,
    "restDays": ["SUN"],
    "skipHolidays": false,
    "defaultReviewIntervals": [1, 2, 3, 7, 15, 30],
    "defaultMissedPolicy": "IMMEDIATE",
    "streakFreezePerMonth": 2
  }
}
```

#### GET /api/preferences/priority-rules

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": [
    { "id": 1, "itemType": "OVERDUE_REVIEW", "sortOrder": 1 },
    { "id": 2, "itemType": "TODAY_REVIEW", "sortOrder": 2 },
    { "id": 3, "itemType": "URGENT_TODO", "sortOrder": 3 },
    { "id": 4, "itemType": "DEADLINE_STUDY", "sortOrder": 4 },
    { "id": 5, "itemType": "NEW_STUDY", "sortOrder": 5 },
    { "id": 6, "itemType": "NO_DEADLINE_TODO", "sortOrder": 6 }
  ]
}
```

#### PUT /api/preferences/priority-rules

**Request**
```json
{
  "rules": [
    { "itemType": "OVERDUE_REVIEW", "sortOrder": 1 },
    { "itemType": "URGENT_TODO", "sortOrder": 2 },
    { "itemType": "TODAY_REVIEW", "sortOrder": 3 },
    { "itemType": "DEADLINE_STUDY", "sortOrder": 4 },
    { "itemType": "NEW_STUDY", "sortOrder": 5 },
    { "itemType": "NO_DEADLINE_TODO", "sortOrder": 6 }
  ]
}
```

**Response 200** — GET과 동일한 형식.

---

### 4.7 캘린더 / 블록 / 복습 / 리스케줄링 / 대시보드

#### GET /api/calendar/daily

일간 스케줄을 조회한다. 스케줄이 없거나 dirty 상태이면 엔진이 자동 생성한다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| date | string (YYYY-MM-DD) | N | 조회 날짜 (기본: 오늘) |

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "date": "2026-04-02",
    "totalBlocks": 9,
    "completedBlocks": 3,
    "blocks": [
      {
        "id": 101,
        "blockType": "ROUTINE",
        "referenceId": 1,
        "title": "헬스",
        "categoryName": "건강",
        "categoryColor": "#4CAF50",
        "startTime": "07:00",
        "endTime": "08:30",
        "status": "COMPLETED",
        "isPinned": false
      },
      {
        "id": 104,
        "blockType": "REVIEW",
        "referenceId": 45,
        "title": "이펙티브 자바 #12 (복습 2회차)",
        "categoryName": "프로그래밍",
        "categoryColor": "#FF9800",
        "startTime": "13:00",
        "endTime": "13:30",
        "status": "SCHEDULED",
        "isPinned": false
      }
    ],
    "warnings": [
      {
        "type": "DEADLINE_CLOSE",
        "message": "스프링 입문 데드라인까지 여유가 5일 남았습니다."
      },
      {
        "type": "TIME_EXCEEDED",
        "message": "과목별 시간 합계가 자유시간을 초과합니다. 시간 할당을 조정해주세요."
      }
    ]
  }
}
```

---

### GET /api/calendar/weekly

주간 스케줄을 조회한다. 7일분 전체 블록을 반환한다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| date | string (YYYY-MM-DD) | N | 주간 기준 날짜 (기본: 오늘) |

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "startDate": "2026-03-30",
    "endDate": "2026-04-05",
    "days": [
      {
        "date": "2026-03-30",
        "totalBlocks": 9,
        "completedBlocks": 9,
        "blocks": [ ... ]
      },
      {
        "date": "2026-03-31",
        "totalBlocks": 8,
        "completedBlocks": 6,
        "blocks": [ ... ]
      }
    ]
  }
}
```

---

### GET /api/calendar/monthly

월간 요약을 조회한다. 날짜별 유형 도트와 달성률만 반환한다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| year | int | N | 연도 (기본: 올해) |
| month | int | N | 월 (기본: 이번 달) |

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "year": 2026,
    "month": 4,
    "days": [
      {
        "date": "2026-04-01",
        "hasFixed": true,
        "hasRoutine": true,
        "hasStudy": true,
        "hasReview": true,
        "hasTodo": false,
        "totalBlocks": 9,
        "completedBlocks": 8,
        "achievementRate": 89
      },
      {
        "date": "2026-04-02",
        "hasFixed": true,
        "hasRoutine": true,
        "hasStudy": true,
        "hasReview": false,
        "hasTodo": true,
        "totalBlocks": 7,
        "completedBlocks": 3,
        "achievementRate": 43
      }
    ]
  }
}
```

---

### PATCH /api/calendar/blocks/{blockId}/complete

블록을 완료 처리한다. 블록 유형에 따라 후속 처리가 다르다.

**Response 200 (STUDY 블록)**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "blockId": 105,
    "status": "COMPLETED",
    "effect": {
      "type": "REVIEW_CREATED",
      "message": "복습 6회가 자동 생성되었습니다.",
      "nextReviewDate": "2026-04-03"
    },
    "dailyProgress": {
      "totalBlocks": 9,
      "completedBlocks": 4
    }
  }
}
```

**Response 200 (REVIEW 블록)**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "blockId": 104,
    "status": "COMPLETED",
    "feedbackRequired": true,
    "reviewId": 45
  }
}
```

복습 블록은 완료 후 피드백 제출이 필요하다.

---

### PUT /api/calendar/blocks/{blockId}/reorder

같은 날 내에서 블록의 시간대를 변경한다. 변경된 블록은 `is_pinned = TRUE`로 마킹되어 재생성 시에도 유지된다.

**Request**
```json
{
  "startTime": "15:00",
  "endTime": "15:30"
}
```

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "blockId": 105,
    "startTime": "15:00",
    "endTime": "15:30",
    "isPinned": true
  }
}
```

---

### POST /api/reviews/{id}/feedback

복습 난이도 피드백을 제출한다.

**Request**
```json
{
  "difficulty": "EASY"
}
```
- difficulty: `EASY` / `NORMAL` / `HARD`

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "reviewId": 45,
    "difficulty": "EASY",
    "nextReview": {
      "sequence": 3,
      "scheduledDate": "2026-04-08",
      "adjustedInterval": "6일 (기존 4일 → 쉬움 반영)"
    }
  }
}
```

---

### POST /api/calendar/blocks/{blockId}/postpone

블록을 미룬다.

**Request**
```json
{
  "strategy": "TOMORROW"
}
```
- strategy: `TOMORROW` / `THIS_WEEK`

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "blockId": 105,
    "postponedTo": "2026-04-03",
    "dailyProgress": {
      "totalBlocks": 8,
      "completedBlocks": 4
    }
  }
}
```

---

### GET /api/rescheduling/options

연속 미완료 시 리스케줄링 선택지를 조회한다.

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "missedDays": 3,
    "missedItems": 12,
    "options": [
      {
        "strategy": "POSTPONE",
        "label": "뒤로 밀기",
        "description": "전체 일정 3일 후퇴",
        "deadlineFeasible": true,
        "newEstimatedCompletion": "2026-07-04"
      },
      {
        "strategy": "COMPRESS",
        "label": "압축",
        "description": "남은 기간에 밀린 양 분산",
        "dailyIncreasePercent": 20,
        "deadlineFeasible": true,
        "newEstimatedCompletion": "2026-07-01"
      },
      {
        "strategy": "KEEP_DEADLINE",
        "label": "데드라인 고정",
        "description": "하루 학습량 증가로 기존 일정 유지",
        "dailyIncreasePercent": 35,
        "deadlineFeasible": false,
        "warning": "하루 가용시간 대비 학습량이 과다합니다"
      }
    ]
  }
}
```

---

### POST /api/rescheduling/apply

리스케줄링 전략을 적용한다.

**Request**
```json
{
  "strategy": "COMPRESS"
}
```

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "strategy": "COMPRESS",
    "affectedDays": 87,
    "newDailyStudyMinutes": 144
  }
}
```

---

### GET /api/materials

학습 자료 목록을 조회한다.

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": [
    {
      "id": 1,
      "title": "이펙티브 자바",
      "type": "BOOK",
      "categoryId": 1,
      "categoryName": "프로그래밍",
      "goalId": 1,
      "goalTitle": "백엔드 취업 준비",
      "deadline": "2026-07-01",
      "deadlineMode": "DEADLINE",
      "status": "ACTIVE",
      "totalUnits": 90,
      "completedUnits": 14,
      "defaultMinutes": 60,
      "dailyRequired": 1,
      "estimatedCompletion": "2026-06-28"
    }
  ]
}
```

---

### GET /api/materials/{id}

학습 자료 상세를 조회한다. 학습 단위, 시간 할당, 복습 설정, 진행률을 포함한다.

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 1,
    "title": "이펙티브 자바",
    "type": "BOOK",
    "categoryId": 1,
    "categoryName": "프로그래밍",
    "goalId": 1,
    "goalTitle": "백엔드 취업 준비",
    "deadline": "2026-07-01",
    "deadlineMode": "DEADLINE",
    "status": "ACTIVE",
    "totalUnits": 90,
    "completedUnits": 14,
    "dailyRequired": 1,
    "estimatedCompletion": "2026-06-28",
    "allocation": {
      "defaultMinutes": 60
    },
    "reviewConfig": {
      "intervals": [1, 2, 3, 7, 15, 30],
      "missedPolicy": "IMMEDIATE"
    },
    "units": [
      {
        "id": 1,
        "title": "아이템 1 - 생성자 대신 정적 팩터리 메서드",
        "sortOrder": 1,
        "estimatedMinutes": 30,
        "difficulty": "EASY",
        "status": "COMPLETED",
        "completedAt": "2026-03-15T14:30:00"
      },
      {
        "id": 15,
        "title": "아이템 15 - 클래스와 멤버의 접근",
        "sortOrder": 15,
        "estimatedMinutes": 30,
        "difficulty": null,
        "status": "PENDING",
        "completedAt": null
      }
    ]
  }
}
```

---

### POST /api/materials

학습 자료를 생성한다.

**Request**
```json
{
  "title": "이펙티브 자바",
  "type": "BOOK",
  "categoryId": 1,
  "goalId": 1,
  "deadline": "2026-07-01",
  "deadlineMode": "DEADLINE",
  "units": [
    { "title": "아이템 1 - 생성자 대신 정적 팩터리 메서드", "estimatedMinutes": 30 },
    { "title": "아이템 2 - 생성자에 매개변수가 많다면 빌더를 고려하라", "estimatedMinutes": 30 }
  ]
}
```

**Response 201**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "id": 1,
    "title": "이펙티브 자바",
    "type": "BOOK",
    "totalUnits": 2,
    "completedUnits": 0,
    "deadlineMode": "DEADLINE",
    "deadline": "2026-07-01",
    "dailyRequired": 1,
    "estimatedCompletion": "2026-06-28"
  }
}
```

---

### PUT /api/materials/{id}/allocation

학습 자료의 하루 기본 할당 시간을 설정한다.

**Request**
```json
{
  "defaultMinutes": 120
}
```

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "materialId": 1,
    "defaultMinutes": 120
  }
}
```

---

### PUT /api/materials/{id}/daily-overrides/{date}

특정 날짜의 할당 시간을 오버라이드한다.

**Request**
```json
{
  "minutes": 180
}
```

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "materialId": 1,
    "overrideDate": "2026-04-05",
    "minutes": 180
  }
}
```

---

### GET /api/dashboard/summary

대시보드 요약을 조회한다.

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "goals": [
      {
        "id": 1,
        "title": "백엔드 취업 준비",
        "progressPercent": 32,
        "paceStatus": "ON_TRACK",
        "expectedCompletionDate": "2026-11-20"
      }
    ],
    "thisWeek": {
      "studyMinutes": 860,
      "reviewCompletionRate": 85,
      "categoryBreakdown": [
        { "categoryId": 1, "name": "프로그래밍", "color": "#FF9800", "percent": 62 },
        { "categoryId": 2, "name": "알고리즘", "color": "#9C27B0", "percent": 38 }
      ]
    },
    "streaks": {
      "overall": { "currentCount": 23, "longestCount": 30, "freezeRemaining": 2 },
      "routines": [
        { "routineId": 1, "title": "헬스", "currentCount": 15 },
        { "routineId": 2, "title": "영어", "currentCount": 23 }
      ]
    },
    "todayProgress": {
      "totalBlocks": 9,
      "completedBlocks": 4
    }
  }
}
```

필드 설명:
- `goals[].expectedCompletionDate`: 현재 pace 기반으로 목표 완료 예상일 (paceStatus 계산과 동일 로직)
- `thisWeek.categoryBreakdown`: 이번 주 카테고리별 학습 시간 비율 (percent는 정수)
- `streaks.overall.freezeRemaining`: 이번 달 남은 프리즈 횟수 (`preferences.streakFreezePerMonth` 기준)

---

### GET /api/dashboard/heatmap

연간 히트맵 데이터를 조회한다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| year | int | N | 연도 (기본: 올해) |

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "year": 2026,
    "days": [
      { "date": "2026-01-01", "achievementRate": 0 },
      { "date": "2026-01-02", "achievementRate": 80 },
      { "date": "2026-01-03", "achievementRate": 100 }
    ]
  }
}
```

---

### GET /api/dashboard/statistics

기간별 통계를 조회한다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| period | string | N | DAILY / WEEKLY / MONTHLY (기본: WEEKLY) |
| startDate | string | N | 시작일 |
| endDate | string | N | 종료일 |

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": {
    "period": "WEEKLY",
    "totalStudyMinutes": 860,
    "totalReviewMinutes": 240,
    "reviewCompletionRate": 85,
    "categoryBreakdown": [
      { "categoryId": 1, "name": "프로그래밍", "color": "#FF9800", "minutes": 680, "percent": 62 },
      { "categoryId": 2, "name": "알고리즘", "color": "#9C27B0", "minutes": 420, "percent": 38 }
    ]
  }
}
```

---

### PUT /api/preferences

사용자 설정을 수정한다.

**Request**
```json
{
  "wakeTime": "07:00",
  "sleepTime": "24:00",
  "dailyStudyMinutes": 240,
  "studyTimePreference": "MORNING",
  "focusMinutes": 50,
  "breakMinutes": 10,
  "restDays": ["SUN"],
  "skipHolidays": false,
  "defaultReviewIntervals": [1, 2, 3, 7, 15, 30],
  "defaultMissedPolicy": "IMMEDIATE",
  "streakFreezePerMonth": 2
}
```

**Response 200**
```json
{
  "code": "요청에 성공하였습니다.",
  "data": { ... }
}
```

---

## 5. Phase별 API 범위

| Phase | API |
|-------|-----|
| 1a | categories, goals, milestones, fixed-schedules, routines (CRUD + check), todos, materials (CRUD + units + allocation + daily-overrides + review-config), preferences, priority-rules |
| 1b | calendar/daily, calendar/blocks/{blockId}/complete, calendar/blocks/{blockId}/reorder |
| 2 | reviews/feedback, calendar/weekly, calendar/monthly, rescheduling, calendar/blocks/postpone |
| 3 | dashboard (summary, streaks, heatmap, statistics), reflections |
| 4 | Google Calendar 연동 API, 학습 자료 OCR/URL 파싱 API, 알림 API |

### Phase 정의

| Phase | 설명 |
|-------|------|
| 1a | 모든 엔티티 CRUD. 스케줄링 엔진 없이 데이터만 관리한다 |
| 1b | 스케줄링 엔진 + 일간 캘린더. 블록 완료, dirty flag, 데드라인 역산, 블록 수동 재배치 포함 |
| 2 | 복습 피드백/놓침 처리, 리스케줄링, 주간/월간 캘린더 |
| 3 | 대시보드, 통계, 일일 회고 |
| 4 | 외부 연동 (Google Calendar, OCR/URL, 알림) |
