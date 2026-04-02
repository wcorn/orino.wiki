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

```
외부 (인터넷)
    ↓
Cloudflare Tunnel (cloudflared)
    ↓
Istio Ingress Gateway
    ↓
Istio VirtualService
    ├→ {domain}     → FE Service (port 80)
    └→ api.{domain} → BE Service (port 8080)
    ↓
Pod (Istio sidecar 자동 주입)
```

- 외부 트래픽은 Cloudflare Tunnel을 통해 클러스터로 진입한다 (LoadBalancer 미사용)
- Istio Gateway가 호스트 기반 라우팅을 수행한다
- orino 네임스페이스에 `istio-injection: enabled` 라벨로 sidecar 자동 주입

## 6. CI/CD 파이프라인

### CI (Pull Request)

```
PR (be/** 또는 fe/** 변경)
    ↓
GitHub Actions
    ├── BE: gradlew build (컴파일 + 테스트)
    ├── FE: lint → build
    └── Infra: yamllint → helm lint → kubeconform
```

### CD (Push to main)

```
main 머지
    ↓
GitHub Actions: Docker 이미지 빌드 → GHCR push (SHA + latest 태그)
    ↓
ArgoCD Image Updater: GHCR에서 새 이미지 감지
    ↓
이미지 digest를 Git에 커밋
    ↓
ArgoCD: Git 변경 감지 → 클러스터 동기화
    ↓
Rolling Update (health probe 기반)
```

### 이미지 업데이트 전략

- `updateStrategy: digest` — latest 태그의 SHA256 digest 변경을 추적
- Image Updater가 감지 후 Helm values의 image.tag를 자동 업데이트

## 7. 시크릿 관리

```
평문 Secret → kubeseal로 암호화 → SealedSecret YAML → Git 커밋
    ↓
ArgoCD 동기화 → Sealed Secrets Controller → Secret 복호화 → Pod에 주입
```

- SealedSecret은 클러스터의 공개키로 암호화되어 Git에 안전하게 저장
- 시크릿이 필요한 Chart는 `templates/sealedsecret.yaml`에 암호화된 데이터를 정의
- 평문 `.env`, `Secret` YAML은 절대 Git에 커밋하지 않는다

## 8. 스토리지

- 분산 블록 스토리지(Longhorn)를 기본 StorageClass로 사용
- PersistentVolumeClaim으로 영구 데이터 관리 (DB 등)
- 캐시(Redis)는 영구 스토리지 없이 인메모리 운영

## 9. 로컬 개발 환경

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

## 10. 새 컴포넌트 추가 가이드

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

## 11. 선택 근거

| 결정 | 대안 | 선택 이유 |
|------|------|----------|
| ArgoCD + GitOps | Flux, Jenkins CD | App of Apps 패턴으로 선언적 관리, UI 제공, 커뮤니티 성숙 |
| Wrapper Chart | 직접 manifest 작성 | upstream 업데이트 추적 용이, values.yaml만 관리 |
| Sealed Secrets | External Secrets, Vault | 외부 시크릿 서비스 불필요, Git만으로 완결 |
| Cloudflare Tunnel | LoadBalancer, NodePort | 고정 IP 불필요, DDoS 방어, SSL 자동 관리 |
| Istio | Nginx Ingress, Traefik | 서비스 메시 (mTLS, 트래픽 관리), Gateway API 지원 |
| Longhorn | local-path, NFS | 분산 복제로 노드 장애 대응, 스냅샷/백업 |
| Image Updater + digest | tag 기반 업데이트 | 동일 태그의 이미지 변경 감지 가능, 이미지 무결성 보장 |
