# ELOG-032 — 테스트가 부르지도 않은 알림이 나갔다

| | |
|---|---|
| 시기 | 2026-09 |
| 분류 | 🔧 트러블슈팅 |
| 관련 | [#1327](https://github.com/wcorn/orino/pull/1339) · [#1326](https://github.com/wcorn/orino/issues/1326) |

## 상황 (Before)

`#1327` 작업 중 `./gradlew check` 전체 실행에서 `PrepReminderTest > 남은 개수를 보낼 때 다시 세어 본문에 넣는다`가 **한 번** 실패했다.

```
1572 tests completed, 1 failed
```

같은 테스트를 단독으로 돌리면 통과했고, 전체 실행을 두 번 더 돌려도 재현되지 않았다. 실패 메시지를 잡기 전에 결과 XML이 다음 실행에 덮여 원문도 남지 않았다.

이 시점에 **오진을 하나 했다.** 단언이 「`dispatchDue()`가 보낸 것이 정확히 하나」였으므로, 이 알림과 무관한 발송이 섞이면 깨질 수 있다고 보고 「준비 알림 본문만」 보도록 좁혔다. 통과했지만 그것은 원인을 고친 게 아니었다.

## 원인 분석

의심 목록을 하나씩 지웠다.

| 가설 | 확인 | 결과 |
|---|---|---|
| 포크끼리 DB 공유 | `TestMySqlConfig`에 `withReuse` 없음, 컨테이너가 스프링 빈 = 컨텍스트당 하나 | ✗ |
| 클래스 병렬 실행 | `junit-platform.properties` 없음, `maxParallelForks`는 **JVM 분리**라 클래스는 포크 안에서 순차 | ✗ |
| 앞 테스트의 잔여 데이터 | `DbCleaner.clean()`이 `push_notification`을 비움 | ✗ |
| **@Scheduled 폴러가 테스트에서도 돈다** | `@EnableScheduling`이 `OrinoApplication`에 있고 `@SpringBootTest`가 그 클래스를 띄운다 | **✓** |

`NotificationScheduler`는 `@Scheduled(fixedDelayString = "${travel.push.poll-interval:30s}")`다. 통합 테스트 컨텍스트에서도 **30초마다 살아 돌고 있었다.**

그러면 이렇게 된다 — 테스트가 여행을 만들면 준비 알림이 곧바로 발송 대상이 되는데, 항목 3개를 넣고 하나를 체크하기까지의 짧은 사이에 폴러의 틱이 들어가면 **「준비 3개 남았어요」가 나가 버린다.** 테스트가 이어서 부른 `dispatchDue()`는 보낼 것을 못 찾고, 단언은 「2개」를 기다리다 실패한다. 30초에 한 번뿐인 창이라 재현되지 않은 것이 당연했다.

**증명.** `dispatchDue()`를 아무도 부르지 않는 임시 테스트를 만들어, 45초 안에 발송이 일어나는지만 봤다.

```java
// dispatchDue()를 부르지 않는다. 폴러가 살아 있으면 스스로 보낸다.
for (int i = 0; i < 90 && stub.sent.isEmpty(); i++) {
    Thread.sleep(500);
}
assertThat(stub.sent).isNotEmpty();
```

**통과했다.** 아무도 부르지 않았는데 알림이 나갔다 — 폴러는 테스트에서 살아 있었다.

## 조치

방아쇠를 프로필로 가른다. 빈은 그대로 두고 **「언제 도는가」만** 끈다.

```java
@Configuration
@EnableScheduling
@Profile("!test")
public class SchedulingConfig {
}
```

`@EnableScheduling`을 `OrinoApplication`에서 뗐다.

**빈까지 없애지 않은 이유** — `StatementCycleScheduler`·`RecurringPostingScheduler` 등 여러 스케줄러가 테스트에서 **직접 주입받아 본문을 호출**하는 방식으로 검증된다. `@Profile("!test")`를 스케줄러마다 붙이면 그 테스트들이 컨텍스트 로딩부터 실패한다. 검증해야 할 것은 「시간이 되면 무슨 일이 일어나는가」이지 「타이머가 도는가」가 아니다.

## 결과 (After)

같은 임시 테스트를 다시 돌렸다 — **이제 실패한다.** 45초를 기다려도 아무것도 나가지 않는다. 진단과 조치가 같은 실험 하나로 확인됐다. 확인 후 임시 테스트는 지웠다.

`./gradlew check` 1572개 통과.

## 교훈

- **재현되지 않는 실패를 「단언을 느슨하게」로 넘기지 않는다.** 그때 넣은 수정은 이 결함을 전혀 막지 못했다 — 폴러가 먼저 보내면 좁힌 단언도 똑같이 「3개」를 보고 깨진다. 통과한 것은 운이었다.
- **`@EnableScheduling`은 앱 클래스에 두면 테스트까지 따라온다.** `@SpringBootTest`가 그 클래스를 그대로 띄우기 때문이다. 시간에 기대는 것은 전부 프로필로 가를 수 있어야 한다.
- 남은 스케줄러 6개는 전부 cron이라 틱이 드물지만, **매시 정각**(`0 0 * * * *`)짜리 둘은 CI가 시각 경계를 지나면 같은 방식으로 끼어들 수 있었다. 이번 조치로 함께 닫혔다.
- 진단은 **관찰이 아니라 실험**으로 끝냈다. 「폴러가 도는 것 같다」와 「아무도 안 불렀는데 나갔다」는 다른 문장이다.
