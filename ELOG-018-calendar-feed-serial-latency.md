# ELOG-018: 통합 캘린더 피드 p95 SLO 위반 (직렬 외부호출 + tasks 무캐시)

| 항목 | 내용 |
|------|------|
| 분류 | ⚡ 성능 개선 |
| 날짜 | 2026-06-19 |
| 영역 | BE |
| 관련 이슈/PR | #544, #547 |
| 상태 | 해결 (정밀 p95는 트래픽 한계로 모니터링) |

## 1. 상황 (Before)

2026-06-19 11:04 `LatencyBurnRateFast`(critical, 14.4×) 발화. 알림 이력상 `LatencyBurnRate*`가 **11:10(pending)→11:20~11:30(firing)** 구간에 떴다. be 30분 p95 = **1739ms**.

`GET /api/planner/calendar`만 위반, 다른 엔드포인트는 정상:

| 엔드포인트 | 지연 |
|---|---|
| `/api/planner/calendar` | **516~1197ms (전 요청 위반, SLO p95<500ms)** |
| `/api/planner/reviews/today` | 123ms ✅ |
| `/api/planner/materials` | 43ms ✅ |

인프라/DB 결백 확정: be 파드 정상(2/2, 재시작 0, CPU 3m / Mem 475Mi), MySQL 테이블 거의 비어있음 + 인덱스 정상 → 슬로우 쿼리·N+1·리소스 문제 아님.

## 2. 원인 분석

`PlannerCalendarService.getFeed()`가 3개 소스를 **순차(직렬)** 실행하며, 이 중 둘이 외부 Google API HTTP 호출이다.

| 소스 | 종류 | 비용 |
|---|---|---|
| Google events | HTTP, Redis 60s 캐시 有 | 캐시 미스 시 토큰조회 + Calendar API 왕복 |
| reviews | DB | 서브밀리초 ✅ |
| Google tasks | HTTP, **캐시 없음 — 매 요청 라이브 호출** | 토큰조회 + Tasks API 왕복 |

서로 다른 Google 호스트(calendar / tasks)에 대한 TLS 왕복을 직렬로 쌓고, access token 캐시 미스 시 refresh-grant 1왕복이 더해져 0.5~1.2s가 된다.

SLO 증폭 요인: 알림 발화 시 트래픽 분모가 극히 작아(calendar 외 거의 무트래픽) burn rate가 14.4×까지 부풀었다. 다만 p95 1739ms 자체가 SLO 위반이라 엔드포인트 수정이 정답.

## 3. 조치 (PR #547)

**① tasks Redis 캐시 추가 — 최대 기여 요인 제거**
- `GoogleTasksQueryService` 신설: 조회에 단기 캐시(60s) 적용 (일정 `GoogleEventQueryService`와 동일 패턴). `GoogleTasksCacheRepository` 키 `google:tasks-cache:{memberId}:{showCompleted}`.
- `GoogleTasksCommandService`: 생성/수정/삭제 후 캐시 evict. 매 요청 라이브 호출되던 Tasks API를 캐시 히트로 흡수.

**② 소스 병렬 실행 — 직렬 합산 → max**
- 외부 Google API 2건(events·tasks)을 **가상 스레드**(`Executors.newVirtualThreadPerTaskExecutor`)로 동시 호출.
- DB 조회인 복습(서브밀리초)은 **요청 스레드에서 유지** → `UserTimeZone` ThreadLocal·OSIV가 워커 스레드에서 깨지지 않게 함(이 분리가 핵심 설계 포인트).
- 미연동/연동만료 시 tasks는 오류가 아닌 '빈 목록'으로 처리해 기존 `partial=false` 시맨틱 및 단독 `/tasks` 409 시맨틱 보존.

## 4. 결과 (After)

배포 후(같은 날 오후) production 관측 신호:

| 지표 | Before | After |
|---|---|---|
| LatencyBurnRate 알림 | 11:10~11:30 firing | **재발 없음** (배포 후 14:50 현재까지) |
| be slow-ratio(>500ms 비율) | 임계 0.72 초과(Fast 발화) | 12:00 이후 관측 구간 **0.0%** |
| 외부 Google 호출 | 직렬 2회(events→tasks) | 병렬(max), tasks는 60s 내 재요청 시 라이브 호출 **0** |

> ⚠️ **정밀 p95 재측정 한계**: 본 서비스는 개인 단일 사용자라 calendar 엔드포인트 트래픽이 희박하다. 수정 후 passive p95 샘플이 거의 없어(이슈가 지적한 "분모 작음"이 측정에도 동일 작용) 단일 after-p95 수치는 신뢰도가 낮다. 대신 **알림 미발화 + slow-ratio 0%**로 회복을 확인했다. 앱 메트릭에는 히스토그램 버킷(`http_server_requests_seconds_bucket`)이 없고, SLO p95는 Istio 메시 메트릭(`istio_request_duration_milliseconds_bucket`, 서비스 단위)에서 산출된다.

## 5. 교훈 / 후속

- **독립 소스를 합성하는 핸들러는 외부 I/O를 병렬화**하면 wall-clock이 합 → max로 준다. 단 DB/ThreadLocal 의존 소스(복습)는 요청 스레드에 두어 OSIV·시간대 컨텍스트를 보존해야 한다 — 무지성 병렬화는 ThreadLocal을 깬다.
- **외부 API 프록시의 캐시는 소스별로 일관되게.** events만 캐시하고 tasks를 빠뜨린 비대칭이 이번 지연의 직접 원인.
- **저트래픽 SLO는 분모가 작아 소수의 느린 요청이 burn rate를 과증폭**한다. 알림 튜닝보다 엔드포인트 자체를 고치는 게 정답.
- 후속: 캐시 staleness(외부 편집 즉시성)는 FE 복귀 재검증으로 별도 처리(#548/#549). 정밀 p95는 트래픽이 늘면 재확인.

## 참고

- PR #547, 이슈 #544
- SLO 지표 정의: [ELOG-014](ELOG-014-slo-dashboard-no-data) (istio `le` 버킷 기반 slow-ratio)
