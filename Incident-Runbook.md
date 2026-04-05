# 장애 대응 런북

Alertmanager 알림 수신 후 진단·복구 절차. 셀프 호스트 운영 시 필수 문서.

## 1. 대응 원칙

| 원칙 | 설명 |
|------|------|
| 관측 → 진단 → 조치 → 기록 | Grafana에서 문제 범위 확인 → 원인 파악 → 조치 → 타임라인 기록 |
| Severity 기준 우선순위 | **critical**은 즉시, **warning**은 근무 시간 내 |
| Git 우선 | 인프라 변경은 Git 커밋 → ArgoCD 동기화. `kubectl edit` 직접 수정 금지 |
| 사후 기록 | 재발 가능성 있는 장애는 본 문서 §5에 사례 추가 |

## 2. 최초 진입 순서

알림을 받으면 다음 순서로 정보를 수집한다.

1. **알림 페이로드 확인** — Discord 메시지에서 알림명·severity·대상 리소스 확인
2. **Grafana 대시보드 열기** — 전체 상태 파악
   - `Kubernetes Cluster Overview` (노드·Pod 상태)
   - `BE Application` (애플리케이션 메트릭)
   - `Istio Service Mesh` (트래픽·에러율)
3. **관련 로그 조회** — 알림이 가리키는 시각 ±10분 Loki 쿼리
4. **최근 배포 확인** — ArgoCD UI 또는 `gh run list`로 최근 CD 상태 확인

## 3. 알림별 대응

### 3.1 critical

#### BackendDown / FrontendDown

**의미**: 애플리케이션 Pod가 1분 이상 Ready 상태가 아님

**진단**
```
1. ArgoCD에서 최근 배포 여부 확인 (잘못된 이미지 digest)
2. kubectl describe pod -n orino <pod> → Events·Conditions 확인
3. kubectl logs -n orino <pod> --previous → 크래시 직전 로그
```

**조치**
- 배포 직후라면 ArgoCD에서 이전 ApplicationSet rollback
- OOM이면 `values.yaml`의 `resources.limits.memory` 상향 커밋
- ImagePull 실패면 GHCR 인증·네트워크 확인

#### MysqlDown / RedisDown

**의미**: 데이터 계층 Pod Down

**MySQL Down 진단**
```
1. kubectl describe pod -n orino mysql-0 → PVC mount, resource 상태
2. Longhorn UI → MySQL volume 상태 (Degraded? Attached?)
3. 노드 상태 (mysql-0이 스케줄된 노드가 NotReady인가)
```

**MySQL 조치**
- PVC mount 실패: Longhorn 볼륨 확인 → 필요 시 replica에서 복원
- 노드 장애: StatefulSet이 다른 노드에서 재시작되도록 taint/toleration 확인
- 디스크 부족: `NodeDiskSpaceLow`와 함께 발생 시 오래된 이미지 정리 or 노드 증설

**Redis Down**: 세션 데이터만 있으므로 재기동 우선. 데이터 유실 시 모든 사용자 재로그인으로 복구.

#### NodeNotReady

**의미**: 노드가 5분 이상 NotReady

**진단**
```
1. kubectl get nodes → 전체 노드 상태
2. kubectl describe node <node> → Conditions·Events
3. SSH로 노드 접속 (`ssh note1` 등) → kubelet·containerd 상태
```

**조치**
- kubelet/containerd 재시작: `systemctl restart kubelet`
- 디스크 부족: `docker system prune`, 로그 로테이션 확인
- 영구 장애: Longhorn이 replica를 다른 노드에 재구성 중인지 확인 → 완료 후 노드 교체

#### PodCrashLoopBackOff

**의미**: Pod가 5분간 재시작 반복

**진단 & 조치**: `BackendDown`과 동일 절차. 근본 원인이 config 오류인 경우가 많음.

#### DeploymentReplicasMismatch

**의미**: 10분 이상 replica 수 불일치

**진단**
```
1. kubectl get deploy -A → 어느 Deployment인지
2. kubectl describe deploy -n <ns> <name> → rollout 상태
3. 스케줄 실패(노드 리소스 부족) 또는 ImagePull 실패 대부분
```

#### LonghornBackupFailed

**의미**: Longhorn RecurringJob(backup) 실패

**진단**
```
1. Longhorn UI → Recurring Jobs → 실패 로그
2. backupTarget(S3) 접근 가능 여부, 용량
3. S3 credentials 유효성
```

※ 현재 orino는 MySQL 백업에 Longhorn backup을 사용하지 않음 ([Backup-Recovery](Backup-Recovery) §4 참조). 이 알림은 향후 Longhorn backup 도입 시 유효.

### 3.2 warning

warning은 근무 시간 내 대응. 방치 시 critical로 전이되므로 트렌드 추적 필수.

| 알림 | 주된 원인 | 조치 |
|------|---------|------|
| PodOOMKilled | memory limit 부족, 메모리 누수 | Grafana에서 heap 추이 확인 → limit 조정 or 코드 수정 |
| PodNotReady | readinessProbe 실패 | startupProbe `initialDelaySeconds` 조정, 의존성(DB) 상태 확인 |
| ContainerMemoryNearLimit | 점진적 증가 | 일시적이면 observe, 계속 증가면 leak 의심 |
| NodeHighCpuUsage | 특정 Pod의 CPU hog | `kubectl top pods -A --sort-by=cpu` |
| NodeHighMemoryUsage | 메모리 파편화 또는 과다 Pod | `kubectl top nodes`, eviction 준비 |
| NodeDiskSpaceLow | 로그·이미지 누적 | containerd GC 확인, 오래된 이미지 삭제 |
| LonghornVolumeDegrade | replica 소실 | 자동 재생성 대기, 30분 내 미복구 시 수동 |
| PvcUsageHigh | 데이터 증가 | PVC expand (Longhorn 지원) 또는 데이터 정리 |

## 4. 진단 쿼리 모음

자주 쓰는 Grafana/Loki/PromQL 쿼리.

### Loki
```logql
# BE 에러 로그 (최근 1시간)
{namespace="orino", app="orino-be"} |= "ERROR"

# 특정 traceId 추적
{namespace="orino"} | json | traceId="abc123"

# HTTP 5xx만
{namespace="orino", app="orino-be"} | json | status >= 500
```

### PromQL
```promql
# BE HTTP 5xx 비율 (5분)
sum(rate(http_server_requests_seconds_count{namespace="orino",status=~"5.."}[5m]))
  / sum(rate(http_server_requests_seconds_count{namespace="orino"}[5m]))

# JVM heap 사용률
jvm_memory_used_bytes{area="heap"} / jvm_memory_max_bytes{area="heap"}

# DB 커넥션 풀 사용률
hikaricp_connections_active / hikaricp_connections_max
```

## 5. 과거 장애 사례

재발 방지를 위해 주요 장애를 기록한다. 사례가 쌓이면 §3 대응 절차를 보강한다.

_(현재 기록 없음. 장애 발생 시 아래 포맷으로 추가)_

```
### YYYY-MM-DD: 장애 제목
- 증상: 어떤 알림이 울렸고 사용자 체감 영향은 무엇이었는지
- 원인: 근본 원인
- 조치: 구체적 복구 절차
- 재발 방지: 알림 추가, 설정 변경 등
```

## 6. 에스컬레이션

현재 단일 운영자. 외부 에스컬레이션 대상 없음.

**향후 고려**:
- critical 알림 2회 이상 자동 재시도 실패 → SMS/전화 알림 추가 (Twilio 등)
- 장기 부재 대비 온콜 대리인 지정 절차

## 7. 관련 문서

- [관측성 (Observability)](Observability) §10 Alerting, §11 SLO
- [백업·복구 전략](Backup-Recovery) — 데이터 복구 절차
- [인프라 아키텍처](Infra-Architecture)
