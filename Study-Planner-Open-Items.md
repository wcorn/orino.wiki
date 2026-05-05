# 미결 사항: Study Planner (v1)

v1(B안: SM-2 복습 사이클 검증) 구현 전 결정한 사항을 기록한다. 모든 항목 결정 완료.

## 1. v1 범위 축소 결정

기존 풀스코프(목표·고정일정·루틴·할일·자동 스케줄링·캘린더·리스케줄링·대시보드 등)는 1인 운영으로는 검증까지 너무 커서 동력이 빠질 우려가 있음.

**결정**: 핵심 차별점인 "자동 복습 사이클"만 v1에 남기고, 나머지는 v2~v∞로 단계 분리.

- v1: 학습 자료 + 단위 + SM-2 복습 사이클
- v2: 카테고리, 목표/마일스톤
- v3: 자동 스케줄링 엔진, 캘린더 시간블록 뷰, 리스케줄링, 고정일정/루틴/할일, 배치 서비스
- v4: 알림, Google Calendar, OCR/URL, PWA, 회고/스트릭/히트맵
- v∞: FSRS 마이그레이션 (누적 리뷰 1,000건 시점)

상태: **반영 완료** ([PRD](PRD), [Architecture](Study-Planner-Architecture))

---

## 2. 복습 알고리즘 선택

후보:
- 단순 에빙하우스 (1·2·3·7·15·30 고정)
- SM-2 (Anki 기본 알고리즘)
- FSRS (머신러닝 기반)

**결정**: SM-2 + Anki 4단계 평가(Again/Hard/Good/Easy). 누적 리뷰 1,000건 이상 쌓이면 FSRS로 마이그레이션.

이유:
- 단순 고정 주기는 사용자 적응성 없음
- FSRS는 충분한 트레이닝 데이터 필요 → 처음에는 부적합
- SM-2의 4지선다 평가는 FSRS 입력 포맷과 동일 → 마이그레이션 시 데이터 그대로 사용 가능

상태: **반영 완료** ([Architecture §3](Study-Planner-Architecture), [Data Model §4](Study-Planner-Data-Model))

---

## 3. 첫 복습 생성 시점/방식

**결정**: 학습 단위 완료 시 **첫 복습 1건만** 생성 (sequence=1, interval=1, ease=2.50). 이후 복습 평가 시 다음 복습 1건씩 생성.

이유: SM-2는 평가 결과로 다음 간격이 결정됨 → 미리 6개 생성 불가능. 1건씩 사이클로 진행하는 것이 알고리즘 정의에 부합.

상태: **반영 완료**

---

## 4. OVERDUE 상태 처리

**결정**: 별도 OVERDUE status 컬럼 없음. `scheduled_date <= today AND status = PENDING` 조건으로 동적 판단.

이유: 단순화. 매일 오전 배치로 OVERDUE 전이를 굴리지 않아도 동일한 효과.

상태: **반영 완료**

---

## 5. 놓친 복습 정책

**결정**: 단순 누적 표시. 즉시보충/리셋/스킵 분기 없음.

규칙:
- "오늘 복습" 화면에 밀린 복습 모두 표시 (지연 일수 라벨)
- 뒤늦게 완료해도 다음 복습은 **today + new_interval**로 계산 (scheduled_date + interval이 아님)
- 완료된 복습이 미래 일정에 영향을 주는 케이스만 SM-2가 자동 처리

상태: **반영 완료** ([Architecture §3.4](Study-Planner-Architecture))

---

## 6. SM-2 파라미터

**결정**:
- 초기 ease_factor: 2.50
- 최소 ease_factor: 1.30 (SM-2 표준)
- 1차 interval: 1일, 2차 interval: 6일, 이후: round(prev × ease)
- AGAIN 시: interval=1, ease -=0.20 (최소 1.30 클램프)

상태: **반영 완료** ([Architecture §3.2](Study-Planner-Architecture))

---

## 7. FSRS 마이그레이션 호환성

**결정**: v1 데이터 모델에 FSRS 트레이닝에 필요한 필드를 처음부터 포함.

- `rating` (4단계): FSRS 입력과 동일
- `interval_days`: 회차별 간격
- `elapsed_days`: 실제 경과일 (= completed_at - scheduled_date)
- `ease_factor`: SM-2 산물이지만 보존 (감사 목적)

마이그레이션 시점: 누적 리뷰 1,000건 이상.

상태: **반영 완료** ([Data Model §2.3](Study-Planner-Data-Model), [Architecture §4](Study-Planner-Architecture))

---

## 8. 배치 서비스 도입 여부

**결정**: v1에서는 도입 안 함. 향후 v3 자동 스케줄링이 부활할 때 `orino-app-batch` + ShedLock 패턴으로 재도입.

이유: v1에는 주기 잡 없음 (OVERDUE도 동적 판단). 운영 복잡도 감소.

상태: **반영 완료**

---

## 9. 단위 의존성

**결정**: 의존성 없음. `sort_order`만으로 진행 순서 표현.

이유: 책/강의/문제집은 순서대로 진행하는 것이 일반적. 교차 의존성이 필요한 경우는 드묾.

상태: **반영 완료**

---

## 10. 빈 화면/온보딩

**결정**: 빈 상태 메시지 + 단일 액션 버튼만. 온보딩 가이드 없음.

이유: 단일 사용자 서비스이므로 학습 곡선 가이드 불필요.

상태: **반영 완료** ([UI Design §3](Study-Planner-UI-Design))

---

## 11. member_id 일관성

**결정**: 처음부터 모든 테이블에 `member_id` FK를 둔다 (자식 테이블에는 비정규화 컬럼).

이유: 단일 사용자지만 멀티유저 확장 대비. 조회 성능을 위해 자식 테이블에도 비정규화.

상태: **반영 완료**

---

## 12. 비즈니스 예외 에러 코드

**결정**: SP-ERR-001~003만 v1 시작 시 정의. 필요 시 추가.

| 코드 | HTTP | 의미 |
|------|------|------|
| SP-ERR-001 | 404 | 존재하지 않는 리소스 |
| SP-ERR-002 | 400 | 유효하지 않은 요청 |
| SP-ERR-003 | 409 | 현재 상태에서 수행 불가 (중복 완료 등) |

상태: **반영 완료** ([API Spec §2](Study-Planner-API-Spec))
