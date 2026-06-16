# ELOG-013: BE CI 병렬화로 PR 빌드 시간 ~40% 단축

| 항목 | 내용 |
|------|------|
| 분류 | ⚡ 성능 개선 |
| 날짜 | 2026-06-16 |
| 영역 | Infra (CI) |
| 관련 이슈/PR | #511, #512 |
| 상태 | 해결 |

## 1. 상황 (Before)

BE CI(`be-ci.yml`)가 **한 잡에서 순차로** 빌드+테스트 → 이미지 빌드 → Trivy를 돌려 PR 피드백이 느렸다. 실측(스텝별):

| 스텝 | 시간 |
|------|------|
| Build and Test (`./gradlew build`) | **203s** |
| Build image for scan (Docker, builder가 소스 자체 컴파일) | **129s** |
| Scan image with Trivy | 24s |
| **합계(순차)** | **~377s (6m17s)** |

## 2. 원인 분석

`Build and Test`(gradle 컴파일+테스트+checkstyle)와 `Build image for scan`(Dockerfile builder 스테이지가 `./gradlew build -x test`로 **소스를 자체 컴파일**)은 **서로의 산출물에 의존하지 않는다.** 그런데 한 잡에 묶여 순차 실행되어 wall-clock이 두 작업의 합이 됐다. 이미지 빌드는 테스트 통과를 기다릴 이유가 없고, 그 반대도 마찬가지다.

## 3. 조치

`be-ci.yml`을 **독립적인 두 잡으로 분리**해 병렬 실행:

- `test`: JDK/Gradle 셋업 + `./gradlew build`
- `image-scan`: Docker Buildx + 이미지 빌드 + Trivy

gha 캐시 `scope=be`는 그대로 유지 → BE CD가 이 캐시를 재사용해 계속 빠르게 빌드. (각 잡은 필요한 셋업만 — test는 JDK, image-scan은 Buildx.)

## 4. 결과 (After)

두 잡이 병렬로 돌아 wall-clock = 두 작업의 합이 아니라 **더 느린 쪽**이 된다.

| | Before | After |
|---|---|---|
| BE CI wall-clock | ~377s (6m17s) | **~229s (3m49s)** |

실측(병렬): `test` 3m49s ∥ `image-scan` 1m47s → 전체 **~3m49s**. 약 **40% 단축**.

## 5. 교훈 / 후속

- CI에서 **서로 의존하지 않는 단계는 잡으로 분리**하면 wall-clock이 합 → 최댓값으로 줄어든다.
- BE는 "이중 컴파일"(test 잡 + Docker builder 각각 컴파일)이 남아 있다. 미리 빌드한 jar를 Docker에 넘기면 한 번으로 줄지만, **Dockerfile이 독립 빌드 불가가 되고 잡 의존성이 생겨 다시 순차**가 된다 → 병렬 유지가 더 낫다고 판단(보류).
- FE CI(~66s)는 이미 빠르고, 분리 시 `npm ci`(15s)가 잡마다 중복돼 오히려 손해라 변경 없음. CD(scan→push)는 본질적 순차 + CI 캐시 재사용으로 이미 빠름.

## 참고

- PR #512
