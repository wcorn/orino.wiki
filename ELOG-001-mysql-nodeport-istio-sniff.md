# ELOG-001: MySQL NodePort 외부 접속 hang (Istio 프로토콜 sniff 충돌)

| 항목 | 내용 |
|------|------|
| 분류 | 🔧 트러블슈팅 |
| 날짜 | 2026-05 |
| 영역 | Infra (Istio / MySQL) |
| 관련 이슈/PR | #387 |
| 상태 | 해결 |

> 인덱스로 돌아가기: [Engineering Log](Engineering-Log)

## 1. 상황 (Before)

외부(예: DataGrip)에서 MySQL에 NodePort `30306`으로 접속하려는데 연결이 hang 됐다.

- `nc -zv <node> 30306` → **성공** (TCP 레벨은 열림)
- 하지만 MySQL JDBC 드라이버는 timeout 또는 `"Incorrect driver and/or database URL specified"`
- Pod 내부 socket 접속(`mysql -u orino_app -p`)은 **정상**

즉 TCP는 뚫리는데 MySQL handshake가 클라이언트까지 도달하지 않는 상태.

## 2. 원인 분석

MySQL Pod에 Istio sidecar(envoy)가 주입되어 있었고, mysql Service 포트에 `portName`/`appProtocol`이 명시되어 있지 않았다.

- Istio Service Discovery는 포트의 `name`(예: `tcp-`, `http-`) 또는 `appProtocol`로 프로토콜을 인식한다
- 명시가 없으면 envoy가 **프로토콜 sniff**를 시도한다 (클라이언트가 먼저 보내는 바이트를 보고 판단)
- 그런데 MySQL은 **server-speaks-first** 프로토콜 — 서버가 먼저 handshake greeting을 보낸다
- envoy는 "클라이언트 greeting"을 기다리고, 클라이언트는 "서버 greeting"을 기다리며 **서로 교착** → hang

## 3. 조치

`infra/helm/mysql/templates/service.yaml`의 포트에 `appProtocol: tcp`를 명시해 envoy가 sniff 없이 plain TCP로 패스스루하도록 했다.

```yaml
ports:
  - name: tcp-mysql
    appProtocol: tcp
    port: 3306
    targetPort: 3306
    nodePort: 30306
```

포트 이름을 `tcp-` 접두로 두고 `appProtocol: tcp`를 함께 지정.

## 4. 결과 (After)

- 외부 JDBC 클라이언트에서 MySQL handshake 정상 수신 → 접속 성공
- TCP만 열리고 프로토콜이 막히던 현상 해소

## 5. 교훈 / 후속

- **server-first 프로토콜(MySQL, Redis, SMTP 등)을 Istio mesh 안에 둘 때는 포트에 `appProtocol: tcp`(또는 `tcp-` 포트명)를 반드시 명시**한다. 안 하면 sniff 교착으로 "TCP는 되는데 앱은 안 되는" 증상이 난다
- 같은 namespace에서 sidecar를 경유하는 다른 워크로드(예: `mysql-backup` CronJob)도 동일 원인일 수 있어 점검 대상
- 후속: 외부 DB 접근 방식 자체는 이후 LAN NodePort 단순화/Tailscale 등으로 재정비됨 (관련 인프라 이슈 흐름 참조)

## 참고

- [Istio Protocol Selection](https://istio.io/latest/docs/ops/configuration/traffic-management/protocol-selection/)
- 이슈 #387
