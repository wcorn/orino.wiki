# ELOG-004: access token 만료 후 첫 요청 403, 새로고침해야 복구

| 항목 | 내용 |
|------|------|
| 분류 | 🔧 트러블슈팅 |
| 날짜 | 2026-06 |
| 영역 | BE (Spring Security) / FE (axios) |
| 관련 이슈/PR | #429, #434 |
| 상태 | 해결 |

> 인덱스로 돌아가기: [Engineering Log](Engineering-Log)

## 1. 상황 (Before)

오랜만에 접속하면 403이 뜨고, **새로고침하면** 정상 조회됐다.

## 2. 원인 분석

- Access token TTL(30분) 만료 후 보호된 API 요청 시, Spring Security 기본 동작상 미인증 요청에 **403(Forbidden)** 반환
- FE axios 인터셉터는 **401일 때만** `/api/auth/reissue` 자동 호출 → 403은 그대로 throw
- 새로고침 시에는 `AuthProvider`가 앱 로드 시 `reissue()`를 호출하므로 복구됨 → "새로고침하면 됨"

즉 "앱 로드 시 재발급"은 있었지만 "런타임 만료 시 자동 재발급"이 403 케이스에서 동작하지 않았다.

## 3. 조치 (#434)

HTTP 시맨틱상 "미인증"은 401이 맞다. 인증 실패를 **401로 통일**:

- `JwtAuthenticationEntryPoint` 추가 → 미인증/만료 토큰 요청에 401 + `ErrorResponse` JSON(`AUTH-ERR-002`) 반환
- `SecurityConfig`에 `authenticationEntryPoint` 연결
- FE 변경 불필요 (기존 401 자동 재발급 로직이 런타임 만료에서도 동작)

> core-web은 웹 MVC 자동설정이 없는 라이브러리 모듈이라 `ObjectMapper` 빈이 없어, JSON을 직접 문자열로 작성했다.

## 4. 결과 (After)

- 미인증/유효하지 않은 토큰 → **401** + `AUTH-ERR-002`
- 런타임에 access token이 만료돼도 인터셉터가 401을 받아 자동으로 reissue → 원요청 재시도 → 사용자는 끊김 없이 사용
- 권한 부족(향후 역할 도입 시)은 여전히 403으로 구분 가능

## 5. 교훈 / 후속

- 인증(미인증/만료)은 **401**, 권한 없음은 **403**으로 시맨틱을 분리해야 클라이언트가 올바르게 분기할 수 있다.
- "새로고침하면 된다"는 단서는 "앱 로드 경로에는 복구 로직이 있고 런타임 경로에는 없다"를 시사한다.

## 참고

- `AuthenticationEntryPoint`는 인증 실패(미인증) 시, `AccessDeniedHandler`는 인가 실패(권한 부족) 시 호출된다.
