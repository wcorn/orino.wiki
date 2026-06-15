# ELOG-009: Cloudflare LAX 라우팅 지연 → 집 회선 직결

| 항목 | 내용 |
|------|------|
| 분류 | ⚡ 성능 개선 |
| 날짜 | 2026-06-15 |
| 영역 | Infra |
| 관련 이슈/PR | #456 |
| 상태 | 해결 |

## 1. 상황 (Before)

prod API 응답이 한국에서 ~600ms로 느림. 실측 TTFB **872ms**(dns 3ms / tcp 138ms / tls 290ms). BE 처리는 27ms로, 대부분이 네트워크.

## 2. 원인 분석

무료 Cloudflare anycast가 한국 트래픽을 **LAX(미국) Edge**로 라우팅(`cf-ray ...-LAX`), tunnel origin은 ICN(서울) → 태평양 왕복. `dig`는 CF 공유 anycast(104.21.x)로 해석.

## 3. 조치

Cloudflare 완전 제거 → 집 회선 직결:
- 가비아 → **NS를 Route53로 위임**
- Route53 **wildcard**(`orino.dev` + `*.orino.dev`) A → 집 공인 IP
- **MetalLB(L2)** VIP `192.168.0.240` ← 공유기 443 포워딩
- **cert-manager + Let's Encrypt(Route53 DNS-01)** wildcard 인증서 → istio Gateway 443 TLS 종단
- img(MinIO)·telemetry(alloy)도 직결 이전 후 cloudflared·터널 제거

## 4. 결과 (After)

직결 HTTPS **TTFB 12~26ms**(872ms 대비 ~97%↓), 유효 LE 인증서. 컨트롤 플레인은 P2P가 아니라 직결이라 지연 없음.

## 5. 교훈 / 후속

- 무료 CF anycast는 지역 라우팅을 보장 안 함(LAX 고정 가능) — 데이터가 그들 Edge를 경유하면 지연.
- DDNS는 단일 사용자라 보류(폴링 어글리, IP 거의 안 바뀜) — 정적 A레코드 + IP 변경 시 수동.
- 새 서브도메인 = VirtualService만 추가(wildcard DNS+cert).

## 참고

- 관련: [Infra-Architecture](Infra-Architecture)
