# 관측성 (Observability)

orino 플랫폼의 로그·메트릭·트레이스(Three Pillars)와 에러 트래킹 스택. 장애·성능 문제를 빠르게 감지·진단한다.

- 저장: **Loki** (로그) · **Thanos** (메트릭) · **Tempo** (트레이스) · **S3** (장기저장)
- 수집: **Alloy** (로그·트레이스) · **Prometheus** (메트릭)
- 조회: **Grafana** (통합 UI, Exemplar 연동)
- 계측: **BE** Micrometer + OpenTelemetry, **Istio** Envoy, **FE** ErrorBoundary

## 1. 설계 원칙

| 원칙 | 설명 |
|------|------|
| 오픈소스 + S3 장기저장 | 외부 SaaS(DataDog, NewRelic 등) 의존 없이 자체 운영. 장기저장은 S3로 비용 절감 |
| 표준 프로토콜 | OpenTelemetry(OTLP)로 계측 표준화. 향후 수집기·백엔드 교체 용이 |
| 상호 연결 | 메트릭↔트레이스↔로그 간 Exemplar로 1-clic 이동. 문제 원인 추적 시간 단축 |
| 관측 가능성 == 운영 근거 | 대시보드·알림 기반으로 운영 결정. 감각에 의존하지 않음 |

## 2. 컴포넌트 스택

| 컴포넌트 | 역할 | Upstream Chart | Helm 경로 |
|---------|------|---------------|-----------|
| **Loki** | 로그 저장·쿼리 (SingleBinary) | `grafana/loki` 6.55.0 | `infra/helm/loki/` |
| **Tempo** | 트레이스 저장·쿼리 | `grafana/tempo` 1.24.4 | `infra/helm/tempo/` |
| **Thanos** | 메트릭 장기저장·글로벌 쿼리 | `bitnami/thanos` (custom) | `infra/helm/thanos/` |
| **Prometheus + Grafana** | 메트릭 수집 + 통합 조회 UI | `prometheus-community/kube-prometheus-stack` 82.16.0 | `infra/helm/kube-prometheus-stack/` |
| **Alloy** | 로그·트레이스 수집 에이전트 (DaemonSet) | `grafana/alloy` 1.7.0 | `infra/helm/alloy/` |
| **MinIO** | S3 호환 오브젝트 스토리지 (일부 테스트용) | `bitnami/minio` 5.4.0 | `infra/helm/minio/` |

배포는 모두 GitOps([Infra-Architecture](Infra-Architecture) §3) 기반. 각 컴포넌트는 `infra/argocd/applications/{name}-app.yaml`로 Application 등록.

## 3. 로그 파이프라인

```
BE Pod (stdout JSON)       FE 브라우저
   │                          │
   │                          │ sendBeacon → BE /api/client-logs (미구현, §11)
   │                          │
   ▼                          ▼
Alloy DaemonSet (파일 tail + 라벨 추가)
   │
   ▼
Loki (3100/loki/api/v1/push)
   │  - TSDB 스키마 v13
   │  - 24h 인덱스 주기
   ▼
S3 (orino-loki-logs 버킷, 90일 보존)
   │
   ▼
Grafana Explore
```

### 3.1 BE 구조화 로깅

**파일**: `be/orino-app-api/src/main/resources/logback-spring.xml`

| Profile | 포맷 | 용도 |
|---------|------|------|
| `local` | 컬러 패턴 (`HH:mm:ss.SSS [level] [requestId] [userId] logger - msg`) | 로컬 개발 가독성 |
| `prod` | **LogstashEncoder JSON** | 운영 (Loki 수집) |
| `test` | 간단 패턴 | 테스트 노이즈 최소화 |

### 3.2 MDC 필드 (prod JSON 출력)

**파일**: `be/orino-core-web/src/main/java/ds/project/orino/core/web/MdcLoggingFilter.java`

`MdcLoggingFilter`(`@Order(HIGHEST_PRECEDENCE)`)가 요청마다 MDC에 주입하는 필드:

| 필드 | 값 | 설명 |
|------|-----|------|
| `requestId` | UUID 앞 8자 | 요청 식별자 (response header `X-Request-Id`로도 반환) |
| `method` | HTTP 메서드 | GET/POST 등 |
| `uri` | 요청 경로 | `/api/...` |
| `userId` | 인증 사용자 | `JwtAuthenticationFilter`에서 주입 |
| `traceId` / `spanId` | OTel SDK 자동 주입 | Tempo 트레이스와 상관관계 |

기본 LogstashEncoder 필드(`@timestamp`, `message`, `logger_name`, `thread_name`, `level` 등)는 자동 포함.

### 3.3 Alloy 수집 구성

**파일**: `infra/helm/alloy/values.yaml`

- Kubernetes Pod discovery → relabel (`namespace`, `pod`, `container`, `app` 라벨)
- JSON 파싱 → Loki 구조화 필드로 보존: `level`, `logger_name`, `requestId`, `userId`, `traceId`

### 3.4 S3 장기저장

- 버킷: `orino-loki-logs` (ap-northeast-2)
- 보존: 90일 (`2160h`)
- 인증: `observability-s3-secret` (SealedSecret, AWS IAM 키)

## 4. 메트릭 파이프라인

```
BE Pod (9090/prometheus)
   │   └─ Micrometer Prometheus Registry
   │   └─ Custom business metrics (#203)
   ▼
Prometheus (ServiceMonitor scrape)
   │  - 단기 보존 7일
   │  - Exemplar storage 활성화
   ▼
Thanos Sidecar → Thanos Store Gateway
   │
   ▼
S3 (Raw/5m/1h 계층 압축: 30d/90d/365d 보존)
   │
   ▼
Grafana (Thanos Query 데이터소스)
```

### 4.1 BE 메트릭 노출

**파일**: `be/orino-app-api/src/main/resources/application-actuator.yml`

- 포트 분리: 관리 포트 **9090** (`/prometheus`, `/health`) — 외부 트래픽 차단
- Micrometer Prometheus Registry로 노출
- `enableFeatures: [exemplar-storage]` — 메트릭에 traceId 첨부

### 4.2 Istio 메트릭

- Istio sidecar가 자동으로 요청 수·지연·에러율(RED) 메트릭 노출
- ServiceMonitor로 수집 → Grafana Istio 대시보드

### 4.3 Thanos 계층 압축

**파일**: `infra/helm/thanos/values.yaml`

| 해상도 | 보존 |
|--------|------|
| Raw | 30일 |
| 5m 다운샘플 | 90일 |
| 1h 다운샘플 | 365일 |

## 5. 트레이스 파이프라인

```
Istio Envoy (100% 샘플링)       BE App (Micrometer Tracing)
    │                               │
    │ OTLP/gRPC:4317                │ OTLP/HTTP:4318
    ▼                               ▼
Alloy OTLP Receiver (gRPC:4317 + HTTP:4318)
    │
    ▼
Tempo (4317/v1/traces)
    │  WAL 로컬 캐시
    ▼
S3 (orino-tempo-traces 버킷, 30일 보존)
    │
    ▼
Grafana Tempo Explore
```

### 5.1 Istio 트레이싱

**파일**: `infra/helm/istiod/values.yaml`, `infra/helm/istiod/templates/telemetry.yaml`

- `extensionProvider`: tempo (OTLP)
- 샘플링: **100%** (초기 운영, 데이터 양 보며 조정)
- Envoy → Alloy → Tempo 경로

### 5.2 BE 트레이싱

**파일**: `be/orino-app-api/src/main/resources/application.yml`

- `spring-boot-starter-actuator` + `micrometer-tracing-bridge-otel`
- Endpoint: OTLP HTTP `:4318`
- 자동 계측: HTTP 요청, JDBC, RestTemplate, WebClient
- MDC `traceId`/`spanId`와 동일한 ID 사용 → 로그↔트레이스 연결

### 5.3 Alloy OTLP 수집

**파일**: `infra/helm/alloy/values.yaml`

- `otelcol.receiver.otlp`: gRPC(4317) + HTTP(4318)
- `otelcol.exporter.otlp` → Tempo

## 6. Exemplar 연동 (상호 링크)

Grafana 단일 UI에서 **한 번의 클릭으로 메트릭↔트레이스↔로그** 이동.

**파일**: `infra/helm/kube-prometheus-stack/values.yaml`

### 6.1 데이터소스 상호 연결

| 방향 | 구성 | 설명 |
|------|------|------|
| Prometheus → Tempo | `exemplarTraceIdDestinations` | 메트릭 그래프 점 → 해당 트레이스 |
| Loki → Tempo | `derivedFields` (traceId 정규식 추출) | 로그 라인 → 해당 트레이스 |
| Tempo → Loki | `tracesToLogsV2` (namespace/pod 필터) | 트레이스 span → 동시간대 로그 |

### 6.2 운영 시나리오

**지연 증가 조사 예시**:
1. Grafana 대시보드에서 BE p95 지연 스파이크 확인
2. 스파이크 구간의 **Exemplar 점** 클릭 → 해당 트레이스로 이동 (Tempo)
3. 느린 span(예: DB 쿼리) 확인 → **Logs for this span** 클릭 → 동시간대 Loki 로그
4. 로그의 `requestId`로 전체 요청 흐름 재구성

## 7. FE 관측성 (Grafana Faro)

브라우저 런타임 텔레메트리(에러·로그·Web Vitals·트레이스·세션)를 **Grafana Faro**로 수집한다. 기존 LGTM 스택에 자연스럽게 통합되며, 별도 SaaS(Sentry 등)가 필요 없다.

**데이터 흐름**:
```
FE 브라우저 (Faro Web SDK)
   │  HTTPS (CORS + API key)
   ▼
Alloy faro.receiver (telemetry.orino.dev:443)
   │
   ├─ logs   → Loki  (기존 로그 파이프라인과 동일)
   └─ traces → Tempo (기존 BE 트레이스와 동일 백엔드)
```

### 7.1 수집 대상 (자동)

| 영역 | 내용 |
|------|------|
| 에러 | `window.error`, `unhandledrejection`, React ErrorBoundary |
| 로그 | `console.*`, `faro.api.pushLog(...)` 수동 호출 |
| Web Vitals | LCP, FID, CLS, INP, TTFB |
| 세션 | 자동 sessionId 생성, 페이지뷰·네비게이션 추적 |
| 트레이스 | fetch/XHR 자동 계측 + **W3C traceparent** 헤더 BE 전파 |
| 사용자 행동 | 라우트 변경 (React Router v7 통합) |

### 7.2 BE와 트레이스 연결

Faro Web SDK의 `TracingInstrumentation`이 fetch/axios 요청에 `traceparent` 헤더를 주입 → BE가 같은 traceId로 span 생성 → **FE 클릭 → BE 처리 → DB 쿼리까지 단일 트레이스**로 Tempo에서 조회.

`propagateTraceHeaderCorsUrls`에 BE URL 패턴(`api.orino.dev`)을 등록해야 작동.

### 7.3 FE SDK 구성

**패키지**:
- `@grafana/faro-react` (React 통합, ErrorBoundary 포함)
- `@grafana/faro-web-tracing` (OTel 트레이싱)

**초기화 (`fe/src/main.tsx`)**:
```typescript
import { initializeFaro, getWebInstrumentations, ReactIntegration,
         createReactRouterV6Options, initializeReactRouterV6Instrumentation } from '@grafana/faro-react';
import { TracingInstrumentation } from '@grafana/faro-web-tracing';

initializeFaro({
  url: import.meta.env.VITE_FARO_URL,      // https://telemetry.orino.dev/collect
  apiKey: import.meta.env.VITE_FARO_KEY,
  app: { name: 'orino-fe', version: __APP_VERSION__, environment: import.meta.env.MODE },
  instrumentations: [
    ...getWebInstrumentations(),
    new TracingInstrumentation({
      instrumentationOptions: {
        propagateTraceHeaderCorsUrls: [/https:\/\/api\.orino\.dev\/.*/],
      },
    }),
    new ReactIntegration({ router: createReactRouterV6Options({ ... }) }),
  ],
});
```

**App.tsx**: 기존 `ErrorBoundary`를 `@grafana/faro-react`의 `FaroErrorBoundary`로 교체 또는 직접 `faro.api.pushError(error)` 호출.

### 7.4 Alloy faro.receiver 구성

**추가 파일**: `infra/helm/alloy/values.yaml`

```river
faro.receiver "app_receiver" {
  server {
    listen_address           = "0.0.0.0"
    listen_port              = 12347
    cors_allowed_origins     = ["https://orino.dev"]
    api_key                  = env("FARO_API_KEY")
    max_allowed_payload_size = "10MiB"
    rate_limiting {
      rate = 100
    }
  }
  sourcemaps { }
  output {
    logs   = [loki.process.json_parse.receiver]           // 기존 파이프라인 재사용
    traces = [otelcol.exporter.otlp.tempo.input]          // 기존 tempo exporter 재사용
  }
}
```

### 7.5 외부 노출

`telemetry.orino.dev` 서브도메인을 Istio Gateway + VirtualService로 Alloy Service(12347 포트)에 라우팅. CORS는 Alloy가 처리.

### 7.6 API Key 관리

SealedSecret(`alloy-faro-secret`)으로 API key 관리. FE는 public key처럼 번들에 포함(노출되어도 rate limit·CORS가 방어).

### 7.7 Source Map 업로드 (선택)

prod 빌드의 minified 스택트레이스를 원본 파일/라인으로 복원하려면 [`faro-javascript-bundler-plugins`](https://github.com/grafana/faro-javascript-bundler-plugins)의 Vite 플러그인 사용. 초기 도입 시 생략 가능, 필요해지면 추가.

## 8. 배포·시크릿 구성

### 8.1 공통 S3 시크릿

SealedSecret: `observability-s3-secret` (Loki/Tempo 공유, Thanos는 별도 `thanos-objstore-secret`)

| 키 | 값 |
|----|-----|
| `AWS_ACCESS_KEY_ID` | IAM 키 |
| `AWS_SECRET_ACCESS_KEY` | IAM 시크릿 |
| `AWS_REGION` | `ap-northeast-2` |

SealedSecret 갱신은 `.secrets` 참조([CLAUDE.md](https://github.com/wcorn/orino/blob/main/CLAUDE.md) Secrets 관리).

### 8.2 네임스페이스

관측성 스택은 `monitoring` 네임스페이스에 집중 배포. `istio-injection: enabled` 미적용(관측성 자체가 무한 루프 유발 방지).

## 9. Grafana 대시보드

| 대시보드 | 용도 |
|---------|------|
| BE 로그 뷰어 | Loki 쿼리 + `requestId`/`userId` 필터 |
| BE 서비스 메트릭 | RED (Rate/Error/Duration), JVM 메트릭 |
| Istio 서비스 메시 | 서비스 간 호출량, 지연, 에러율 |
| Thanos 글로벌 뷰 | 장기 트렌드 |
| K8s 클러스터 | 노드·Pod 리소스 |

대시보드 JSON은 Grafana 내장 또는 `kube-prometheus-stack`의 자동 제공 세트 활용.

## 10. 알림 (미구축)

현재 Prometheus Alertmanager 알림 규칙·채널은 미구성.

**향후 검토**:
- 규칙 대상: BE 에러율 임계값, DB 연결 포화, 디스크 사용률
- 채널: Slack/Discord (기존 argocd-notifications와 동일 채널)
- Issue 필요 시 생성

## 11. 알려진 gap · 향후 개선

### 11.1 FE 에러 트래킹 미작동 → Faro 전환 예정

**현상**: FE `error-logger.ts`가 prod에서 `/api/client-logs`로 sendBeacon 전송하나, BE에 해당 컨트롤러 없어 에러 로그 유실 중.

**결정**: BE proxy 방식(#292)은 **폐기**. Grafana Faro로 전환 (§7 설계).

이유:
- LGTM 스택과 공식 통합 (Loki·Tempo에 자동 라우팅)
- Web Vitals·세션·자동 계측 기본 제공
- BE 공격 표면 증가 회피
- 자체 fetch/XHR 트레이싱 + BE와 traceparent 연결 → E2E 트레이스

관련 이슈:
- wcorn/orino#292 (폐기, Faro 이슈로 대체)
- wcorn/orino#296 Infra: Alloy faro.receiver + telemetry.orino.dev 노출
- wcorn/orino#297 FE: Faro Web SDK 도입 (#296 블록)

### 11.2 Alertmanager 알림 규칙 미구성
§10 참조.

### 11.3 SLO·에러 예산 정의 부재
서비스별 가용성 목표(SLO) 및 에러 예산(error budget) 미정의. 운영 성숙도가 올라가면 도입 검토.

## 12. 참조

- 코드·배포:
  - `infra/helm/{loki,tempo,thanos,kube-prometheus-stack,alloy}/` — Helm 구성
  - `be/orino-app-api/src/main/resources/logback-spring.xml` — 로깅 포맷
  - `be/orino-core-web/src/main/java/ds/project/orino/core/web/MdcLoggingFilter.java` — MDC 주입
  - `be/orino-app-api/src/main/resources/application.yml` — Tracing 설정
  - `fe/src/shared/error/` — FE 에러 트래킹
- 문서:
  - [Infra-Architecture](Infra-Architecture) — GitOps·Helm 구조
  - [BE-Architecture](BE-Architecture) — 애플리케이션 구조
  - [Environment-Config](Environment-Config) — profile별 설정
- 외부:
  - [Grafana LGTM 스택](https://grafana.com/oss/lgtm/)
  - [OpenTelemetry](https://opentelemetry.io)
