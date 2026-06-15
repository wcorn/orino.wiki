# ELOG-010: sealed-secrets helm repo 이전으로 Infra CI 전면 실패

| 항목 | 내용 |
|------|------|
| 분류 | 🔧 트러블슈팅 |
| 날짜 | 2026-06-15 |
| 영역 | Infra |
| 관련 이슈/PR | #492 |
| 상태 | 해결 |

## 1. 상황 (Before)

모든 인프라 PR의 CI(`helm-lint`, `kubeconform`)가 "Add Helm repositories" 단계에서 실패. 특정 PR 문제가 아니라 전체.

## 2. 원인 분석

`helm repo add bitnami-labs https://bitnami-labs.github.io/sealed-secrets` → **404**. sealed-secrets 차트가 `bitnami-labs.github.io` → **`bitnami.github.io`** 로 이전됨(구 URL의 index.yaml 사라짐). `bash -e`라 repo-add 한 줄 실패가 스텝 전체를 죽임.

## 3. 조치

- `infra-ci.yml`(양쪽 잡)·`infra/helm/sealed-secrets/Chart.yaml`의 repo URL을 `https://bitnami.github.io/sealed-secrets`로 교정.
- 제거된 cloudflare repo 삭제 + tailscale repo 추가.
- 깨끗한 venv로 sealed-secrets·tailscale-operator dep build + lint 통과 재현.

## 4. 결과 (After)

CI 3개 체크 모두 pass. 모든 인프라 PR 정상화.

## 5. 교훈 / 후속

- 외부 helm repo가 사라지면 CI repo-add가 전면 실패 — upstream 차트의 hosting 이전을 주기적으로 점검.
- CI repo-add를 개별 `|| true`로 감싸 한 줄 실패가 전체를 죽이지 않게 하는 것도 고려.

## 참고

- 관련: [CICD-Pipeline](CICD-Pipeline)
