# API 설계: 데일리 플랜 (Day Plan)

> **범위**: 플랜(블록 묶음+반복) CRUD + 기간 펼침(배경 레이어용) + 차임 미러 토글. 플랜은 orino가 진실이므로 **자체 엔드포인트**를 가진다(Routine처럼 Google 프록시가 아님). 미러만 Google을 건드린다.
>
> **상태**: 기획 완료 — 구현 대기. Planner API 위에 올라가며 인증·에러·시간대 규약을 상속한다. 결정 근거는 [결정 기록](Day-Plan-Open-Items).

Base URL: `/api`

모든 API는 인증 필요 (`Authorization: Bearer {accessToken}`). 시간대는 `X-Timezone` 헤더. 응답/에러 형식은 [BE 에러 처리 컨벤션](BE-Error-Convention)을 따른다.

## 1. 에러 코드

Planner 에러 코드를 재사용한다([Planner API](Planner-API-Spec) §1).

| 코드 | HTTP | 메시지 |
|------|------|--------|
| PLN-ERR-002 | 400 | 유효하지 않은 요청입니다 (반복 규칙/블록 시간 오류) |
| PLN-ERR-003 | 409 | Google 연동이 필요합니다 (미러 토글 시) |
| PLN-ERR-004 | 502 | Google API 호출에 실패했습니다 (미러 동기화) |
| PLN-ERR-005 | 401 | Google 연동이 만료되어 재연결이 필요합니다 |

- 플랜 CRUD·펼침은 Google 무관 → 미연동이어도 동작(미러 OFF면 Google 호출 0).

## 2. 엔드포인트 목록

| Method | Path | 설명 | Google |
|--------|------|------|--------|
| GET    | `/api/planner/plans` | 플랜+블록 목록(관리 화면) | — |
| POST   | `/api/planner/plans` | 플랜 생성(블록 포함) | 미러 ON 시 동기화 |
| PATCH  | `/api/planner/plans/{planId}` | 플랜·블록 수정 | 미러 ON 시 재동기화 |
| DELETE | `/api/planner/plans/{planId}` | 플랜 삭제 | 미러 이벤트 정리 |
| GET    | `/api/planner/plans/instances` | 기간 펼침(배경 레이어용) | — |
| PUT    | `/api/planner/plans/mirror` | 차임 미러 토글 | 캘린더 생성·백필/정리 |
| GET    | `/api/planner/google/status` | (확장) `planMirrorEnabled` 추가 | — |

---

## 3. 플랜 생성

```
POST /api/planner/plans
```
```json
{
  "name": "평일 공부",
  "color": "violet",
  "recurrence": {
    "freq": "WEEKLY",
    "interval": 1,
    "byDay": ["MO","TU","WE","TH","FR"],
    "byMonthDay": null,
    "startsOn": "2026-06-22",
    "until": null
  },
  "blocks": [
    { "startTime": "08:00", "endTime": null,    "label": "기상",        "chime": true },
    { "startTime": "10:00", "endTime": "12:00", "label": "개인 프로젝트", "chime": false },
    { "startTime": "12:00", "endTime": "13:00", "label": "점심",        "chime": true },
    { "startTime": "13:00", "endTime": "18:00", "label": "공부",        "chime": false }
  ]
}
```

| 필드 | 설명 |
|------|------|
| `recurrence.freq` | `DAILY` \| `WEEKLY` \| `MONTHLY` (Routine과 동일 모델) |
| `recurrence.interval` | N일/N주 간격(기본 1) |
| `recurrence.byDay` | WEEKLY 요일(`MO..SU`) |
| `recurrence.byMonthDay` | MONTHLY 일자(1~31) |
| `recurrence.startsOn` | DTSTART `YYYY-MM-DD` |
| `recurrence.until` | 종료일 `YYYY-MM-DD`(포함). null=무기한 |
| `blocks[].startTime`/`endTime` | 벽시계 `HH:mm`. `endTime` null=시점 블록 |
| `blocks[].chime` | true면 미러 ON 시 보조 캘린더로 push + 시작 알림 |

- **Response 201**: 생성된 플랜 요약(§5 항목 형식). 미러 ON 상태면 차임 블록을 보조 캘린더에 반복 이벤트로 insert(실패해도 플랜 저장은 성공 — 미러는 self-heal로 보정).
- 블록 시간 역전(`end < start`)·중복 등 검증 실패 시 **400 PLN-ERR-002**.

---

## 4. 플랜 수정

```
PATCH /api/planner/plans/{planId}
```
```json
{
  "name": "평일 공부",
  "color": "violet",
  "recurrence": { "freq": "WEEKLY", "byDay": ["MO","WE","FR"], "startsOn": "2026-06-22", "until": "2026-12-31" },
  "blocks": [
    { "id": 11, "startTime": "08:00", "endTime": null,    "label": "기상", "chime": true },
    {            "startTime": "09:00", "endTime": "12:00", "label": "운동+공부", "chime": false }
  ]
}
```

- **블록 전량 교체(declarative)**: 요청 `blocks` = 최종 상태. `id` 있으면 update, 없으면 insert, 빠진 기존 블록은 delete.
- 미러 ON이면 `PlanMirrorService.reconcile(planId)`가 추가/변경/삭제 블록의 보조 캘린더 반복 이벤트를 insert/patch/delete로 맞춘다(멱등·self-heal).
- **Response 200**: 수정된 플랜 요약. 없는 id면 404, 규칙/블록 오류 400.
- v1엔 scope 개념 없음(플랜 전체가 곧 시리즈). "이 날짜만 다르게"는 차후([결정 기록](Day-Plan-Open-Items)).

---

## 5. 플랜 목록 (관리)

```
GET /api/planner/plans
```
**Response 200**:
```json
{ "code": "SUCCESS", "data": { "plans": [
  {
    "id": 5,
    "name": "평일 공부",
    "color": "violet",
    "enabled": true,
    "recurrence": { "freq": "WEEKLY", "interval": 1, "byDay": ["MO","TU","WE","TH","FR"], "byMonthDay": null, "startsOn": "2026-06-22", "until": null },
    "recurrenceText": "매주 월~금",
    "blocks": [
      { "id": 11, "startTime": "08:00", "endTime": null,    "label": "기상",        "chime": true },
      { "id": 12, "startTime": "10:00", "endTime": "12:00", "label": "개인 프로젝트", "chime": false },
      { "id": 13, "startTime": "12:00", "endTime": "13:00", "label": "점심",        "chime": true },
      { "id": 14, "startTime": "13:00", "endTime": "18:00", "label": "공부",        "chime": false }
    ]
  }
] } }
```
- `recurrenceText`는 표시용 한글 요약(1차 BE 제공 — Routine과 동일 기조).

---

## 6. 기간 펼침 (배경 레이어용)

```
GET /api/planner/plans/instances?from=2026-06-22&to=2026-06-28
```
- BE `PlanExpander`가 활성 플랜들의 RRULE을 `[from,to]`에 펼쳐 **날짜별 블록**으로 반환. 일/주 타임라인 배경 레이어가 소비한다.

**Response 200**:
```json
{ "code": "SUCCESS", "data": { "days": [
  {
    "date": "2026-06-22",
    "blocks": [
      { "planId": 5, "planName": "평일 공부", "color": "violet", "startTime": "08:00", "endTime": null,    "label": "기상" },
      { "planId": 5, "planName": "평일 공부", "color": "violet", "startTime": "10:00", "endTime": "12:00", "label": "개인 프로젝트" }
    ]
  },
  { "date": "2026-06-27", "blocks": [ { "planId": 8, "planName": "주말", "color": "sky", "startTime": "10:00", "endTime": "11:00", "label": "운동" } ] }
] } }
```
- 매칭 플랜이 없는 날짜는 `blocks: []`로 포함하거나 생략(FE 합의 — 생략 권장).
- 여러 플랜이 한 날짜에 겹치면 블록을 모두 싣는다(전경 일정과 별개 레이어이므로 시각적 겹침 허용).

---

## 7. 플랜 삭제

```
DELETE /api/planner/plans/{planId}
```
- orino에서 플랜·블록 삭제 + 미러 ON이면 해당 플랜의 보조 캘린더 반복 이벤트 전부 delete.
- **Response 200**: `{ "code": "SUCCESS", "data": null }`.

---

## 8. 차임 미러 토글

```
PUT /api/planner/plans/mirror
{ "enabled": true }
```
- **enable=true**: `plan_calendar_id` 없으면 `calendars.insert`로 "orino 플랜" 생성·저장 → 미연동 시 **409 PLN-ERR-003** → 모든 활성 플랜의 차임 블록 백필 reconcile → `plan_mirror_enabled=1`.
- **enable=false**: 모든 미러 반복 이벤트 delete + `google_event_id` null + `plan_mirror_enabled=0`(빈 캘린더는 보존).
- 동기화 자체엔 별도 엔드포인트 없음 — 플랜 생성/수정/삭제 서비스 내부에서 `reconcile(plan)` 호출.

**Response 200**: `{ "code": "SUCCESS", "data": { "enabled": true, "planCalendarId": "..." } }`.

---

## 9. `google/status` 확장

`GET /api/planner/google/status` 응답에 필드 추가:
```json
{ "connected": true, "email": "me@gmail.com", "reviewMirrorEnabled": false, "planMirrorEnabled": true }
```

## 10. 보안 / Security 설정

- 신규 보안 설정 변경 없음. `/api/planner/plans/**` 는 인증 필요(Planner와 동일 규칙).
- 플랜 CRUD/펼침은 Google 무관. 미러 쓰기만 미연동 시 409, `invalid_grant` 시 401로 재연동 유도.
- 미러 동기화 실패는 플랜 저장을 막지 않는다(다음 reconcile에서 self-heal).
