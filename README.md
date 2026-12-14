# my_ootd

날씨, 오늘 일정, 내 옷장을 보고 입을 옷을 골라 주는 웹 서비스입니다.

날씨 앱은 기온만 알려 주고, 코디 앱은 내가 가진 옷을 모릅니다. my_ootd는 오늘 기온과 외출 목적을 바탕으로 코디를 추천하고, 등록해 둔 옷 중에서 실제로 입을 옷까지 골라 줍니다.

- 개발 기간: 2026.04 ~ 2026.05
- 구성: Next.js 14 + Spring Boot 3.3 + MariaDB, Gemini API, OpenWeather API

## 기능

- **오늘의 추천**: 로그인하지 않아도 날씨 기준 추천을 볼 수 있습니다. 로그인하면 성별, 퍼스널 컬러, 체형, 오늘 설문(외출 목적과 메모)을 반영합니다.
- **내 옷장 추천**: 등록한 옷에서 상의, 아우터, 하의, 신발, 액세서리를 하나씩 고르고 이유를 붙입니다.
- **주간 추천**: 오늘부터 8일의 예보로 날짜별 코디를 추천합니다.
- **데일리룩 평가**: 사진을 올리면 AI가 핏과 색 조합을 평가합니다. 평가 내용에 맞는 대체 아이템을 내 옷장에서 찾아 줍니다.
- **OOTD 게시판**: 여러 장 업로드, 사진 위 브랜드 태그, 해시태그, 좋아요, 댓글과 대댓글.

## 설계에서 신경 쓴 것

### AI 호출 줄이기

처음에는 추천을 볼 때마다 Gemini를 불렀습니다. 토큰을 아끼려고 추천 결과를 DB에 저장해 두고 다시 쓰도록 바꿨습니다(`RecommendationAiCacheService`).

| 대상 | 다시 쓰는 기준 | 호출 횟수 |
|---|---|---|
| 비로그인 | 날짜 + 지역 · 날씨 · 5℃ 단위 기온 + 성별 | 남녀 추천을 한 번에 받아 같은 조건이면 모두 공유 |
| 로그인 | 날짜 + 사용자 + 성별 | 사용자마다 하루 한 번 |

기온을 5℃ 단위로 묶어서 18℃와 19℃가 서로 다른 요청이 되지 않습니다. 같은 조건의 요청이 동시에 들어오면 유니크 제약으로 하나만 저장하고, 나머지는 저장된 값을 다시 읽습니다.

### AI가 실패해도 추천은 나오게

키가 없거나, 호출이 실패하거나, 응답을 해석하지 못하면 기온 구간과 일교차로 만든 규칙 기반 추천을 씁니다. 날씨도 OpenWeather 호출이 실패하면 예시 날씨로 대신합니다. 외부 API 키 없이도 전체 흐름을 실행해 볼 수 있습니다.

### 옷장 추천은 AI 없이

옷장에서 고르는 일은 점수 계산으로 처리합니다(`MemberClosetRecommendationService`). 결과가 일정하고, 왜 골랐는지 설명할 수 있기 때문입니다.

| 기준 | 점수 예 |
|---|---|
| 계절 | 지금 계절 5, 사계절 3, 그 외 1 |
| 두께 | 더운 날 얇은 옷 6, 두꺼운 옷 -3 |
| 핏 | 출근 · 격식 일정에 레귤러나 슬림 4 |
| 비 오는 날 신발 | 방수 4, 어두운 색 2 |
| 최근 등록 | 2주 안 2, 두 달 안 1 |

## 구조

```mermaid
flowchart LR
    A[Next.js] -->|REST + JWT| B[Spring Boot]
    B --> C[(MariaDB)]
    B --> D[OpenWeather]
    B --> E[Gemini]
    B --> F[업로드 폴더]
```

```
backend/src/main/java/com/ootd/backend
├── auth, security, user    가입, 로그인, JWT, 프로필
├── weather                 날씨 제공자(openweather, mock)와 캐시
├── survey                  오늘의 설문
├── recommendation          오늘 · 주간 · 옷장 추천, AI 캐시
├── ai                      추천용 Gemini 프롬프트와 응답 해석
├── closet                  옷장
├── ootdreview              사진 평가와 대체 아이템 추천
└── ootdpost                게시판
frontend
├── app/                    페이지 (App Router)
├── components/             화면 구성 요소
└── lib/                    API 호출, 토큰, 설문 상태
```

백엔드는 기능별 패키지로 나누고 그 안에 controller, service, repository, entity를 둡니다. 날씨 제공자와 이미지 저장소는 인터페이스 뒤에 두어, 저장소를 S3로 바꿀 때 구현체만 갈아 끼우면 됩니다.

## 기술 스택

| 구분 | 사용 |
|---|---|
| 백엔드 | Java 21, Spring Boot 3.3, Spring Security, Spring Data JPA, jjwt 0.12 |
| 프론트엔드 | Next.js 14 (App Router), TypeScript, Tailwind CSS, SWR |
| DB | MariaDB 11.4 |
| 외부 API | Gemini 2.5 Flash, OpenWeather One Call 3.0 |
| 배포 | Docker Compose |

## 실행

### Docker

```bash
cp .env.example .env    # 키와 비밀번호 채우기
docker compose up -d --build
```

| 서비스 | 주소 |
|---|---|
| 화면 | http://localhost:3000 |
| API | http://localhost:8080 |
| DB | localhost:3307 |

### 로컬 개발

JDK 21과 Node 20이 필요합니다. DB만 Docker로 띄우면 편합니다.

```bash
docker compose up -d mariadb

cd backend
./gradlew bootRun

cd frontend
npm install
npm run dev
```

`bootRun`은 루트의 `.env`를 읽지 않으니, 키가 필요하면 환경 변수로 넘깁니다. `prod` 프로필이 아니면 서버가 시작할 때 시험 계정과 옷 다섯 벌을 만듭니다. 계정 정보는 `DemoDataInitializer`에 있습니다.

### 주요 환경 변수

| 변수 | 설명 |
|---|---|
| `GEMINI_API_KEY` | 비우면 규칙 기반 추천으로 동작 |
| `GEMINI_ENABLED` | `false`면 키가 있어도 Gemini를 부르지 않음 |
| `OPENWEATHER_API_KEY` | One Call 3.0을 쓸 수 있는 키 |
| `WEATHER_PROVIDER` | `openweather` 또는 `mock` |
| `WEATHER_CACHE_REFRESH_MINUTES` | 날씨를 다시 받는 간격. 기본 60 |
| `JWT_SECRET` | 운영에서는 반드시 변경 |
| `CORS_ALLOWED_ORIGINS` | 쉼표로 여러 개 |

전체 목록은 [`.env.example`](.env.example)에 있습니다. `NEXT_PUBLIC_API_BASE_URL`은 Next.js 빌드 때 값이 정해집니다. 지금 Dockerfile은 이 값을 빌드에 넘기지 않아서, `localhost:8080`이 아닌 주소로 배포하려면 `frontend/Dockerfile`에 build arg를 추가해야 합니다.

### 테스트

```bash
cd backend && ./gradlew test
```

Gemini 프롬프트 구성과 응답 해석을 확인합니다.

## API

로그인이 필요한 API에는 `Authorization: Bearer <token>`을 붙입니다.

| 메서드 | 경로 | 로그인 | 설명 |
|---|---|:-:|---|
| POST | `/api/auth/signup`, `/api/auth/login` | | 가입, 로그인 |
| GET | `/api/weather/today` | | 지역별 날씨 |
| GET | `/api/recommendations/today` | | 날씨 기준 추천 |
| GET | `/api/recommendations/member/today` | ● | 개인 맞춤 추천 |
| GET | `/api/recommendations/today/closet` | ● | 내 옷장 추천 |
| GET | `/api/recommendations/weekly` | ● | 주간 추천 |
| GET | `/api/recommendations/history` | ● | 지난 추천 10건 |
| GET, POST | `/api/surveys/today`, `/api/surveys` | ● | 오늘의 설문 |
| CRUD | `/api/closet-items` | ● | 옷장 |
| GET, POST | `/api/ootd-reviews` | ● | 사진 평가 |
| GET | `/api/ootd-reviews/{id}/closet-suggestions` | ● | 대체 아이템 |
| CRUD | `/api/ootd-posts` | 조회는 불필요 | 게시판 |

## 남은 일

- 로그인 추천은 하루 한 번만 만들기 때문에, 설문을 다시 해도 그날은 결과가 바뀌지 않습니다. 설문을 저장할 때 캐시를 지우도록 고칠 예정입니다.
- 주간 추천에는 아직 캐시가 없어 열 때마다 Gemini를 부릅니다.
- AI 캐시는 한국 시간으로, 날씨 캐시는 서버 시간으로 날짜를 나눕니다. UTC 서버에서는 오전 9시 전에 하루가 어긋납니다.
- 운영 프로필도 `ddl-auto: update`로 돌고 있습니다. 마이그레이션 도구로 바꿔야 합니다.
- 업로드 이미지를 서버 디스크에 저장합니다. S3로 옮길 예정입니다.
