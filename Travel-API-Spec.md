# API 설계: 여행 (Travel)

> [확정 명세 v2.0](Travel-Spec-v2) · [유스케이스](Travel-Usecase) · [아키텍처](Travel-Architecture) · [데이터 모델](Travel-Data-Model)
>
> Base: `/api/travel`. 인증: JWT(전 엔드포인트). 응답은 orino 공통 envelope `{ code, data }`(`CustomResponseCode`), 에러는 `{ code: "GLB-ERR-XXX", message }`.
> 날짜는 `YYYY-MM-DD`, 시각은 `HH:mm` — **둘 다 여행 타임존 벽시계 값이며 UTC 오프셋을 붙이지 않는다**(§4.1). 절대시각(`scheduledAt` 등)만 ISO-8601 UTC.

## 1. 엔드포인트 요약

| 그룹 | 메서드 | 경로 | 단계 |
|---|---|---|---|
| 요약 | GET | `/api/travel/summary` | 1 |
| 여행 | GET | `/api/travel/trips?status=` | 1 |
| 여행 | POST | `/api/travel/trips` | 1 |
| 여행 | GET | `/api/travel/trips/{tripId}` | 1 |
| 여행 | PUT | `/api/travel/trips/{tripId}` | 1 |
| 여행 | DELETE | `/api/travel/trips/{tripId}` | 1 |
| 여행 | GET | `/api/travel/trips/{tripId}/shrink-preview?endDate=` | 1 |
| 보드 | GET | `/api/travel/trips/{tripId}/board` | 1 |
| 일정 | POST | `/api/travel/trips/{tripId}/activities` | 1 |
| 일정 | GET | `/api/travel/activities/{activityId}` | 1 |
| 일정 | PUT | `/api/travel/activities/{activityId}` | 1 |
| 일정 | DELETE | `/api/travel/activities/{activityId}` | 1 |
| 일정 | PUT | `/api/travel/trips/{tripId}/activities/order` | 1 |
| 장소 | GET | `/api/travel/places/search?q=&tripId=` | 2 |
| 장소 | GET | `/api/travel/places/cities?q=` | 2 |
| 장소 | GET | `/api/travel/places/{placeId}` | 2 |
| 장소 | POST | `/api/travel/places` | 2 |
| 푸시 | GET | `/api/travel/push/public-key` | 3 |
| 푸시 | POST | `/api/travel/push/subscriptions` | 3 |
| 푸시 | DELETE | `/api/travel/push/subscriptions` | 3 |
| 푸시 | POST | `/api/travel/push/test` | 3 |
| 도구 | GET | `/api/travel/trips/{tripId}/weather` | 4 |
| 도구 | GET | `/api/travel/fx?base=&quote=` | 4 |
| 기록 | PUT | `/api/travel/activities/{activityId}/log` | 4 |
| 기록 | POST | `/api/travel/activities/{activityId}/photos` | 4 |
| 기록 | DELETE | `/api/travel/photos/{photoId}` | 4 |
| 이미지 | POST | `/api/travel/images/upload-url` | 4 |

---

## 2. 요약 · 여행

### GET `/api/travel/summary`
`/select` 화면의 여행 카드와 S-01 홈이 함께 쓴다.

```jsonc
// Response.data
{
  "ongoing": { "id": 3, "title": "도쿄 3박 4일", "boardPath": "/travel/trips/3/board" }, // 없으면 null
  "next": {                                    // 다음 예정 여행. 없으면 null
    "id": 3, "title": "도쿄 3박 4일", "destinationName": "도쿄",
    "startDate": "2026-10-24", "endDate": "2026-10-27",
    "dDay": 78, "activityCount": 13
  },
  "recentCompleted": { "id": 2, "title": "오사카 2박 3일", "endDate": "2026-05-11", "activityCount": 9 }
}
```
- 세 필드가 전부 `null`이면 FE는 "여행 만들기" 단일 버튼만 그린다(§S-01).

### GET `/api/travel/trips?status=UPCOMING|ONGOING|COMPLETED`
`status` 생략 시 전체. 정렬은 서버가 확정한다 — 예정·진행 중은 `startDate` 오름차순, 완료는 `endDate` 내림차순(§S-02).

```jsonc
// Response.data
{
  "counts": { "upcoming": 1, "ongoing": 0, "completed": 2 },   // 탭 라벨 뒤 건수
  "trips": [
    { "id": 3, "title": "도쿄 3박 4일", "destinationName": "도쿄",
      "startDate": "2026-10-24", "endDate": "2026-10-27",
      "status": "UPCOMING", "dDay": 78, "activityCount": 13 }
  ]
}
```

### POST `/api/travel/trips`

```jsonc
// Request
{
  "title": "도쿄 3박 4일",          // 빈 문자열/생략 시 destinationName 으로 채운다(§S-03)
  "destinationName": "도쿄",
  "destinationPlaceId": 12,        // 2단계~. 1단계는 생략
  "startDate": "2026-10-24",
  "endDate": "2026-10-27",
  "timezone": "Asia/Tokyo",
  "currency": "JPY",
  "lat": 35.6762, "lng": 139.6503, // 날씨 기준점. 목적지 선택 시 자동
  "defaultNotifyMinutes": 15
}
```
검증 — `endDate >= startDate`, `timezone`은 유효한 IANA ID, `currency`는 ISO 4217 3자리, `title` ≤ 50자.

### PUT `/api/travel/trips/{tripId}`
전체 수정. **기간 단축 시 잘리는 일정은 보관함으로 이동한다**(§1.9) — 클라이언트가 미리 개수를 알아야 하므로 확인 모달용 엔드포인트를 따로 둔다.

```jsonc
// Request (생성과 동일 + )
{ "morningSummaryEnabled": true, "confirmArchive": true }
```
- 기간이 줄어드는데 `confirmArchive`가 `false`/생략이면 **409**로 거부하고 이동 예정 건수를 돌려준다. 실수로 일정을 잃지 않게 하는 안전장치다.
- 타임존이 바뀌면 일정 시각은 그대로 두고 **PENDING 알림을 전량 재계산**한다(§4.1).

### GET `/api/travel/trips/{tripId}/shrink-preview?startDate=&endDate=`
```jsonc
// Response.data
{ "movedActivityCount": 4 }   // ConfirmDialog 의 "일정 {n}개가 미배정 보관함으로 이동합니다."
```

### DELETE `/api/travel/trips/{tripId}`
일정·기록·사진·예약 알림이 함께 정리된다(FK CASCADE + MinIO 정리).

---

## 3. 보드

### GET `/api/travel/trips/{tripId}/board`
**주 화면의 단일 조회.** 날짜 탭·일정·이동시간·날씨 요약을 한 번에 내려준다. 화면이 N+1 호출을 하지 않게 하고, 오프라인 캐시가 응답 하나로 성립하게 하려는 설계다(§4.6).

```jsonc
// Response.data
{
  "trip": {
    "id": 3, "title": "도쿄 3박 4일", "timezone": "Asia/Tokyo", "currency": "JPY",
    "startDate": "2026-10-24", "endDate": "2026-10-27",
    "status": "UPCOMING", "recordMode": false        // status=COMPLETED 이면 true
  },
  "days": [                                          // 기간에서 생성. 마지막에 보관함이 붙는다(FE 처리)
    { "dayIndex": 1, "date": "2026-10-24", "weekday": "금", "activityCount": 4,
      "weather": { "icon": "CLEAR", "tempMax": 15, "tempMin": 8, "precipProbability": 20 } },
    { "dayIndex": 2, "date": "2026-10-25", "weekday": "토", "activityCount": 3,
      "weather": null }                              // 예보 범위 밖 → 3행 비움
  ],
  "archiveCount": 3,
  "activities": [                                    // 요청한 날짜의 일정만. sort_order 순
    { "id": 91, "title": "숙소 체크아웃", "startTime": "09:00",
      "place": { "id": 12, "name": "시부야 스테이", "address": "…", "lat": 35.6, "lng": 139.7 },
      "notifyEnabled": true, "departureNotifyEnabled": false,
      "hasLog": false, "sortOrder": 0 },
    { "id": 92, "title": "기념품 사기", "startTime": null, "place": null,
      "notifyEnabled": false, "departureNotifyEnabled": false, "hasLog": false, "sortOrder": 1 }
  ],
  "legs": [                                          // 장소 있는 연속 두 일정 사이에만(§4.4)
    { "fromActivityId": 91, "toActivityId": 93, "mode": "WALK",
      "durationMinutes": 12, "distanceM": 900, "fallback": false }
  ]
}
```

쿼리 파라미터

| 파라미터 | 값 | 설명 |
|---|---|---|
| `date` | `YYYY-MM-DD` | 해당 날짜의 일정 |
| `archive` | `true` | 보관함(`activity_date IS NULL`) |
| (생략) | | 진행 중이면 **여행 타임존의 오늘**, 아니면 1일차 |

- `legs[].fallback = true`이면 Routes 호출이 실패·차단된 것 → FE는 `약 N.Nkm`로 표기(§4.4).
- `days[].weather`는 여행 전체 기간을 항상 내려준다(날짜 탭이 전부 필요). 캐시 6시간.
- 오프라인에서는 SW 캐시가 이 응답을 그대로 돌려주므로 이동시간·날씨가 함께 보인다. FE는 `fallback`과 무관하게 **캐시 표시(회색)** 처리를 `navigator.onLine`으로 판단한다.

---

## 4. 일정

### POST `/api/travel/trips/{tripId}/activities`
```jsonc
// Request
{
  "title": "시부야 스카이",
  "activityDate": "2026-10-25",   // null = 보관함
  "startTime": "10:30",           // null 허용
  "placeId": 12,                  // null 허용 (제목만으로 추가 가능 §1.5)
  "memo": null, "url": null
}
// Response.data → 생성된 활동 (sortOrder는 서버가 해당 날짜 끝에 배정)
```

### PUT `/api/travel/activities/{activityId}`
계획 영역 전체 수정. `activityDate`·`startTime`·`notify*`가 바뀌면 **알림을 재계산**한다(§4.2).

```jsonc
{
  "title": "시부야 스카이", "activityDate": "2026-10-25", "startTime": "10:30",
  "placeId": 12, "memo": "티켓 예매함", "url": "https://…",
  "notifyEnabled": true, "notifyMinutes": 15, "departureNotifyEnabled": true
}
```
- `startTime`이 `null`인데 `notifyEnabled=true`면 저장은 하되 **알림은 만들지 않는다**(§1.2). FE는 해당 영역을 비활성으로 그린다.

### DELETE `/api/travel/activities/{activityId}`
예약 알림을 `CANCELED`로 전이시킨다.

> **실행취소(§1.9)는 서버 기능이 아니다.** FE가 스낵바 5초 동안 요청을 보류하고 낙관적으로만 지운다. 취소하면 요청 자체가 나가지 않는다. 화면 이탈·언마운트 시에는 보류 중인 요청을 즉시 flush한다. (소프트 삭제·복원 API를 두지 않는 이유는 [결정 기록 D-4](Travel-Open-Items))

### PUT `/api/travel/trips/{tripId}/activities/order`
드래그 결과를 **한 번에** 반영한다. 순서 변경과 날짜 이동이 같은 요청이다.

```jsonc
// Request — 영향받은 날짜의 전체 순서를 보낸다(부분 갱신 금지)
{
  "moves": [
    { "date": "2026-10-25", "activityIds": [93, 91, 92] },
    { "date": null,          "activityIds": [95] }        // 보관함
  ]
}
// Response.data → 재계산된 legs 포함(이동시간이 바로 갱신되도록)
{ "legs": [ … ] }
```
- 서버는 각 배열 순서대로 `sort_order`를 0..n-1로 재부여하고, 소속 날짜를 갱신한다. 한 트랜잭션.
- 영향받은 일정의 알림을 재계산한다(§4.2 — 순서 변경은 출발 알림의 이동시간을 바꾼다).
- `legs`는 **건드린 날짜 전체**의 구간이다(날짜 이동이면 두 날짜). 구간이 일정 id로 식별되므로 날짜가 섞여도 모호하지 않다. **보관함(`date: null`)은 포함하지 않는다** — 배정되지 않은 목록이라 순서에 이동 의미가 없다.

### GET `/api/travel/trips/{tripId}/legs`
이동수단 시트(§S-04)가 여는 **단건** 조회. 자동 판정되지 않은 수단을 물을 때만 쓴다.

```
GET /api/travel/trips/12/legs?from=91&to=93&mode=WALK
```
```jsonc
{ "fromActivityId": 91, "toActivityId": 93, "mode": "WALK",
  "durationMinutes": 163, "distanceM": 11400, "fallback": false }
```
- 보드는 직선거리로 정한 **한쪽 수단만** 내려준다(§1.3). 다른 쪽을 보려면 여기로 온다.
- **보드에서 두 수단을 미리 계산하지 않는다.** 호출당 과금이라 아무도 안 열어 볼 값까지 사게 된다([ELOG-023](ELOG-023-travel-external-api-call-cost)). 시트를 열었을 때만 부르고, 보드와 **같은 캐시**를 태워 두 번째부터는 외부 호출이 없다.
- 두 일정 중 좌표가 없거나(직접 입력) 보관함 일정이면 **400 `TRAVEL-ERR-009`** — 화면에도 그 구간의 이동시간 행이 없다.
- 딥링크(§4.5)는 이 엔드포인트를 쓰지 않는다. 좌표로 URL만 만들면 되고, **항상 대중교통**이다.

---

## 5. 장소 (2단계)

전부 **BE 프록시 + 캐시**. 브라우저가 Google API를 직접 부르지 않는다.

### GET `/api/travel/places/cities?q=도쿄`
S-03 목적지 검색. 도시 단위 결과만 돌려주고 **타임존·통화·좌표를 함께 확정**해서 내려준다.

```jsonc
// Response.data
[ { "googlePlaceId": "ChIJ…", "name": "도쿄", "address": "일본 도쿄도",
    "lat": 35.6762, "lng": 139.6503, "timezone": "Asia/Tokyo", "currency": "JPY" } ]
```
- 타임존은 좌표 → IANA 매핑, 통화는 국가 코드 → ISO 4217 매핑으로 서버가 결정한다. FE는 받아서 보여주기만 한다(§S-03의 "자동 지정됐어요" Alert).

### GET `/api/travel/places/search?q=&tripId=`
S-06. 결과 20개(§S-06). 검색은 `tripId`의 목적지 좌표를 중심으로 편향시킨다(§1.5 "목적지 주변 우선").

```jsonc
// Response.data
[ { "id": 12,                          // 이미 저장된 장소면 내부 id, 아니면 null
    "googlePlaceId": "ChIJ…", "name": "시부야 스카이",
    "category": "전망대", "address": "…", "rating": 4.4,
    "photoUrl": "https://img.orino.dev/travel/places/ChIJ….jpg",  // MinIO 캐시. 없으면 null
    "lat": 35.65, "lng": 139.70,
    "lng": 139.7966 }                  // photoUrl은 항상 null (장소 사진 미도입, D-16)
]
```
- 검색 결과 캐시 1시간, 장소 상세·사진 캐시 30일(§4.7).
- `담기`를 누르면 FE가 이 장소를 `POST /activities`에 `googlePlaceId`로 실어 보내고, 서버가 `travel_place`에 upsert 후 `place_id`로 연결한다.

### GET `/api/travel/places/{placeId}`
장소 상세(영업시간·전화번호). `details_refreshed_at`이 30일 지났으면 갱신 후 응답.

### POST `/api/travel/places`
직접 입력(§S-06 "검색 결과가 없어요" → 직접 입력). `manual = true`로 저장.

---

## 6. 푸시 (3단계)

### GET `/api/travel/push/public-key`
```jsonc
{ "publicKey": "BKd…" }   // VAPID 공개키(base64url). SW 구독 시 applicationServerKey
```

### POST `/api/travel/push/subscriptions`
```jsonc
// Request — PushSubscription.toJSON() 그대로
{ "endpoint": "https://fcm.googleapis.com/fcm/send/…",
  "keys": { "p256dh": "B…", "auth": "…" } }
```
- `endpoint` SHA-256 해시로 upsert(같은 기기 재구독 시 중복 생성 방지).

### DELETE `/api/travel/push/subscriptions`
```jsonc
{ "endpoint": "https://fcm.googleapis.com/fcm/send/…" }
```

### POST `/api/travel/push/test`
S-09 검증용 즉시 발송. **3단계 실기기 3일 연속 검증(§5.1)에 필요하다.**

---

## 7. 도구 (4단계)

### GET `/api/travel/trips/{tripId}/weather`
Open-Meteo 프록시. 여행 좌표·기간 기준. 캐시 6시간.

```jsonc
// Response.data
{
  "source": "Open-Meteo", "license": "CC BY 4.0",   // 출처 표기 필수(§S-08)
  "fetchedAt": "2026-08-07T09:00:00Z",
  "daily": [
    { "date": "2026-10-24", "icon": "CLEAR", "tempMax": 15, "tempMin": 8, "precipProbability": 20 }
  ],
  "hourly": {                                        // 선택 날짜 시간대별
    "2026-10-24": [ { "time": "09:00", "icon": "CLEAR", "temp": 14 } ]
  }
}
```
- 예보 범위 밖 날짜는 `daily`에서 **생략**한다(FE가 "예보 범위 밖" 처리).
- `icon`은 enum(`CLEAR`·`CLOUD`·`RAIN`·`SNOW`)으로 정규화해서 내린다. lucide 매핑은 FE. **강수확률 60% 이상 강조(§1.8)는 FE 규칙**이다.

### GET `/api/travel/fx?base=JPY&quote=KRW`
ECB 기준. 캐시 24시간.

```jsonc
{ "base": "JPY", "quote": "KRW", "rate": 9.42,
  "source": "ECB", "referenceDate": "2026-08-07", "fetchedAt": "2026-08-07T08:00:00Z" }
```
- ECB는 KRW·JPY를 EUR 기준으로 고시하므로 서버가 교차환산한다.
- 면책 문구("실제 결제 환율과 다를 수 있습니다")는 FE 고정 문구(§S-08).

---

## 8. 기록 · 사진 (4단계)

### PUT `/api/travel/activities/{activityId}/log`
평점·메모 upsert. **사진과 분리된 요청**이다(§5.1 위험 대응).

```jsonc
{ "rating": 4, "memo": "야경이 좋았다" }   // 둘 다 null 허용
```
- 여행 시작일 이전에는 **404가 아니라 400**(`TRAVEL-ERR-012`)으로 거부한다. 일정은 실재하고, 아직 기록할 때가 아닐 뿐이다(기록 영역은 시작일 이후에만 노출 §S-07). 판정 기준은 **여행 타임존의 오늘**이다
- `rating` 1~5, `memo` 2000자. 둘 다 비면 기록을 지우고 `data: null`을 돌려준다 — "다 지웠다"와 "빈 기록이 있다"는 다른 상태다
- 화면은 **자동 저장**(1초 디바운스)이라 저장 버튼이 없다. 계획 저장(`PUT /activities/{id}`)과 요청이 분리돼 있어 계획을 저장하지 않아도 기록만 남는다

일정 응답(`ActivityResponse`)에 기록이 함께 실린다.

```jsonc
{ "hasLog": true,
  "log": { "rating": 4, "memo": "야경이 좋았다", "updatedAt": "2026-10-24T13:20:11Z" } }
```
- **보드 목록에도 `log`를 통째로 싣는다.** 보드 응답이 곧 오프라인 캐시라(§S-04), `hasLog`만 내려주면 비행기 모드에서 "기록 있음"만 뜨고 내용은 못 본다

### POST `/api/travel/activities/{activityId}/photos/upload-url`
```jsonc
// Request
{ "contentType": "image/jpeg", "kind": "ORIGINAL" }  // kind: ORIGINAL | THUMB
// Response.data
{ "uploadUrl": "https://minio…/note-images/travel/activities/91/uuid.jpg?X-Amz-…",
  "publicUrl": "https://img.orino.dev/note-images/travel/activities/91/uuid.jpg",
  "objectKey": "travel/activities/91/uuid.jpg" }
```
- `image/jpeg`만 받는다 — canvas 재인코딩으로 EXIF를 떨군 결과가 JPEG이다. 원본 형식을 허용하면 재인코딩을 건너뛴 파일이 위치정보를 달고 올라온다
- 발급 단계에서도 **소유권과 여행 시작일을 본다.** 남의 일정 경로에 올릴 수 없어야 하고, 어차피 등록이 거부될 사진을 올리게 하지 않는다

### POST `/api/travel/activities/{activityId}/photos`
업로드 완료 후 메타 등록. **성공한 파일만 보낸다** — 실패한 파일은 FE가 재시도 목록에 남긴다(§2.5).

```jsonc
{ "photos": [ { "objectKey": "travel/…/a.jpg", "thumbKey": "travel/…/a_t.jpg",
                "width": 2560, "height": 1920 } ] }
// Response.data — 그 일정의 사진 전체(업로드 순서)
[ { "id": 1, "url": "https://img.orino.dev/…/a.jpg",
    "thumbUrl": "https://img.orino.dev/…/a_t.jpg", "width": 2560, "height": 1920 } ]
```
- 기존 장수 + 요청 장수 > 10이면 400(`TRAVEL-ERR-013`). **부분 반영하지 않는다** — 화면과 서버 장수가 어긋난다
- `thumbKey`는 null 가능(썸네일만 실패할 수 있다)
- 평점·메모가 없으면 빈 기록을 만들어 붙인다 — 사진만 남기는 것도 기록이다
- 여행 시작 전이면 400(`TRAVEL-ERR-012`)

### DELETE `/api/travel/photos/{photoId}`
행 삭제 + MinIO 객체 삭제. **오브젝트 삭제는 best-effort다** — 실패해도 행은 지운다. 반대로 하면 화면에서 지운 사진이 새로고침에 되살아난다.

---

### 장소 사진 (캐시 규칙)

Google이 주는 것은 사진 **리소스 이름**(`places/X/photos/Y`)이고 이미지 URL은 **만료된다.** 그래서 URL을 저장할 수 없고, 서버가 받아 MinIO에 넣은 뒤 우리 URL을 내려준다.

- **검색 필드마스크에 `photos`를 넣지 않는다.** 결과 20개에 사진을 달면 화면 한 번에 유료 호출 20번이다. 사진은 **담아 둔 장소**에만 붙는다(담기·상세 갱신 시점)
- 검색 응답의 `photoUrl`은 **이미 담아 둔 장소**만 채워진다. 이미 받아 둔 것을 보여주는 것은 공짜다
- 이미 `photo_object_key`가 있으면 다시 받지 않는다 — 사진 호출도 건당 과금이고, 장소 사진이 바뀌는 일은 드물다. 상세 갱신 주기(30일)가 와도 사진까지 다시 사지 않는다
- 실패해도 장소는 그대로 보인다(사진만 없음). 다음 갱신 때 다시 시도한다
- media 호출은 `skipHttpRedirect=true`로 URI만 받아 두 번째 호출에서 키 없이 내려받는다 — 리다이렉트를 따라가면 **API 키가 CDN 요청에 실려 나간다**
- 리소스 이름에 슬래시가 있어 URI 템플릿 변수로 넘기면 `%2F`로 인코딩돼 404가 난다. 경로로 붙인다

> ⚠️ **이 캐시는 구글 약관의 허용 범위 밖이다**(#1102). [ToS](https://cloud.google.com/maps-platform/terms) §3.2.3(b)는 Service Specific Terms가 명시적으로 허용한 것 외의 캐싱을 금지하고, [SST](https://cloud.google.com/maps-platform/terms/maps-service-terms) §14.3이 Places에 허용하는 것은 **위경도 30일**뿐이다(`place_id`는 무기한). [Place Photos 문서](https://developers.google.com/maps/documentation/places/web-service/place-photos)는 사진 이름에 대해 *"You cannot cache a photo name."*라고 못박는다.
>
> "성능 목적 30일 캐시"라는 포괄 조항은 [2018년판](https://developers.google.com/maps/terms-20180207) §10.5(d)에 있던 것이고 **현행 약관에는 없다** — API별 화이트리스트로 바뀌었다. 이 문서의 이전 판에 "허용 범위 안"이라고 적혀 있었는데 잘못된 서술이었다.
>
> 방식(무캐시 프록시 / 짧은 TTL / 감수)은 #1102에서 정한다. 확인 시점 2026-08-09.

**표기 의무**(캐시 방식과 무관하게 지켜야 한다)

- 사진 저작자: `authorAttributions[]`는 배열이고 각 항목이 `displayName`·`uri`·`photoUri`를 가진다. **링크까지 포함해 이미지와 나란히 표시**해야 한다 — 지금은 `displayName` 하나만 저장해 링크가 빠지고 다중 저작자가 유실된다(#1102)
- 지도 없이 Places 데이터를 보여주는 화면(S-06)에는 **Google 로고**(공간이 좁으면 "Google Maps" 텍스트)가 있어야 한다
- Places 콘텐츠(위경도·`place_id` 제외)는 **비구글 지도와 함께 쓸 수 없다.** 현재 OSM 지도에는 좌표만 찍어 문제없지만, 그 위에 이름·사진을 얹으면 위반이다

---

## 9. 에러

기존 `ErrorCode`(`GLB-ERR-XXX`) 체계에 여행 도메인 코드를 추가한다.

| 상황 | HTTP | 비고 |
|---|---|---|
| 여행/일정 없음 또는 타 멤버 소유 | 404 | 존재 여부를 흘리지 않도록 소유권 실패도 404 |
| 종료일 < 시작일 | 400 | |
| 기간 밖 날짜로 일정 이동 | 400 | |
| 기간 단축인데 `confirmArchive` 없음 | 409 | 이동 예정 건수를 함께 반환 |
| 이동시간 단건 조회에서 좌표 없음 · 보관함 일정 | 400 | `TRAVEL-ERR-009`. 화면에도 그 구간의 이동시간 행이 없다 |
| 사진 10장 초과 | 400 | `TRAVEL-ERR-013` |
| 15MB 초과 | — | FE가 고르는 순간 거른다(서버까지 오지 않는다) |
| 없는 사진 삭제 · 남의 사진 | 404 | `TRAVEL-ERR-014` |
| 여행 시작일 이전 기록 저장 | 400 | `TRAVEL-ERR-012` |
| 외부 API 실패(Places·Routes·날씨·환율) | 200 | **에러로 만들지 않는다.** 폴백값 + `fallback: true`로 화면이 계속 동작해야 한다 |
| 푸시 구독 만료(410/404) | — | 서버가 구독 행을 삭제하고 조용히 넘어간다 |
