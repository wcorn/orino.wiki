# ELOG-022: 노드 팬 소음 — idle 부스트가 원인, 팬 하한은 EC가 결정

| 항목 | 내용 |
|------|------|
| 분류 | 🔧 트러블슈팅 |
| 날짜 | 2026-07-27 |
| 영역 | Infra / 노드 OS |
| 관련 이슈/PR | #989, PR #990, PR #991 |
| 상태 | 완화 (소프트웨어 한계 도달) |

## 1. 상황 (Before)

note1/note2(ASUS + AMD **Ryzen 7 5800H** 노트북을 k8s 노드로 사용)에서 팬 소음이 상시 크게 남. 여름이라도 과하다는 체감.

측정해보니 **CPU는 거의 idle(98~99%)인데도 팬이 상시 3200rpm**으로 돌고 있었다.

| 항목 | note1 | note2 |
|------|-------|-------|
| CPU idle | 98% | 99% |
| Tctl | 61℃ | 70℃ |
| 팬 | 3200rpm | 3200rpm |
| platform_profile | balanced | balanced |
| EPP | performance | performance |
| 부스트 주파수 | 3.5GHz | 4.2GHz |

## 2. 원인 분석

두 갈래로 나뉘었다.

**(a) 발열 — 전력 정책이 성능 편향으로 고정.**
`amd-pstate-epp active` 모드에서 `energy_performance_preference=performance` + `platform_profile=balanced`. 노드가 놀아도 CPU가 base(3.2GHz)를 넘어 최대 4.4GHz까지 부스트 → 불필요한 발열. 5800H는 부스트 시 전력/발열이 급증하는 45W APU라 idle에서도 60~70℃.

**(b) 팬 하한 — EC(임베디드 컨트롤러)가 결정.**
발열을 낮춰도 팬이 어디까지 내려가는지는 별개 문제였다. ASUS는 팬을 EC 펌웨어가 제어하고, 이 모델은 **커스텀 팬 커브/수동 PWM sysfs 인터페이스를 노출하지 않는다**:
- `hwmon(asus)`에 `pwm1_enable`(=2, 자동)만 있고 `pwm1` 쓰기 불가, `fan_curve`/`auto_point` 속성 없음
- `throttle_thermal_policy=2`(silent)로 이미 최정숙, 게다가 `platform_profile=quiet`가 이를 강제해 **read-only**

즉 팬 속도의 **하한은 quiet 프로파일의 EC 팬 커브가 못박은 값(≈2600rpm)**이고, 그 밑으로는 소프트웨어 노브가 없다.

## 3. 조치

Ansible `node_os` 역할에 전력/발열 튜닝을 코드화(재부팅 유지: systemd oneshot `orino-power-tuning.service`). sysfs 쓰기는 휘발되므로 부팅마다 재적용.

**1차 (PR #990) — idle 부스트 억제:**
- `platform_profile` → **quiet** (팬 커브 완화)
- 전 코어 `energy_performance_preference` → **power**

**2차 (PR #991) — 최대 주파수 캡:**
- 1차 후에도 idle 클럭이 ~3.3GHz까지 올라 발열이 정체 → 전 코어 `scaling_max_freq`를 **2.2GHz로 캡**(base 3.2GHz 아래로 내려 부스트 사실상 차단). `cpuinfo_max` 클램프·`scaling_min` 역전 방어 포함, `node_os_scaling_max_freq_khz` 변수(0=해제).
- 16스레드라 대부분 idle 인 클러스터엔 성능 여유 충분.

인터페이스가 없거나 미지원 값이면 스크립트에서 안전하게 스킵.

## 4. 결과 (After)

| 항목 | 원본 | 1차 후(#990) | 2차 후(#991) |
|------|------|------|------|
| CPU 최대주파수 | 4.46GHz | 4.46GHz | **2.2GHz(캡)** |
| Tctl (note1/note2) | 61 / 70℃ | 61 / 68℃ | **50 / 52℃** |
| 팬 (note1/note2) | 3200 / 3200 | **2600 / 2600** | 2600 / 2600 |

- **소음 저감의 실질 효과는 1차(3200→2600rpm, ≈20%)가 전부.** quiet 프로파일 전환이 팬을 EC 하한까지 내렸다.
- **2차 캡은 온도를 11~16℃ 낮췄지만 팬은 그대로.** 2600rpm은 온도가 아니라 **EC 팬 커브 하한**에 걸린 값이라, 50℃로 시원해져도 더 내려가지 않았다.
- 2.2GHz 캡은 팬 소음엔 무관하나 발열·수명 이득이 있어 **유지**하기로 결정(idle 클러스터라 성능 체감 손해 거의 없음).

## 5. 교훈 / 후속

- **"발열 낮추기"와 "팬 속도 낮추기"는 다른 문제다.** 팬을 EC가 제어하고 팬 커브가 노출 안 되면, 온도를 아무리 낮춰도 팬은 프로파일 하한에서 멈춘다. 소음이 목표라면 먼저 팬 제어 인터페이스(`pwm*`, `fan_curve`, `throttle_thermal_policy`) 존재부터 확인할 것.
- 없는 인터페이스는 만들 수 없다. 2600rpm 밑으로는 소프트웨어 영역 밖 — BIOS Q-Fan(콘솔 접근 시), 물리 조치(먼지 청소·서멀 재도포·거치대 흡기 확보)가 남은 카드.
- 노드 튜닝은 sysfs 직접 쓰기가 아니라 **Ansible + systemd oneshot으로 재부팅 유지**되게 코드화(#461 노드 IaC 라인 연장). [ELOG-007](ELOG-007-node-inotify-exhaustion)과 같은 `node_os` 역할.

## 참고

- Ansible: `infra/ansible/roles/node_os/` (templates `orino-power-tuning.sh.j2`, `.service.j2`)
- PR #990 (1차: quiet + EPP=power), PR #991 (2차: 2.2GHz 캡)
- 대상 하드웨어: AMD Ryzen 7 5800H, `amd-pstate-epp` active
