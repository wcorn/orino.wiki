# 연동 (Integrations — Google 연결)

> **모듈 횡단 공통 기능.** Google OAuth 연결 그 자체(연결/상태/해제/콜백)는 특정 모듈 소유가 아니라 **캘린더 · 루틴 · 복습→캘린더 미러**가 함께 쓰는 공용 자원이다. 그래서 `/planner` 밖 **공용 네임스페이스**로 분리한다.
>
> **상태**: 개념 분리·API 이전은 [#962](https://github.com/wcorn/orino/issues/962)에서 진행(Epic [#963](https://github.com/wcorn/orino/issues/963)). 아래 "현재"는 이전 前, "목표"는 이전 後.

## 1. 무엇이 공용인가

**연결 그 자체**(이전 대상):

| 기능 | 현재 경로 | 목표 경로 |
|------|-----------|-----------|
| 인증 URL 발급 | `GET /api/planner/google/oauth/url` | `GET /api/integrations/google/oauth/url` |
| OAuth 콜백 | `GET /api/planner/google/oauth/callback` | `GET /api/integrations/google/oauth/callback` |
| 연결 상태 | `GET /api/planner/google/status` | `GET /api/integrations/google/status` |
| 연결 해제 | `POST /api/planner/google/disconnect` | `POST /api/integrations/google/disconnect` |

**플래너 기능**(공용 아님 — `/api/planner/*` 유지): 캘린더 피드 `/planner/calendar`, 이벤트 `/planner/calendar/events`, 할일 `/planner/tasks`, 루틴 `/planner/routines`.

**경계 사례 — 복습 미러 토글** `PUT /api/planner/reviews/mirror`: Google 연결에 의존하지만 **복습 도메인 동작**이라 복습 아래 유지(결정). 연동 페이지에는 "이 연결을 쓰는 기능"으로만 안내.

## 2. 연결을 공유하는 기능들

| 기능 | 연결 사용처 |
|------|-------------|
| 캘린더 | 일정(Calendar)·할일(Tasks) 읽기/쓰기 |
| 루틴 | Google 반복 이벤트(RRULE) 생성·편집 |
| 복습→캘린더 미러 | 보조 "orino 복습" 캘린더에 단방향 push ([Review-Calendar-Mirror](Review-Calendar-Mirror)) |

스코프: `auth/calendar` + `auth/tasks` (재동의 불필요, 보조 캘린더 생성 가능).

## 3. UI · 라우트 (확정)

- 좌측 사이드바에 **「연동 설정」** 항목(플래너와 별개 상위 항목) → **`/integrations`**.
- 연동 설정 페이지 라우트: 현재 `/planner/settings` → **`/integrations`** 로 이전([#962](https://github.com/wcorn/orino/issues/962)). FE 네임스페이스를 BE(`/api/integrations/google/*`)와 1:1로 맞춘다.
- **OAuth 복귀**: BE 콜백이 브라우저를 **`/integrations?google=connected|error`** 로 302 리다이렉트 → 이 페이지가 쿼리를 읽어 토스트 + 연결 상태 갱신. 기존 `/planner` 콜백 shim(`PlannerCallbackRedirect`)은 **폐기**.
- 화면 요소: Google 연결/해제 카드, 연결 상태, 복습 미러 토글. 상세는 [Planner UI](Planner-UI-Design).

> **주의**: Google Cloud Console에 등록하는 redirect URI는 **BE 콜백**(`…/api/integrations/google/oauth/callback`)이다. FE `/integrations` 복귀는 내부 이동이라 Console 등록 대상이 아니다.

## 4. 마이그레이션 체크리스트 (#962)

연결 네임스페이스를 바꿀 때 **동시에** 손봐야 하는 지점:

- **BE**: `GoogleOAuthController` `@RequestMapping` · `SecurityConfig` permitAll 콜백 매처 · `GoogleOAuthService.redirect()`의 FE 복귀 경로 · `application.yml` `redirect-uri`
- **Infra/운영**: `infra/helm/be/values.yaml` + `deployment.yaml`의 `GOOGLE_REDIRECT_URI` · `be/.env*` · **Google Cloud Console 등록 redirect URI**
- **FE**: `features/google/api/googleApi.ts` 경로 문자열 · `router.tsx` 콜백 라우트 + `PlannerCallbackRedirect` · 연동 설정 라우트/사이드바 · MSW `handlers.ts` 목
- **배포 순서(무중단)**: 구/신 redirect URI **동시 등록** → 배포 → 구 URI 제거

> FE는 이미 `features/google/` 공용 폴더로 분리돼 있어, 실제 작업은 대부분 **경로 문자열 정리**에 가깝다.

## 5. 관련 문서

[플래너 모듈 개요](Planner-Module) · [Planner API](Planner-API-Spec) · [복습→캘린더 미러](Review-Calendar-Mirror) · [보안 위협 모델](Security-Model)
