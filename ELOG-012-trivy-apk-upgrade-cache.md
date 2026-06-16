# ELOG-012: Trivy 스캔이 stale한 apk upgrade 레이어 캐시로 반복 실패

| 항목 | 내용 |
|------|------|
| 분류 | 🔧 트러블슈팅 |
| 날짜 | 2026-06-16 |
| 영역 | Infra (CI/CD) |
| 관련 이슈/PR | #507, #508 (선행 #493/#494) |
| 상태 | 해결 |

## 1. 상황 (Before)

FE 머지 후 **FE CD의 Trivy 이미지 스캔이 실패**했다(`ghcr.io/wcorn/orino/fe`). alpine 패키지 HIGH CVE:

- `CVE-2026-45447` (openssl/libssl3/libcrypto3, Heap UAF) — installed `3.5.6-r0`, fixed `3.5.7-r0`
- `CVE-2026-6732` (libxml2) — `2.13.9-r0` → `2.13.9-r1`

혼란스러운 점: **`fe/Dockerfile`엔 이미 `RUN apk update && apk upgrade --no-cache`가 있었다.** 그런데도 `3.5.6-r0`(미패치)가 남아 있었다. 앞서 BE(#494)는 `apk upgrade` 추가로 통과했는데 FE는 같은 라인이 있어도 실패.

## 2. 원인 분석

로컬에서 동일 이미지를 빌드해 비교했다:

- 일반 빌드: `alpine 3.23.4 → 3 HIGH` (openssl `3.5.6-r0` 잔존)
- **`docker build --no-cache --pull`: `0 vulnerabilities`** ✅

즉 `apk upgrade` 자체는 정상 동작한다. 문제는 **CD가 `cache-from/to: type=gha`로 Docker 레이어를 캐시**한다는 것. `RUN apk upgrade` 레이어가 **패치(3.5.7-r0) 공개 전에 캐시**되어, 이후 빌드가 stale 레이어를 그대로 재사용했다. 레이어 캐시 키는 `FROM` 다이제스트와 명령 텍스트로만 결정되므로, 새 CVE가 공개돼도 캐시는 갱신되지 않는다.

BE(#494)가 통과했던 건 운: 그때 `apk upgrade` 라인을 **새로 추가**해 캐시 미스가 났을 뿐, 다음 빌드부터는 동일하게 stale해진다(잠재 버그).

## 3. 조치

`apk upgrade` 레이어를 **빌드마다 무효화**하도록 cache-busting 도입:

- `fe/Dockerfile`·`be/Dockerfile`: `ARG CACHEBUST`를 RUN에서 **참조**(`RUN echo "cachebust ${CACHEBUST}" && apk ... upgrade`). BuildKit은 ARG가 RUN에서 쓰일 때만 캐시를 무효화한다.
- `fe-cd`·`be-cd`·`be-ci` 워크플로우의 `build-push-action`에 `build-args: CACHEBUST=${{ github.sha }}`.

핵심: github.sha는 커밋마다 바뀌므로 apk 레이어는 매번 재실행되지만, **npm/gradle builder 스테이지 레이어는 영향받지 않아 빌드 캐시는 유지**된다.

## 4. 결과 (After)

- CACHEBUST를 바꿔 두 번 빌드 → apk 레이어만 재빌드되고 npm builder 레이어는 `CACHED` 유지 확인
- CACHEBUST 빌드 FE 이미지 Trivy(CRITICAL,HIGH): **alpine 0 vulnerabilities**
- #508 CI green, 머지 후 FE CD 정상 배포

## 5. 교훈 / 후속

- **`apk upgrade`(또는 OS 보안 패치)는 반드시 캐시 무효화와 함께.** gha/registry 레이어 캐시를 쓰면 패치 레이어가 stale해져 Trivy가 "고친 줄 알았는데 또 깨지는" 형태로 재발한다.
- 보안 스캔이 "코드 변경 없이" 깨지면 베이스 이미지/캐시를 의심한다. 로컬 `--no-cache --pull` 빌드로 빠르게 가설 검증.
- upstream(temurin/nginx alpine)이 패치 포함 이미지를 재빌드하면 apk upgrade 자체가 no-op이 되지만, 그 시점은 통제 불가하므로 cache-bust로 항상 최신 패치를 흡수한다.

## 참고

- PR #508 (CACHEBUST), 선행 #494 (apk upgrade 도입)
