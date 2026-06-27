# ELOG-020: alloy config의 River `{{ }}`가 Helm tpl에 평가돼 조용히 미동작

| 항목 | 내용 |
|------|------|
| 분류 | 🔧 트러블슈팅 |
| 날짜 | 2026-06-27 |
| 영역 | Infra |
| 관련 이슈/PR | #628/#629, #631/#632 |
| 상태 | 해결 |

## 1. 상황 (Before)

BE(LogstashEncoder) 로그가 Grafana/Loki에서 raw JSON 전체로 보여 장황했다.

```
info { "@timestamp": "...", "message": "HikariPool-1 - Shutdown completed.", "logger_name": "...", "thread_name": "...", "level": "INFO" }
```

수집 단계(alloy)에서 본문을 `message`로 축약하기로 하고, `stage.template`로 message(+stack_trace)를 뽑고 plain text는 원본(`.Entry`)을 유지하는 파이프라인을 작성·배포했다(#629). helm 렌더와 `alloy fmt`로 검증했고 sync도 성공했다 — **그런데 배포 후에도 BE 로그는 여전히 raw JSON이었다.**

## 2. 원인 분석

배포된 파드의 실제 로드 config를 직접 확인하니 결정적 단서가 나왔다:

```
stage.template {
  source   = "log_line"
  template = ""        ← 비어 있음
}
```

`template`이 **빈 문자열**로 렌더돼 있었다. 추적해보니:

- alloy 차트는 `configMap.content`를 **Helm `tpl`로 렌더링**한다(`tpl $values.configMap.content .`).
- 그래서 River config 안에 쓴 Go-template `{{ if .message }}{{ .message }}...{{ .Entry }}...`가 **Helm tpl 단계에서 평가**되어 빈 문자열로 치환됐다.
- 빈 `template`은 alloy에서 output **no-op**으로 처리되어, 본문 교체가 조용히 무효화됐다(다행히 plain text가 깨지진 않음).

검증이 이걸 못 잡은 이유도 분명했다:
- `helm template` 출력에서 `template = ""`를 눈으로 확인하지 않았다.
- `alloy fmt`는 **빈 template도 문법상 유효**라 통과시킨다.
- 별도 `alloy run` 실증을 했지만 `loki.source.file` 테스트라 차트의 Helm tpl 경로를 거치지 않아 정상으로 보였다.

추가로, 수정 과정에서 주석에 `{{ }}`를 글자 그대로 적자 `tpl ... missing value for command`로 **helm template 자체가 실패**했다 — River뿐 아니라 주석의 중괄호도 Helm이 평가한다.

## 3. 조치

`{{ }}`를 **아예 쓰지 않는** 방식으로 전환했다(#632).

- `stage.template`(Go-template) 제거 → **`stage.output { source = "message" }`** 만 사용.
  - BE: `message` 추출됨 → 본문이 message로 교체.
  - FE nginx / redis / istio: `message` 키 없음 → output **no-op** → 원본 라인 유지.
- 예외 스택(`stack_trace`)은 `stage.structured_metadata`로 보존 → 본문은 message, 스택은 로그 디테일에서 조회.
- 주석에서도 `{{ }}` 표기를 제거.

검증도 보강했다:
- `{{ }}` 제거로 **helm template 렌더 성공**(이전엔 tpl 에러).
- alloy 파드에서 `alloy run`으로 5종(JSON 2 + plain 3)을 실제 파이프라인에 흘려, plain 원본 유지 + BE message 축약 + stack_trace 메타데이터 보존을 출력으로 확인.
- 배포 후 실클러스터에서 BE 요청을 유발해 본문이 `GET /actuator/health 401 1ms`처럼 축약되고 fe는 원본임을 확인.

## 4. 결과 (After)

| 입력 | Before | After |
|------|--------|-------|
| BE JSON | `{ "@timestamp":..., "message":"HikariPool-1 - Shutdown completed.", ... }` | `HikariPool-1 - Shutdown completed.` |
| BE 예외 | raw JSON | `NullPointer occurred` (본문) + `stack_trace` 메타데이터 |
| fe/redis/istio | 원본 | 원본 유지(no-op) |
| 식별 필드 | JSON 안 | structured metadata(logger/requestId/userId/traceId/thread_name) |

대시보드/Explore 어디서나 BE 로그가 깔끔한 message로 보이고, plain text는 안 깨진다. 대시보드 쿼리도 `| json | line_format` 우회 없이 단순하게 유지된다.

## 5. 교훈 / 후속

- **"sync 성공 + fmt 통과 = 동작"이 아니다.** alloy/Helm처럼 config가 한 번 더 렌더링(`tpl`)되는 구조에선 **배포된 파드의 실제 로드값**(`/etc/alloy/config.alloy`)을 확인해야 한다. 조용한 빈값(no-op)은 에러를 안 낸다.
- **alloy(River) config에 Go-template `{{ }}`를 쓰지 말 것.** 차트의 Helm `tpl`이 평가한다. 주석의 `{{ }}`도 마찬가지로 helm 렌더를 깨뜨린다. 불가피하면 Helm 백틱 raw 이스케이프(렉서 충돌 주의).
- **실증 테스트는 실제 경로와 같아야 한다.** `loki.source.file` 미니 테스트는 차트 렌더를 안 거쳐 가짜 안심을 준다. 차트 렌더 결과를 그대로 검증하라.
- 같은 목적이면 `{{ }}` 없는 순수 River(`stage.output { source = ... }`)가 더 단순하고 견고하다.

## 참고

- PR #629(미동작), #632(복구) / 이슈 #628, #631
- 관련: [ELOG-019](ELOG-019-grafana-datasource-stale-pvc-drift)(같은 세션의 로그 관측 정비), [ELOG-017](ELOG-017-argocd-self-managed-gitops)
