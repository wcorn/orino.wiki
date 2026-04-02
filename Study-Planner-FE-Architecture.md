# FE 코드 아키텍처: Study Planner

## 1. 기술 스택

| 영역 | 선택 | 버전 |
|------|------|------|
| 빌드 | Vite | 7.x |
| 프레임워크 | React | 19.x |
| 언어 | TypeScript | 5.x |
| 라우팅 | React Router | v7 |
| 서버 상태 | TanStack Query | v5 |
| 클라이언트 상태 | Zustand | v5 |
| API 클라이언트 | Axios | - |
| 스타일링 | Tailwind CSS + shadcn/ui | - |

## 2. 폴더 구조

Feature-based (도메인별) 구조를 사용한다. BE 패키지 구조와 대칭을 이룬다.

```
fe/src/
├── app/                        # 앱 엔트리, 프로바이더, 라우터
│   ├── App.tsx
│   ├── router.tsx
│   └── providers.tsx
│
├── features/                   # 도메인별 모듈
│   ├── auth/                   # 인증
│   │   ├── api/                # API 호출 함수
│   │   ├── components/         # 도메인 컴포넌트
│   │   ├── hooks/              # 도메인 훅
│   │   ├── store/              # Zustand 스토어 (필요 시)
│   │   └── types/              # 도메인 타입
│   ├── calendar/               # 캘린더 뷰
│   ├── goal/                   # 목표
│   ├── material/               # 학습 자료
│   ├── routine/                # 루틴
│   ├── todo/                   # 할 일
│   ├── review/                 # 복습
│   ├── dashboard/              # 대시보드
│   └── settings/               # 설정
│
├── shared/                     # 공통 모듈
│   ├── api/                    # Axios 인스턴스, 인터셉터
│   ├── components/             # 공통 UI (shadcn/ui 기반)
│   ├── hooks/                  # 공통 훅
│   ├── lib/                    # 유틸리티
│   └── types/                  # 공통 타입
│
├── pages/                      # 페이지 컴포넌트 (라우트 단위)
│   ├── CalendarPage.tsx
│   ├── DashboardPage.tsx
│   ├── GoalPage.tsx
│   ├── GoalDetailPage.tsx
│   ├── MaterialPage.tsx
│   ├── MaterialDetailPage.tsx
│   ├── RoutinePage.tsx
│   ├── TodoPage.tsx
│   ├── SettingsPage.tsx
│   └── LoginPage.tsx
│
└── main.tsx
```

### 폴더 규칙

- `features/{domain}/` 안에서 도메인 관련 코드를 모두 관리한다
- `features/` 간 직접 import 금지. 공유가 필요하면 `shared/`로 올린다
- `pages/`는 라우트 진입점만 담당하고, 실제 UI는 `features/` 컴포넌트를 조합한다
- 파일이 1~2개뿐인 feature는 하위 폴더 없이 플랫하게 둬도 된다

## 3. 상태 관리 전략

### 서버 상태: TanStack Query

API로 가져오는 모든 데이터는 TanStack Query로 관리한다.

```
features/calendar/api/useCalendarDaily.ts  → useQuery
features/goal/api/useGoals.ts              → useQuery
features/calendar/api/useCompleteBlock.ts  → useMutation + invalidate
```

- 쿼리 키 컨벤션: `[domain, ...params]` (e.g., `['calendar', 'daily', date]`)
- 뮤테이션 성공 시 관련 쿼리 자동 무효화

### 클라이언트 상태: Zustand

UI 상태만 Zustand로 관리한다.

| 상태 | 예시 |
|------|------|
| 선택된 날짜 | `selectedDate` |
| 캘린더 뷰 모드 | `viewMode: 'daily' \| 'weekly' \| 'monthly'` |
| 모달 열림/닫힘 | `feedbackModalOpen` |
| 인증 토큰 | `accessToken` (메모리 저장) |

- 스토어를 도메인별로 분리하되 가볍게 유지한다
- 서버 데이터를 Zustand에 복제하지 않는다

## 4. API 클라이언트

### Axios 인스턴스

```
shared/api/
├── client.ts           # Axios 인스턴스 + 인터셉터
└── index.ts
```

- 요청 인터셉터: Access Token을 Authorization 헤더에 자동 첨부
- 응답 인터셉터: 401 → /api/auth/reissue 호출 → 성공 시 원래 요청 재시도, 실패 시 /login 이동

### API 함수 컨벤션

```
features/{domain}/api/
├── use{Domain}s.ts          # 목록 조회 (useQuery)
├── use{Domain}.ts           # 상세 조회 (useQuery)
├── useCreate{Domain}.ts     # 생성 (useMutation)
├── useUpdate{Domain}.ts     # 수정 (useMutation)
├── useDelete{Domain}.ts     # 삭제 (useMutation)
```

## 5. 라우팅

React Router v7으로 구성한다.

| 경로 | 페이지 | 인증 |
|------|--------|------|
| `/login` | LoginPage | 불필요 (PublicRoute) |
| `/` | CalendarPage (일간) | 필요 |
| `/weekly` | CalendarPage (주간) | 필요 |
| `/monthly` | CalendarPage (월간) | 필요 |
| `/dashboard` | DashboardPage | 필요 |
| `/goals` | GoalPage | 필요 |
| `/goals/:id` | GoalDetailPage | 필요 |
| `/materials` | MaterialPage | 필요 |
| `/materials/:id` | MaterialDetailPage | 필요 |
| `/routines` | RoutinePage | 필요 |
| `/todos` | TodoPage | 필요 |
| `/settings` | SettingsPage | 필요 |

- `PrivateRoute`: 미인증 → `/login` 리다이렉트
- `PublicRoute`: 인증됨 → `/` 리다이렉트

## 6. 스타일링

### Tailwind CSS

- 디자인 토큰(색상, 간격, 폰트)을 Tailwind 설정에 정의
- 블록 유형별 색상을 Tailwind 커스텀 색상으로 등록

### shadcn/ui

- Button, Input, Dialog, Select, DropdownMenu 등 기본 UI 컴포넌트 사용
- `shared/components/ui/`에 배치
- 캘린더 타임라인, 히트맵 등 도메인 특화 컴포넌트는 직접 구현

## 7. 선택 근거 요약

| 결정 | 대안 | 선택 이유 |
|------|------|----------|
| Feature-based 구조 | Layer-based, FSD | BE 구조와 대칭, 도메인 응집도, FSD는 1인 개발에 과함 |
| TanStack Query + Zustand | Redux Toolkit, Jotai | 서버/클라이언트 분리 명확, 보일러플레이트 최소 |
| Tailwind + shadcn/ui | CSS Modules, styled-components | 혼자 개발 시 UI 생산성 극대화, 기본 컴포넌트 재구현 불필요 |
| Axios | ky, fetch | 인증 인터셉터 설계와 직결, 생태계 성숙 |
| React Router v7 | TanStack Router | 안정성, 레퍼런스 풍부, 라우팅 복잡도 낮음 |
