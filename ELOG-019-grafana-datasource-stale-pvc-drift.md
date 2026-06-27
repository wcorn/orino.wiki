# ELOG-019: Grafana 로그 대시보드 — "json parse 에러"에서 시작한 4겹 드리프트(stale PVC가 뿌리)

| 항목 | 내용 |
|------|------|
| 분류 | 🔧 트러블슈팅 |
| 날짜 | 2026-06-27 |
| 영역 | Infra |
| 관련 이슈/PR | #615/#616, #619/#620, #622/#623 |
| 상태 | 해결 |

## 1. 상황 (Before)

"Grafana 로그 화면에서 **json parse 에러**가 난다"는 한 줄 제보로 시작했다. 보고된 로그는 FE(nginx) access log였다:

```
127.0.0.6 - - [27/Jun/2026:04:40:12 +0000] "GET / HTTP/1.1" 200 680 "-" "kube-probe/1.34" "-"
```

표면 증상 하나를 걷어낼 때마다 더 깊은 문제가 드러나, 최종적으로 **4겹**이었다.

## 2. 원인 분석

각 겹을 측정/로그로 좁혔다.

**1겹 — JSONParserErr.** 문제의 패널은 GitOps repo 밖에서 **UI로 수동 생성**된 `app-logs`("Application Logs") 대시보드였다. 쿼리가 `{namespace="orino"} | json ...`으로 orino 전체에 `| json`을 적용했는데, BE는 LogstashEncoder JSON이라 정상이지만 **FE는 nginx plain text**라 파싱에 실패했다. repo에는 이미 라벨 기반 표준 대시보드(`uid: orino-logs`)가 있어 중복이었다.

**2겹 — datasource not found.** 표준 대시보드로 일원화했더니 이번엔 전 패널이 `datasource not found`. 대시보드는 `uid: "loki"`를 참조하는데 실제 Loki 데이터소스 uid는 랜덤 `P8E80...`. 게다가 Tempo·Thanos 데이터소스가 **아예 없었고** Grafana Pod는 **85일째 재시작 0회**. provisioning이 시작 시점에 멈춰 있었다.

**3겹 — sidecar reload 401.** datasource sidecar 로그:

```
Writing /etc/grafana/provisioning/datasources/datasource.yaml (ascii)   ← 파일은 정상 기록
reload ... Response: 401 Unauthorized {"message":"Invalid username or password"}
```

sidecar는 올바른 datasource.yaml(Loki uid=loki, Tempo, Thanos 포함)을 쓰지만 reload API 인증에 실패했다. 원인은 **admin 비밀번호 드리프트**: persistence DB의 admin 비번은 `CgfPTeKFR8KaX3V`(로그인으로 확인)인데, `values.yaml`의 `adminPassword: admin`이 그대로 secret에 들어가 sidecar가 `admin/admin`으로 호출 → 401.

**4겹 — reload 500.** admin 비번을 코드에 맞췄더니 인증은 뚫렸으나(401→해소) 이번엔 reload가 500:

```
level=error msg="Failed to provision data sources" error="Datasource provisioning error: data source not found"
```

DB에 옛 Loki(uid=`P8E80`, **readOnly**)가 남아 새 provisioning(uid=`loki`)과 충돌했고, readOnly라 API 삭제도 403으로 거부되는 교착이었다.

**공통 뿌리.** 3겹·4겹은 결국 하나 — **Grafana persistence PVC가 GitOps 코드와 어긋난 stale 상태(옛 admin 비번, 옛 datasource)를 85일째 보존**하고 있었다. 이 환경은 datasource·대시보드·admin을 전부 코드(provisioning)로 관리하므로, PVC는 사실상 드리프트만 유발하고 있었다.

## 3. 조치

겹마다 GitOps PR로 처리했다.

- **#616** — 수동 `app-logs` 대시보드 삭제(백업 후). 표준 `orino-logs`를 정비: `app` → `service_name`(fe/be는 `app.kubernetes.io/name` 라벨이 없어 누락됐음), `level` 변수 `allValue` `.+` → `.*`(level 라벨 없는 nginx 로그도 "All"에 포함). Loki 실측으로 `level=~".*"`가 fe 포함, `.+`는 0건임을 확인.
- **#620** — Grafana admin 자격증명을 SealedSecret(`grafana-admin-secret`)으로 일원화(현 운영값 `CgfPTeKFR8KaX3V`). `adminPassword` 평문 제거 → `admin.existingSecret` 참조. helm 렌더로 본체 `GF_SECURITY_ADMIN_*` + sidecar `REQ_*`가 모두 동일 secret 참조함을 확인.
- **#623** — `grafana.persistence.enabled: false`(stateless). PVC가 stale 드리프트의 공통 뿌리이므로 제거. 매 시작 시 코드 기준으로 깨끗하게 재구성.

## 4. 결과 (After)

#623 sync 후 stateless Grafana가 깨끗한 DB로 떴고, provisioning이 정상 삽입됐다:

```
inserting datasource ... name=Loki   uid=loki
inserting datasource ... name=Tempo  uid=tempo
inserting datasource ... name=Thanos uid=...
```

| 지표 | Before | After |
|------|--------|-------|
| datasource 수 | 3 (Loki 랜덤 uid, Tempo/Thanos 없음) | **5** (Loki uid=loki, Tempo uid=tempo, Thanos 생성) |
| `uid/loki`·`uid/tempo` 조회 | 404 | **200** |
| sidecar reload | 401 → 500 | **정상** |
| `datasource not found` 에러(3분) | 다수 | **0건** |
| stale grafana PVC | 잔존 | **prune됨** |
| admin 비번 | values 평문 `admin`(실제와 불일치) | SealedSecret 일원화 |

Grafana→Loki proxy로 표준 대시보드 쿼리를 실행해 로그가 정상 반환됨(service_name 필터 동작)을 확인했다. 부수 효과로 **Tempo·Thanos 데이터소스가 85일 만에 처음 정상화**됐고 Grafana admin 평문 비번도 제거됐다.

## 5. 교훈 / 후속

- **"표면 증상 한 겹"을 의심하라.** 대시보드 쿼리 → 데이터소스 → 인증 → persistence 순으로, 고칠 때마다 다음 겹이 드러났다. 같은 류(Grafana/sidecar provisioning 미반영)를 만나면 **Pod age와 RESTARTS부터** 본다(85일째 0회가 결정적 단서였다).
- **provisioning은 시작 시 로드 + reload API 의존.** "ConfigMap은 맞는데 Grafana는 옛 상태"면 sidecar 로그의 **reload 응답 코드(401/500)** 를 먼저 본다. 401이면 admin 자격증명, 500이면 datasource.yaml/DB 충돌.
- **persistence는 GitOps 드리프트의 뿌리가 될 수 있다.** datasource·대시보드·admin을 전부 코드로 관리한다면 Grafana는 **stateless**가 정합적이다. persistence가 보존하는 "옛 상태"는 자산이 아니라 부채였다.
- **수동 생성물(UI 대시보드)은 코드와 충돌한다.** repo 밖 대시보드가 표준과 중복·드리프트를 일으켰다. 코드 관리 대시보드로 일원화.
- 후속: admin 비번처럼 `values` 평문이 실제 운영값과 어긋나는 다른 컴포넌트가 없는지 점검. Loki↔Tempo provisioning 상호참조는 stateless에서 문제없음을 확인(Grafana는 `datasourceUid`를 검증 없이 저장).

## 참고

- PR #616(대시보드 일원화), #620(admin SealedSecret), #623(persistence 비활성화)
- 이슈 #615, #619, #622
- 관련: [ELOG-014](ELOG-014-slo-dashboard-no-data), [ELOG-015](ELOG-015-tempo-oom-crashloop), [ELOG-017](ELOG-017-argocd-self-managed-gitops)
