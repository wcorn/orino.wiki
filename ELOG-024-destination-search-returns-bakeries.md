# ELOG-024: 목적지 검색이 "파리"에 파리바게뜨를 준다 (includedType은 힌트일 뿐)

| 항목 | 내용 |
|------|------|
| 분류 | 🔧 트러블슈팅 |
| 날짜 | 2026-08-08 |
| 영역 | BE |
| 관련 이슈/PR | #1061, #1062 |
| 상태 | 해결 |

## 1. 상황 (Before)

여행 만들기(S-03)의 목적지를 검색으로 교체하고 브라우저에서 눌러 보다 발견했다. **"파리"를 치니 파리바게뜨 지점들이 나왔다.**

```
파리            [point_of_interest,service]  Asia/Seoul
파리바게뜨 대림현대점  [bakery,food_store]          Asia/Seoul
파리바게뜨 동작대방점  [bakery,food_store]          Asia/Seoul
파리바게뜨 상도4동점  [bakery,food_store]          Asia/Seoul
파리15구공원       [park,point_of_interest]     Asia/Seoul
```

목적지를 고르면 **타임존·통화·좌표가 함께 정해지는** 구조라(#1061), 이걸 그대로 고르면 프랑스 여행에 `Asia/Seoul` · `KRW` · 서울 좌표가 박힌다. 그리고 그 좌표는 장소 검색 편향에 그대로 쓰인다 — 파리 여행에서 라멘을 검색하면 서울 가게가 나오게 된다.

서버 코드에는 이미 방어가 들어 있었고, 주석까지 달려 있었다.

```java
// 행정구역만 받아 "도쿄 라멘집"이 목적지 후보로 뜨지 않게 한다
Map<String, Object> body = Map.of(..., "maxResultCount", 5, "includedType", "locality");
```

BE 통합 테스트도 전부 통과 중이었다. **스텁이 "행정구역 후보"를 돌려주도록 짜여 있어서, 진짜 구글이 무엇을 주는지는 아무도 안 보고 있었다.**

## 2. 원인 분석

Places API (New)의 `includedType`은 **필터가 아니라 힌트**다. 끄고 켜도 결과가 같았다.

실제로 키를 들고 직접 호출해 확인했다(`maxResultCount: 5`).

| 검색어 | `includedType: locality` (기본) | `+ strictTypeFiltering: true` |
|---|---|---|
| 도쿄 | 도쿄도 `[administrative_area_level_1]` | **(없음)** |
| 파리 | 파리바게뜨 5곳 | **(없음)** |
| 오사카 | 오사카시 `[locality]` | 오사카시 |
| 뉴욕 | 뉴욕 `[locality]` | 뉴욕 |

여기서 두 가지가 동시에 드러났다.

**① `strictTypeFiltering`은 답이 아니다.** 켜면 파리바게뜨는 사라지지만 **도쿄도까지 같이 사라진다**. 도쿄도는 `locality`가 아니라 `administrative_area_level_1`이다. 도시가 어느 행정 단계로 잡히는지가 나라마다 다르다 — 오사카·런던·뉴욕·방콕은 `locality`, 도쿄도는 `admin_1`, 파리는 `admin_3`(아홍디쓰멍 드 파리)이다. **`locality` 하나로는 애초에 못 거른다.**

**② 진짜 파리가 응답에 없던 게 아니라 뒤에 있었다.** `maxResultCount`를 20으로 올려 다시 보니:

| 검색어 | 전체 | 행정구역 | 첫 행정구역 |
|---|---|---|---|
| 파리 | 11 | 1 | 아홍디쓰멍 드 파리 `Europe/Paris` |
| 도쿄 | 1 | 1 | 도쿄도 `Asia/Tokyo` |

즉 **상위 5개가 전부 파리바게뜨라 잘려나갔던 것**이다. 한국 IP에서 한국어로 검색하니 국내 POI가 상위를 독식했다. `regionCode=FR`을 주면 진짜 파리(`locality`)가 1등으로 오지만, 사용자가 나라를 먼저 고르게 할 수는 없다.

## 3. 조치 (PR #1062)

`strictTypeFiltering`을 켜는 대신, **넉넉히 받아 우리가 응답의 `types`로 거른다.**

```java
// includedType은 힌트일 뿐이라(strictTypeFiltering을 켜면 도쿄도·파리가 통째로 사라진다)
// 실제 걸러내기는 응답의 types로 한다. 그래서 넉넉히 받아 온다 —
// "파리"는 상위 5개가 전부 파리바게뜨 지점이고 진짜 파리는 그 뒤에 있다.
"maxResultCount", CITY_CANDIDATE_COUNT   // 20
```

**목적지로 인정할 타입을 명시**했다. `locality` 하나가 아니라 행정 단계 전체다.

```java
private static final Set<String> DESTINATION_TYPES = Set.of(
        "locality", "postal_town", "administrative_area_level_1",
        "administrative_area_level_2", "administrative_area_level_3", "country");
```

**좁은 행정구역을 먼저** 보여준다(같은 검색어에 시·도가 함께 걸리면 여행 목적지는 보통 시다). 걸러낸 뒤 5개로 자른다.

걸러내기는 구글 호출과 떼어 순수 함수로 뒀다 — **이 규칙이 기능의 전부라 따로 검증할 수 있어야 한다.**

```java
static List<PlaceResult> selectDestinations(List<PlaceResult> candidates) { ... }
```

`CITY_MASK`에 `places.types`를 추가했다(걸러내려면 타입을 받아야 한다).

## 4. 결과 (After)

로컬에서 실제 Google 응답으로 확인했다.

| 검색어 | Before | After |
|---|---|---|
| 파리 | 파리바게뜨 대림현대점 (`Asia/Seoul` · `KRW`) | **아홍디쓰멍 드 파리 (`Europe/Paris` · `EUR`)** |
| 도쿄 | 도쿄도 (`Asia/Tokyo` · `JPY`) | 도쿄도 (동일) |
| 오사카 | 오사카시 | 오사카시 |
| 런던 · 뉴욕 · 방콕 | — | `Europe/London`·GBP / `America/New_York`·USD / `Asia/Bangkok`·THB |
| zzzqqxx | — | (없음) |

끝까지 이어지는지도 확인했다. 오사카로 여행을 만들어 `lat=34.6952474, lng=135.5012079`가 저장되고, **그 여행에서 `라멘`을 치면 20개가 전부 오사카 가게**(우메다·신사이바시·난바)로 나왔다. 좌표가 목적지 검색 → 여행 → 장소 검색 편향까지 이어진다.

파리가 `아홍디쓰멍 드 파리`로 나오는 것은 구글이 주는 이름 그대로다. 타임존·통화·좌표는 정확하고 여행 제목은 따로 정할 수 있어 그대로 뒀다.

## 5. 교훈 / 후속

- **외부 API의 "필터처럼 생긴 옵션"이 정말 필터인지 확인한다.** `includedType`은 이름도 주석도 필터처럼 읽히지만 힌트다. 코드도 테스트도 통과했는데 화면에 빵집이 떴다.
- **스텁이 이상적인 응답을 주면 그 테스트는 통과만 한다.** BE 통합 테스트는 처음부터 초록이었다 — 스텁이 "행정구역 후보"를 돌려줬기 때문이다. 외부 API를 붙일 때는 **한 번은 실제로 호출해 눈으로 본다.** 이번 결함은 브라우저에서 눌러 보다가 나왔다.
- **한 번 켜 보고 끝내지 않는다.** `strictTypeFiltering`은 "파리" 하나만 봤으면 정답처럼 보였다. 도쿄를 같이 넣어 본 덕에 도쿄도가 죽는 걸 봤다.
- **분류 체계가 지역마다 다를 수 있다고 의심한다.** `locality`가 도시라는 전제가 일본·프랑스에서 깨졌다.
- 걸러내기처럼 **규칙이 곧 기능인 로직은 I/O에서 떼어 낸다.** 순수 함수로 두니 실제 응답에서 관측한 케이스(파리바게뜨·도쿄도·파리)를 그대로 테스트로 옮길 수 있었다.

## 참고

- PR #1062, 이슈 #1061
- [Travel Spec v2](Travel-Spec-v2) §S-03 목적지, [Travel UI Design](Travel-UI-Design)
- Places API (New) `searchText` — `includedType` · `strictTypeFiltering` · `places.types`
