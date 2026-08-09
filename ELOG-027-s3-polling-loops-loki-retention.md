# ELOG-027: S3 비용이 안 줄던 이유 — 폴링 루프 4개와 한 번도 안 돈 Loki retention

| 항목 | 내용 |
|------|------|
| 분류 | 💰 비용 최적화 |
| 날짜 | 2026-08-09 |
| 영역 | Infra |
| 관련 이슈/PR | #1104/#1105, #1107/#1108, #1110/#1111, #1114/#1115 |
| 상태 | 조치 완료 · 청구 반영 모니터링 중 |

[ELOG-008](ELOG-008-s3-request-cost)의 후속. 그때 조치가 왜 청구에 안 나타났는지 추적한 기록이다.

## 1. 상황 (Before)

[ELOG-008](ELOG-008-s3-request-cost)에서 Longhorn 폴링을 끄고 Thanos caching bucket을 넣었는데 **두 달이 지나도 청구가 그대로**였다.

| 월 | S3 | 총 청구 |
|---|---|---|
| 2026-04 | $9.30 | $10.23 |
| 2026-05 | $14.02 | $15.42 |
| 2026-06 | $13.12 | $15.07 |
| 2026-07 | $13.58 | $15.50 |

일 단위로 보면 더 분명했다. 6월 평균 $0.43/day → 8월 평균 $0.45/day로 **줄기는커녕 소폭 올랐다.**

7월 S3 $13.58의 내역:

| 항목 | 금액 | 요청 |
|---|---|---|
| Tier1 (PUT/LIST) | $8.82 | 1.96M/월 = 66.5k/day |
| Tier2 (GET/HEAD) | $3.00 | 8.57M/월 = 277k/day |
| 저장 70GB | $1.76 | — |

## 2. 원인 분석

### 측정 방법 — 유료 request metrics 없이 귀속하기

ELOG-008에선 per-bucket request metrics를 켜서 측정했지만(버킷당 ~$4.8/월) 이번엔 **클러스터 메트릭으로 무료 귀속**했다.

- Thanos: `thanos_objstore_bucket_operations_total{job,operation}` — Prometheus가 이미 스크랩 중
- Loki/Tempo: Prometheus 스크랩 대상이 아니라 `kubectl port-forward` 후 `/metrics` 직접 조회
- 버킷 객체 수/용량: CloudWatch `NumberOfObjects` / `BucketSizeBytes` (무료)

> **함정**: 누적 카운터 ÷ uptime은 *평균*이라 현재 rate와 다를 수 있다. Loki `S3.List`는 53일 평균이 16.4k/day였지만 **현재 rate는 39.7k/day(2.4배)** 였다 — 뒤에 나오듯 테이블이 계속 늘고 있었기 때문. **짧은 창(300초) 델타로 현재 rate를 재야 한다.**

> **함정 2**: Cost Explorer 일별 조회에서 usage type을 `--group-by`로 걸면 Tier1이 격일로 0이 찍힌다(아티팩트). `--filter`로 걸면 매일 정상값이 나오고 월별 합계와 정확히 일치한다. group-by 결과만 보고 "월별이 2배 부풀려졌다"고 오판할 뻔했다.

### 원인 A — Tier2 전량이 thanos-compactor (폴링 루프 4개)

ELOG-008의 caching bucket은 **효과가 있었다**. store-gateway GET은 108k/day → 1.5k/day로 -99%. 그런데 그 뒤에 가려 있던 **compactor**가 자리를 그대로 물려받았다.

```
139,716/day  thanos-compactor     get
139,353/day  thanos-compactor     exists
  1,501/day  thanos-storegateway  get      ← 캐싱 후 무해
```

합 279k/day로 CE Tier2 277k/day와 사실상 100% 일치. 같은 기간 실제 compaction 실행은 **0회**(`thanos_compact_group_compactions_total` = 0) — 전량이 "할 일 없음"을 재확인하는 폴링이었다.

`thanos compact`에는 **독립적인 주기 루프가 4개** 있고 전부 기본값이 짧았다. compactor는 매 루프마다 전체 블록의 `meta.json`과 마커 파일을 재조회하는데, `meta.json`은 BaseFetcher 메모리 캐시가 먹지만 **마커 파일(`deletion-mark.json`, `no-compact-mark.json`) HEAD는 캐시되지 않는다.** caching bucket은 store-gateway 전용이라 compactor엔 적용되지 않는다.

### 원인 B — Loki retention이 한 번도 작동한 적 없음

Tier1은 **Loki `S3.List` 단독 39,744/day = 월 $5.25**로, Thanos를 잡고 나면 청구 전체의 단일 최대 항목이었다.

`values.yaml`에 `limits_config.retention_period: 2160h`(90일)가 선언돼 있었지만, Loki는 **`compactor.retention_enabled: true`가 있어야 retention을 집행하며 기본값이 `false`** 다. 운영 중인 Loki `/config` 실측:

```
compactor.retention_enabled:                 false    ← 문제
compactor.apply_retention_interval:          0s
storage_config.tsdb_shipper.resync_interval: 5m
limits_config.retention_period:              90d      ← 선언만, 무의미
```

결과:

- 인덱스 테이블 **135개**(`index_20539` ~ `index_20673` = 2026-03-27 ~ 08-08). 90일 정책이면 90개여야 한다
- Loki 버킷 객체 수 15일간 118,886 → 128,880, **감소 구간 0**
- shipper가 5분마다 전 테이블을 LIST → **135 × 288회/day = 38,880** (실측 39,744와 일치)

테이블이 매일 1개씩 늘기 때문에 **비용이 매달 자동으로 오르는(약 +$0.04/월) 구조**였다. 비용 문제이기 이전에 **90일 보관 정책 자체가 지켜지지 않고 있었다.**

## 3. 조치

**Thanos compactor — 주기 플래그 전수 조정** (#1105 · #1108 · #1111)

| 플래그 | 기본 | 변경 |
|---|---|---|
| `--wait-interval` | 5m | 1h |
| `--compact.cleanup-interval` | 5m | 1h |
| `--block-viewer.global.sync-block-interval` | 1m | 1h |
| `--compact.progress-interval` | 5m | 1h |

**Loki — retention 활성화 + 폴링 완화** (#1115)

```yaml
compactor:
  retention_enabled: true       # 기본 false — 핵심
  delete_request_store: s3      # retention_enabled 시 필수(누락 시 기동 실패)
  apply_retention_interval: 24h # 기본 0s(=compaction 주기 10m마다)
storage_config:
  tsdb_shipper:
    resync_interval: 30m        # 기본 5m
```

`resync_interval`은 최근 3시간 데이터를 ingester가 직접 서빙하므로(`query_ingesters_within`) 늘려도 조회 신선도에 영향이 없다. retention 활성화로 90일 초과 로그 약 45일치가 삭제된다(사전 승인).

## 4. 결과 (After)

**Tier2 — 배포 후 4회 실측**

| | Tier2 요청 | Tier2 비용 | 최초 대비 |
|---|---|---|---|
| 최초 | 279,069/day | $3.00/월 | — |
| #1105 후 | 157,632/day | $1.69/월 | -44% |
| #1108 후 | 72,192/day | $0.78/월 | -74% |
| **#1111 후** | **19,248/day** | **$0.21/월** | **-93%** |

최종 상태에서 compactor는 900초 동안 **S3 요청 0건**(카운터 `exists 305`/`get 492`/`iter 5` 불변, sync 로그 0건). 시간당 버스트 802 요청 × 24회/day만 남는다.

**Tier1 — Loki**

| | 현재 | 조치 후 |
|---|---|---|
| 인덱스 테이블 | 135개 (무한 증가) | 90개 (상한) |
| shipper 폴링 | 288회/day | 48회/day |
| LIST | 38,880/day | 4,320/day |
| 비용 | $5.25/월 (상승 중) | $0.58/월 (고정) |

**S3 월 $13.58 → ~$5.9 예상.** Loki 쪽은 설정 반영·기동까지 확인했고 테이블 수렴과 LIST rate 실측, 실제 청구 반영은 모니터링 중.

## 5. 교훈 / 후속

**진단**

- **`--help`의 주기 플래그를 전수 조사하고 시작하라.** `thanos_compact_iterations_total` 하나만 보고 "compactor = 컴팩션 루프"라고 단정해 PR을 3개로 쪼개 냈다. 처음부터 `--help | grep -E "^\s+--.*interval"`을 돌렸으면 하나로 끝났다
- **반드시 배포 후 실측으로 검증하라.** 추정으로 보고했으면 3번 다 틀렸다(93% → 실제 44%, 다시 93% → 실제 74%)
- **선언과 집행을 구분하라.** `retention_period`가 values에 있다고 retention이 도는 게 아니다. 운영 중인 프로세스의 `/config`를 직접 읽어 실제 동작값을 확인해야 한다
- 누적 카운터 ÷ uptime은 평균일 뿐 — 현재 rate는 짧은 창 델타로 재라

**틀린 가설 (다시 의심하지 말 것)**

- **"Longhorn 백업 GC 미작동"** — 틀렸다. 객체 수 단조 증가(231,837 → 261,428)로 의심했으나 `list-object-versions`로 열어보니 **현재 버전 35,397개(49.57GB) / 비현재 버전 0개 / 삭제 마커 228,206개(86.6%, 0바이트)**. 버킷 versioning이 `Suspended`(과거 Enabled)라 삭제 때마다 0바이트 마커가 남을 뿐이고 GC는 정상이다. 용량 추이도 오르내린다(8/7 -4.09GB). **`NumberOfObjects`만으로 GC를 판단하지 말고 버전/마커를 분리해서 볼 것**
- **"삭제 마커가 LIST를 증폭시킨다"** — 틀렸다. 실측 36요청 / 35,397키 = 요청당 983개로 증폭 1.0배. 삭제 마커는 키 이름 길이만큼만 과금(≈23MB)이라 비용 영향도 사실상 0. `ExpiredObjectDeleteMarker` lifecycle 정리는 위생 작업이지 레버가 아니다

**남은 과제**

- Tier1 미귀속 ~17.6k/day (~$1.4/월). 무료 측정 수단은 소진했고, 확정하려면 request metrics를 버킷 2개에 3일 켜야 하는데(프로레이트 ~$1) **측정비가 절감 가능액에 육박**해 추적을 종료했다. 취미 클러스터 과투자 금지
- Terraform S3 모듈은 versioning을 관리하지 않는다 — `orino-longhorn-backup`의 `Suspended` 상태는 콘솔 드리프트
- **기각**: 관측성 3종의 로컬 MinIO 이전. ELOG-008 시점엔 "큰 레버"로 봤으나 위 조치로 명분이 대부분 사라졌다

## 참고

- 선행: [ELOG-008](ELOG-008-s3-request-cost)
- 관련: [Observability](Observability), [Backup-Recovery](Backup-Recovery)
