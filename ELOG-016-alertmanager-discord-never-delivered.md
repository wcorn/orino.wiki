# ELOG-016: 알림이 Discord로 한 번도 전달되지 않음

| 항목 | 내용 |
|------|------|
| 분류 | 🚨 장애 대응 |
| 날짜 | 2026-06-17 |
| 영역 | Infra |
| 관련 이슈/PR | #538, #539 |
| 상태 | 조치 — 배포(머지) 검증 대기 |

## 1. 상황 (Before)

`tempo-0`가 37시간 OOM CrashLoop(ELOG-015)였는데 **아무 통보도 없었다.** 알림 파이프라인을 의심.

## 2. 원인 분석

- Prometheus 기준 알림은 정상 발동: `ALERTS{alertstate="firing"}` **32건**(TempoDown=critical 포함), `alertmanager_alerts{state="active"}=32` → AM까지 도달.
- 그러나 AM에 로드된 config(`-generated` 시크릿)는 **차트 기본값 `receiver: "null"`** → 전부 버려짐.
- `alertmanager_notifications_total{integration="discord"} = 0` (전송 시도 0회).
- prometheus-operator 로그: `provision alertmanager configuration: failed to initialize from secret: yaml: unmarshal errors: line 28: field webhook_url_file not found in type alertmanager.discordConfig`.
  - 즉 우리 raw `alertmanager.config`의 discord `webhook_url_file`을 **operator(v0.89)가 미지원 필드로 거부** → config 전체를 reject하고 기본 null로 fallback. 16분마다 reconcile 실패 반복(설정이 적용된 적 없음).
  - 비-`-generated` 시크릿엔 우리 discord config가 정상으로 들어 있었으나(ArgoCD 적용 OK), operator 검증에서 탈락한 것. ([operator #7159](https://github.com/prometheus-operator/prometheus-operator/issues/7159))
- 메타: 이 사고를 알렸어야 할 `PrometheusOperatorSyncFailed` 알림도 같은 null로 버려짐.

## 3. 조치 (PR #539)

- raw `alertmanager.config`에서 깨진 discord 제거 → base는 `null` receiver + Watchdog 라우트만(operator reject 해소).
- Discord를 **AlertmanagerConfig CRD(`orino-discord`)** 로 분리. CRD의 `apiURL`(SecretKeySelector)로 기존 `alertmanager-discord-secret`(monitoring ns) 참조 — operator가 허용하는 방식.
- `alertmanagerSpec.alertmanagerConfigMatcherStrategy.type: None` → orino 등 전 네임스페이스 catch-all.
- 외부 dead-man's-switch는 개인 프로젝트라 미도입(과설계). Discord 복구만으로 충분.

## 4. 결과 (After)

- (머지/동기화 후) operator reconcile 성공 → `-generated` config가 discord 라우팅 반영 → `notifications_total{integration="discord"}` 증가 예상.
- 향후 alertmanager config가 깨지면 기존 `PrometheusOperatorSyncFailed`가 **이제는 Discord로** 자가신고.

## 5. 교훈 / 후속

- **"Synced/Healthy" ≠ 동작.** ArgoCD는 시크릿을 적용했지만 operator가 거부. 알림 같은 핵심 경로는 **end-to-end 실측**(`notifications_total`, 실제 채널 도착)으로 검증해야 한다.
- prometheus-operator는 alertmanager가 지원하는 필드라도 **자체 타입에 없으면 raw config를 통째로 거부**한다(`webhook_url_file` 등). 시크릿 참조는 **AlertmanagerConfig CRD의 `*Secret`/`apiURL`(SecretKeySelector)** 로.
- 머지 후 검증: `alertmanager_notifications_total{integration="discord"}` 증가 + Discord 채널 수신 + operator 로그에 reconcile 에러 소멸 확인.

## 참고

- 이슈 #538, PR #539 / 연관 ELOG-015(tempo OOM)
- [Observability (Wiki)](Observability) §10 알림
