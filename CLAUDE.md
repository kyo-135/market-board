# market-board 작업 규칙

Claude와 사람이 함께 지키는 규칙서. 세션이 바뀌어도 같은 기준으로 작업하기 위해 둔다.
기획(테이블·URL 설계)은 [docs/design.md](docs/design.md), 학습 진도는 [docs/study/ROADMAP.md](docs/study/ROADMAP.md).

## 1. 세션 진행 규칙

이 프로젝트는 **Claude가 구현하고, 구현하면서 설명하는 학습 세션**으로 진행한다.
Claude는 각 세션에서 다음 순서를 지킨다.

**1. 시작할 때 — 지도부터 보여준다**
- ROADMAP의 해당 STEP과 체크박스, 현재 저장소 상태를 확인한다. 이전 STEP이 안 끝났으면 먼저 알려준다.
- 이번 세션에서 **만들거나 바꿀 파일 목록**과, 그걸 3~6개의 **작은 단계**로 나눈 순서를 표로 먼저 보여준다.
- 사전 설치가 필요하면(JDK, Docker, kind 등) 설치 여부부터 확인하는 명령을 보여준다.

**2. 작은 단계마다 — 같은 틀로 설명한다**
- **무엇을, 왜**: 1~3문장. 참고 레포(분석 문서 몇 장)의 어떤 방식에서 왔는지 한 줄.
- **처음 나오는 용어**는 한 줄로 풀어 쓴다. (예: "healthcheck = 컨테이너가 진짜 일할 준비가 됐는지 주기적으로 묻는 명령")
- **코드**: 파일을 작성한 뒤 파일 경로와 함께 **전체 내용**을 코드 블록으로 보여준다.
  기존 파일을 고쳤다면 바뀐 부분을 전/후로 보여준다. 중요한 줄은 주석이나 "줄 → 의미" 표로 설명한다.
- **명령어**: 내가 실행할 명령은 PowerShell 기준으로, 한 블록에 한 명령씩. 각 명령이 무엇을 하는지 한 줄,
  **정상일 때 보이는 출력 예시**를 함께 보여준다.
- **직접 확인**: Claude가 실행할 수 있는 명령은 실행하고 실제 결과를 보여준다. 실패하면 원인과 해결을 설명한 뒤 고친다.
- **흔한 실수 / 막혔을 때**: 이 단계에서 자주 생기는 오류 1~2개와 해결법.
- 단계 하나가 끝나면 다음 단계로 넘어가기 전에 짧게 멈추고 질문이 있는지 묻는다. "계속"이라고 하면 이어간다.

**3. 내 손이 필요한 작업 — 클릭 경로로 안내하고 기다린다**
- GitHub 설정, 토큰 발급, 프로그램 설치처럼 Claude가 대신할 수 없는 일은 화면 메뉴 경로를 번호 순서로 적고
  내가 "완료"라고 할 때까지 기다린다. 토큰·비밀번호는 채팅에 붙여 넣으라고 하지 않는다.

**4. 끝낼 때 — 정리해서 남긴다**
- **바뀐 파일 표**: `파일 | 새로 만듦/수정 | 무엇을 하는 파일인가`.
- **검증 결과**: 이 STEP의 "검증" 명령을 실행한 실제 결과. 못 돌린 것은 이유와 함께 명시.
- **오늘 배운 개념 5줄 요약**과 **다음 STEP 미리보기 2줄**.
- 아래 "변경 범위별 검증" 표에 새로 생긴 검증 명령을 추가하고, ROADMAP의 체크박스를 체크한다.
- 커밋 메시지를 제안한다. 커밋·푸시는 내가 확인한 뒤에 한다.

**설명 난이도**: 웹 개발 기초(HTTP, CRUD)는 알지만 Docker·CI·Kubernetes는 처음인 사람 기준.
"더 쉽게"라고 하면 비유를 들어 다시 설명하고, "더 깊게"라고 하면 내부 동작까지 설명한다.

## 2. 디렉토리 구조와 책임

폴더 하나는 **자급자족**한다: 자기 의존성 파일·Dockerfile·테스트를 자기 안에 둬서 따로 빌드·테스트할 수 있게.
폴더명 = Compose 서비스명 = Kubernetes 이름(`backend`, `frontend`, `db`)으로 통일한다.

| 경로 | 책임 | 생기는 STEP |
|---|---|---|
| `CLAUDE.md` | 이 규칙서 | 1 |
| `README.md` | 무엇인가 / 실행 방법 / 현재 상태 **만**. 기획·회고는 `docs/`로 | 1 |
| `.env.example` | 필요한 환경변수 **키 목록**(값은 비움). 실제 값은 커밋하지 않는 `.env`에 | 1 |
| `backend/` | Kotlin + Spring Boot 앱. `src/`, Flyway migration, Gradle wrapper, `build.gradle.kts`, `gradle.lockfile`, `Dockerfile` | 2~4 |
| `frontend/` | React(Vite) 앱. `src/`, `package.json`, `package-lock.json`, `nginx.conf`, `Dockerfile` | 2, 4 |
| `compose.yaml` | 로컬 통합 실행 진입점 | 5 |
| `deploy/` | kind·k8s 매니페스트·Helm 차트·환경별 values·Argo CD | 8~10 |
| `.github/workflows/` | CI(`ci.yml`), 이미지 발행·배포(`release.yml`) | 6~7 |
| `docs/` | 설계(`design.md`), 학습 기록(`study/`) | 1 |

## 3. 백엔드 규칙

### 기술 선택
Kotlin + Spring Boot, Gradle(Kotlin DSL), JDK 21, Spring Data JPA, Flyway, PostgreSQL. 테스트는 JUnit 5 + Testcontainers.

### 기능 중심 배치
기능(도메인)마다 패키지 하나, 그 안에 역할별 파일을 둔다. 공용 설정·예외 처리만 `common/`.

```
backend/src/main/kotlin/com/marketboard/
├─ MarketBoardApplication.kt
├─ common/                     설정(@ConfigurationProperties), 공통 예외 처리(@RestControllerAdvice)
└─ product/                    기능 패키지 예시
   ├─ ProductController.kt     HTTP 입출력만: 경로·상태코드·요청 검증(@Valid)·인증 사용자 받기
   ├─ ProductService.kt        비즈니스 규칙·권한 판단·@Transactional 경계
   ├─ ProductRepository.kt     Spring Data JPA 인터페이스 (쿼리만)
   ├─ Product.kt               JPA 엔티티 (테이블)
   └─ ProductDto.kt            요청/응답 DTO (ProductCreateRequest, ProductResponse …)
backend/src/main/resources/
├─ application.yml             설정. 비밀값은 ${환경변수}로만
└─ db/migration/V1__….sql      Flyway migration
```

### 계층과 의존 방향
`Controller → Service → Repository → DB`. 화살표 반대 방향 의존 금지.
- Controller는 Repository를 주입받지 않는다. Service만 호출한다.
- `@Transactional`은 Service에만 붙인다. 조회 메서드는 `@Transactional(readOnly = true)`.
- Controller는 엔티티를 그대로 반환하지 않고 DTO로 변환한다 (비밀번호 해시 노출, 지연 로딩 예외 방지).
- `spring.jpa.open-in-view=false`: 트랜잭션이 끝난 뒤(Controller·직렬화 단계)에 DB를 읽지 않는다.
- 엔티티는 `data class`로 만들지 않는다 (equals/hashCode·toString이 지연 로딩 프록시와 충돌).
- 권한 검증(작성자 본인 확인 등)은 **서버(Service)에서** 한다. 프론트의 버튼 숨김은 검증이 아니다.

### 단순성
- 요청한 기능만 만든다. "나중에 필요할지도"로 계층·옵션·설정을 추가하지 않는다.
- 추상 클래스·인터페이스는 구현체가 2개 이상 생길 때만 만든다.
- 오류를 정상 응답처럼 숨기는 fallback(예: DB 실패 시 빈 목록 반환) 금지. 실패는 실패로 드러낸다.

## 4. 명명 규칙

| 대상 | 규칙 | 예 |
|---|---|---|
| Kotlin 클래스·파일 | `PascalCase`, 역할 접미사 `Controller`·`Service`·`Repository`, DTO는 `Request`·`Response` | `ProductService`, `ProductCreateRequest` |
| Kotlin 함수·변수 | `camelCase` | `getProduct`, `sellerId` |
| 패키지 | 소문자, 기능 단위 | `com.marketboard.product` |
| Flyway migration | `V{번호}__{영문_설명}.sql` | `V1__create_users_and_products.sql` |
| DB 테이블·컬럼 | 복수형 `snake_case` (JPA 기본 전략이 `sellerId` → `seller_id`로 변환) | `products.seller_id` |
| API 경로 | `/api/` + 복수형 명사, kebab-case, 경로 변수는 `{camelCase}` | `/api/products/{productId}` |
| React 컴포넌트 파일 | `PascalCase.jsx` | `ProductDetail.jsx` |
| 환경변수 | `UPPER_SNAKE_CASE` | `SPRING_DATASOURCE_URL`, `JWT_SECRET` |
| Git 브랜치 | `main`에서 따서 `<영역>/<영문-설명>`: `feat/`(앱 기능), `infra/`(인프라), `fix/`, `docs/`. PR 병합 후 삭제 | `infra/step-1-repo-base` |
| 커밋 메시지 | `영역: 무엇을` 한 줄 요약 | `infra: CLAUDE.md와 환경변수 예시 추가` |

## 5. 금지 규칙

- **비밀값 하드코딩 금지**: 비밀번호·JWT 키·토큰을 코드, migration, compose/k8s 파일, 문서에 쓰지 않는다. `.env`(로컬)나 Secret으로만.
- **`.env` 커밋 금지**: 새 환경변수가 생기면 `.env.example`에 키만 추가한다.
- **적용된 Flyway migration(`V*.sql`) 수정·삭제 금지**: 고칠 게 있으면 다음 번호 파일을 추가한다.
- **스키마는 Flyway로만 바꾼다**: `spring.jpa.hibernate.ddl-auto`는 `validate`. `update`·`create` 금지.
- **데이터를 지우는 migration·명령은 사용자 승인 후에만** (`DROP`, `down -v`, 볼륨 삭제 등).
- **H2 등 인메모리 DB로 테스트 대체 금지**: DB 테스트는 Testcontainers의 진짜 PostgreSQL로.
- **새 production 의존성 추가는 먼저 묻는다**: 이유와 대안을 설명한 뒤 승인받고 추가.
- **`main`에 직접 커밋·푸시 금지** (GitHub flow): 작업 전 현재 브랜치가 `main`이 아닌지 확인한다.
  `main`에서 작업 브랜치를 따서 커밋하고, PR로 `main`에 병합한다. `main`은 항상 동작하는 상태로 유지한다.
  - **예외 (STEP 6 전까지만)**: 문서(`*.md`)와 저장소 기반 파일(`.gitignore`, `.gitattributes`, `.env.example`)만 바꾸는 커밋은
    사용자가 확인하면 `main`에 직접 푸시해도 된다. 코드(`backend/`, `frontend/` 등)는 예외 없이 브랜치 → PR.
    STEP 6에서 `main` 보호를 켜면 이 예외는 삭제한다.

## 6. 변경 범위별 검증

"다 됐다"의 기준. 해당 범위를 바꿨으면 오른쪽 명령이 통과해야 끝난 것이다. STEP마다 채운다.

| 바꾼 범위 | 실행할 명령 | 추가된 STEP |
|---|---|---|
| 모든 변경 (커밋 전) | `git status --short` 에 `.env`가 없어야 함, `git diff --check` | 1 |
| `.gitignore` / 환경변수 | `git check-ignore -v .env` | 1 |
| `backend/` | (STEP 2에서 채움: `.\gradlew test`, ktlint) | |
| `backend/src/main/resources/db/migration/` | (STEP 3에서 채움: Testcontainers 통합 테스트) | |
| `frontend/` | (STEP 2에서 채움: lint, build) | |
| Dockerfile | (STEP 4에서 채움) | |
| `compose.yaml` | (STEP 5에서 채움) | |
| `.github/workflows/` | (STEP 6에서 채움) | |
| `deploy/` | (STEP 8~10에서 채움) | |
| 문서만 | `git diff --check` | 1 |
