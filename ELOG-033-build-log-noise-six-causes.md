# ELOG-033: 통과하는데 에러가 가득한 빌드 로그 — 여섯 갈래를 전부 지우다

| 항목 | 내용 |
|------|------|
| 분류 | 🔧 트러블슈팅 |
| 날짜 | 2026-09-06 |
| 영역 | BE |
| 관련 이슈/PR | #1350, #1351 |
| 상태 | 해결 |

## 1. 상황 (Before)

BE CI는 초록인데 로그에는 `ERROR`와 `WARNING`이 가득했다. "중간에 에러가 종종 보이는데 왜 이러는 거야, 일단 pass긴 했어"에서 시작했다.

변경 전 실행([run 33980730198](https://github.com/wcorn/orino/actions/runs/33980730198))의 실측:

| 메시지 | 건수 |
|---|---|
| `HHH000478: Unsuccessful: drop table ...` (+ `CommunicationsException` 스택) | 106 |
| `Sharing is only supported for boot loader classes` | 8 |
| `WARNING: A restricted method in java.lang.System has been called` | 4 |
| `Failed to validate connection (No operations allowed after connection closed)` | 4 |
| `Cannot reconnect to [localhost/...]` (lettuce) | 1 |
| `No appenders present in context [default]` (logback) | 1 |
| `Note: ... uses or overrides a deprecated API` | 2 |

`Test and Checkstyle` 스텝 로그가 **371줄**. 실패가 하나도 없는 빌드의 로그다.

문제는 심미가 아니다. 진짜 실패가 났을 때 이 안에서 그것을 골라낼 수 없다는 것.

## 2. 원인 분석

한 원인이 아니라 **여섯 갈래**였고, 서로 무관했다.

### (1) `HHH000478` — 셧다운 훅 둘의 경합

스택이 전부 `SpringApplicationShutdownHook.run` → `SchemaDropperImpl$DelayedDropActionImpl.perform`이었다. 즉 테스트 중이 아니라 **JVM 종료 훅**에서 난다.

`orino-domain-rdb`의 `ddl-auto: create-drop`은 컨텍스트가 닫힐 때 모든 테이블에 `drop`을 날리는데, 그 컨텍스트 close가 JVM 셧다운 훅에서 일어난다. Testcontainers도 자기 훅으로 컨테이너를 내린다. **JVM 셧다운 훅들 사이엔 순서 보장이 없다** — 컨테이너가 먼저 죽으면 drop 문이 전부 `EOFException: Can not read response from server`로 실패한다. 테이블 약 50개 × 컨텍스트 2벌 = 106줄.

### (2) CDS — 런타임에 붙는 에이전트

워커 커맨드라인을 실제로 떠서 확인하니 `-Xbootclasspath`가 **없었다**(`@argfile`에도 `-cp`뿐). 부트스트랩에 얹는 주체는 실행 중에 자가 부착하는 Mockito/ByteBuddy 에이전트다. 그 순간 CDS는 이미 "boot loader 클래스만 공유"로 반쯤 꺼진다.

### (3) 네이티브 접근 — JDK 25의 예고

JNA(도커 API)와 netty(lettuce)가 네이티브 라이브러리를 연다. JDK 25는 그때마다 경고하고 "앞으로 막겠다"고 예고한다. 테스트 JVM이 허용을 선언한 적이 없었다.

### (4) Hikari — 오진했다가 스레드 이름으로 바로잡음

처음엔 종료 순서 문제로 보고, `orino-app-api`만 쓰던 `jdbc:tc:` URL을 지목했다(그 드라이버는 **JVM 셧다운 훅에서 컨테이너를 직접 멈춘다**). 컨테이너 빈으로 바꾸니 메시지의 커넥션 타입이 `org.testcontainers.jdbc.ConnectionWrapper` → `com.mysql.cj.jdbc.ConnectionImpl`로 바뀌었지만 **경고는 그대로였다.**

두 번째 가설은 "유휴 커넥션이 도커 포트 프록시에서 죽는다"였다. 컨테이너를 직접 띄워 서버 변수를 확인해 **MySQL 쪽은 결백**함을 먼저 확정했다(`wait_timeout` 28800 = 8시간).

```
wait_timeout 28800 / interactive_timeout 28800 / max_connections 151
```

이 가설로 Hikari `keepalive-time`·`max-lifetime`을 넣었는데, **이것도 틀렸다.**

결정적 증거는 로그 패턴이었다. `orino-app-api`의 `logback-spring.xml` test 프로파일은 `%-5level %logger{36} - %msg` — **시각도 스레드도 없다.** 그래서 이 줄들이 언제 났는지 알 수 없었고 내내 "종료 중 에러"로 읽었다. 패턴에 시각과 스레드를 넣자 한 줄로 끝났다:

```
03:00:26.465 WARN [HikariPool-5:housekeeper] com.zaxxer.hikari.pool.PoolBase
  - HikariPool-5 - Failed to validate connection ...
```

`[HikariPool-N:housekeeper]` — 풀이 닫히며 커넥션을 끊는 사이, **같은 풀의 하우스키퍼 스레드가 그 커넥션을 검증한 것**이다. 풀 내부의 종료 경합이고 테스트가 쓰는 커넥션과 무관하다. 우리 쪽에 고칠 자리가 없다.

### (5) logback — 자기가 내려간 뒤에 오는 로그

스프링은 컨텍스트를 닫으며 로그백까지 내린다. 그 뒤에도 로그를 남기는 쪽이 있다(도커 클라이언트, lettuce 워치독). 설정이 사라진 로그백이 그 이벤트를 받고 `No appenders present in context [default]`를 찍는다 — **없는 문제를 보고하는 셈.**

lettuce의 `Cannot reconnect ... CancellationException`도 같은 시점이다. 클라이언트를 닫으면 워치독이 채널 끊김을 보고 재연결을 걸고, 이어지는 종료가 그것을 취소한다. 정상 종료의 일부다.

### (6) deprecated 알림 — 위치를 안 알려주는 로그

javac는 기본적으로 `Note: Some input files use or override a deprecated API` 한 줄만 남긴다. **어디인지 말해 주지 않으니 읽어도 할 수 있는 게 없다.** `-Xlint:deprecation`을 켜자 네 곳이 나왔고, 그중 하나는 이번 작업에서 내가 "고쳤다"고 생각한 자리였다 — Testcontainers 2.x에서는 `MySQLContainer`의 String 생성자가 아니라 **`org.testcontainers.containers.MySQLContainer` 클래스 자체**가 deprecated였다(`org.testcontainers.mysql`로 이사). `DockerImageName.parse()`로 바꾼 것만으로는 경고가 그대로였다.

## 3. 조치

| 갈래 | 조치 |
|---|---|
| (1) | `orino-domain-rdb` 테스트 `ddl-auto: create-drop` → `create`. 컨테이너는 어차피 폐기되므로 종료 시 drop은 얻는 게 없다 |
| (2) | 테스트 JVM `-Xshare:off` |
| (3) | 테스트 JVM `--enable-native-access=ALL-UNNAMED` |
| (4) | `com.zaxxer.hikari.pool.PoolBase`만 `error`로. 오진을 겨눴던 keepalive 설정은 **되돌렸다** |
| (5) | `logging.register-shutdown-hook: false`로 로그백을 JVM 끝까지 살림 + `io.lettuce.core.protocol.ConnectionWatchdog`만 `error`로 |
| (6) | `-Xlint:deprecation` 상시 켬 + 나온 4곳 수정 (`org.testcontainers.mysql.MySQLContainer` 3곳, Jackson 3 `JsonNode.asText()` → `asString()` 1곳) |

곁들여 둘:

- `orino-app-api`의 `jdbc:tc:` URL을 다른 모듈과 같은 `@ServiceConnection` 컨테이너 빈으로 통일했다. 이번 경고의 원인은 아니었지만, **그 드라이버는 JVM 셧다운 훅에서 컨테이너를 멈춘다** — (1)과 같은 계열의 순서 뒤집기다. 컨테이너 빈엔 그 훅이 없다: 스프링 부트가 `Startable` 빈의 추론 destroy를 지우고(`TestcontainersLifecycleBeanFactoryPostProcessor`, 바이트코드로 확인), 정리는 Ryuk이 **JVM이 끝난 뒤에** 한다. 종료가 「컨텍스트 → JVM → 컨테이너」 한 방향이 된다.
- 테스트 로그 패턴에 시각·스레드를 넣었다. (4)를 오진하게 만든 바로 그 결핍이다.

## 4. 결과 (After)

변경 후 실행([run 33983167661](https://github.com/wcorn/orino/actions/runs/33983167661)) — 위 일곱 종류 **전부 0건**.

| | 변경 전 | 변경 후 |
|---|---|---|
| 경고·에러 줄 | 126 | **0** |
| `Test and Checkstyle` 스텝 로그 | 371줄 | **93줄** |

로컬 `./gradlew check --rerun-tasks`(31개 태스크 전부 새로 실행)도 전체 로그 80줄에 `WARN`·`ERROR`·`warning`·`Note:` 0건.

남은 것은 `orino-domain-rdb` 테스트 JVM이 종료하며 남기는 INFO 6줄(`Closing JPA EntityManagerFactory`, `HikariPool-1 - Shutdown completed`)뿐이다. 경고가 아니라 정상 종료 기록이고, 지우려면 그 모듈 테스트의 root 레벨을 내려야 하는데 그건 진짜 문제까지 함께 가린다.

## 5. 교훈 / 후속

- **로그 한 줄의 값어치는 "언제·어디서"에 달렸다.** 시각도 스레드도 없는 패턴 때문에 Hikari 경고를 두 번 오진했고, 두 번째 오진으로는 설정까지 넣었다가 되돌렸다. 스레드 이름 하나(`housekeeper`)가 나오자 바로 끝났다. 테스트 로그라고 패턴을 줄이면 그 로그를 읽는 날에 값을 치른다.
- **위치를 안 알려주는 알림은 로그가 아니라 소음이다.** `Note: Some input files use...`는 몇 년을 찍혀도 아무도 못 고친다. `-Xlint:deprecation` 한 줄로 4곳이 드러났고 전부 고쳤다.
- **JVM 셧다운 훅 사이엔 순서가 없다.** 스프링 컨텍스트 종료도, Testcontainers 컨테이너 정지도, JDBC 드라이버의 정리도 전부 훅이다. 종료 시점에 자원을 정리하는 코드를 짤 때는 "누가 먼저 죽어도 괜찮은가"를 물어야 한다. 컨테이너처럼 **어차피 버릴 자원은 종료 때 정리하지 않는 편**이 낫다(Ryuk이 JVM 밖에서 지운다).
- **끄는 것과 고치는 것을 구분해 적어 둔다.** 여섯 중 넷은 원인을 없앴고, 둘(lettuce·Hikari)은 **우리 쪽에 고칠 자리가 없음을 확인한 뒤** 해당 로거만 껐다. 왜 껐는지는 설정 옆 주석에 남겼다 — 다음 사람이 "이거 왜 꺼져 있지"를 다시 파지 않도록.
- 라이브러리 메이저 업그레이드 때 **클래스 이동**은 생성자 deprecation과 다르게 잡힌다. Testcontainers 2.x의 `containers` → 도메인별 패키지 이사가 그 예다.

## 참고

- 이슈 [#1350](https://github.com/wcorn/orino/issues/1350) · PR [#1351](https://github.com/wcorn/orino/pull/1351)
- 변경 전 CI [run 33980730198](https://github.com/wcorn/orino/actions/runs/33980730198) / 변경 후 [run 33983167661](https://github.com/wcorn/orino/actions/runs/33983167661)
- [ELOG-032](ELOG-032-scheduler-live-in-tests) — 같은 스위트에서 테스트 격리를 다룬 앞 기록
- [ELOG-031](ELOG-031-ci-cold-cache-and-context-fanout) — 컨텍스트 수와 컨테이너 공유 구조를 정리한 기록
