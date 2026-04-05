# 백업·복구 전략

orino는 단일 사용자 서비스지만 학습 기록·목표·복습 이력 등 **잃으면 회복 불가능한 데이터**를 다룬다. 본 문서는 데이터 보호 전략과 장애 시 복구 절차를 정의한다.

## 1. 보호 대상

| 데이터 | 위치 | 중요도 | 회복 가능성 |
|--------|------|--------|------------|
| MySQL 데이터 | `orino` DB (Longhorn PV) | 치명 | 불가 |
| Redis 데이터 | Redis 인메모리 | 낮음 | 재로그인으로 복구 |
| 관측성 데이터 (Loki/Tempo) | AWS S3 (ap-northeast-2) | 낮음 | 재수집 불가하지만 운영 영향 적음 |
| MinIO 애플리케이션 데이터 | MinIO PV (Longhorn) | 중 | 애플리케이션 용도, Phase 별로 결정 |
| SealedSecret 암호화 키 | `sealed-secrets` controller | 치명 | 분실 시 모든 시크릿 재발급 |
| Git 저장소 | GitHub | 낮음 | GitHub가 관리 |

**핵심 보호 대상**: MySQL 데이터 + SealedSecret 키

## 2. 보호 수준 목표

| 지표 | 목표 값 | 정의 |
|------|---------|------|
| RPO (Recovery Point Objective) | **24시간** | 최대 24시간치 데이터 손실 허용 |
| RTO (Recovery Time Objective) | **4시간** | 장애 발생 후 4시간 내 복구 |
| 백업 보관 기간 | **30일** | 일일 백업 30일 롤링 |

단일 사용자 서비스임을 고려한 현실적 목표. 장애 빈도가 낮으므로 완전 자동화보다 **명확한 복구 절차** 중시.

## 3. 현재 방어 계층

### 3.1 Longhorn 복제 (1차 방어)

- `defaultReplicaCount: 2` — 모든 PV가 2개 노드에 복제됨
- 단일 노드 장애 시 자동 페일오버
- **한계**: 노드 전체 소실(디스크 물리 고장)이나 데이터 오염(논리 오류)은 복제본도 함께 오염됨

### 3.2 Git 선언적 인프라

- 모든 인프라 정의가 Git에 있음 (ArgoCD가 재생성 가능)
- Secret은 SealedSecret으로 암호화되어 Git에 있음
- **한계**: `sealed-secrets` controller의 master key가 분실되면 복호화 불가

## 4. 백업 전략 (구축 필요)

### 4.1 저장소

**백업 저장소 = AWS S3 (ap-northeast-2)**

| 속성 | 값 |
|------|-----|
| 버킷 | `orino-mysql-backup` (신규 생성 필요) |
| 리전 | ap-northeast-2 (기존 관측성 버킷과 동일) |
| Lifecycle rule | 30일 후 자동 삭제 |
| Credential | 신규 IAM 사용자 또는 기존 관측성 credential 재사용 |

**왜 AWS S3인가**:
- 이미 Loki/Tempo가 AWS S3를 사용 중 (관측성 credential 재사용 가능)
- **클러스터 외부에 있어 오프사이트 백업 요건 충족** (클러스터 전체 장애 시에도 안전)
- S3 lifecycle rule로 보관 기간 자동 관리
- 99.999999999% durability

**MinIO는 백업 저장소로 사용하지 않음**: MinIO는 애플리케이션 오브젝트 저장 용도로 예약. 클러스터 내부에 있어 오프사이트 요건 미충족.

### 4.2 MySQL 논리 백업 — `mysqldump` CronJob

**주기**: 매일 오전 4시 (KST), 전체 DB 덤프 → AWS S3 업로드

**구현 방식**:
- K8s CronJob으로 `mysql:8.4.4` 이미지에서 `mysqldump --single-transaction --routines --triggers` 실행
- 결과를 gzip 압축 후 `aws s3 cp`로 업로드
- S3 경로: `s3://orino-mysql-backup/{YYYY-MM-DD}.sql.gz`
- 30일 이상 된 파일은 S3 lifecycle rule로 자동 삭제

**백업 파일 구조**:
```
s3://orino-mysql-backup/
├── 2026-04-06.sql.gz
├── 2026-04-07.sql.gz
└── ...
```

**왜 mysqldump인가**:
- MySQL 공식 권장 도구, 논리 백업으로 이식성·가독성 확보
- `--single-transaction`으로 InnoDB 일관성 보장 (락 없이)
- 단일 사용자 규모에서 덤프 시간·용량 모두 적정
- 데이터 규모 커지면 `xtrabackup`으로 업그레이드 경로 명확

### 4.3 SealedSecret master key 백업

**주기**: 변경 시마다 (거의 없음)

**구현 방식**:
- `kubectl get secret -n kube-system sealed-secrets-key -o yaml` 출력을 암호화하여 오프라인 보관
- 1Password 등 외부 비밀 저장소에 저장 (Git에는 절대 저장하지 않음)
- 변경 감지: `kubectl get secrets -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key` 주기적 확인

## 5. 복구 절차

### 5.1 MySQL 데이터 복구 (논리 오류 / 실수 삭제)

가장 빈번한 시나리오. 최근 데이터 손실은 있지만 물리 장애는 아님.

```
1. 장애 원인 파악·문제 데이터 확인
2. 서비스 임시 중단 (ArgoCD 앱 일시 정지)
3. AWS S3에서 직전 백업 다운로드
   aws s3 cp s3://orino-mysql-backup/{date}.sql.gz .
4. gunzip 후 MySQL에 임포트
   gunzip -c {date}.sql.gz | mysql -h <host> -u <user> -p orino
5. 데이터 정합성 확인
6. 서비스 재개
```

### 5.2 MySQL PV 손상 (Longhorn 볼륨 장애)

```
1. MySQL StatefulSet scale to 0
2. Longhorn UI에서 PV 상태 확인
   - Degraded: replica 자동 재구성 대기 (대부분 자동 복구)
   - Faulted: 복제본 모두 소실 → 백업 복원 필요
3. Faulted 시: 새 PVC 생성 → StatefulSet scale to 1 → 빈 DB 생성됨
4. S3 최근 백업에서 임포트 (§5.1 절차)
5. 동작 확인
```

### 5.3 클러스터 전체 장애

드문 시나리오. 새 클러스터를 구축하고 데이터 복구.

```
1. K8s 클러스터 재구축 (노드·Longhorn 설치)
2. ArgoCD 설치, root-app 적용 → 모든 애플리케이션 재배포
3. SealedSecret master key 복원 (오프라인 보관본)
4. ArgoCD 재동기화 → 모든 Secret 복호화 성공 확인
5. AWS S3 → MySQL 백업 파일 임포트
6. DNS/Cloudflare Tunnel 재연결
7. 동작 검증
```

**예상 소요**: 2~4시간 (숙련 시). RTO 4시간 내 달성 가능하도록 절차를 숙지한다.

## 6. 검증 정책

- **복구 훈련**: 분기 1회 임시 DB에 최근 백업 복원 → 데이터 열람 확인
- **백업 성공 모니터링**: CronJob 실패 시 Alertmanager로 알림 (`CronJobFailed`)
- **백업 크기 변화 추적**: 갑작스런 증감은 이상 신호

## 7. 구축 체크리스트

백업 전략 구현 시 수행할 작업. Issue로 분리하여 관리.

- [ ] AWS S3 버킷 `orino-mysql-backup` 생성 + 30일 lifecycle rule 적용
- [ ] 백업용 IAM 사용자·Access Key 발급 (최소 권한: 해당 버킷 get/put/list/delete)
- [ ] `infra/helm/mysql-backup/` Helm chart 작성 (CronJob + SealedSecret)
- [ ] MySQL 백업 CronJob 실패 Alertmanager rule 추가
- [ ] SealedSecret master key 오프라인 백업 절차 수립 및 1회 실행
- [ ] 분기 복구 훈련 일정 수립 (최초 1회는 구축 직후)

## 8. 관련 문서

- [인프라 아키텍처](Infra-Architecture) §8 스토리지
- [관측성 (Observability)](Observability) §10 Alerting
- [장애 대응 런북](Incident-Runbook)
