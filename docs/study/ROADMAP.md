# market-board 인프라 학습 로드맵 (STEP 1 ~ 11)

> 배경 설명은 [00-reference-analysis.md](00-reference-analysis.md)(참고 레포 1: 인프라·배포)와
> [01-final-reference-analysis.md](01-final-reference-analysis.md)(참고 레포 2: 훅·스킬·CI)에 있습니다. 먼저 읽고 오세요.
> 참고 레포 2에서 가져온 항목은 각 STEP에 **"➕ 참고 레포 2"** 로 표시했습니다.
> **한 STEP = 한 세션**이 기준입니다. 각 STEP 끝의 "세션 시작 프롬프트"를 새 세션에 그대로 붙여 넣으면 됩니다.

## 진행 방식

- **Claude가 구현하고, 구현하면서 설명합니다.** 나는 따라 읽고, 명령을 실행해 보고, 궁금한 걸 묻습니다.
- 모든 세션은 아래 **"세션 진행 규칙"** 을 따릅니다. STEP 1에서 이 규칙을 `CLAUDE.md`에 옮겨 두면,
  이후 세션은 프롬프트에 적지 않아도 자동으로 따릅니다.
- **완료 기준**은 각 STEP의 "검증" 명령이 실제로 통과하는 것. 통과 못 한 항목은 다음 STEP으로 넘기지 말고 기록.
- STEP이 끝나면 Claude가 이 파일의 체크박스를 체크합니다. 다음 세션은 이 파일로 진행 상황을 파악합니다.

## 세션 진행 규칙

> STEP 1에서 루트 [`CLAUDE.md`](../../CLAUDE.md)의 "1. 세션 진행 규칙"으로 옮겼습니다. 규칙을 고칠 때는 CLAUDE.md만 고칩니다.
> (Claude Code는 세션 시작 시 CLAUDE.md를 자동으로 읽으므로 프롬프트에 적지 않아도 적용됩니다.)

## 앱 개발(design.md 추천 개발 순서 1~7단계)과의 순서

인프라 STEP은 `/api/health` 하나만 있어도 진행할 수 있습니다. 추천 순서:

```
STEP 1~3  (저장소·구조·DB 기반)       ← 지금 바로
  └ STEP 1.5 (Claude Code 훅·스킬)     ← STEP 1 직후. 이후 모든 세션이 훅의 도움을 받음
STEP 4~6  (Docker·Compose·CI)          ← 지금 바로, 앱 기능 개발과 병행 시작
  └ 앱 design.md 2~4단계 (DB 조회, 인증, 상품 CRUD) 개발
STEP 7~10 (이미지 발행·k8s·Helm·Argo)  ← 로그인+상품 CRUD가 동작한 뒤 (배포할 게 있어야 재미있음)
STEP 11   (선택: Ingress·백업·클라우드)
```

## 목표 모습

```
market-board/
├─ CLAUDE.md                   규칙서 (STEP 1, 1.5에서 다이어트)
├─ README.md                   현재 상태·실행 방법
├─ .env.example                필요한 환경변수 목록
├─ .claude/
│  ├─ settings.json            훅 등록 (STEP 1.5)
│  ├─ hooks/guard.py           Git 규칙·.env·종료 점검 훅 + test_guard.py (STEP 1.5)
│  └─ skills/step, verify/     프로젝트 스킬 /step, /verify (STEP 1.5)
├─ compose.yaml                로컬 통합 실행 진입점 (STEP 5)
├─ infra/compose.base.yaml …   Compose base·local·ci 분리 (STEP 5)
├─ backend/
│  ├─ CLAUDE.md                백엔드 전용 규칙 (STEP 2)
│  ├─ src/main/kotlin/         기능별 패키지(user/, product/ …) (STEP 2~)
│  ├─ src/main/resources/      application.yml, db/migration/ Flyway (STEP 3)
│  ├─ src/test/kotlin/         JUnit 5 + Testcontainers
│  ├─ build.gradle.kts + gradle.lockfile + gradlew (STEP 2)
│  └─ Dockerfile + .dockerignore (STEP 4)
├─ frontend/
│  ├─ CLAUDE.md                프론트 전용 규칙 (STEP 2)
│  ├─ src/ + package.json + package-lock.json (STEP 2)
│  ├─ nginx.conf               /api 프록시
│  └─ Dockerfile + .dockerignore (STEP 4)
├─ deploy/
│  ├─ kind/cluster.yaml        (STEP 8)
│  ├─ k8s/                     손으로 쓴 매니페스트 (STEP 8)
│  ├─ helm/market-board/       차트 (STEP 9)
│  ├─ environments/local.yaml  환경별 values, CD가 digest를 갱신 (STEP 9~10)
│  └─ argocd/application.yaml  (STEP 10)
├─ docs/
│  ├─ design.md                기획 (STEP 1)
│  └─ decisions.md             결정 기록 DEC-01 … (STEP 1.5)
├─ .coderabbit.yaml            (선택) 한국어 AI 코드 리뷰 (STEP 6)
└─ .github/
   ├─ pull_request_template.md PR 본문 순서 (STEP 6)
   └─ workflows/
      ├─ ci.yml                (STEP 6)
      └─ release.yml           (STEP 7, 10)
```

---

## STEP 1. 저장소 기반: CLAUDE.md, README, 환경변수, Git 규칙
- [x] 완료 (2026-12-10. `main` 보호는 STEP 6에서 CI와 함께 켬)

**왜**: 참고 레포는 AGENTS.md로 "구조·이름·검증 기준"을 글로 고정했습니다(분석 문서 2장).
규칙이 없으면 세션마다 다른 스타일의 코드가 생깁니다.

**할 일**
1. `CLAUDE.md` 작성 — 최소 항목:
   - 세션 진행 규칙 (위 섹션을 그대로 옮김)
   - 디렉토리 구조와 각 폴더의 책임
   - 백엔드 계층 규칙 (예: `Controller → Service → Repository(Spring Data JPA)`; Controller가 Repository를 직접 쓰지 않기 등 — 원하는 규칙으로)
   - 명명 규칙, 금지 규칙 (비밀값 하드코딩 금지, 적용된 migration 수정 금지)
   - **변경 범위별 검증 표** (백엔드 바꾸면 무엇을, 프론트 바꾸면 무엇을 실행하는지 — 지금은 빈칸, STEP마다 채움)
2. README 정리: 지금의 기획(테이블 설계, URL 목록)은 `docs/design.md`로 옮기고, README에는 "무엇인가 / 실행 방법 / 현재 상태"만.
3. `.env.example` 작성 (`SPRING_DATASOURCE_URL=` 등 키만, 값은 비움). `.env`는 이미 `.gitignore`에 있음 → 확인.
4. `.gitattributes`에 `* text=auto eol=lf` (Windows에서 쉘 스크립트·Dockerfile 줄바꿈 문제 예방).
5. 브랜치 규칙 정하기: `main` 보호, 작업은 `feat/…`, `infra/…` 브랜치 → PR → 병합.
6. GitHub 원격 저장소 연결, 첫 커밋.

**검증**
```powershell
git status --short          # .env 가 보이지 않아야 함
git check-ignore -v .env    # .gitignore 규칙이 잡히는지
```

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 1을 진행해줘. ROADMAP의 "세션 진행 규칙"대로 구현하면서 설명해줘.
참고: docs/study/00-reference-analysis.md 2·3장.
- CLAUDE.md를 작성하고, 규칙마다 왜 필요한지 참고 레포 AGENTS.md의 해당 부분과 비교해서 설명해줘.
  ROADMAP의 "세션 진행 규칙"도 CLAUDE.md에 옮겨서, 다음 세션부터는 자동으로 따르게 해줘.
- README의 기획 내용은 docs/design.md로 옮기고 README는 "무엇인가 / 실행 방법 / 현재 상태"로 다시 구성해줘.
  옮기기 전과 후의 목차를 나란히 보여줘.
- .env.example과 .gitattributes를 만들고, .gitignore가 .env를 실제로 막는지 명령을 실행해서 보여줘.
- 브랜치 전략(main 보호, feat/… · infra/… 브랜치, PR)을 그림으로 설명하고,
  GitHub 원격 저장소 연결부터 첫 커밋·푸시까지 내가 칠 명령을 순서대로 안내해줘.
```

---

## STEP 1.5. Claude Code 작업 환경: 훅·스킬·결정 기록 ➕ 참고 레포 2
- [ ] 완료

**왜**: 참고 레포 2는 지침을 163줄 → 70줄로 줄이고, 꼭 지켜야 할 것은 **훅(코드)으로 강제**했습니다(분석 문서 2 1·3장).
글로 쓴 규칙은 잊히지만 훅은 매번 실행됩니다. STEP 1 직후에 해 두면 이후 모든 STEP이 그 도움을 받습니다.

**전제**: STEP 1 완료(첫 커밋, CLAUDE.md 존재). 이 PC에는 `python`·`python3`(3.12), `uv`, `gh`가 설치되어 있음(2026-12-10 확인).

**할 일**
1. **Git 규칙 확정** → `docs/decisions.md` 첫 결정으로 기록
   - 브랜치 `<type>/<영문-소문자-설명>`, 커밋 `<type>: <한국어 설명>` (type 목록 확정. 예: feat, fix, docs, refactor, test, chore, build, ci, infra)
   - 이슈 → 브랜치 → PR(본문 `Closes #n`) → 사용자 확인 후 병합. `main` 직접 푸시는 확인 필요.
   - CLAUDE.md 4장 명명 규칙의 브랜치·커밋 줄을 위 형식과 **일치**시킨다(훅 정규식과 문서가 다르면 안 됨).
2. **`docs/decisions.md`** 만들기: `| ID | 결정 | 상태 |` 표. DEC-01 = Git 규칙. design.md의 "상품 삭제 후 채팅 기록 보존"처럼 미정인 항목은 "미정"으로 등록.
   CLAUDE.md에 "문서에 없는 정책은 임의로 정하지 않고 묻는다. 정하면 decisions.md에 기록한다" 추가.
3. **`.claude/hooks/guard.py`** (Python 표준 라이브러리만) — 참고 레포 `guard.py`를 Claude 전용으로 줄인 버전
   - `PreToolUse`(Bash): 브랜치 이름·커밋 메시지 형식 위반 **차단**, `.env` `git add` **차단**,
     `main` 푸시·`gh pr merge`는 **사용자 확인(ask)**
   - `Stop`: 코드 파일이 바뀌었으면 **변경마다 한 번** 점검 요청
     ("CLAUDE.md 검증 표에서 해당 범위 명령 실행 / 로직이면 테스트 추가 / ROADMAP 체크·바뀐 파일 표").
     `stop_hook_active`와 diff 지문(해시)으로 무한 반복 방지, 상태 파일은 `.git/` 아래.
   - `SessionStart`: 현재 브랜치와 "ROADMAP의 다음 미완료 STEP"을 한 줄로 주입
4. **`.claude/hooks/test_guard.py`**: 임시 git 저장소에서 차단·통과·확인 경우를 검사하는 unittest.
5. **`.claude/settings.json`**에 세 훅 등록. 명령은 `python "$CLAUDE_PROJECT_DIR/.claude/hooks/guard.py"`.
   개인 설정은 `.claude/settings.local.json`(커밋 안 함, `.gitignore` 확인).
6. **프로젝트 스킬 2개**
   - `.claude/skills/step/SKILL.md` → `/step` 또는 `/step 3`: ROADMAP에서 다음(또는 지정) STEP을 찾아 그 "세션 시작 프롬프트"대로 진행.
     → 이후로는 프롬프트를 복붙하지 않고 `/step`만 입력하면 됨.
   - `.claude/skills/verify/SKILL.md` → `/verify`: `git status`로 바뀐 범위를 보고 CLAUDE.md "변경 범위별 검증" 표의 해당 명령만 실행·보고.
   (참고 레포의 심볼릭 링크 방식은 Windows에서 깨지므로 `.claude/skills/`에 직접 둔다.)
7. **CLAUDE.md 다이어트**: 훅이 강제하는 내용은 한 줄 요약 + "훅이 검사함"으로 줄인다. 세션 진행 규칙은 유지.
   CLAUDE.md "변경 범위별 검증" 표에 `.claude/` 행 추가.

**검증**
```powershell
python -m unittest discover -s .claude/hooks -v
```
```powershell
'{"hook_event_name":"PreToolUse","tool_name":"Bash","tool_input":{"command":"git switch -c MyBranch"},"cwd":"."}' | python .claude/hooks/guard.py; $LASTEXITCODE   # 2 = 차단
```
그다음 **새 Claude 세션**을 열어 `/step`을 입력했을 때 다음 STEP을 찾는지, `git add .env`를 시켰을 때 막히는지 확인.

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 1.5를 진행해줘. CLAUDE.md의 "세션 진행 규칙"대로 구현하면서 설명해줘.
참고: docs/study/01-final-reference-analysis.md 2~5장 (참고 레포 2의 .agent-hooks/guard.py, .claude/settings.json).
- 훅이 무엇이고 SessionStart / PreToolUse / Stop이 각각 언제 실행되는지 그림으로 먼저 보여줘.
  훅이 stdin으로 받는 JSON과, 종료 코드 0·2와 출력 JSON(ask, block)이 Claude에게 어떤 의미인지 표로 설명해줘.
- Git 규칙(브랜치·커밋 type 목록)은 선택지를 보여주고 내게 물어본 뒤, docs/decisions.md의 DEC-01로 기록해줘.
- guard.py를 기능 하나씩(브랜치 → 커밋 → .env → push/merge 확인 → Stop 점검 → SessionStart) 추가하고,
  추가할 때마다 test_guard.py에 테스트를 먼저 쓰고(실패 확인) 구현해서 통과시키는 TDD 순서로 보여줘.
- Stop 훅이 무한 반복되지 않는 원리(stop_hook_active, diff 지문)를 실제로 두 번 실행해 보며 설명해줘.
- /step, /verify 스킬을 만들고 SKILL.md의 name·description이 어떻게 쓰이는지 설명해줘.
- CLAUDE.md에서 훅이 대신 지키게 된 부분을 줄이고, 전/후 줄 수를 비교해줘.
- 마지막으로 새 세션에서 확인할 체험 목록(/step 입력, 잘못된 브랜치 이름, git add .env)을 알려줘.
```

---

## STEP 2. 디렉토리 구조와 의존성 관리
- [ ] 완료

**왜**: 참고 레포는 서비스 폴더마다 잠금파일을 두고 CI에서 "잠금파일과 다르면 실패"시켰습니다(5장).
백엔드는 참고 레포의 Core API와 같은 **Kotlin + Spring Boot + Gradle** 이라 그 방식을 거의 그대로 가져옵니다.

**할 일**
1. JDK 21과 Docker Desktop 설치 확인. Spring Initializr(start.spring.io)로 `backend/` 생성:
   Gradle - Kotlin DSL, Kotlin, JDK 21, 의존성 Spring Web · Spring Data JPA · Validation · Actuator · PostgreSQL Driver.
   Spring Boot는 그 시점의 최신 안정 버전으로 고정. 남아 있는 Python 시험 코드(`backend/app/`, 루트 `requirements.txt`) 삭제.
2. 잠금: Gradle wrapper(`gradlew`, `gradlew.bat`, `gradle/wrapper/`)와 **dependency locking**(`gradle.lockfile`, STRICT 모드)을 커밋.
   wrapper 배포본은 `distributionSha256Sum`으로 검증.
3. 로컬 PostgreSQL 하나를 Docker로 띄우기 (JPA를 쓰는 Spring Boot 앱은 DB가 없으면 시작하지 않음. STEP 5에서 compose로 흡수):
   `docker run -d --name mb-pg -e POSTGRES_PASSWORD=... -e POSTGRES_DB=market_board -p 127.0.0.1:5432:5432 -v mb-pg-data:/var/lib/postgresql/data postgres:17`
4. 설정: `application.yml`은 `${SPRING_DATASOURCE_URL}` 같은 환경변수 참조만(비밀값 기본값 금지), `ddl-auto: validate`, `open-in-view: false`.
   로컬 실행 때 루트 `.env`를 읽는 방법을 정한다(예: `spring.config.import: optional:file:../.env[.properties]`).
5. health: Actuator를 `/api` 아래로(`management.endpoints.web.base-path: /api`) → `GET /api/health`.
   probe 그룹을 켜고 readiness에 DB 포함(`group.readiness.include: readinessState,db`) → `GET /api/health/readiness`. 나중에 k8s probe로 씀.
6. `frontend/`에 React(Vite) 생성, `package-lock.json` 커밋, Node 버전 고정(`package.json`의 `engines` 또는 `.nvmrc`).
   Vite dev server의 `/api` 프록시를 `http://127.0.0.1:8080`으로.
7. ktlint(Gradle 플러그인) 추가. CLAUDE.md의 검증 표에 `.\gradlew test`, `.\gradlew ktlintCheck`, `npm run lint`, `npm run build` 추가.
8. ➕ 참고 레포 2: **폴더별 규칙 파일** `backend/CLAUDE.md`(계층·명명·테스트 규칙), `frontend/CLAUDE.md`(컴포넌트 구조, API 호출 위치).
   루트 CLAUDE.md의 백엔드 규칙(3장)은 `backend/CLAUDE.md`로 옮기고 루트에는 링크만. 그 폴더를 작업할 때만 읽혀서 문맥이 가벼워짐.
9. ➕ 참고 레포 2: **TDD 규칙**을 `backend/CLAUDE.md`에: 로직 변경은 실패하는 테스트부터(Red → Green → Refactor).
   `/api/health`도 테스트를 먼저 쓰고 구현한다. JUnit 태그 `integration`으로 단위/통합을 나눔
   (`test` 태스크는 integration 제외 = 로컬 기본, `integrationTest` 태스크는 integration만).
10. ➕ 참고 레포 2: **`VITE_*` 환경변수에 비밀값 금지**를 `frontend/CLAUDE.md`에. Vite는 `VITE_`로 시작하는 값을 번들에 그대로 넣음.

**검증**
```powershell
cd backend; .\gradlew build
```
```powershell
cd backend; .\gradlew bootRun
```
```powershell
curl.exe http://127.0.0.1:8080/api/health/readiness
```
```powershell
cd frontend; npm ci; npm run build
```

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 2를 진행해줘. CLAUDE.md의 "세션 진행 규칙"대로 구현하면서 설명해줘.
참고: 분석 문서 3·5장, 6-1장(참고 레포 Core API도 Kotlin + Spring Boot + Gradle).
- JDK 21·Docker 설치 확인부터 시작해서 Spring Initializr로 backend/를 만들고,
  생성된 파일(gradlew, build.gradle.kts, settings.gradle.kts, src/)의 역할을 표로 설명해줘. 남은 Python 시험 코드는 삭제해줘.
- build.gradle.kts의 plugins / dependencies 블록을 한 줄씩 해석하고, dependency locking으로 gradle.lockfile을 만든 뒤
  build.gradle.kts와 gradle.lockfile의 차이를 예시로 설명해줘.
- PostgreSQL 컨테이너를 띄우고 application.yml을 환경변수 참조로 작성해줘. 로컬 실행 때 루트 .env를 어떻게 읽는지도.
  요청 하나가 DispatcherServlet → Controller → Service → Repository를 거쳐 응답이 되는 흐름도를 보여주고,
  DB를 끄면 앱 시작이 실패하는 것과, 실행 중 DB를 멈추면 /api/health/readiness가 DOWN이 되는 걸 실제로 보여줘.
- frontend를 Vite + React로 만들고, /api 프록시가 왜 필요한지(CORS) 예시로 설명해줘.
- 백엔드 실행 → curl로 확인 → 프론트 화면에 health 결과가 보이기까지 실제로 실행한 결과를 보여줘.
- (참고 레포 2) /api/health는 TDD로: 테스트를 먼저 써서 실패하는 걸 보여주고, 구현해서 통과시켜줘.
  backend/CLAUDE.md, frontend/CLAUDE.md를 만들고 루트 CLAUDE.md에서 옮긴 부분을 전/후로 보여줘.
  VITE_ 변수에 비밀값을 넣으면 왜 위험한지 npm run build 결과물(dist/)에서 직접 찾아 보여줘.
```

---

## STEP 3. DB 스키마 관리: Flyway + JPA 엔티티 + 실제 DB 테스트
- [ ] 완료

**왜**: 참고 레포의 규칙 "스키마는 migration 파일로만, 적용된 migration은 수정 금지, 테스트는 진짜 DB로"(9장 ①).
참고 레포도 Flyway를 썼으므로 같은 도구로 그대로 따라갑니다.

**할 일**
1. 의존성 추가: Flyway(`flyway-core`, `flyway-database-postgresql`), 테스트용 Testcontainers(PostgreSQL). `gradle.lockfile` 갱신.
2. `src/main/resources/db/migration/V1__create_users_and_products.sql`: design.md의 `User`, `Product`와 제약조건
   (UNIQUE, CHECK price ≥ 0, status 제한)을 **SQL로 직접** 작성. 앱이 시작할 때 Flyway가 적용.
3. JPA 엔티티 `User`, `Product` 작성. `ddl-auto: validate`가 시작 시 엔티티와 테이블이 일치하는지 검사.
4. 시드 데이터: `db/seed/`에 SQL을 두고 `local` 프로필에서만 Flyway location에 추가. `ON CONFLICT DO NOTHING`으로 여러 번 실행해도 중복 없게(멱등성).
5. 테스트: Testcontainers로 **진짜 PostgreSQL**을 띄우고(`@ServiceConnection`) Flyway migration 적용 후 테스트, 끝나면 컨테이너 정리.
   (H2로 대체하지 않기 — 참고 레포가 H2를 금지한 이유와 같음)
6. CLAUDE.md에 migration 규칙 보강: 데이터 삭제 migration은 승인 필요, `spring.flyway.clean-disabled: true`(DB 전체 삭제 명령 차단).
7. ➕ 참고 레포 2: 실제 DB를 쓰는 테스트에는 `@Tag("integration")`을 붙인다(로컬 기본 `test`에서 빠지고 `integrationTest`·CI에서 실행).
   design.md 설계 중 정해지지 않은 정책(삭제 방식 등)을 모델에 반영해야 하면 `docs/decisions.md`에 DEC로 기록한다.

**검증**
```powershell
cd backend; .\gradlew test
```
```powershell
cd backend; .\gradlew integrationTest
```
```powershell
docker exec mb-pg psql -U postgres -d market_board -c "select version, description, success from flyway_schema_history"
```

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 3을 진행해줘. CLAUDE.md의 "세션 진행 규칙"대로 구현하면서 설명해줘.
참고: 분석 문서 9장 ①.
- psql로 mb-pg에 접속해 보는 것부터 시작해줘. 자주 쓸 psql 명령(\l, \dt, \d 테이블)도 알려줘.
- design.md 설계의 User, Product를 Flyway SQL(V1)로 작성하고, 각 컬럼과 제약조건이 설계 표의 어느 줄에 해당하는지 대응표로 보여줘.
  앱을 실행해 Flyway가 migration을 적용하는 로그와 psql의 flyway_schema_history 테이블을 보여줘.
- JPA 엔티티를 작성하고, 엔티티와 테이블을 일부러 어긋나게 해서 ddl-auto: validate가 시작을 막는 걸 보여줘.
- "이미 적용된 migration은 수정 금지" 규칙이 왜 필요한지, V1 파일을 고쳤을 때 나는 checksum 오류를 실제로 보여주며 설명해줘.
  Flyway 무료판에는 downgrade(undo)가 없다는 점과, 대신 되돌릴 때는 어떻게 하는지도.
- 여러 번 실행해도 중복이 안 생기는 seed(local 프로필 전용)와 Testcontainers 테스트를 작성하고
  "가격이 음수면 DB가 거절한다" 테스트를 돌려 결과를 보여줘.
- (참고 레포 2) DB 테스트에 integration 태그를 붙이고, test / integrationTest 실행 결과 차이를 보여줘.
  모델을 만들다 정책을 정해야 하는 부분(상품 삭제 시 채팅 보존 등)이 나오면 선택지를 묻고 docs/decisions.md에 기록해줘.
```

---

## STEP 4. Dockerfile: 백엔드·프론트엔드 이미지
- [ ] 완료

**왜**: 멀티스테이지·non-root·화이트리스트 `.dockerignore`(6-1, 6-2장).

**할 일**
1. `backend/Dockerfile`: builder 단계(JDK 이미지, Gradle 파일부터 복사해 의존성 캐시 → `./gradlew bootJar`)
   → runtime 단계(JRE 이미지에 jar만 복사), 전용 사용자로 실행, `EXPOSE 8080`, `ENTRYPOINT ["java", "-jar", "/app/app.jar"]`.
   분석 문서 6-1의 Core API Dockerfile과 거의 같은 모양.
2. `backend/.dockerignore`: `**` 후 필요한 것만 `!` 로 포함, `.env` 재차 제외.
3. `frontend/Dockerfile`: `node` 단계에서 `npm ci && npm run build` → `nginx` 단계에서 `dist/` 서빙.
   `frontend/nginx.conf`: SPA 새로고침 대응(`try_files $uri /index.html`), `/api/` → `http://backend:8080` 프록시.
4. 이미지 크기·레이어 확인, 컨테이너 안에서 `whoami`가 root가 아닌지 확인.

**검증**
```powershell
docker build -t market-board-backend:dev backend
```
```powershell
docker run --rm market-board-backend:dev whoami
```
```powershell
docker build -t market-board-frontend:dev frontend; docker images market-board-*
```

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 4를 진행해줘. ROADMAP의 "세션 진행 규칙"대로 구현하면서 설명해줘.
참고: 분석 문서 6-1, 6-2장.
- backend/Dockerfile은 단순한 한 단계 버전부터 만들고, 멀티스테이지로 개선해서 두 이미지 크기를 실제로 비교해줘.
- 코드 한 줄만 바꿔 다시 빌드했을 때 의존성 설치 단계가 캐시로 건너뛰어지는 걸 빌드 로그로 보여주고, 레이어 캐시를 설명해줘.
- .dockerignore 화이트리스트 방식이 블랙리스트보다 안전한 이유를 ".env가 이미지에 들어가는 사고" 예시로 보여줘.
- frontend/Dockerfile과 nginx.conf를 작성하고, SPA 새로고침 404 문제를 try_files가 어떻게 해결하는지 설명해줘.
- 컨테이너 안에서 whoami를 실행해 root가 아닌지 확인하고, non-root가 왜 중요한지 설명해줘.
```

---

## STEP 5. Docker Compose 로컬 통합 실행
- [ ] 완료

**왜**: "DB가 준비된 뒤 앱 시작", "비밀값 누락 즉시 실패", "데이터는 볼륨에"(6-3장).

**할 일**
1. 루트 `compose.yaml`:
   - `db`: `postgres:17`, `healthcheck: pg_isready`, named volume, 포트는 `127.0.0.1:5432`만.
   - `migrate` 분리 여부 결정: Spring Boot는 앱 시작 시 Flyway를 실행하므로 `backend` 하나로도 됨. 분리한다면 `flyway/flyway` 공식 이미지로
     `db/migration`을 적용하고 종료(`depends_on: db: service_healthy`), backend는 `service_completed_successfully`로 대기. 결정은 decisions.md에.
   - `backend`: `SPRING_DATASOURCE_URL`·`_USERNAME`·`_PASSWORD`는 `${…:?}`로 필수 처리.
   - `frontend`: `127.0.0.1:3000:80`(로컬에서 직접 띄운 backend의 8080과 겹치지 않게), backend에 의존.
   - 업로드 이미지 폴더용 volume (design.md의 이미지 업로드 기능 대비).
2. STEP 3에서 띄운 단독 컨테이너(`mb-pg`) 데이터를 옮길지 결정. 옮긴다면 `pg_dump` → `pg_restore` (분석 문서 9장 ④).
3. 시드 실행 방법을 README에 기록.
4. CLAUDE.md 검증 표에 `docker compose config --quiet`, `docker compose up --build` 추가.
5. ➕ 참고 레포 2: **Compose 계층화**. 공통은 `infra/compose.base.yaml`, 로컬 전용(소스 빌드·호스트 포트)은
   `infra/compose.local.yaml`, 루트 `compose.yaml`은 `include`로 둘을 합치는 진입점만.
   CI 전용 `infra/compose.ci.yaml`: DB를 `tmpfs`(메모리)로, 포트는 열지 않음 → STEP 6에서 사용.
   (환경이 하나뿐일 때 분리가 과하다고 판단되면 이유를 남기고 단일 파일로 두어도 됨 — 세션에서 판단)

**검증**
```powershell
docker compose config --quiet
```
```powershell
docker compose up --build -d; docker compose ps
```
```powershell
curl.exe http://127.0.0.1:3000/api/health/readiness
```
```powershell
docker compose down; docker compose up -d   # 데이터가 남아 있는지 확인
```

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 5를 진행해줘. ROADMAP의 "세션 진행 규칙"대로 구현하면서 설명해줘.
참고: 분석 문서 6-3장.
- compose.yaml에 서비스를 하나씩(db → backend → frontend) 추가하고, 추가할 때마다 docker compose up 결과를 보여줘.
- depends_on 조건 세 가지(service_started / service_healthy / service_completed_successfully)의 차이를 시간 순서 그림으로 설명해줘.
  Flyway를 앱 시작 때 돌리는 것과 migrate 서비스로 분리하는 것의 차이(backend가 여러 개 뜰 때 포함)를 설명하고 내 선택을 물어봐줘.
- ${VAR:-기본값}과 ${VAR:?에러메시지}의 차이를, .env에서 값을 지워 보며 실제 에러 메시지로 보여줘.
- 서비스 이름이 곧 주소(DNS)가 된다는 걸 backend 컨테이너 안에서 db에 접속해 보며 설명해줘.
- docker compose down과 down -v의 차이를 직접 실행해 볼륨이 데이터를 지키는 걸 보여줘.
  STEP 3에서 띄운 단독 DB의 데이터를 옮겨야 하면 pg_dump / pg_restore로 옮겨줘.
- (참고 레포 2) base / local / ci 로 나누는 게 지금 규모에 맞는지 먼저 판단해서 알려주고, 나누기로 하면
  docker compose config 로 합쳐진 최종 결과를 보여주며 include가 어떻게 합치는지 설명해줘.
```

---

## STEP 6. CI: GitHub Actions
- [ ] 완료

**왜**: 영역별 job, 잠금파일 강제, 진짜 DB로 테스트, 컨테이너 통합 검증(7-1, 7-2장).

**할 일**
1. `.github/workflows/ci.yml` (push·pull_request, `permissions: contents: read`, `concurrency`로 중복 실행 취소):
   - `backend` job: `actions/setup-java`(JDK 21) + Gradle 캐시 → wrapper 검증 → `./gradlew build`(lockfile STRICT 검사 포함)
     → `ktlintCheck` → `integrationTest`(Testcontainers가 러너의 Docker로 PostgreSQL을 띄움)
   - `frontend` job: `npm ci` → `npm run lint` → `npm run build`
   - `compose` job: `docker compose up --build -d` → `curl /api/health/readiness` → 실패 시 로그 출력 → `down -v`
2. Actions 버전 고정(최소 메이저 태그, 가능하면 커밋 SHA + 주석).
3. GitHub에서 `main` 브랜치 보호: PR 필수 + 위 job들을 required check로 지정.
   보호를 켠 뒤 CLAUDE.md 5절의 "main 직접 푸시 예외 (STEP 6 전까지만)"를 삭제.
4. 일부러 테스트를 깨뜨린 PR을 올려 CI가 막는지 확인.
5. ➕ 참고 레포 2: **`Required CI` 집계 job** — `needs: [backend, frontend, compose]`, `if: always()`에서 각 결과가
   `success` 또는 "의도한 skip"인지 검사. 브랜치 보호에는 **이것 하나만** 필수 체크로 등록.
6. ➕ 참고 레포 2: **변경 경로 선택** — 첫 job에서 바뀐 경로를 보고 문서만 바뀌면 backend/frontend job을 건너뜀
   (`dorny/paths-filter` 액션 또는 `git diff --name-only`). 집계 job 덕분에 건너뛰어도 PR이 막히지 않음.
7. ➕ 참고 레포 2: backend job 안에서 **빌드 → 단위(`./gradlew test`) → 통합(`./gradlew integrationTest`)** 순서, 앞 단계 실패 시 중단.
   CI 전용 가짜 값은 워크플로 `env`에 `ci-test-only` 형태로. 실패 시 컨테이너 로그를 artifact로 7일 보관.
8. ➕ 참고 레포 2: **`.github/pull_request_template.md`** — 변경 → 동작 → 결정 → 한계 → 남은 일 → 검증 → 한 줄 요약.
9. ➕ 참고 레포 2 (선택): **`.coderabbit.yaml`** — 한국어, `review-ready` 라벨을 붙일 때만 리뷰, `CLAUDE.md`를 리뷰 기준으로.
   CodeRabbit GitHub 앱 설치가 필요(무료 플랜 범위 확인).

**검증**: PR 화면에서 `Required CI`가 초록색, 깨뜨린 PR은 병합 버튼이 막힘. 문서만 바꾼 PR은 backend job이 skip되어도 `Required CI`는 통과.

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 6을 진행해줘. ROADMAP의 "세션 진행 규칙"대로 구현하면서 설명해줘.
참고: 분석 문서 7-1, 7-2장.
- 워크플로 파일의 구조(on / permissions / jobs / steps)를 그림으로 먼저 보여주고, ci.yml을 job 하나씩 추가하며 설명해줘.
- Testcontainers가 GitHub 러너의 Docker로 PostgreSQL을 어떻게 띄워 테스트와 연결하는지 설명해줘(services: postgres 방식과 비교).
- 브랜치 생성 → 푸시 → PR 생성 → Actions 탭에서 로그 읽기까지 명령과 클릭 경로로 안내해줘.
- 일부러 테스트 하나를 깨뜨린 PR로 빨간불을 보고, 로그에서 원인을 찾고, 고쳐서 초록불이 되는 과정을 함께 해줘.
- main 브랜치 보호 규칙(PR 필수, 필수 체크)을 GitHub 설정 화면 클릭 경로로 안내해줘.
- (참고 레포 2) Required CI 집계 job을 만들고, 필수 체크를 job마다 등록할 때와 집계 하나만 등록할 때의 차이를
  "문서만 바꾼 PR" 예시로 보여줘. 변경 경로 선택으로 job이 skip되는 걸 실제 PR로 확인해줘.
- (참고 레포 2) PR 템플릿을 만들고 이번 STEP의 PR 본문을 그 순서대로 함께 작성해줘. CodeRabbit은 설치할지 먼저 물어봐줘.
```

---

## STEP 7. 이미지 발행 (CD 전반부): GHCR
- [ ] 완료

**왜**: "CI를 통과한 커밋만 이미지로 만든다", "태그가 아니라 digest로 추적한다"(7-3장).

**할 일**
1. `.github/workflows/release.yml`: `on: workflow_run: workflows: [CI], types: [completed]` + `branches: [main]`,
   `if: github.event.workflow_run.conclusion == 'success'`.
2. job 권한 `packages: write`, `docker/login-action`(GITHUB_TOKEN), `docker/build-push-action`으로
   `ghcr.io/<계정>/market-board-backend`, `-frontend` 발행. 태그는 커밋 SHA, 출력으로 **digest** 확보.
3. `workflow_run`은 체크아웃할 커밋을 `github.event.workflow_run.head_sha`로 명시해야 함(참고 레포 gate.py가 확인하던 지점).
4. GHCR 패키지 공개/비공개 결정 — 비공개면 STEP 8에서 `imagePullSecret` 필요.
5. ➕ 참고 레포 2: **오래된 실행 차단** — 발행 전에 `gh api repos/$GITHUB_REPOSITORY/commits/main --jq .sha`가
   `head_sha`와 같은지 확인. 다르면 더 새 커밋이 있으므로 발행하지 않음(늦게 끝난 옛 CI가 새 이미지를 덮어쓰는 사고 방지).
6. ➕ 참고 레포 2: **같은 소스면 재빌드 생략** — `git rev-parse <sha>:backend`(폴더의 tree 해시)를 `tree-<해시>` 태그로 붙이고,
   이미 있으면 빌드를 건너뜀. 문서만 바뀐 커밋에서 이미지를 다시 만들지 않음.

**검증**
```powershell
docker pull ghcr.io/<계정>/market-board-backend@sha256:<digest>
```

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 7을 진행해줘. ROADMAP의 "세션 진행 규칙"대로 구현하면서 설명해줘.
참고: 분석 문서 7-3, 7-4장.
- 컨테이너 레지스트리와 GHCR이 무엇인지 먼저 설명하고, 태그와 digest의 차이를 로컬 docker 명령으로 재현해줘
  (같은 태그가 다른 이미지를 가리키게 되는 상황).
- release.yml을 작성하고, workflow_run 트리거로 CI와 이어지는 순서를 순서도로 보여줘. head_sha를 체크아웃하는 이유도.
- 발행이 끝난 뒤 GitHub에서 패키지를 찾는 클릭 경로와, docker pull 이미지@sha256:… 로 받아 실행하는 명령을 안내해줘.
- 패키지를 공개로 둘지 비공개로 둘지 기준을 설명하고 내 선택을 물어봐줘.
- (참고 레포 2) 커밋 두 개를 연달아 병합했을 때 옛 실행이 새 이미지를 덮어쓰는 상황을 시간 순서 그림으로 보여주고,
  HEAD 확인 단계가 그걸 어떻게 막는지 설명해줘. tree 해시 태그로 문서만 바뀐 커밋에서 빌드가 생략되는 것도 실제로 확인해줘.
```

---

## STEP 8. Kubernetes 기초: kind + 손으로 쓴 매니페스트
- [ ] 완료

**왜**: Helm·Argo는 결국 이 YAML들을 만들어 주는 도구입니다. 먼저 날것으로 이해해야 합니다(8-1장).

**사전 준비 (Windows)**: Docker Desktop, `kind`, `kubectl` 설치 (예: `winget install Kubernetes.kind`, `winget install Kubernetes.kubectl`).
참고 레포는 WSL2 사용을 권장했지만 kind는 Windows 네이티브로도 동작합니다. 막히면 WSL2로 전환.

**할 일** (`deploy/kind/cluster.yaml`, `deploy/k8s/*.yaml`)
1. kind 클러스터 생성 (`apiServerAddress: 127.0.0.1`, 노드 이미지 버전 고정).
2. `Namespace` → `Secret`(DB 비밀번호, JWT 키 — **파일은 커밋 금지**, `kubectl create secret`로 생성) → `ConfigMap`(비밀 아닌 설정).
3. PostgreSQL: `StatefulSet` + `PersistentVolumeClaim` + headless `Service`.
4. 마이그레이션: STEP 5의 결정대로 앱 시작 시 Flyway, 또는 `Job`(flyway 이미지).
5. backend: `Deployment`(readinessProbe `/api/health/readiness`, livenessProbe `/api/health/liveness`, resources, `runAsNonRoot`) + `Service`.
6. frontend: `Deployment` + `Service`.
7. 이미지 적재: 로컬 빌드 이미지를 `kind load docker-image`로 넣거나 STEP 7의 GHCR digest 사용.
8. `kubectl port-forward svc/frontend 3000:80`으로 접속.
9. 개발 반영 루프 익히기: `docker build` → `kind load` → `kubectl rollout restart` (참고 레포 `dev.py --watch`를 손으로 하는 것).

**검증**
```powershell
kubectl get pods -n market-board
```
```powershell
kubectl delete pod -n market-board -l app=postgres; kubectl get pods -n market-board -w   # 재생성 후 데이터 유지 확인
```

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 8을 진행해줘. ROADMAP의 "세션 진행 규칙"대로 구현하면서 설명해줘.
참고: 분석 문서 8-1, 8-3장.
- kind와 kubectl 설치 여부 확인부터 시작해서 클러스터를 만들고 kubectl get nodes 결과를 보여줘.
- 쿠버네티스 객체를 "Compose의 무엇에 해당하는가" 대응표로 먼저 설명해줘
  (서비스 → Deployment + Service, volume → PVC, environment → ConfigMap/Secret, migrate → Job).
- 매니페스트를 하나씩 작성하고 apply할 때마다 kubectl get / describe / logs 결과를 보여주며 읽는 법을 설명해줘.
- Pod를 지우면 자동으로 다시 생기는 것, Postgres Pod를 지워도 데이터가 남는 것을 실제로 보여줘.
- 코드 수정 → docker build → kind load → kubectl rollout restart 개발 루프를 한 번 같이 돌려줘.
- 일부러 잘못된 이미지 이름을 넣어 ImagePullBackOff를 만들고, 원인을 진단하는 순서를 보여줘.
```

---

## STEP 9. Helm 차트화
- [ ] 완료

**왜**: STEP 8의 YAML 반복을 템플릿 하나 + 환경별 values로 정리. 템플릿 안에 실수 차단 장치(8-2, 8-3장).

**할 일**
1. `deploy/helm/market-board/` 차트: backend·frontend 템플릿, migrate Job(STEP 5에서 분리하기로 했다면) (PostgreSQL은 별도 차트 또는 공식 차트 사용 결정).
2. `deploy/environments/local.yaml`: 이미지 repository·digest, 리소스, 설정값.
3. 가드레일 추가: digest 없으면 `fail`(로컬 모드 예외), `env`에 `PASSWORD|SECRET|TOKEN`으로 끝나는 키가 있으면 `fail`.
4. (migrate Job이 있다면) Helm hook(`pre-install,pre-upgrade`)으로 둘지 결정하고 이유 기록.
5. CI에 `helm lint --strict`, `helm template` job 추가.

**검증**
```powershell
helm lint deploy/helm/market-board -f deploy/environments/local.yaml --strict
```
```powershell
helm upgrade --install market-board deploy/helm/market-board -n market-board -f deploy/environments/local.yaml
```
```powershell
helm history market-board -n market-board; helm rollback market-board 1 -n market-board
```

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 9를 진행해줘. ROADMAP의 "세션 진행 규칙"대로 구현하면서 설명해줘.
참고: 분석 문서 8-2, 8-3장.
- STEP 8의 YAML과 Helm 템플릿을 나란히 놓고, 어떤 값이 values 파일로 빠졌는지 보여줘.
- helm template으로 렌더링 결과를 확인하고, install → upgrade → history → rollback을 실제로 실행해줘.
- 가드레일을 넣은 뒤, 비밀번호를 env에 넣었을 때 helm template이 실패하는 걸 실제 에러 메시지로 보여줘.
- migrate Job을 Helm hook으로 둘지 판단하고 그 이유를 설명해줘.
- CI에 helm lint / helm template 검사를 추가해줘.
```

---

## STEP 10. GitOps: Argo CD + 자동 이미지 승격
- [ ] 완료

**왜**: "배포 = Git의 values 한 줄 변경"(7-3, 8-5장). 사람이 `helm upgrade`를 치지 않습니다.

**할 일**
1. kind에 Argo CD 설치, UI 접속(`port-forward`), 초기 admin 비밀번호 확인.
2. `deploy/argocd/application.yaml`: repoURL=내 GitHub, path=`deploy/helm/market-board`, valueFiles=`../../environments/local.yaml`.
   처음엔 `automated` 없이 **수동 sync**.
3. `release.yml`에 promotion 단계 추가: 발행한 digest를 `deploy/environments/local.yaml`에 기록 →
   `helm lint`/`helm template` 통과 시 `github-actions[bot]`이 `main`에 커밋
   (GITHUB_TOKEN push는 새 workflow를 트리거하지 않아 무한 루프 없음 — 참고 레포와 같은 방식).
4. 비공개 GHCR이면 클러스터에 `imagePullSecret` 생성(`read:packages` 권한만 가진 토큰, Git에 커밋 금지).
5. 흐름 확인 후 `automated: {prune: true, selfHeal: true}`로 전환 여부 결정.
6. dev 모드 vs gitops 모드 규칙을 CLAUDE.md에 기록 (Argo가 관리하는 리소스를 손으로 바꾸면 selfHeal이 되돌림).

**검증**: 코드 한 줄 수정 → PR → 병합 → CI → 이미지 발행 → bot 커밋 → Argo에서 새 digest로 Pod 교체까지 **손대지 않고** 진행됨.

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 10을 진행해줘. ROADMAP의 "세션 진행 규칙"대로 구현하면서 설명해줘.
참고: 분석 문서 7-3, 7-4, 8-5, 8-6장.
- GitOps를 "push 방식 배포 vs pull 방식 배포" 그림으로 먼저 설명해줘.
- Argo CD 설치, UI 접속(port-forward), 초기 admin 비밀번호 확인 명령을 안내해줘.
- Application을 등록하고 수동 Sync한 뒤, UI의 리소스 트리를 읽는 법을 설명해줘.
- release.yml에 digest를 values 파일에 커밋하는 단계를 추가하고, bot 커밋이 무한 루프를 만들지 않는 이유를 설명해줘.
- 코드 한 줄 수정 → PR → 병합 → CI → 이미지 발행 → bot 커밋 → Argo 배포까지 전 과정을 함께 따라가며
  단계마다 어디를 보면 진행 상황을 알 수 있는지 안내해줘.
- kubectl로 손으로 바꾼 설정을 selfHeal이 되돌리는 걸 보여줘.
```

---

## STEP 11. (선택) 확장
- [ ] Ingress: `ingress-nginx` + kind `extraPortMappings`로 `http://localhost`에서 port-forward 없이 접속
- [ ] DB 백업/복구: `pg_dump` CronJob → 복원 리허설 (참고 레포 10/5 이후 작업의 축소판)
- [ ] 클라우드 배포: EKS(참고 레포 후반) 또는 저렴한 단일 VM + k3s. 비용·삭제 절차를 먼저 정하고 시작
- [ ] 관측: 로그 수집, `/metrics`

**세션 시작 프롬프트**
```
docs/study/ROADMAP.md 의 STEP 11 중 <항목>을 진행해줘. ROADMAP의 "세션 진행 규칙"대로 구현하면서 설명해줘.
현재 클러스터 상태를 먼저 확인하고, 이 항목이 왜 필요한지와 비용·위험
(클라우드라면 예상 요금과 리소스 삭제 절차)을 먼저 설명한 뒤 시작해줘.
```
