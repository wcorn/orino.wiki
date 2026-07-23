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

## 모듈 4: Planner (Google Calendar 연동)

일정(Google Calendar)·할 일(Google Tasks)·복습(orino)을 한 캘린더에서. ✅ 구현 완료 (2026-06).

- [유스케이스](Planner-Usecase)
- [시스템 아키텍처](Planner-Architecture)
- [데이터 모델링](Planner-Data-Model)
- [API 설계](Planner-API-Spec)
- [화면 설계](Planner-UI-Design)
- [결정 기록](Planner-Open-Items)
- [복습 → Google Calendar 단방향 미러링](Review-Calendar-Mirror) (하위 기능)
- [월간 목표](Monthly-Goal) (하위 기능 — 월 뷰 년월 옆 목표 적기)

## 모듈 5: Routine (반복 루틴 / 고정 일정)

시작일~종료일 + 반복 규칙을 지정하면 Google Calendar 반복 이벤트로 자동 생성. 체크형 습관 + 시간 고정 일정 통합. Planner 위에 올라간다. ✅ 구현 완료 (2026-06).

- [유스케이스](Routine-Usecase)
- [시스템 아키텍처](Routine-Architecture)
- [데이터 모델링](Routine-Data-Model)
- [API 설계](Routine-API-Spec)
- [화면 설계](Routine-UI-Design)
- [결정 기록](Routine-Open-Items)

## 모듈 6: 주간 계획표 (Weekly Plan, 구 Day Plan)

일~토 한 주를 시간 블록으로 그리는 독립 페이지 한 장. "내가 어떻게 살지"의 모양을 요일별로 배치하는 **정적 시각 템플릿** — 캘린더 연동·알림·반복 펼침 없음. 멤버당 단일 주간 템플릿이며 orino 내부에만 존재한다. ✅ 구현 완료 (2026-06, WP0 #633 · WP1 #636). (옛 "반복 하루 템플릿 + 캘린더 배경 + Google 차임 미러" 설계는 2026-06-27 축소 재설계로 폐기, [결정 기록](Day-Plan-Open-Items) §0)

- [유스케이스](Day-Plan-Usecase)
- [시스템 아키텍처](Day-Plan-Architecture)
- [데이터 모델링](Day-Plan-Data-Model)
- [API 설계](Day-Plan-API-Spec)
- [화면 설계](Day-Plan-UI-Design)
- [결정 기록](Day-Plan-Open-Items)

## 모듈 7: 메모 (Memo)

학습 자료와 무관하게 아무 때나 적는 **독립 메모장**. Notion 스타일 트리 + Tiptap 에디터 + 자동 저장. Study Planner 노트의 에디터 엔진을 재활용하되, 자료에 종속되지 않는 최상위 메모를 별도 테이블·API·라우트로 다룬다. 기획 진행 중.

- [유스케이스](Memo-Usecase)
- [시스템 아키텍처](Memo-Architecture)
- [데이터 모델링](Memo-Data-Model)
- [API 설계](Memo-API-Spec)
- [화면 설계](Memo-UI-Design)
- [결정 기록](Memo-Open-Items)

## 모듈 8: 일상기록 (Lifelog)

지금 순간을 계속 기록(일기+인스타)하고, 흩어진 기록을 **하나의 흐름(예: 제주 여행)**으로 엮어 시간순 서사·지도로 다시 읽는다. 사진(다중)·본문·발생시각·위치·기분·태그를 담는 **Moment(기록)** + 수동 컬렉션 **Flow(흐름, N:M)**. 노트/메모 트리를 재사용하지 않는 독립 도메인, 사진은 self-hosted MinIO. 📝 기획 완료 (2026-07-24).

- [유스케이스](Lifelog-Usecase)
- [시스템 아키텍처](Lifelog-Architecture)
- [데이터 모델링](Lifelog-Data-Model)
- [API 설계](Lifelog-API-Spec)
- [화면 설계](Lifelog-UI-Design)
- [결정 기록](Lifelog-Open-Items)

## 모듈 3: Tools (보류)

v2 검증 이후 재개 검토. 기획 문서는 보존된다.

- [Tools 모듈 개요](Tools-Module)
- [메이플 재획 타이머](Tools-Timer)
- [공통 사운드 시스템](Shared-Audio)
- [미결 사항](Tools-Open-Items)
