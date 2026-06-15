# 인프라 아키텍처

Kubernetes GitOps 기반 인프라 구조를 정의한다. 모든 인프라 변경은 이 아키텍처를 따른다.

## 1. 설계 원칙

| 원칙 | 설명 |
|------|------|
| GitOps | 모든 인프라는 Git에 선언적으로 정의한다. `kubectl apply`, `helm install` 직접 실행 금지 |
| App of Apps | ArgoCD가 루트 Application을 통해 하위 Application을 관리한다 |
| Wrapper Chart | Helm Chart는 upstream chart를 `dependencies`로 감싸고 `values.yaml`로 커스터마이징한다 |
| Sealed Secrets | 시크릿은 암호화된 SealedSecret으로 Git에 커밋한다. 평문 Secret 커밋 금지 |

## 2. 디렉토리 구조

```
infra/
├── argocd/
│   ├── app-of-apps/
│   │   └── root-app.yaml               # 루트 Application (진입점)
│   ├── project/
│   │   └── project.yaml                 # AppProject (RBAC, 네임스페이스 제한)
│   └── applications/
│       └── {name}-app.yaml              # 개별 Application (Helm 참조)
│
└── helm/
    └── {name}/
        ├── Chart.yaml                   # dependencies로 upstream chart 참조
        ├── Chart.lock                   # dependency lock
        ├── values.yaml                  # 커스텀 설정
        └── templates/                   # 추가 리소스 (필요 시)
            └── {resource}.yaml
```

## 3. ArgoCD App of Apps 패턴

```
root-app (argocd/app-of-apps/)
  │
  │  infra/argocd/applications/ 디렉토리를 감시
  │
  ├── {name}-app.yaml  →  infra/helm/{name}/  (Helm Chart)
  ├── {name}-app.yaml  →  infra/helm/{name}/
  └── ...
```

### 루트 Application

- `infra/argocd/applications/` 경로를 source로 지정
- Auto Sync 활성화 (prune, selfHeal)
- 하위 Application YAML 추가만으로 새 컴포넌트 배포

### 개별 Application

각 Application은 하나의 Helm Chart를 참조한다.

```yaml
# infra/argocd/applications/{name}-app.yaml
spec:
  source:
    path: infra/helm/{name}
  destination:
    namespace: {target-namespace}
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

배포 순서가 필요한 경우 `sync-wave` 어노테이션으로 제어한다.

### AppProject

- 허용된 source repository와 destination namespace를 제한
- 새 네임스페이스가 필요하면 project.yaml에 추가

## 4. Helm Chart 구조

### Wrapper Chart (외부 의존성이 있는 경우)

upstream chart를 dependency로 감싸고 values.yaml로 설정을 오버라이드한다.

```yaml
# Chart.yaml
dependencies:
  - name: {upstream-chart}
    version: {version}
    repository: {helm-repo-url}
```

```yaml
# values.yaml
{upstream-chart}:
  {설정 키}: {값}
```

### Custom Chart (자체 리소스인 경우)

BE, FE, MySQL, Redis 등 직접 작성하는 Chart는 templates/에 리소스를 정의한다.

```
helm/{name}/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml 또는 statefulset.yaml
    ├── service.yaml
    └── sealedsecret.yaml (필요 시)
```

## 5. 네트워크 구조

### 외부 트래픽 (집 회선 직결)

```
외부 (인터넷)
    ↓   Route53  (orino.dev + *.orino.dev wildcard A → 집 공인 IP)
공유기 443 포워딩
    ↓
MetalLB(L2) VIP 192.168.0.240
    ↓
Istio Gateway (443 HTTPS, cert-manager wildcard TLS 종단)
    ↓   Istio VirtualService (호스트 기반)
    ├→ orino.dev           → FE (80)
    ├→ api.orino.dev       → BE (8080)
    ├→ img.orino.dev       → MinIO (9000)
    └→ telemetry.orino.dev → Alloy (Faro)
    ↓
Pod (Istio sidecar 자동 주입)
```

- **Cloudflare를 제거하고 집 회선 직결로 전환** — 무료 CF anycast의 LAX(미국) 라우팅 지연 해소. TTFB 872ms → 12~26ms ([ELOG-009](ELOG-009-cloudflare-lax-direct)).
- 가비아 도메인의 **NS를 Route53로 위임**, **wildcard** A레코드/인증서 → 새 서브도메인은 VirtualService만 추가.
- **MetalLB(L2)**가 LAN VIP 할당(공유기 443 포워딩 대상), **cert-manager + Let's Encrypt(Route53 DNS-01)**가 wildcard TLS 자동 발급/갱신.
- 동적 공인 IP는 정적 A레코드 + 변경 시 수동 갱신(단일 사용자, DDNS 보류).
- orino 네임스페이스에 `istio-injection: enabled` 라벨로 sidecar 자동 주입.

### 원격 운영 접근 (Tailscale)

- **Tailscale operator + API server proxy**로 맥에서 `kubectl`을 안전하게 — **공개 노출 없이**(데이터 P2P, 컨트롤 플레인만 Tailscale 클라우드). 신원 기반 RBAC.
- **subnet router(Connector)**가 `192.168.0.0/24`를 tailnet에 광고 → CI 러너/원격 클라이언트가 노드 LAN에 접근(**노드 호스트 설치 0**). Ansible CI/CD가 이 경로를 사용.

## 6. CI/CD 파이프라인

```
PR → CI (빌드/테스트/린트) → 머지 → CD (이미지 빌드 → GHCR)
    → Image Updater (digest 감지 → Git 커밋) → ArgoCD (클러스터 동기화)
```

- 앱(BE/FE): 이미지 빌드 → GHCR → Image Updater → ArgoCD.
- **인프라(Terraform/Ansible)도 CI/CD 자동화** — PR=plan/lint, main 머지=apply. Terraform은 AWS **OIDC**(정적 키 없음), Ansible은 **Tailscale subnet router 경유**로 노드 적용.

상세: [CI/CD 파이프라인](CICD-Pipeline)

## 7. 관측성 스택

Loki(로그) · Thanos(메트릭) · Tempo(트레이스) · Alloy(수집) · Grafana(조회) + S3 장기저장으로 구성된 self-hosted LGTM 스택을 운영한다.

상세: [관측성 (Observability)](Observability)

## 8. 시크릿 관리

```
평문 Secret → kubeseal로 암호화 → SealedSecret YAML → Git 커밋
    ↓
ArgoCD 동기화 → Sealed Secrets Controller → Secret 복호화 → Pod에 주입
```

- SealedSecret은 클러스터의 공개키로 암호화되어 Git에 안전하게 저장
- 시크릿이 필요한 Chart는 `templates/sealedsecret.yaml`에 암호화된 데이터를 정의
- 평문 `.env`, `Secret` YAML은 절대 Git에 커밋하지 않는다

## 9. 스토리지

- 분산 블록 스토리지(Longhorn)를 기본 StorageClass로 사용
- PersistentVolumeClaim으로 영구 데이터 관리 (DB 등)
- 캐시(Redis)는 영구 스토리지 없이 인메모리 운영

## 10. 로컬 개발 환경

```yaml
# docker-compose.yml
services:
  mysql:    # 운영과 동일 버전
  redis:    # 운영과 동일 버전
  be:       # Dockerfile.dev (bootRun)
```

- 운영 환경과 동일한 DB/캐시 버전 사용
- BE는 `Dockerfile.dev`로 핫 리로드 개발
- FE는 로컬 `npm run dev`로 개발 (Vite 프록시 → BE 컨테이너)

## 11. 새 컴포넌트 추가 가이드

### 외부 Helm Chart 추가 시

1. `infra/helm/{name}/Chart.yaml` — dependency에 upstream chart 등록
2. `infra/helm/{name}/values.yaml` — 커스텀 설정
3. `helm dependency build` 로 Chart.lock 생성
4. `infra/argocd/applications/{name}-app.yaml` — Application 리소스 생성
5. 새 네임스페이스가 필요하면 `infra/argocd/project/project.yaml`에 추가

### 자체 애플리케이션 추가 시

1. `infra/helm/{name}/` — Chart.yaml + values.yaml + templates/ 작성
2. `infra/argocd/applications/{name}-app.yaml` — Application 리소스 생성
3. `.github/workflows/{name}-cd.yml` — 이미지 빌드/푸시 워크플로우 생성
4. ArgoCD Image Updater에 이미지 감시 대상 추가

## 12. 선택 근거

| 결정 | 대안 | 선택 이유 |
|------|------|----------|
| ArgoCD + GitOps | Flux, Jenkins CD | App of Apps 패턴으로 선언적 관리, UI 제공, 커뮤니티 성숙 |
| Wrapper Chart | 직접 manifest 작성 | upstream 업데이트 추적 용이, values.yaml만 관리 |
| Sealed Secrets | External Secrets, Vault | 외부 시크릿 서비스 불필요, Git만으로 완결 |
| 집 회선 직결 (Route53 + MetalLB + cert-manager) | Cloudflare Tunnel | 무료 CF anycast의 LAX 라우팅 지연 제거(872ms→~20ms), 비용↓. DDoS 방어는 상실하나 개인 프로젝트라 허용 |
| Tailscale operator (원격 kubectl) | API 공개 노출, 정적 kubeconfig | 공개 노출 없이(P2P) 신원 기반 접근. self-hosted(Headscale)는 단일노드 운영부담↑ |
| Ansible (노드 IaC) | 수동 노드 설정 | 노드 OS(sysctl 등)를 코드로, idempotent, 새 노드 재현 |
| Istio | Nginx Ingress, Traefik | 서비스 메시 (mTLS, 트래픽 관리), Gateway API 지원 |
| Longhorn | local-path, NFS | 분산 복제로 노드 장애 대응, 스냅샷/백업 |
| Image Updater + digest | tag 기반 업데이트 | 동일 태그의 이미지 변경 감지 가능, 이미지 무결성 보장 |
