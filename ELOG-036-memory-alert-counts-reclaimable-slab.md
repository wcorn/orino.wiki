# ELOG-036: minio가 limit 91%라는데 쓰는 건 102Mi — 알림이 회수 가능한 커널 캐시를 세고 있었다

| 항목 | 내용 |
|------|------|
| 분류 | 🔧 트러블슈팅 |
| 날짜 | 2026-09-19 |
| 영역 | Infra |
| 관련 이슈/PR | #1403, #1404 |
| 상태 | 해결 (PR 머지 후 반영) |

## 1. 상황 (Before)

`ContainerMemoryNearLimit`(warning)이 `orino/minio`에서 2026-09-17 17:19에 처음 발동해 15분 뒤 해제됐고, 2026-09-18 04:09부터는 **해제되지 않고 계속 켜져 있었다.** Discord에는 약 4시간 간격으로 같은 알림이 반복됐다. 설명문은 "메모리 limit의 91% 사용 중 (OOMKilled 위험)"이었다.

- minio limit 512Mi, `kubectl top` 516Mi(istio-proxy 포함)
- 파드 나이 96일, 재시작 0회

## 2. 원인 분석

### 숫자를 쪼개 보니 프로세스는 작았다

cAdvisor 지표로 minio 컨테이너를 나눠 봤다.

| 지표 | 값 |
|---|---|
| `container_memory_working_set_bytes` | 468Mi |
| `container_memory_usage_bytes` | 476Mi |
| `container_memory_rss` | **101Mi** |
| `container_memory_cache` | 17Mi |

usage 476Mi 중 rss와 cache를 합쳐도 118Mi다. **나머지 ~358Mi는 어느 지표에도 이름이 없었다.**

### cgroup을 직접 읽었다

컨테이너 안에서 `/sys/fs/cgroup/memory.stat`을 읽었다.

| 항목 | 값 |
|---|---|
| `anon` | 102Mi |
| `file` | 18Mi |
| **`slab_reclaimable`** | **356Mi** |
| `slab_unreclaimable` | 0.3Mi |
| `memory.events` oom / oom_kill | **0 / 0** |

빈칸의 정체는 **회수 가능한 커널 slab(dentry·inode 캐시)**였다. cgroup v2는 이 캐시를 그걸 만든 컨테이너에 과금한다. `working_set = usage − inactive_file`이라 slab은 빠지지 않고 전부 "사용 중"으로 잡힌다.

회수 가능한 slab은 limit에 닿으면 커널이 memcg 단위로 먼저 회수한다(노드 커널 6.8, dentry·inode shrinker는 memcg-aware). OOM은 회수 불가한 anon과 unreclaimable 메모리가 limit을 채울 때 난다. **알림이 "OOMKilled 위험"이라고 부른 것은 커널이 필요하면 언제든 버릴 캐시였다.**

### 추세 — 늘어나는 건 캐시뿐이다

Thanos에서 약 5주를 조회했다(3일 max).

| | 08-14 | 09-01 | 09-19 |
|---|---|---|---|
| working set | 309Mi | 388Mi | 469Mi |
| rss | 103Mi | 103Mi | 103Mi |

working set은 **하루 ~4.4Mi 직선 증가**, rss는 평평했다. MinIO 볼륨 사용량은 **4.9MB**뿐이라 객체가 많아서 생긴 캐시도 아니다. MinIO가 임시 파일을 만들고 지울 때 남는 negative dentry가 쌓인다는 가설이 유력하지만, 노드 slabinfo는 보지 않아 **메커니즘은 미확정**이다. 어느 쪽이든 조치는 같다. 회수되는 캐시이고, 알림이 이를 세지 않으면 된다.

### minio만의 일인가

| 컨테이너 | working set / limit | rss / limit |
|---|---|---|
| orino/minio | **91%** | **20%** |
| monitoring/memcached | 84% | 84% |
| orino/mysql | 83% | 82% |
| orino/be | 67% | 66% |

두 값이 벌어진 건 minio 하나뿐이었다. 실제로 메모리를 쓰는 컨테이너는 어느 식으로 봐도 같은 숫자다.

## 3. 조치

`ContainerMemoryNearLimit` 식에서 분자를 `container_memory_working_set_bytes`에서 **`container_memory_rss`(anon)**로 바꿨다. 근거는 룰 옆에 주석으로 남겼다.

```yaml
expr: container_memory_rss{container!=""} / on(namespace, pod, container) kube_pod_container_resource_limits{resource="memory"} * 100 > 90
```

하지 않은 것:

- **limit 상향**: 하루 4.4Mi씩 자라므로 1Gi로 올려도 100여 일 뒤 같은 알림이 다시 뜬다. argocd 컨테이너 limit을 올린 전례는 평상 사용량 자체가 limit에 붙어 있던 경우라 이번과 다르다.
- **파드 재시작**: 캐시만 비울 뿐 다시 쌓인다.

## 4. 결과 (After)

Thanos에서 지난 30일을 두 식으로 다시 계산했다.

| | 기존 식(working set) | 새 식(rss) |
|---|---|---|
| 90% 초과 컨테이너 | `orino/minio` (233 포인트, 전부 오탐) | **없음** |
| 현재 70% 초과 | minio 91 · memcached 84 · mysql 83 · alloy 72 | memcached 84 · mysql 82 |

- 오탐 하나만 빠지고, 실제 메모리를 쓰는 컨테이너 판정은 그대로다.
- 보존 이력의 OOMKilled는 2026-06-15 01:01에 7개 컨테이너가 동시에 난 한 건뿐이다. 모두 **limit이 없는** 컨테이너(longhorn CSI 사이드카, prometheus-operator, loki-canary)라 두 식 모두 대상이 아니고, `PodOOMKilled`가 따로 담당한다.
- 검증: `yamllint` · `helm lint` · `helm template | kubeconform -strict`(91 valid) · `promtool check rules`(43 rules) 통과

## 5. 교훈 / 후속

- **working set은 "프로세스가 쓰는 메모리"가 아니다.** cgroup v2에서는 커널이 그 컨테이너를 위해 만든 slab까지 과금된다. 숫자가 이상하면 cAdvisor 지표를 더하지 말고 `memory.stat`을 먼저 본다. 이름 없는 빈칸이 거기서 이름을 얻는다.
- **알림 식은 설명문이 약속한 것을 재야 한다.** "OOMKilled 위험"이면 OOM을 일으키는 것(회수 불가 메모리)을 재야 한다.
- 남은 한계: rss에는 메모리 tmpfs(shmem)가 잡히지 않는다. 지금 memory emptyDir은 istio 소켓용 소량뿐이지만, 큰 memory emptyDir을 쓰는 워크로드가 생기면 이 식을 다시 봐야 한다.

## 참고

- 이슈 #1403, PR #1404
- `infra/helm/kube-prometheus-stack/templates/prometheusrule.yaml` — `ContainerMemoryNearLimit`
- [ELOG-016](ELOG-016-alertmanager-discord-never-delivered) — 이 알림이 Discord로 오게 된 경로
