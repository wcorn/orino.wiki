# 데이터 모델링: 인증 모듈

## 1. ERD

```
┌─────────────────────────────┐
│           member             │
├─────────────────────────────┤
│ PK  id          BIGINT      │
│     login_id    VARCHAR(50)  │
│     password    VARCHAR(255) │
│     created_at  DATETIME     │
│     updated_at  DATETIME     │
└─────────────────────────────┘
```

## 2. 테이블 정의

### member

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| id | BIGINT | PK, AUTO_INCREMENT | 기본키 |
| login_id | VARCHAR(50) | UNIQUE, NOT NULL | 로그인 아이디 |
| password | VARCHAR(255) | NOT NULL | BCrypt 암호화 비밀번호 |
| created_at | DATETIME | NOT NULL | 생성일시 (JPA Auditing) |
| updated_at | DATETIME | NOT NULL | 수정일시 (JPA Auditing) |

## 3. Redis 키 구조

### Refresh Token

| 키 | 값 | TTL |
|----|-----|-----|
| `auth:refresh:{memberId}` | Refresh Token 문자열 | 14일 |

사용자당 하나의 Refresh Token만 유지한다. 새 토큰 발급 시 기존 토큰을 덮어쓴다.

## 4. 초기 데이터 스크립트

```sql
-- 초기 계정 등록 (비밀번호는 애플리케이션에서 BCrypt 인코딩한 값을 사용)
INSERT INTO member (login_id, password, created_at, updated_at)
VALUES ('dongseok', '{BCrypt 인코딩된 비밀번호}', NOW(), NOW());
```

Spring Boot 초기화 스크립트(`data.sql`) 또는 별도 CLI 명령으로 실행한다.
