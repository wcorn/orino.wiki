# 데이터 모델: 여행 (Travel)

> [확정 명세 v2.0](Travel-Spec-v2) · [유스케이스](Travel-Usecase) · [아키텍처](Travel-Architecture) · [API 설계](Travel-API-Spec)
>
> Liquibase: `047-create-travel-tables.yaml`(1·2단계) · `048`·`049`(3단계 푸시) · `050-create-trip-activity-log.yaml`(4단계).
> 컨벤션 — 불리언은 **`BIT(1)`**(Hibernate `validate` 호환), 절대시각은 엔티티 `Instant` / DB `DATETIME(6)`, 단일 사용자지만 최상위 엔티티에 **`member_id` 스코프**를 둔다(`Note`·`Moment` 관례).
>
> 컬럼명은 **MySQL 8.4 예약어를 피한다.** 예약어를 쓰면 Liquibase가 만드는 DDL과 Hibernate가 만드는 SQL이 문법 오류로 깨진다(`manual` → `manual_entry`로 교체한 이유).

## 1. ERD

```
trip 1 ──< trip_activity ──? travel_place        (activity.place_id, NULL 허용)
 │              │
 │              1 ──? trip_activity_log 1 ──< trip_activity_photo
 │
 └──< push_notification >── push_subscription (발송 시점 조인, FK 아님)

trip.destination_place_id ──? travel_place       (목적지 도시)
travel_place 는 trip 에 종속되지 않는다 — 멤버 단위로 재사용(같은 장소를 두 번 저장하지 않는다)
```

| 테이블 | 역할 |
|---|---|
| `trip` | 여행 1건. 상태(예정/진행 중/완료)는 **저장하지 않고 파생** |
| `trip_activity` | 일정 1건. `activity_date IS NULL` = **미배정 보관함** |
| `travel_place` | 장소 캐시. 여행을 넘어 멤버 단위로 재사용 |
| `trip_activity_log` | 일정당 최대 1건의 사후 기록(평점·메모) |
| `trip_activity_photo` | 기록 사진 0~10장 (MinIO key) |
| `push_subscription` | 브라우저 푸시 구독. **여행 전용 아님 — 공용** |
| `push_notification` | 예약된 알림 1건. 발송 스케줄러가 폴링 |

---

## 2. 테이블

### 2.1 trip

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| member_id | BIGINT | NOT NULL | 소유 멤버(스코프) |
| title | VARCHAR(50) | NOT NULL | 최대 50자(§2.1). 미입력 시 목적지명으로 채워 저장 |
| destination_name | VARCHAR(100) | NOT NULL | 목적지 표시명(denormalize). 목록 카드 메타에 쓴다 |
| destination_place_id | BIGINT | FK→travel_place(id), NULL | 검색으로 고른 목적지 도시. **1단계는 NULL**(수동 입력) |
| start_date | DATE | NOT NULL | |
| end_date | DATE | NOT NULL | `>= start_date` (애플리케이션 검증) |
| timezone | VARCHAR(64) | NOT NULL | IANA ID (`Asia/Tokyo`) |
| currency | CHAR(3) | NOT NULL | ISO 4217 (`JPY`) |
| lat | DECIMAL(10,7) | NULL | 목적지 좌표 — **날씨 조회 기준점** |
| lng | DECIMAL(10,7) | NULL | |
| default_notify_minutes | INT | NOT NULL, DEFAULT 15 | 여행 단위 기본 알림 시점(§1.2) |
| morning_summary_enabled | BIT(1) | NOT NULL, DEFAULT b'0' | 아침 요약 알림(§4.3) |
| created_at / updated_at | DATETIME(6) | NOT NULL | JPA Auditing |

인덱스
- `idx_trip_member_start (member_id, start_date)` — 예정·진행 중 정렬(시작일 오름차순)
- `idx_trip_member_end (member_id, end_date DESC)` — 완료 정렬(종료일 내림차순)

> **상태 컬럼을 두지 않는다.** `LocalDate.now(ZoneId.of(timezone))`와 기간을 비교해 매 조회 시 파생한다(§2.1). 저장하면 날짜가 넘어갈 때 갱신할 주체가 없어 반드시 어긋난다.

### 2.2 trip_activity

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| trip_id | BIGINT | FK→trip(id), NOT NULL, **ON DELETE CASCADE** | |
| title | VARCHAR(100) | NOT NULL | 최대 100자(§2.2) |
| activity_date | DATE | NULL | **NULL = 미배정 보관함**. 여행 기간 내 날짜만 허용 |
| sort_order | INT | NOT NULL | 같은 날짜(또는 보관함) 내 정렬 |
| start_time | TIME | NULL | **여행 타임존 벽시계 시각.** UTC 변환하지 않는다(§4.1) |
| place_id | BIGINT | FK→travel_place(id), NULL, ON DELETE SET NULL | |
| memo | VARCHAR(1000) | NULL | 최대 1000자 |
| url | VARCHAR(500) | NULL | 예약 페이지 링크 1개 |
| notify_enabled | BIT(1) | NOT NULL, DEFAULT b'0' | 일정 알림 |
| notify_minutes | INT | NULL | NULL이면 `trip.default_notify_minutes` 사용 |
| departure_notify_enabled | BIT(1) | NOT NULL, DEFAULT b'0' | 출발 알림 |
| created_at / updated_at | DATETIME(6) | NOT NULL | |

인덱스
- `idx_activity_trip_date_order (trip_id, activity_date, sort_order)` — 보드 조회의 유일한 접근 경로

정렬 규칙
- **`sort_order`가 유일한 정렬 기준이다.** 시각으로 정렬하지 않는다 — 시각 없는 일정이 허용되고(§1.1), 사용자가 드래그로 정한 순서가 시각보다 우선한다.
- 순서 변경은 해당 날짜의 행 전체를 **0..n-1로 재부여**한다. 하루 일정이 10건 남짓이라 gap/fractional index는 과설계다([데이터 그리드 #778](https://github.com/wcorn/orino/issues/778)과 상황이 다르다).
- 날짜 이동 = `activity_date` 변경 + 양쪽 날짜 재인덱싱. 한 트랜잭션으로 처리한다.

> **알림 유효성은 DB 제약이 아니라 애플리케이션에서 판정한다.** `start_time IS NULL`이면 `notify_enabled`가 켜져 있어도 알림을 만들지 않는다(§1.2). 출발 알림은 추가로 "직전 장소 있는 일정"이 있어야 유효하다.

### 2.3 travel_place

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| member_id | BIGINT | NOT NULL | |
| google_place_id | VARCHAR(255) | NULL | 구글 장소 식별자. 직접 입력이면 NULL |
| name | VARCHAR(200) | NOT NULL | |
| address | VARCHAR(500) | NULL | |
| lat | DECIMAL(10,7) | NULL | |
| lng | DECIMAL(10,7) | NULL | |
| category | VARCHAR(100) | NULL | |
| phone | VARCHAR(50) | NULL | 장소 상세용 |
| rating | DECIMAL(2,1) | NULL | 구글 평점(§S-06 결과 카드) |
| opening_hours | JSON | NULL | 캐시. 30일 만료 |
| photo_object_key | VARCHAR(512) | NULL | **MinIO에 캐시한 대표 사진** key (`travel/places/{placeId}/{uuid}.jpg`). 대표 한 장만 받는다 |
| photo_attribution | VARCHAR(500) | NULL | Google 사진 저작자. **사진을 보여주는 곳마다 함께 표시해야 한다.** 지금은 `displayName` 하나만 담는데 원본은 `displayName`·`uri`·`photoUri`를 가진 **배열**이라 링크가 빠진다 → JSON으로 바꿔야 한다(#1102) |
| details_refreshed_at | DATETIME(6) | NULL | 영업시간·사진 갱신 시각. **+30일이 지나면 재조회**(§4.7) |
| manual_entry | BIT(1) | NOT NULL, DEFAULT b'0' | 직접 입력 여부(§2.3). **`manual`은 MySQL 8.4 예약어**라 쓸 수 없다 |
| created_at / updated_at | DATETIME(6) | NOT NULL | |

인덱스
- `uk_place_member_google (member_id, google_place_id)` — UNIQUE. 같은 장소를 두 번 저장하지 않는다(NULL은 중복 허용 = 직접 입력 다건 OK)
- `idx_place_member_name (member_id, name)` — 최근/이름 조회

> **여행에 종속시키지 않는다.** 같은 장소를 일정마다 새 행으로 만들면 영업시간·좌표 캐시가 장소 수만큼 중복되고, 한 행만 갱신돼 나머지가 옛 값으로 남는다. `uk_place_member_google`이 멤버당 한 행을 강제한다.
>
> (원래 근거는 `⭐ 좋았던 곳` 배지의 여행 간 장소 동일성 요구였는데, 그 기능은 미도입으로 정리됐다 — D-18. 재사용 자체의 이유는 위와 같이 그대로 남는다.)

### 2.4 trip_activity_log

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| activity_id | BIGINT | FK→trip_activity(id), NOT NULL, **UNIQUE**, ON DELETE CASCADE | 일정당 최대 1개(§2.4) |
| memo | VARCHAR(2000) | NULL | 최대 2000자. 공백만 남으면 NULL로 저장한다 |
| rating | TINYINT | NULL | 1~5. 별 해제가 가능해야 해서 NULL을 허용한다 |
| created_at / updated_at | DATETIME(6) | NOT NULL | |

> 사진과 **분리된 테이블**이라는 점이 중요하다. 사진 업로드가 실패해도 평점·메모는 독립적으로 저장된다(§5.1 단계 4 위험 대응).

> `rating`이 `TINYINT`라 엔티티 필드를 `Integer`로 두면 Hibernate가 `INTEGER`를 기대해 `ddl-auto: validate`가 컨텍스트를 통째로 못 띄운다. `@JdbcTypeCode(SqlTypes.TINYINT)`로 매핑을 맞춘다 — `Byte`로 바꾸면 호출부마다 캐스팅이 번진다. (`BIT(1)` 불리언과 같은 부류의 함정이다.)

> 평점·메모가 **둘 다 비면 행을 지운다.** 빈 행을 남기면 `hasLog`가 계속 참이라 목록에 기록 표시가 남는데, 사용자가 보기엔 다 지운 상태다.

### 2.5 trip_activity_photo

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| log_id | BIGINT | FK→trip_activity_log(id), NOT NULL, **ON DELETE CASCADE** | |
| object_key | VARCHAR(512) | NOT NULL | MinIO 원본 (`travel/activities/{activityId}/{uuid}.jpg`) |
| thumb_key | VARCHAR(512) | NULL | 썸네일 |
| width / height | INT | NULL | 원본 px |
| sort_order | INT | NOT NULL, DEFAULT 0 | 업로드 순서(§2.5) |
| created_at | DATETIME(6) | NOT NULL | |

인덱스: `idx_photo_log (log_id, sort_order)`

- 최대 10장·15MB 제한은 **애플리케이션 검증**(§2.5).
- EXIF는 FE canvas 재인코딩으로 이미 제거된 상태로 올라온다. 위치정보 컬럼을 두지 않는다(§1.6 — 사진 위치정보 활용 없음).
  - **원본도 재인코딩한다.** 파일을 그대로 올리면 촬영 위치가 따라간다. 재인코딩 결과가 JPEG이라 업로드 URL 발급은 `image/jpeg`만 받는다.
  - 단 **orientation은 버리기 전에 적용**한다(`createImageBitmap(file, { imageOrientation: "from-image" })`). 회전 플래그만 떨구면 아이폰 세로 사진이 눕는다 — 정보를 지우는 것과 그림을 망치는 것은 다르다.
  - `width`/`height`는 **재인코딩 후** 크기다(원본은 긴 변 2560px로 축소). DB 값과 실제 오브젝트가 어긋나면 안 된다.
- `object_key`만 저장하고 공개 URL은 `img.orino.dev` + key로 조립한다(호스트 하드코딩 회피). **응답에는 key가 아니라 URL을 담는다** — 조립 규칙이 화면마다 흩어지면 환경이 바뀔 때 한 곳만 고쳐도 나머지가 깨진다.
- key prefix는 원본 `travel/activities/{activityId}/`, 썸네일 `travel/thumbs/{activityId}/`. MinIO·버킷·자격증명은 노트/일상기록 이미지와 공유하고 prefix만 가른다.
- `thumb_key`는 NULL을 허용한다 — **썸네일만 실패할 수 있다.** 그때는 화면이 원본을 줄여 쓴다.
- 사진은 일정이 아니라 **기록**에 매달린다. 평점·메모 없이 사진만 올리면 빈 기록을 만들어 붙이고, 반대로 평점·메모를 다 지워도 **사진이 남아 있으면 기록 행을 지우지 않는다**(지우면 CASCADE로 사진까지 날아간다).

### 2.6 push_subscription (공용)

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| member_id | BIGINT | NOT NULL | |
| endpoint | VARCHAR(1000) | NOT NULL | 푸시 서비스 엔드포인트 |
| endpoint_hash | CHAR(64) | NOT NULL, **UNIQUE** | `SHA-256(endpoint)` — endpoint가 길어 직접 인덱싱 불가 |
| p256dh | VARCHAR(255) | NOT NULL | 구독 공개키 |
| auth | VARCHAR(255) | NOT NULL | 인증 시크릿 |
| user_agent | VARCHAR(255) | NULL | 기기 식별용(디버깅) |
| last_success_at | DATETIME(6) | NULL | |
| failure_count | INT | NOT NULL, DEFAULT 0 | |
| created_at | DATETIME(6) | NOT NULL | |

- 발송 시 `410 Gone` / `404`를 받으면 **행을 삭제**한다(브라우저가 구독을 폐기한 것).
- 여행 전용이 아니다. 복습 알림 등에 나중에 재사용할 수 있도록 `push` 도메인에 둔다.

### 2.7 push_notification

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | BIGINT | PK, AI | |
| member_id | BIGINT | NOT NULL | |
| trip_id | BIGINT | FK→trip(id), NOT NULL, **ON DELETE CASCADE** | |
| activity_id | BIGINT | FK→trip_activity(id), NULL, **ON DELETE CASCADE** | 아침 요약은 NULL |
| type | VARCHAR(20) | NOT NULL | `ACTIVITY` · `DEPARTURE` · `MORNING_SUMMARY` |
| target_date | DATE | NULL | 아침 요약이 가리키는 날짜 |
| scheduled_at | DATETIME(6) | NOT NULL | **UTC 절대시각.** 벽시계 시각을 `trip.timezone`으로 환산한 결과 |
| status | VARCHAR(20) | NOT NULL | `PENDING` · `SENT` · `FAILED` · `CANCELED` |
| sent_at | DATETIME(6) | NULL | |
| fail_reason | VARCHAR(255) | NULL | |
| created_at | DATETIME(6) | NOT NULL | |

인덱스
- `idx_notification_due (status, scheduled_at)` — 스케줄러 폴링(`PENDING AND scheduled_at <= now`)
- `idx_notification_activity (activity_id, status)` — 재계산 시 PENDING 일괄 취소

> **payload(제목·본문)를 저장하지 않는다.** 발송 시점에 `trip_activity`를 조인해 조립한다. §4.2 재계산 트리거에 "제목 변경"이 없으므로, 저장해두면 제목만 고친 일정이 옛 제목으로 알림된다.
> 재계산은 **삭제가 아니라 `CANCELED` 전이 + 신규 INSERT**로 한다. 알림이 왜 그 시각에 갔는지(혹은 안 갔는지)를 나중에 추적할 수 있어야 한다.

---

## 3. 파생 규칙 (저장하지 않는 값)

| 값 | 계산 | 위치 |
|---|---|---|
| 여행 상태 | `today(trip.timezone)` vs `start_date`/`end_date` | BE `TripStatus` · FE `lib/tripStatus.ts` |
| D-day | `start_date − today(trip.timezone)` | 동일 |
| 일차 번호 | `activity_date − start_date + 1` | 동일 |
| 이동시간 | Haversine → 모드 판정 → Routes 캐시 | BE, 보드 응답에 포함 |
| 오프라인 저장 용량 | Cache Storage / IndexedDB 실측(`navigator.storage.estimate()`) | FE (S-09) |

> 런타임 캐시 이름(`travel-api`)은 `shared/lib/cacheNames.ts` 한 곳에 둔다. 서비스워커와 설정 화면이 각자 문자열을 들면 한쪽만 고쳤을 때 **화면은 "저장된 것 없음"이라 하고 캐시는 계속 쌓인다**.

## 4. 마이그레이션 순서

| 파일 | 단계 | 내용 |
|---|---|---|
| `047-create-travel-tables.yaml` | 1 | `trip`, `trip_activity`, `travel_place` — 장소 컬럼까지 한 번에 만든다(2단계에서 채우기만) |
| `048-create-push-subscription.yaml` | 3 | `push_subscription` |
| `049-create-push-notification.yaml` | 3 | `push_notification` |
| `050-create-trip-activity-log.yaml` | 4 | `trip_activity_log` |
| `051-create-trip-activity-photo.yaml` | 4 | `trip_activity_photo` |

> 1단계에서 `travel_place`를 미리 만드는 이유: `trip.destination_place_id`·`trip_activity.place_id` FK를 나중에 추가하면 ALTER가 필요하다. 테이블은 처음부터 두고 2단계에 **쓰기 시작**한다.
