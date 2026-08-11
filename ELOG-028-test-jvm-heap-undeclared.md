# ELOG-028: 테스트 하나를 더했더니 CI가 죽었다 (테스트 JVM 한계를 선언한 적이 없음)

| 항목 | 내용 |
|------|------|
| 분류 | 🔧 트러블슈팅 |
| 날짜 | 2026-08-11 |
| 영역 | BE / CI |
| 관련 이슈/PR | PR #1195, 이슈 #1160 |
| 상태 | 해결 |

## 1. 상황 (Before)

캐시 설계를 고정하는 **통합 테스트 한 개**를 더한 PR(#1195)에서 BE CI가 깨졌다. 테스트 코드만 스물몇 줄 추가한 PR이다.

```
SecurityConfigTest > /v3/api-docs 경로는 인증 없이 접근할 수 있다 FAILED
    jakarta.servlet.ServletException at SecurityConfigTest.java:55
        Caused by: java.lang.OutOfMemoryError at Class.java:-2

1042 tests completed, 1 failed, 1 skipped

> Test process encountered an unexpected problem.
   > Could not complete execution for Gradle Test Executor 2.
```

깨진 것은 **내가 건드리지 않은 `SecurityConfigTest`**였고, 실패 원인은 단언 실패가 아니라 **테스트 JVM이 죽은 것**이었다. `Class.java:-2`는 `Class.forName0` — 클래스를 로딩하다 메모리를 못 얻었다는 뜻이다. Gradle 로그에는 OOM의 상세 메시지(`Java heap space` / `Metaspace`)가 **남지 않았다.**

로컬에서는 같은 명령이 통과했다.

```
$ ./gradlew build
BUILD SUCCESSFUL in 5m 29s
```

## 2. 원인 분석

### 2.1 "main이 초록이니 내 탓이 아니다"는 틀린 추론이었다

먼저 main의 최근 실행을 봤다. 전부 초록이다.

```
success  BE CD  feat : 할당량에 걸려도 앱이 죽지 않는다 (#1194)
success  BE CD  feat : 유료 외부 API 호출을 메트릭으로 본다 (#1193)
```

**그런데 `be-cd.yml`은 테스트를 돌리지 않는다.** 이미지를 빌드해 푸시하고 Trivy로 스캔할 뿐이다. 테스트가 도는 곳은 **PR에서만 도는 `be-ci.yml`의 `test` 잡** 하나다.

즉 **main의 초록은 "테스트가 통과했다"는 뜻이 아니었다.** 워크플로가 경로별로 갈려 있으면(BE CI / BE CD / FE CI / …) "어느 초록이 무엇을 보증하는가"를 확인하지 않고는 아무것도 배제할 수 없다.

실제 근거는 CD가 아니라 **BE CI 이력**에 있었다.

| 결과 | PR |
|---|---|
| **failure** | test : 다른 여행이 같은 두 장소를 이어도 새로 부르지 않는다 ← 이번 |
| success | feat : 할당량에 걸려도 앱이 죽지 않는다 (#1194) |
| success | feat : 유료 외부 API 호출을 메트릭으로 본다 (#1193) |
| success | fix : 이미 숙소에 있으면 숙소 이동 행을 만들지 않는다 (#1192) |
| success | (그 아래로 12건 연속 초록) |

**이번이 BE CI의 첫 실패다.** 직전 PR까지는 통과했고, 테스트 하나를 더하자 죽었다. 내 테스트가 넘긴 것이 맞다 — 다만 그건 **넘어갈 자리에 서 있었기 때문**이다.

### 2.2 오답 후보를 먼저 끊었다 — 컨텍스트 폭증이 아니다

이 리포에는 전례가 있다. 스텁 설정 조합마다 스프링 컨텍스트가 새로 떠서 커넥션이 마르고 메모리가 터진 적이 있고, 그때 `StubExternalsConfig` 하나로 합쳐 막았다. 증상이 같아 보여 먼저 의심했다.

세어 보니 아니었다.

```
$ grep -rh "@Import(" be/orino-app-api/src/test/java | sort | uniq -c
  12 @Import(FixedClockConfig.class)
   8 @Import(StubExternalsConfig.class)
   2 @Import(TestRedisConfig.class)
   1 @Import(PreRolloverClockConfig.class)
```

컨텍스트를 가르는 축이 **5종**(기본 + 위 4개)뿐이다. 스프링 테스트 컨텍스트 캐시 상한은 32라 근처도 가지 않는다. **예전의 그 함정은 이미 막혀 있었고, 이번 것은 다른 문제였다.**

### 2.3 진짜 원인 — 한계를 선언한 적이 없다

`be/build.gradle`의 테스트 설정은 이랬다.

```groovy
tasks.withType(Test).configureEach {
    useJUnitPlatform()
    finalizedBy jacocoTestReport
}
```

**메모리에 대한 언급이 한 줄도 없다.** 그러면 Gradle의 `Test` 기본값인 **힙 512m**으로 돈다. 그 512m 안에서 스프링 컨텍스트 다섯 벌이 캐시되고, jacoco가 전 클래스를 계측해 클래스 데이터까지 부풀린다.

여기서 중요한 건 512m이라는 숫자 자체가 아니다. **512m을 강제해 로컬에서 전량 재실행하면 통과한다.**

```
$ ./gradlew :orino-app-api:test --rerun-tasks -PtestHeap=512m
BUILD SUCCESSFUL in 4m 22s
```

같은 상한인데 한쪽은 살고 한쪽은 죽는다. 즉 스위트는 **선언된 한계가 아니라 "지금 이 기계에 남은 램"에 기대어** 돌고 있었다. 러너는 Gradle 데몬 + 테스트 JVM + TestContainers의 MySQL 8.4.4 + Redis를 한 상자에서 돌리므로 여유가 노트북과 다르다. 그 차이만큼이 마진이었고, 테스트 하나가 그 마진을 먹었다.

**어느 영역이 먼저 말랐는지는 끝내 특정하지 못했다.** Gradle이 OOM 상세 메시지를 남기지 않았고, 로컬에서는 재현되지 않아 힙과 메타스페이스를 갈라 볼 수 없었다. 이 불확실성이 아래 조치의 형태를 정했다.

## 3. 조치 (PR #1195)

한계를 **선언했다.**

```groovy
tasks.withType(Test).configureEach {
    useJUnitPlatform()
    finalizedBy jacocoTestReport
    /*
     * 테스트 JVM의 한계를 선언한 적이 없어 Gradle 기본값(힙 512m)으로 돌고 있었다.
     * 스프링 컨텍스트가 다섯 벌 캐시되고 jacoco가 전 클래스를 계측하는 스위트라,
     * 남는 여유는 "지금 이 기계에 램이 얼마나 있는가"에 달려 있었다 — 로컬은 통과하고
     * CI에서만 테스트 JVM이 클래스 로딩 중 OutOfMemoryError로 죽은 이유가 그것이다.
     *
     * 테스트를 줄여 512m에 맞출 값이 아니라, 처음부터 정했어야 할 값이다.
     * 메타스페이스도 함께 준다 — 컨텍스트마다 프록시 클래스가 쌓이는 쪽이 힙보다 먼저
     * 바닥나고, 그때 나는 오류는 힙 부족과 구분되지 않는다.
     */
    maxHeapSize = '2g'
    jvmArgs '-XX:MaxMetaspaceSize=1g'
}
```

**두 값을 함께 준 것은 원인을 특정하지 못했기 때문이다.** 로그가 어느 영역인지 말해 주지 않았으므로 한쪽만 올리면 절반의 확률로 헛수고다. 둘 다 선언하면 다음에 같은 일이 나도 **어느 한계에 부딪혔는지가 오류 메시지에 찍힌다** — 지금처럼 "그냥 죽었다"로 끝나지 않는다.

**하지 않은 선택**: 테스트를 지우거나 `@Disabled`로 넘기는 것. 그건 한계를 정하지 않은 대가를 커버리지로 치르는 것이다. 깨진 테스트(`SecurityConfigTest`)는 **아무 잘못이 없었고**, 단지 JVM이 죽을 때 마침 실행 중이었을 뿐이다.

## 4. 결과 (After)

| | Before | After |
|---|---|---|
| BE CI `test` 잡 | **fail** (10m 2s) | ✅ **pass** (7m 50s) |
| 결과 | `1042 tests completed, 1 failed` · Executor 사망 | 전량 통과 |
| `image-scan` | pass | pass |

한계를 올렸는데 **시간이 늘지 않았다**(10m 2s → 7m 50s). 러너 편차가 있어 이 차이만으로 "메모리를 쥐어짜느라 느렸다"고 단정할 수는 없지만, 적어도 **힙을 넉넉히 준 대가로 느려지지는 않았다**는 것은 말할 수 있다.

## 5. 교훈 / 후속

- **선언하지 않은 값은 "기본값"이 아니라 환경에 대한 암묵적 의존이다.** 512m은 우리가 고른 값이 아니라 Gradle이 골라 준 값이었고, 그 안에서 살아남을 수 있느냐는 실행하는 기계에 달려 있었다. 빌드가 어떤 자원을 얼마나 쓰는지는 빌드 파일이 말해야 한다.
- **"main이 초록이다"는 "테스트가 통과했다"가 아니다.** 워크플로가 경로별로 갈려 있으면 각 초록이 무엇을 보증하는지 확인해야 한다. 이 리포에서 테스트가 도는 곳은 PR의 BE CI뿐이고, main에 찍히는 BE CD는 이미지 빌드와 스캔만 한다. 하마터면 "내 탓이 아니다"로 결론 낼 뻔했다.
- **로컬 통과는 CI 통과의 근거가 아니다.** 특히 메모리·CPU처럼 총량이 유한한 자원에서는 그렇다. 같은 명령·같은 상한으로도 결과가 갈렸다.
- **전례가 있는 증상일수록 먼저 세어 본다.** 컨텍스트 폭증은 이 리포가 실제로 겪은 문제라 의심할 만했지만, 세어 보니 5종이었다. 전례를 근거로 원인을 단정했다면 엉뚱한 곳을 고쳤을 것이다.
- **원인을 못 좁혔으면 다음 사람이 좁힐 수 있게 고친다.** 힙과 메타스페이스를 둘 다 선언한 실질적 이유가 그것이다. 재발 시 로그가 어느 쪽인지 말해 준다.
- 후속: 테스트 스위트는 계속 자란다(1042개). 지금 마진은 넉넉하지만, **CI 러너의 램은 유한하다.** 언젠가 다시 닿으면 그때는 값을 올릴 게 아니라 컨텍스트 수와 jacoco 계측 범위를 봐야 한다.

## 참고

- PR #1195 (테스트 추가 + 이 조치), 이슈 #1160
- 워크플로: `.github/workflows/be-ci.yml`(테스트 수행) · `.github/workflows/be-cd.yml`(이미지 빌드·스캔만)
- [ELOG-013](ELOG-013-be-ci-parallel-jobs) — BE CI를 test / image-scan 두 잡으로 가른 기록
- [ELOG-025](ELOG-025-study-day-test-helper-drift) — "모르는 실패를 보면 내 브랜치를 의심하기 전에 main을 찍어 본다"가 이번엔 통하지 않은 이유(main은 테스트를 안 돌린다)
- [Test Strategy](Test-Strategy) · [CICD Pipeline](CICD-Pipeline)
