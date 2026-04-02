# CI/CD 파이프라인

GitHub Actions 기반 CI/CD 구조를 정의한다.

## 1. 전체 흐름

```
PR 생성 (feature → main)
    ↓
CI: 빌드 + 테스트 + 린트
    ↓
코드 리뷰 → 머지
    ↓
CD: Docker 이미지 빌드 → GHCR 푸시
    ↓
ArgoCD Image Updater: 새 이미지 감지 → digest 커밋
    ↓
ArgoCD: Git 변경 감지 → 클러스터 동기화 → Rolling Update
```

## 2. CI (Pull Request)

PR이 main 브랜치로 열릴 때 변경된 경로에 따라 실행된다.

| 워크플로우 | 트리거 경로 | 실행 내용 |
|-----------|-----------|----------|
| BE CI | `be/**` | `./gradlew build` (컴파일 + 테스트) |
| FE CI | `fe/**` | `npm ci` → `npm run lint` → `npm run build` |
| Infra CI | `infra/**` | yamllint → helm lint → kubeconform |

### BE CI

- JDK 25 (Temurin) + Gradle 설정
- `./gradlew build`가 컴파일, 테스트, JAR 패키징을 모두 수행
- TestContainers 테스트는 GitHub Actions의 Docker 환경에서 자동 실행

### FE CI

- Node.js 22 + npm 캐싱
- lint: ESLint로 코드 품질 검사
- build: TypeScript 타입 체크 (`tsc -b`) + Vite 번들링

### Infra CI

3개 잡이 병렬로 실행된다.

| 잡 | 도구 | 역할 |
|----|------|------|
| yaml-lint | yamllint | YAML 문법/포맷 검사 |
| helm-lint | helm lint | Chart 구조/값 검증 |
| kubeconform | kubeconform | 생성된 K8s 매니페스트의 스키마 검증 |

- helm-lint와 kubeconform은 upstream dependency를 build한 후 실행
- kubeconform은 자체 템플릿 Chart(be, fe, mysql, redis)만 대상으로 검증

## 3. CD (Push to main)

main 브랜치에 머지되면 변경된 경로에 따라 실행된다.

| 워크플로우 | 트리거 경로 | 실행 내용 |
|-----------|-----------|----------|
| BE CD | `be/**` | Docker 이미지 빌드 → GHCR 푸시 |
| FE CD | `fe/**` | Docker 이미지 빌드 → GHCR 푸시 |

### 이미지 빌드 및 푸시

```
1. GHCR 로그인 (GITHUB_TOKEN)
2. 메타데이터 추출 (태그 생성)
3. Docker 빌드 + 푸시
```

### 이미지 태깅 전략

| 태그 | 형식 | 용도 |
|------|------|------|
| SHA | `{커밋 해시}` | 특정 커밋 추적, 롤백 시 사용 |
| latest | `latest` | Image Updater가 감시하는 태그 |

모든 이미지는 `ghcr.io/{owner}/{repo}/{be|fe}` 경로에 저장된다.

### 자동 배포 (Image Updater → ArgoCD)

```
GHCR에 latest 태그로 새 이미지 푸시
    ↓
ArgoCD Image Updater: latest 태그의 digest 변경 감지
    ↓
Helm values의 image.tag를 새 digest로 업데이트 → Git 커밋
    ↓
ArgoCD: Git 변경 감지 → Helm template 렌더링 → 클러스터 동기화
    ↓
Deployment Rolling Update (health probe 기반)
```

- `updateStrategy: digest` — 동일 태그(latest)의 SHA256 변경을 추적
- 이미지 내용이 변경되지 않으면 배포가 발생하지 않음

## 4. 롤백

### 이미지 롤백

ArgoCD에서 이전 sync revision으로 롤백하거나, Image Updater가 커밋한 digest를 이전 값으로 되돌린다.

### 인프라 롤백

Git에서 해당 커밋을 revert하면 ArgoCD가 자동으로 이전 상태로 동기화한다.

## 5. 워크플로우 추가 가이드

새 애플리케이션의 CI/CD 워크플로우를 추가할 때:

### CI 워크플로우

```yaml
on:
  pull_request:
    branches: [ main ]
    paths:
      - '{app}/**'
```

### CD 워크플로우

```yaml
on:
  push:
    branches: [ main ]
    paths:
      - '{app}/**'
```

- 이미지 이름: `ghcr.io/{owner}/{repo}/{app}`
- 태그: SHA + latest
- Dockerfile: `{app}/Dockerfile`
- Image Updater에 감시 대상 등록 필요
