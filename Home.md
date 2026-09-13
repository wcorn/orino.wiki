# orino Wiki

orino는 개인용 서비스 플랫폼이다. 다양한 기능 모듈을 점진적으로 추가해 평생 운영한다.

## 공통 문서

### 기획

- [PRD](PRD)
- [메인 대시보드](Main-Dashboard)
- [성공 지표](Success-Metrics)

### BE

- [코드 아키텍처](BE-Architecture)
- [에러 처리 컨벤션](BE-Error-Convention)
- [DB 마이그레이션](DB-Migration)
- [테스트 전략](Test-Strategy)

### FE

- [코드 아키텍처](FE-Architecture)
- [디자인 시스템](Design-System)
- [공통 사운드 시스템](Shared-Audio)
- [테스트 전략](Test-Strategy)

### Infra

- [인프라 아키텍처](Infra-Architecture)
- [CI/CD 파이프라인](CICD-Pipeline)
- [환경 설정 가이드](Environment-Config)
- [관측성 (Observability)](Observability)
- [릴리즈·버전 관리](Release-Management)
- [백업·복구 전략](Backup-Recovery)
- [장애 대응 런북](Incident-Runbook)
- [보안 위협 모델](Security-Model)

### 공통

- [코딩 컨벤션](Coding-Convention)
- [Engineering Log (트러블슈팅·성능 개선)](Engineering-Log)

### 공통 기능 (모듈 횡단)

- [데이터 Import](Data-Import) — 외부 데이터를 노트·메모 에디터로 (v1: 엑셀 → 표). `NoteEditor` 공유로 Study Planner 노트 + Memo 양쪽 적용
- [연동 (Integrations — Google 연결)](Integrations) — Google OAuth 연결/상태/해제. 캘린더·루틴·복습 미러가 공유하는 **공용 연결**. API `/api/integrations/google/*` · FE `/integrations` (#962 완료)

## 모듈 1: 인증

- [시스템 아키텍처](Auth-Architecture)
- [데이터 모델링](Auth-Data-Model)
- [API 설계](Auth-API-Spec)
- [화면 설계](Auth-UI-Design)

## 모듈 2: Study Planner v2.5 (노트 트리 + 플래시카드(순서·양방향) + 복습 허브)

- [유스케이스](Study-Planner-Usecase)
- [시스템 아키텍처](Study-Planner-Architecture)
- [데이터 모델링](Study-Planner-Data-Model)
- [API 설계](Study-Planner-API-Spec)
- [화면 설계](Study-Planner-UI-Design)
- [결정 기록](Study-Planner-Open-Items)

> v2 이후 장기 비전(목표·자동 스케줄링·노트↔카드 통합 등)은 [PRD §6.A](PRD)에 보존.

## 모듈 4: 플래너 (통합 — 캘린더 · 주간 계획표 · 루틴)

좌측 「플래너」 탭 하나 아래 **3개 하위 뷰**(캘린더 · 주간 계획표 · 루틴)로 통합. 셋은 코드상 한 모듈(`features/planner`)이고 라우트도 `/planner/*`로 이미 한 지붕이다. 통합 개요·결정은 [플래너 모듈 개요](Planner-Module) 참고. ✅ 통합 완료: 좌측 탭 단일화 #961 · 연동 공용화 #962 (Epic #963). *(구 모듈 5·루틴 / 6·주간 계획표를 이 우산으로 흡수)*

> **정체성은 보존한다.** 캘린더=Google 연동 뷰 · 루틴="내가 하는 일"(진실 Google) · 주간 계획표="내 한 주의 모양"(진실 orino 내부). 통합은 내비게이션·문서 묶음이지 데이터 통합이 아니다.
>
> Google **연결(연동)** 자체는 캘린더·루틴·복습 미러가 공유하는 **공용 기능**이라 플래너 하위가 아니라 [공통 기능 → 연동](Integrations)으로 분리한다.

### 4-1. 캘린더 (Google Calendar 연동) ✅ 2026-06

일정(Google Calendar)·할 일(Google Tasks)·복습(orino)을 한 캘린더에서.

- [유스케이스](Planner-Usecase) · [시스템 아키텍처](Planner-Architecture) · [데이터 모델링](Planner-Data-Model) · [API 설계](Planner-API-Spec) · [화면 설계](Planner-UI-Design) · [결정 기록](Planner-Open-Items)
- [복습 → Google Calendar 단방향 미러링](Review-Calendar-Mirror) (하위 기능)
- [월간 목표](Monthly-Goal) (하위 기능 — 월 뷰 년월 옆 목표 적기)

### 4-2. 루틴 (반복 루틴 / 고정 일정) ✅ 2026-06

시작일~종료일 + 반복 규칙 → Google Calendar 반복 이벤트 자동 생성. 체크형 습관 + 시간 고정 일정 통합. 캘린더 뷰 위에 인스턴스로 합류한다.

- [유스케이스](Routine-Usecase) · [시스템 아키텍처](Routine-Architecture) · [데이터 모델링](Routine-Data-Model) · [API 설계](Routine-API-Spec) · [화면 설계](Routine-UI-Design) · [결정 기록](Routine-Open-Items)

### 4-3. 주간 계획표 (Weekly Plan, 구 Day Plan) ✅ 2026-06

일~토 한 주를 시간 블록으로 그리는 **정적 시각 템플릿** — 캘린더 연동·알림 없음, orino 내부 전용. 멤버당 단일 템플릿. (옛 "반복 하루 템플릿 + 캘린더 배경 + Google 차임 미러" 설계는 2026-06-27 축소 재설계로 폐기, [결정 기록](Day-Plan-Open-Items) §0)

- [유스케이스](Day-Plan-Usecase) · [시스템 아키텍처](Day-Plan-Architecture) · [데이터 모델링](Day-Plan-Data-Model) · [API 설계](Day-Plan-API-Spec) · [화면 설계](Day-Plan-UI-Design) · [결정 기록](Day-Plan-Open-Items)

## 모듈 7: 메모 (Memo) — ⚠️ 폐기, 노트로 흡수 (2026-07-06)

별도 모듈로 만들지 않았다. `note.material_id`를 nullable로 완화해 **자료 종속 노트(material_id 있음)와 독립 노트(NULL)를 한 도메인으로 통합**했다(#740, PR #741). `memo` 테이블·`/api/memos`·`/memo` 라우트는 **존재하지 않는다** — 진입은 `/notes`, 사이드바는 "노트"다. 현행 노트 설계는 모듈 2의 [시스템 아키텍처](Study-Planner-Architecture) · [데이터 모델링](Study-Planner-Data-Model) · [API 설계](Study-Planner-API-Spec)에 있다.

아래는 분리 시절(Epic #718)의 기록으로 보존한다.

- [유스케이스](Memo-Usecase)
- [시스템 아키텍처](Memo-Architecture)
- [데이터 모델링](Memo-Data-Model)
- [API 설계](Memo-API-Spec)
- [화면 설계](Memo-UI-Design)
- [결정 기록](Memo-Open-Items)

## 모듈 8: 일상기록 (Lifelog)

지금 순간을 계속 기록(일기+인스타)하고, 흩어진 기록을 **하나의 흐름(예: 제주 여행)**으로 엮어 시간순 서사·지도로 다시 읽는다. 사진(다중)·본문·발생시각·위치·기분·태그를 담는 **Moment(기록)** + 수동 컬렉션 **Flow(흐름, N:M)**. 노트/메모 트리를 재사용하지 않는 독립 도메인, 사진은 self-hosted MinIO. ✅ 구현 완료 (2026-07-24, [Epic #949](https://github.com/wcorn/orino/issues/949)).

- [유스케이스](Lifelog-Usecase)
- [시스템 아키텍처](Lifelog-Architecture)
- [데이터 모델링](Lifelog-Data-Model)
- [API 설계](Lifelog-API-Spec)
- [화면 설계](Lifelog-UI-Design)
- [결정 기록](Lifelog-Open-Items)

## 모듈 9: 여행 (Travel)

여행 계획을 **일정 보드 하나**로 모은다. 날짜 탭 + 일정 리스트 + 사이사이 이동시간이 전부이고, 현지에서는 그 화면만 열면 된다. 알림(웹푸시)·지도·오프라인 조회·환율/날씨까지. **10/24 일본 여행 실사용이 마감**인 첫 마감형 모듈(기능 동결 10/13).
✅ v2.0 구현 완료 (2026-08-09, [Epic #1029](https://github.com/wcorn/orino/issues/1029)) · 📝 **v2.1(다구간) 기획 완료 (2026-08-10)**

> **워크스페이스 분리**: 로그인 → `/select`에서 **여행 / 일상**을 고른다. 전환은 사이드바 최상단 스위처. 일상(홈·학습 자료·노트·일상기록·복습·플래너·연동)의 범위는 **변경 없다**. 통합이 아니라 병렬 분리다.
>
> **v2.1**: 목적지를 여행이 아니라 **날짜가 갖는다.** 날짜마다 기준 도시가 붙고 타임존·통화·검색좌표·날씨가 거기서 파생된다. 숙소는 별도 엔티티, 구간(Leg)은 파생.
>
> **v2.2**: **경비**와 **준비**를 더한다. 경비는 여행 안에 장부를 만들지 않고 **가계부 원장에 `trip_id`로 연결**한 읽기 뷰이고, 준비는 네 분류 체크리스트(기한은 절대 날짜가 아니라 **D−N**)다.

- [**확정 명세 v2.2 (경비 · 준비)**](Travel-Spec-v2-2) — **현행 정본**
- [확정 명세 v2.1 (다구간)](Travel-Spec-v2-1) — 원문 보존(§ 번호 인용 유지)
- [확정 명세 v2.0](Travel-Spec-v2) — 원문 보존(§ 번호 인용 유지)
- [유스케이스](Travel-Usecase)
- [시스템 아키텍처](Travel-Architecture)
- [데이터 모델링](Travel-Data-Model)
- [API 설계](Travel-API-Spec)
- [화면 설계](Travel-UI-Design) — 디자인 핸드오프 흡수
- [결정 기록](Travel-Open-Items)

## 모듈 10: 단축 URL (링크, Shortlink)

**한 번 뿌린 주소를 죽지 않게 만든다.** `s.orino.dev/{5자}` — **최종 17자 고정**의 짧은 주소를 발급하고, **주소는 그대로 둔 채 목적지만 갈아끼운다**(만료된 presigned URL·정리된 공유 링크 때문에 이미 보낸 메시지의 링크가 죽는 문제). QR·방문 통계·태그 관리까지. 📝 기획 완료 (2026-08-23)

> **세 번째 워크스페이스다.** 로그인 → `/select`가 **여행 · 일상 · 링크** 3카드가 되고 사이드바 전환도 3분할이 된다. 일상의 하위 메뉴가 아니다([결정 기록 D-1](Shortlink-Open-Items)).
>
> **orino 최초의 비인증 공개 표면**(`s.orino.dev`)이 생긴다. 실패는 없음·꺼짐·만료·삭제를 구분하지 않는 **404 한 장**이고, 방어는 [보안 위협 모델 §2.5·§3.5](Security-Model)에 있다.

- [**확정 명세 v1**](Shortlink-Spec) — **정본**(§ 번호 인용 유지)
- [유스케이스](Shortlink-Usecase)
- [시스템 아키텍처](Shortlink-Architecture)
- [데이터 모델링](Shortlink-Data-Model)
- [API 설계](Shortlink-API-Spec)
- [화면 설계](Shortlink-UI-Design) — 디자인 핸드오프 흡수
- [결정 기록](Shortlink-Open-Items)

## 모듈 11: 가계부 (Ledger)

**이미 쓴 돈과 앞으로 나갈 돈을 한 화면에 놓아, "이번 달 얼마 쓰게 되고 월말에 얼마 남나"에 답한다.** 자산(카드·계좌) 단위 복식부기 + 카드 청구 사이클 정산 + 정기 항목(구독·보험·자동이체) 자동 기록. 수동 입력의 통제권은 사람이 갖고 계산은 서비스가 한다. 📝 기획 완료 (2026-08-28, [Epic #1257](https://github.com/wcorn/orino/issues/1257))

> **네 번째 워크스페이스다.** `/select`가 **여행 · 일상 · 링크 · 가계부** 4카드가 되고, 사이드바 스위처는 224px에 4칸이 들어가지 않아 **드롭다운으로 바뀐다**. PRD 초안의 「일상 워크스페이스 소속」은 폐기했다([결정 기록 D-1](Ledger-Open-Items)).
>
> **신규 배포 대상도 유료 외부 API도 없다.** 공휴일(`HolidayQueryService`)·환율(`EcbRatesClient`, ECB 무료)은 이미 있는 것을 쓴다. 대신 **원장에 쓰는 스케줄러가 생긴다** — 중복 기록은 애플리케이션 락이 아니라 `UNIQUE(recurring_id, occurrence_date)`로 막는다([D-2](Ledger-Open-Items)).

- [**확정 명세 v1·v1.5·v2**](Ledger-Spec) — **정본**(§ 번호 인용 유지)
- [덧붙인 명세: 청약 · 대출 · 마이너스통장](Ledger-Spec-Savings-Loan) — 2026-09-13
- [유스케이스](Ledger-Usecase)
- [시스템 아키텍처](Ledger-Architecture)
- [데이터 모델링](Ledger-Data-Model)
- [API 설계](Ledger-API-Spec)
- [화면 설계](Ledger-UI-Design) — 디자인 핸드오프 흡수
- [결정 기록](Ledger-Open-Items)

## 모듈 3: Tools (보류)

v2 검증 이후 재개 검토. 기획 문서는 보존된다.

- [Tools 모듈 개요](Tools-Module)
- [메이플 재획 타이머](Tools-Timer)
- [공통 사운드 시스템](Shared-Audio)
- [미결 사항](Tools-Open-Items)
