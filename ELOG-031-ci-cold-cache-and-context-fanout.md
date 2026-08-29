# ELOG-031: CI 9분 — 한 번도 채워진 적 없는 캐시와, 조합이 낳은 컨텍스트 6벌

| 항목 | 내용 |
|------|------|
| 분류 | ⚡ 성능 개선 |
| 날짜 | 2026-08-29 |
| 영역 | Infra (CI) / BE / FE |
| 관련 이슈/PR | #1282, #1283, #1284, #1286, #1287, #1289 |
| 상태 | 해결 |

## 1. 상황 (Before)

PR 피드백이 느렸다. [ELOG-013](ELOG-013-be-ci-parallel-jobs)에서 `test`와 `image-scan`을 갈라
병렬로 만들어 둔 상태였고, 그 뒤로 기능이 쌓이며 `test` 잡이 다시 wall-clock을 독차지했다.

BE CI 실측(런 33238375256, **9분07초**). `image-scan`은 2분32초라 병렬로 묻힌다.

| 구간 | 시간 | 비중 |
|---|---|---|
| Gradle 배포판 다운로드 + 데몬 기동 + 의존성 해석 | 37s | 7% |
| compile + checkstyle + bootJar | 66s | 12% |
| `:orino-app-api:test` | 401s | 73% |
| 나머지 모듈 test + jacoco 리포트 | 42s | 8% |

FE CI는 잡이 하나뿐이라 전부 줄을 섰다(런 33236949294, **7분18초**) — vitest 2m42s,
Playwright 브라우저 설치 42s, E2E 2m40s.

## 2. 원인 분석

### (1) Gradle 캐시가 한 번도 채워진 적이 없다

로그 두 줄이 전부였다.

```
cache-read-only: true
Gradle User Home cache not found. Will initialize empty.
```

`gradle/actions/setup-gradle`은 **기본 브랜치에서만** 캐시를 쓴다(PR 실행은 read-only).
그런데 main에서 Gradle이 도는 워크플로우가 하나도 없었다 — `be-ci.yml`은 `pull_request`
전용이고, `be-cd.yml`은 Gradle을 안 쓰고 Docker builder 스테이지 안에서 빌드한다.
읽을 캐시를 쓰는 사람이 아무도 없었으니, 모든 PR이 gradle 배포판부터 전 의존성을 새로 받았다.

### (2) 테스트가 단일 포크

`maxParallelForks`를 선언한 적이 없어 1363개가 JVM 하나에서 순차로 돌았다.
[ELOG-028](ELOG-028-test-jvm-heap-undeclared)의 힙과 같은 계열 — 선언한 적 없는 기본값이
그대로 굳어 있었다.

### (3) jacoco가 CI에서 도는데 읽는 곳이 없다

`.github/` 전체에 codecov도 sonar도 리포트 업로드도 없다. 전 클래스 계측 비용만 냈다.

### (4) 스프링 컨텍스트마다 Redis 컨테이너가 따로 떴다

테스트를 돌리며 `docker ps`를 샘플링하니 redis 컨테이너가 **포크당 아홉 개**까지 쌓였다.
`TestRedisConfig`가 `RedisContainer`를 `@Bean`으로 만들고 있었고, 컨텍스트마다 새 인스턴스가
생겼기 때문이다. MySQL은 `jdbc:tc:mysql:8.4.4:///toy` URL이라 이미 JVM당 하나를 공유하고
있었는데 **Redis만 그 혜택 밖**에 있었다.

### (5) 컨텍스트 조합이 여섯 갈래

(4)의 숫자가 곧 컨텍스트 수라는 뜻이었다. `org.springframework.test.context.cache`를 TRACE로
켜서 `MergedContextConfiguration` 키를 세니 정확히 여섯 벌이었다.

| 클래스 수 | 설정 |
|---|---|
| 67 | `Import[TestRedisConfig]` |
| 60 | `Import[StubExternalsConfig, TestRedisConfig]` |
| 36 | `Import[TestRedisConfig, FixedClockConfig]` |
| 30 | `Import[StubExternalsConfig, TestRedisConfig, FixedClockConfig]` |
| 1 | `Import[TestRedisConfig, PreRolloverClockConfig]` |
| 1 | `Import[TestRedisConfig]` + `properties(management.server.port=)` |

`StubExternalsConfig`의 javadoc은 이미 "안 쓰는 스텁은 아무 일도 하지 않는다"고 적어 놓았다.
그렇다면 넣고 빼며 조합을 만들 이유가 애초에 없었다. 시각도 마찬가지다 —
`FixedClockConfig`와 `PreRolloverClockConfig`는 둘 다 `Clock.fixed(...)`를 `@Primary`로 얹을
뿐이고 다른 건 못박은 시각 하나인데, 그 값 하나 때문에 컨텍스트가 갈렸다.

## 3. 조치

**BE (#1283)**

- main push에 `be-gradle-cache.yml`을 새로 두어 PR이 읽을 캐시를 채운다
  (`testClasses checkstyleMain checkstyleTest`, 2분18초). `org.gradle.caching`도 켜서
  컴파일·checkstyle 산출물까지 캐시에 남긴다
- `maxParallelForks = max(1, cpu/2)` — 러너(4 vCPU)에서 2포크
- jacoco를 `-Pcoverage` opt-in으로. CI 기본 경로에서 뺀다
- `RedisContainer`를 `static final`로 JVM당 하나 공유. 안전한 이유를 바이트코드로 확인했다 —
  `GenericContainer.start()`는 `containerId != null`이면 즉시 반환하고,
  `TestcontainersLifecycleBeanFactoryPostProcessor`가 `Startable` 빈의 추론된 destroy
  메서드를 지우므로 먼저 닫히는 컨텍스트가 뒤 컨텍스트의 Redis를 멈추지 않는다
- `test` 잡을 `build` → `check`(bootJar는 `image-scan`이 어차피 만든다), CI에서 ryuk 비활성

**BE 컨텍스트 (#1289)**

- `StubExternalsConfig`를 `@IntegrationTest`에 접어 넣고 개별 `@Import` 19건 제거
- 고정 시계를 설정이 아니라 **값**으로. `TestClock`(못박았다 풀 수 있는 `Clock`) 하나를 기본
  컨텍스트에 두고 `@FixedClock`으로 시각만 지정한다. 애너테이션이라 컨텍스트를 가르지 않는다.
  `withZone()`이 돌려주는 뷰는 못박은 시각을 **공유**한다 — 프로덕션이
  `LocalDate.now(clock.withZone(zone))` 꼴로 쓰는 자리가 여섯 군데라, 뷰가 값을 복사해 가면
  만든 뒤의 변경을 놓친다
- `ApiTestSupport`가 매 테스트 전에 시계를 되돌린다. 컨텍스트가 한 벌이면 시계도 하나다
- `FixedClockConfig`·`PreRolloverClockConfig` 삭제, 못박는 시각은 `TestInstants` 상수로.
  [ELOG-025](ELOG-025-study-day-test-helper-drift)가 남긴 롤오버 창은
  `@FixedClock(TestInstants.PRE_ROLLOVER_NOW)`로 그대로 지킨다

**FE (#1286)**

- 잡을 `unit`(format·lint·vitest·build)과 `e2e`로 분리해 병렬화
- Playwright 브라우저를 **Playwright 버전**을 키로 캐시. 브라우저 바이너리는 그 버전에만
  달려 있어 의존성이 바뀌어도 재사용된다
- `paths`에 워크플로우 자신을 추가

## 4. 결과 (After)

**BE CI `test` 잡 — 9분07초 → 6분10초 (-33%)**

| 구간 | 이전 | #1283 직후(캐시 아직 콜드) | #1289 (캐시 워밍) |
|---|---|---|---|
| Gradle 기동 + 의존성 해석 | 37s | 44s | **21s** |
| compile + checkstyle | 66s | 77s | 58s |
| 테스트 전체 | 443s | 310s | **281s** |
| **합계** | **9m07s** | 7m23s | **6m10s** |

워밍이 실제로 붙은 것은 로그로 확인했다 — `Restored cache entry with key gradle-home-v1|...`,
`:orino-common:compileJava FROM-CACHE`, 그리고 `Downloading gradle-9.3.1-bin.zip` 줄의 소멸.

**FE CI — 7분18초 → 3분47초 (-48%)**. `unit` 3m47s / `e2e` 3m29s 병렬.

**컨테이너·컨텍스트**

| | 이전 | 이후 |
|---|---|---|
| redis 테스트컨테이너 | 컨텍스트당 1개 (포크당 9개) | 포크당 1개 |
| 고유 컨텍스트 설정 | 6벌 | **2벌** (187개 클래스가 한 벌 공유) |

로컬(8코어·4포크) `:orino-app-api:test`는 3m32s → 2m31s. 1363개 전부 통과.

## 5. 교훈 / 후속

- **"캐시를 켰다"와 "캐시가 있다"는 다르다.** `setup-gradle`은 기본 브랜치에서만 쓰는데
  그 브랜치에서 Gradle이 도는 워크플로우가 없었다. 설정은 처음부터 옳았고 **쓰는 사람이
  없었을 뿐**이다. 캐시를 의심할 땐 hit/miss가 아니라 "누가 언제 쓰는가"를 먼저 본다.
- **컨텍스트 수는 세는 방법이 있다.** 컨테이너를 컨텍스트당 띄우던 동안은 `docker ps`로
  셀 수 있었고, 그게 막힌 뒤에는 `org.springframework.test.context.cache`를 TRACE로 켜서
  `MergedContextConfiguration` 키를 셌다. 후자가 정확하다 —
  `DefaultContextCache`의 `size`는 포크당 4~6으로 찍혔지만 실제 고유 키는 2벌이었다.
  이 불일치는 아직 설명하지 못했고, **키를 센 쪽만 근거로 삼았다.**
- **테스트가 조합을 만들면 그만큼 컨텍스트가 생긴다.** `StubExternalsConfig`는 자기 javadoc에
  이미 답을 적어 놓고도(안 쓰면 아무 일도 안 한다) 조합의 축으로 쓰이고 있었다.
  값에 불과한 것(시각)은 설정이 아니라 값으로 다뤄야 한다.
- **CI 정의를 고친 PR에서 그 CI가 안 돈다.** `paths` 필터에 워크플로우 자신이 빠져 있어,
  FE CI를 통째로 갈아엎은 PR이 FE CI를 한 번도 돌리지 않고 머지될 뻔했다. 두 워크플로우
  모두 자기 경로를 추가했다.
- **larger runner는 이 레포에서 쓸 수 없다.** GitHub-hosted larger runner는 조직·엔터프라이즈
  전용이고 `wcorn/orino`는 개인 계정 소유다("public이면 무료"는 조직 소유 public 레포 얘기).
  대안으로 무료 ARM 러너를 재보니 `test` 잡이 **6m09s로 x64 7m23s보다 1분14초 빨랐지만**
  되돌렸다 — 배포 노드(note1)가 x86_64이고 ansible도 `linux-amd64`를 쓴다. 배포하지 않는
  아키텍처에서만 테스트가 도는 것은 1분과 바꿀 값이 아니다.
- 남은 것: 테스트 281초가 여전히 `test` 잡의 76%다. 포크가 2개뿐(러너 4 vCPU)이라
  컨텍스트 절감이 로컬(-61초)보다 작게(-29초) 나온다. self-hosted runner(note1은 16코어
  x86_64)가 이론상 가장 큰 레버지만, public 레포에서 fork PR이 노드에서 임의 코드를 실행할
  수 있어 채택하지 않았다.

## 참고

- [ELOG-013](ELOG-013-be-ci-parallel-jobs) — BE CI를 `test`/`image-scan` 두 잡으로 가른 앞선 조치
- [ELOG-028](ELOG-028-test-jvm-heap-undeclared) — 같은 계열(선언한 적 없는 테스트 JVM 기본값)
- [ELOG-025](ELOG-025-study-day-test-helper-drift) — 이번에 `@FixedClock`으로 옮긴 롤오버 창의 출처
- [CICD-Pipeline](CICD-Pipeline)
