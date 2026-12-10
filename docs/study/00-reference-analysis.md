# 참고 레포 분석: SKN34-4th-1Team(GovBiz)은 작업 기반을 어떻게 만들었나

> 대상: https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-4th-1Team
> 분석 범위: 첫 커밋 `2d6b1c21`(2026-09-20) ~ 최신 `a07e8d1d`(2026-10-22), 전체 **1,191개 커밋**
> 목적: "처음에 무엇을 어떤 순서로 깔았는지"를 이해하고 market-board에 맞게 줄여서 적용하기

---

## 0. 한 장 요약

| 영역 | 이 팀이 한 일 | 한 줄 핵심 |
|---|---|---|
| AGENTS.md | AI 코딩 에이전트(Codex)가 읽는 **팀 규칙서**를 루트에 둠 | "어디에 무엇을, 어떻게 이름 짓고, 무엇으로 검증하나"를 글로 고정 |
| 디렉토리 | `frontend/ · backend/ · infrastructure/ · docs/ · .github/` **모노레포** | 서비스마다 자기 Dockerfile·잠금파일·README·테스트를 따로 가짐 |
| 아키텍처 | React → Core API(Spring) → 서비스별 DB, AI(FastAPI)·Catalog·Ops(Django) 분리 | **서비스 하나 = DB 하나.** 남의 DB는 직접 못 건드리고 HTTP로만 받음 |
| 의존성 | `uv.lock`, `gradlew`, 루트 `pnpm-lock.yaml` 하나 | 잠금파일 + CI에서 "잠금파일과 다르면 실패" |
| Docker | 멀티스테이지 빌드, non-root 사용자, 화이트리스트 `.dockerignore` | 작고 안전하고 재현 가능한 이미지 |
| Compose | `healthcheck` + `depends_on: service_healthy`, 필수 env는 `${X:?}` | "DB가 진짜 준비된 뒤에 앱 시작", "비밀값 빠지면 즉시 실패" |
| CI | 영역별 job(웹·모바일·Core·AI·컨테이너 통합), push·PR 모두 실행 | 바뀐 영역을 **깨끗한 환경에서** 다시 빌드·테스트 |
| CD | CI 성공 → GHCR 이미지 발행 → 이미지 **digest**를 Git에 커밋 → Argo CD가 배포 | "배포 = Git 파일 한 줄 바뀜" (GitOps) |
| Kubernetes | kind(로컬 클러스터) + Helm 차트 1개를 4개 서비스가 values로 재사용 | 차트 템플릿 안에 안전장치(`latest` 금지, 비밀값 env 금지 등) |
| DB 동기화 | Flyway 마이그레이션, UPSERT 수집 규칙, 서비스 간 snapshot 복제, 기존 볼륨 재사용 | "되돌릴 수 없는 것은 막고, 실패하면 기존 데이터를 지킨다" |

---

## 1. 먼저 알아야 할 사실: 첫 커밋은 "빈 프로젝트"가 아니었다

첫 커밋 하나에 **파일 2,385개, 60만 줄**이 들어 있습니다. 커밋 메시지는
`초기화: GovBiz 애플리케이션과 GitOps 인프라 통합`.

즉 이 팀은 3차 프로젝트에서 따로 키운 두 저장소(`GovBiz` 앱, `GovBiz-infra` 인프라)를
**하나의 모노레포로 합치면서** 4차 프로젝트를 시작했습니다.
그래서 "처음부터 완벽한 기반을 설계했다"기보다 **이미 돌아가던 것을 정리·통합**한 결과입니다.

### 시간 순서로 본 흐름

| 날짜 | 커밋 | 무엇이 생겼나 |
|---|---|---|
| 09-20 | `2d6b1c21` | 앱 + 인프라 통합. AGENTS.md, compose, Dockerfile, CI 7종, Helm·Argo·kind 전부 포함 |
| 09-20 | `c358f7d0` | **개인 포크 기반** 개발/배포 흐름 (`fork_cluster.py`, `dev.py`) |
| 09-20 | `b98ebc51` | 처음으로 `github-actions[bot]`이 "이미지 digest 자동 갱신" 커밋 → CD 체인 첫 동작 |
| 09-21 | `1103e8e4`, `b9f77bf0` | 비공개 GHCR 준비 도구, 이미지 불필요 파일 제거 |
| 09-21 | `8fcc8acc`, `0c9e6e84` | 로컬 Kubernetes 외부 연동, **Windows 설치 안내** |
| 09-22 ~ | `e250616b` … | 팀원들이 기능 개발 시작 (인증, 문서처리, LLMOps 등) |
| 09-29 | `69f5db06` | **배포 흐름 단순화** — 별도 배포 브랜치·PR 자동화를 걷어냄 |
| 10-01 | `f25099e1` | 필수 CI 통과해야 병합되는 정책 |
| 10-05 ~ | | DB 암호화 백업·격리 복원 검증, 최초 migration 경로 |
| 10-06 ~ | | Argo CD 전환 사전검사, 공개 GHCR 전환 |
| 후반 | | AWS **EKS** 배포(`infrastructure/eks/`, `eks-release.yml`) |

**교훈 두 가지**

1. 기반은 "한 번에" 완성되지 않았습니다. 처음엔 크게 만들고, 9/29에 **복잡했던 배포 자동화를 오히려 줄였습니다.**
   → 우리는 처음부터 작게 시작하는 게 맞습니다.
2. 1,191개 커밋 중 인프라 관련이 매우 많습니다. 인프라를 **앱 기능과 같은 무게로** 다뤘다는 뜻입니다.

### 팀 Git 작업 방식

- 교육기관 원본 = **제출·병합 대상**(`upstream`). 각자 자기 계정에 **포크**(`origin`).
- 작업 단위마다 브랜치 `skn34-1`, `skn-62` … → 원본에 PR → 병합.
- 병합 후 각자 포크의 `main`을 원본과 동기화 → **그 포크의 CI가** 이미지를 발행하고 자기 PC 클러스터에 배포.
- 학교 organization에는 절대 이미지를 올리지 않도록 workflow 조건으로 막음
  (`if: github.repository_owner != 'SKNETWORKS-FAMILY-AICAMP' && github.event.repository.fork`).

> market-board는 1인 프로젝트이므로 포크 구조는 필요 없습니다. **브랜치 → PR → CI 통과 → main 병합**만 가져오면 됩니다.

---

## 2. AGENTS.md — AI가 읽는 팀 규칙서

### 무엇인가
Codex·Claude 같은 코딩 에이전트는 작업을 시작할 때 루트의 규칙 파일을 읽습니다
(Codex는 `AGENTS.md`, Claude Code는 `CLAUDE.md`). 사람에게도 그대로 "코딩 컨벤션 문서"가 됩니다.

### 이 팀의 AGENTS.md 구성 (최신 253줄)

```
# Codex 구현 지침
## 적용 범위            ← 어떤 규칙이 어느 폴더에 적용되는지
## AI Service 구현 규칙
   ### 단순성 우선       ← "요청한 기능만", "나중에 필요할지도"로 구조 추가 금지
   ### 추상화 제한       ← 인터페이스/베이스클래스는 구현체 2개 이상일 때만
   ### 현재 제품 정책     ← 장애를 정상 응답으로 숨기는 fallback 금지
   ### 변경 범위와 검증
## Core API 구조 및 명명 규칙
   ### 기능 중심 배치     ← 기능 폴더 안에 controller/service/repository
   ### 역할별 이름        ← Controller·Service·Client·Mapper·Repository 접미사 규칙
   ### Helper 규칙
   ### MySQL 및 MyBatis 영속성 규칙  ← Controller → Service → Repository → Mapper → DB
   ### 스키마와 데이터 동기화 규칙    ← (아래 9장에서 자세히)
   ### 데이터베이스 검증             ← H2 금지, 진짜 MySQL(Testcontainers)로 테스트
   ### 의존 방향과 변경 원칙
## 변경 범위별 검증      ← "무엇을 바꿨으면 어떤 명령을 돌려야 하는가" 표
```

### 잘 만든 포인트
- **검증 매트릭스**: "Core 코드를 바꿨다 → `./gradlew test`", "프론트를 바꿨다 → `pnpm test && lint && build`",
  "문서만 바꿨다 → `git diff --check`만". 에이전트도 사람도 "다 됐다"의 기준이 같아집니다.
- **금지 규칙이 구체적**: `SELECT *` 금지, `${...}` 문자열 치환 금지, 적용된 migration 수정 금지,
  비밀번호를 코드·migration에 넣기 금지.
- **"모르면 묻는다" 지점이 명시**: 새 production 의존성 추가, 되돌리기 어려운 migration은 사용자 승인 필요.

### market-board에 적용할 때
- Claude Code를 쓰므로 `CLAUDE.md`로 만듭니다(내용은 같은 성격).
- 이 프로젝트는 Claude가 구현하고 설명하는 **학습 세션** 방식으로 진행합니다. CLAUDE.md에
  "바뀐 파일·명령어·코드를 보여주며 단계별로 설명한다" 같은 세션 진행 규칙을 적어 두면
  세션마다 같은 약속을 반복하지 않아도 됩니다. (규칙 원문: [ROADMAP.md](ROADMAP.md)의 "세션 진행 규칙")

---

## 3. 디렉토리 구조

```
SKN34-4th-1Team/
├─ AGENTS.md                  에이전트·팀 규칙
├─ README.md                  현재 상태·실행 방법 (기획/회고는 docs/로 분리)
├─ .env.example               필요한 환경변수 목록 (값은 비움)
├─ compose.yaml               로컬 통합 실행 진입점 (include로 쪼갬)
├─ package.json / pnpm-workspace.yaml / pnpm-lock.yaml   Node 워크스페이스 (잠금파일은 루트 하나)
├─ frontend/
│  ├─ web/                    React(Vite) + Dockerfile.dev
│  ├─ mobile/                 React Native
│  └─ packages/shared/        웹·앱 공통 타입·계약
├─ backend/
│  ├─ core-service/           Kotlin Spring Boot (Dockerfile, gradlew, src, README)
│  ├─ catalog-service/        공고 수집 전용 Spring Boot
│  ├─ ai-service/             Python FastAPI (pyproject.toml + uv.lock + Dockerfile)
│  └─ ops-service/            Django 관리/LLMOps
├─ infrastructure/
│  ├─ compose.yaml …          서비스 정의 본체
│  ├─ gitops/
│  │  ├─ charts/              Helm 차트 (govbiz-service, govbiz-local-data)
│  │  ├─ environments/        환경별 values (local, portfolio, fork …)
│  │  ├─ argocd/              Argo CD Application/Project
│  │  ├─ kind/local.yaml      로컬 클러스터 정의
│  │  └─ scripts/             검사·배포 파이썬 스크립트 + 각각의 test_*.py
│  ├─ release/                이미지 발행 게이트(gate.py, publish.py)
│  ├─ seed/                   데모 데이터 SQL
│  └─ stubs/                  외부 API 가짜 서버 (OpenAI, 공공API) — 비용 없이 통합 테스트
├─ evaluation/                AI 품질 평가 도구
├─ docs/                      설계·검증 기록
└─ .github/workflows/         CI·CD
```

### 핵심 규칙
1. **서비스 폴더는 자급자족**: 각 서비스 폴더 안에 `Dockerfile`, `.dockerignore`, 잠금파일, `README.md`, `tests`.
   → 서비스 하나만 떼어서 빌드·테스트할 수 있습니다.
2. **이름 통일**: 폴더명 = Compose 서비스명 = Kubernetes Deployment/Service명 = 내부 DNS
   (`core-service`, `ai-service` …). 어디서 보든 같은 이름이라 헷갈리지 않습니다.
3. **인프라 코드도 코드**: `infrastructure/gitops/scripts/*.py` 마다 `test_*.py`가 붙어 있고 CI에서 돌립니다.
4. **README는 "지금 상태"만**: 3차 프로젝트 소개·회고는 `docs/third-project/README.md`로 분리.

---

## 4. 시스템 아키텍처

```
               ┌──────────── 사용자 ────────────┐
               │  Web(React)   Mobile(RN)       │
               └──────┬─────────────────────────┘
                      │ HTTPS /api
               ┌──────▼──────┐   내부 HTTP + 토큰   ┌──────────────┐
               │ core-service│◄────────────────────│catalog-service│── catalog-mysql
               │ (Spring)    │  snapshot 복제        │ (공고 수집)    │── Elasticsearch
               └─┬──┬──┬──┬──┘                      └──────┬───────┘
     core-mysql ◄┘  │  │  └► RabbitMQ (비동기 작업)          │ 색인 요청
            Redis ◄─┘  │                                   ▼
                       └──────────── HTTP ────────► ai-service (FastAPI) ── Qdrant, OpenAI

               ops-service (Django, 관리자/LLMOps) ── ops-mysql
```

### 원칙
- **DB 소유권**: 서비스마다 자기 DB. Core는 Catalog DB 주소조차 모릅니다. 남의 데이터는 **HTTP API로만** 받습니다.
- **내부 통신 인증**: 서비스 사이 호출도 `Authorization: Bearer <CATALOG_INTERNAL_TOKEN>` (32자 이상) 필요.
- **외부 의존성은 가짜로 대체 가능**: `infrastructure/stubs/`의 OpenAI·공공API 스텁으로 CI에서 비용 0원 통합 테스트.

### market-board에 적용할 때
우리는 **서비스 1개(FastAPI) + DB 1개(PostgreSQL) + 프론트 1개(React)** 면 충분합니다.
MSA 분리, RabbitMQ, Elasticsearch, Qdrant는 지금 문제를 풀지 않으므로 가져오지 않습니다.

```
Browser ─► frontend (React 빌드 결과를 nginx가 서빙, /api는 backend로 프록시)
                └─► backend (FastAPI/uvicorn) ─► PostgreSQL
                         └─► 업로드 이미지 저장소 (Docker volume → k8s PVC)
```

---

## 5. 의존성 관리

| 언어 | 정의 파일 | 잠금 파일 | CI에서 잠금 강제 |
|---|---|---|---|
| Python (AI, Ops) | `pyproject.toml`, `.python-version` | `uv.lock` | `uv lock --check`, `uv sync --locked` |
| Kotlin (Core, Catalog) | `build.gradle` | Gradle wrapper(`gradlew` + `gradle-wrapper.properties`) | `./gradlew clean build` |
| Node (웹, 앱) | 각 `package.json` + `pnpm-workspace.yaml` | **루트 `pnpm-lock.yaml` 하나** | `pnpm install --frozen-lockfile` |

그 밖에 고정한 것들:
- 런타임 버전: Python 3.12, JDK 21, Node 24 — Dockerfile·CI·문서가 같은 버전.
- Docker 베이스 이미지 태그: `python:3.12-slim-bookworm`, `mysql:8.4`, `redis:8.2.9-alpine`.
- GitHub Actions: `actions/checkout@3d3c42e…  # v7.0.1` 처럼 **커밋 SHA로 고정**(태그는 바뀔 수 있으므로).
- CI에서 내려받는 helm·kubectl은 **sha256 체크섬 검증** 후 사용.

### market-board 현재 상태와 차이
- 루트 `requirements.txt`는 `pip freeze` 결과인데, `backend/app/database.py`가 쓰는
  `sqlalchemy`, `python-dotenv`, PostgreSQL 드라이버가 **빠져 있습니다**. (`uvicorn`도 없음)
- 직접 설치한 패키지와 딸려온 패키지가 섞여 있어 무엇이 "진짜 의존성"인지 알기 어렵습니다.
  → `backend/pyproject.toml`(직접 의존성만) + `uv.lock`(전부 고정)으로 옮기는 것을 추천합니다.

---

## 6. Docker와 Compose

### 6-1. Dockerfile 패턴 (예: `backend/core-service/Dockerfile`)

```dockerfile
FROM eclipse-temurin:21-jdk-jammy AS builder        # ① 빌드 전용 단계 (JDK 포함, 무거움)
COPY gradlew gradle build.gradle settings.gradle ./  # ② 의존성 정의부터 복사 → 캐시 재사용
COPY src ./src
RUN --mount=type=cache,target=/root/.gradle ./gradlew bootJar   # ③ 빌드 캐시 마운트

FROM eclipse-temurin:21-jre-jammy AS runtime        # ④ 실행 단계 (JRE만, 가벼움)
RUN groupadd --system govbiz && useradd --system --gid govbiz ... govbiz
COPY --from=builder --chown=govbiz:govbiz /workspace/application.jar /app/application.jar
USER govbiz:govbiz                                   # ⑤ root가 아닌 사용자로 실행
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/application.jar"]
```

Python 서비스(`ai-service`)도 같은 구조입니다: `uv`로 builder에서 `.venv`를 만들고 runtime에는 `.venv`와 `app/`만 복사.
`CMD ["python", "-m", "uvicorn", "app.main:create_app", "--factory", "--host", "0.0.0.0", "--port", "8000"]`.

### 6-2. `.dockerignore`는 "화이트리스트"

```
**                 # 일단 전부 제외하고
!pyproject.toml    # 필요한 것만 다시 포함
!uv.lock
!app/
!app/**
**/.env            # 그 안에서도 비밀/캐시는 다시 제외
**/__pycache__
```
→ `.env`나 로컬 가상환경이 실수로 이미지에 들어가는 사고를 원천 차단합니다.

### 6-3. Compose 패턴

- 루트 `compose.yaml`은 `include:`로 여러 파일을 합치는 **진입점** 역할만 합니다.
- 모든 상태 저장 서비스(MySQL, Redis, RabbitMQ, ES)에 `healthcheck`가 있고, 앱은
  ```yaml
  depends_on:
    mysql: {condition: service_healthy}
  ```
  로 **DB가 실제로 응답할 때까지** 기다립니다.
- 환경변수 문법을 의도적으로 구분합니다.
  - `${MYSQL_PASSWORD:-govbiz-local}` → 없으면 로컬용 기본값
  - `${OPENAI_API_KEY:?OPENAI_API_KEY is required}` → **없으면 즉시 실행 실패**
- 포트 공개는 최소한: DB는 `127.0.0.1:3306:3306`(내 PC에서만), Redis·RabbitMQ는 아예 공개 안 함.
- 데이터는 named volume(`mysql-data:/var/lib/mysql`)에 둠 → 컨테이너를 지워도 데이터 유지.
- MySQL 문자셋을 command로 고정: `--character-set-server=utf8mb4` (한글 깨짐 방지).
- 컨테이너 이름(`container_name`)을 고정하지 않음 → 같은 PC에서 프로젝트 여러 개를 띄워도 충돌 없음.

---

## 7. CI/CD

### 7-1. 워크플로 목록 (초기 → 최신)

| 파일 | 언제 | 하는 일 |
|---|---|---|
| `ci.yml` | 모든 push·PR | 웹·모바일·Core·AI 각각 빌드/테스트 + **컨테이너 통합**(compose up 후 검증 스크립트) |
| `catalog-ci.yml`, `ops-ci.yml`, `llmops-ci.yml` | push·PR | 서비스별 추가 검증 (실제 MySQL로 통합 테스트 등) |
| `infra-ci.yml` | push·PR | Helm lint/template, 매니페스트 검사, 인프라 스크립트 테스트 (Ubuntu·Mac·Windows 매트릭스) |
| `msa-images.yml` | 위 CI들이 **성공한 뒤** (`workflow_run`) | 서비스별 이미지를 빌드해 **GHCR**에 발행 |
| `msa-promotion.yml` (초기) | 이미지 발행 성공 뒤 | 새 이미지 digest를 `environments/fork/*.yaml`에 쓰고 bot이 커밋 |
| `local-release.yml`, `eks-release.yml` (후기) | CI 성공 뒤 | 로컬 Argo / AWS EKS 릴리스 |

### 7-2. CI job 하나의 모양

```yaml
permissions:
  contents: read                    # 기본 권한은 읽기만
jobs:
  ai-service:
    runs-on: ubuntu-24.04
    services:
      qdrant: {image: qdrant/qdrant:v1.17.1, ports: ["6333:6333"]}   # 테스트용 의존 서비스
    defaults: {run: {working-directory: backend/ai-service}}
    steps:
      - uses: actions/checkout@<sha>  # v7.0.1
      - run: uv lock --check          # 잠금파일이 최신인가
      - run: uv sync --locked --extra dev
      - run: uv run --locked --extra dev python -m pytest
      - run: uv build
```

### 7-3. CD 체인 (GitOps) — 가장 중요한 그림

```
 PR 병합 → main push
     │
     ▼
 [CI 전부 통과] ──workflow_run──► [이미지 발행]
                                    gate.py: "main의 이 커밋이 정말 모든 CI를 통과했나?" 다시 확인
                                    publish: 서비스별 docker build → ghcr.io/<계정>/<서비스>
                                    결과: 이미지 digest(sha256:...) 영수증 저장
     │
     ▼
 [promotion] digest를 Git의 values 파일에 기록
     environments/fork/core-service.yaml
       image:
         digest: sha256:a29bfa...      ← 이 한 줄이 바뀜
     helm lint / helm template / git diff --check 로 검증 후
     github-actions[bot]이 main에 커밋
     │
     ▼
 [Argo CD] Git의 values가 바뀐 것을 보고 클러스터에 반영 (처음엔 수동 sync)
```

왜 태그(`:latest`, `:v1`)가 아니라 **digest**인가? 태그는 나중에 다른 이미지를 가리키도록 바뀔 수 있지만,
digest는 이미지 내용의 해시라서 "Git에 적힌 것 = 실제로 돌아가는 것"이 보장됩니다.

### 7-4. 안전장치
- 기능 스위치: 저장소 변수 `vars.MSA_RELEASE_ENABLED == 'true'`일 때만 발행 → clone만으로는 아무 일도 안 일어남.
- `environment: msa-release` → GitHub Environment 승인/비밀값 범위 제한.
- bot 커밋은 `GITHUB_TOKEN`으로 push → 새 workflow를 트리거하지 않아 **무한 루프 방지**.
- `concurrency` 그룹으로 발행이 동시에 두 번 돌지 않게 함.

### 7-5. 9/29 단순화에서 배울 점
초기에는 "배포 후보 브랜치 → 자동 PR → 수동 병합" 같은 단계가 더 있었는데,
`69f5db06`에서 **별도 배포 브랜치와 PR 자동화를 제거**했습니다. 자동화 단계가 많을수록 깨질 곳도 많습니다.

---

## 8. Kubernetes와 GitOps

### 8-1. 로컬 클러스터: kind
```yaml
# infrastructure/gitops/kind/local.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  apiServerAddress: "127.0.0.1"     # 내 PC에서만 접근
nodes:
  - role: control-plane
    image: kindest/node:v1.36.4@sha256:...   # 노드 이미지까지 digest 고정
```
kind = Docker 컨테이너 안에 Kubernetes를 띄우는 도구. 노트북에서 진짜 k8s를 연습하기 좋습니다.
(이 팀은 Windows에서 **WSL2 Ubuntu** 안에서 실행하도록 안내했습니다.)

### 8-2. Helm 차트 하나를 서비스 4개가 재사용
```
charts/govbiz-service/          ← 범용 "서비스 1개" 차트
  templates/deployment.yaml
  templates/service.yaml
  values.yaml                   ← 기본값
environments/portfolio/core-service.yaml   ← 서비스별·환경별 값만 덮어씀
environments/portfolio/ai-service.yaml
```
`environments/portfolio/core-service.yaml` 예시:
```yaml
serviceName: core-service
image: {repository: ghcr.io/..., digest: sha256:a29b...}
port: 8080
healthPath: /api/v1/health
env:                                  # 비밀 아닌 설정
  SPRING_DATASOURCE_URL: jdbc:mysql://core-mysql:3306/govbiz_core
  AI_SERVICE_BASE_URL: http://ai-service:8000
secretName: core-runtime              # 비밀값은 k8s Secret에서 주입
secretKeys: [SPRING_DATASOURCE_PASSWORD, ACCOUNT_JWT_SECRET]
```

### 8-3. 차트 템플릿 속 안전장치 (`deployment.yaml` 상단)
```gotemplate
{{- if not .Values.image.digest -}}  → localMode가 아니면 digest 필수, latest 태그 금지
{{- if ne (int .Values.replicas) 1 -}} fail "replicas must remain 1 ..."
{{- range $key, $value := .Values.env -}}
  {{- if regexMatch "(?i)(PASSWORD|SECRET|TOKEN|API_KEY)$" $key -}}
    {{- fail "... must be injected through secretKeys, not env" -}}
```
→ 실수로 비밀번호를 평문 env에 넣으면 **`helm template` 단계에서 실패**합니다.

그 외 Pod 보안 기본값: `runAsNonRoot`, `readOnlyRootFilesystem`, `capabilities: drop [ALL]`,
`automountServiceAccountToken: false`, `startupProbe`/`readinessProbe`/`livenessProbe`,
`strategy: Recreate`(DB 쓰는 프로세스가 동시에 두 개 뜨지 않도록).

### 8-4. DB는 별도 차트
`charts/govbiz-local-data/` — MySQL StatefulSet + PVC, Redis 등. 앱 차트와 수명주기를 분리.

### 8-5. Argo CD
서비스마다 `Application` 하나:
```yaml
spec:
  source:
    repoURL: https://github.com/.../SKN34-4th-1Team.git
    targetRevision: main
    path: infrastructure/gitops/charts/govbiz-service
    helm: {valueFiles: [../../environments/portfolio/core-service.yaml]}
  destination: {namespace: govbiz-msa}
  syncPolicy:
    automated: {enabled: false}       # 처음엔 수동 sync로 시작
```

### 8-6. 두 가지 실행 모드 (dev vs gitops)
| 모드 | 반영 대상 | 흐름 |
|---|---|---|
| `dev` | 내 PC에 저장한 코드 (커밋 전 포함) | 로컬 `docker build` → `kind load` → Deployment 이미지 교체 (`dev.py --watch`가 2초마다 감시) |
| `gitops` | main에 병합되고 CI 통과한 코드 | GHCR 이미지 → Argo CD가 배포 |
같은 Deployment를 Argo와 개발 도구가 동시에 고치지 않도록, dev 모드로 갈 때 Argo Application을 떼어 냅니다.

---

## 9. DB 데이터 동기화 — 네 가지 의미

이 레포에서 "DB 동기화"는 네 가지 다른 문제를 가리킵니다. market-board에 필요한 것은 ①, ④입니다.

### ① 스키마 동기화: 마이그레이션 도구 (Flyway)
- 스키마 변경은 **`db/migration/V{번호}__{설명}.sql` 파일로만**.
- **이미 적용됐을 수 있는 migration은 절대 수정·삭제 금지** → 고칠 게 있으면 다음 번호 파일을 추가.
- 고유성·참조 무결성은 앱 코드뿐 아니라 **DB 제약조건으로도** 보장.
- 되돌리기 어려운 migration(데이터 삭제 등)은 사람 승인 필수.
- 테스트는 H2 같은 가짜 DB가 아니라 **운영과 같은 MySQL 8.4**(Testcontainers)로.

> market-board 대응: **Alembic**(SQLAlchemy용 마이그레이션 도구) + 진짜 PostgreSQL로 테스트.

### ② 외부 데이터 수집 규칙 (공공 API → DB)
- 외부 API 호출은 DB transaction **밖에서**. 전부 받아서 검증한 뒤 짧은 transaction 한 번으로 반영.
- 같은 데이터를 두 번 넣어도 결과가 같게(**UPSERT, 멱등성**).
- 일부 페이지 실패·건수 불일치면 "전체 실패"로 보고 **기존 데이터를 지우지 않음**.

### ③ 서비스 간 데이터 복제 (Catalog → Core)
- Catalog가 원본을 소유하고, Core는 내부 HTTP로 **snapshot**을 받아 자기 DB에 "읽기용 복사본(projection)"을 만듦.
- `revision`(버전), 건수, 지문(fingerprint)을 검사하고 이상하면 **이전 데이터 유지**.

### ④ 환경 간 데이터 이동·보존
- `compose.existing-data.yaml`: 예전 개발 데이터 볼륨을 `external: true`로 연결
  → 볼륨이 없으면 "빈 DB를 새로 만드는" 대신 **명시적으로 실패**.
- `infrastructure/seed/*.sql`: 데모 데이터.
- 후반에는 Ops DB를 **암호화 백업 → 격리된 곳에 복원 → 검증 → Kubernetes로 이전**하는 절차까지 만듦.

---

## 10. market-board에 가져올 것 / 버릴 것

| 가져온다 | 이유 |
|---|---|
| `CLAUDE.md` 규칙서 (구조·명명·검증 매트릭스·세션 진행 규칙) | 세션이 바뀌어도 같은 기준 유지 |
| `backend/ · frontend/ · deploy/ · docs/` 구조, 폴더별 자급자족 | 서비스별 빌드·테스트 가능 |
| 잠금파일 + CI에서 잠금 강제 (`uv.lock`, `package-lock.json`) | "내 PC에선 되는데" 방지 |
| 멀티스테이지 Dockerfile, non-root, 화이트리스트 `.dockerignore` | 작고 안전한 이미지 |
| Compose `healthcheck` + `service_healthy`, `${X:?}` | 순서 문제·비밀값 누락을 즉시 발견 |
| Alembic 마이그레이션 + "적용된 migration 수정 금지" | 스키마 이력 보존 |
| 진짜 PostgreSQL로 테스트 (CI service container) | SQLite와 동작 차이 제거 |
| CI(영역별 job) → GHCR 이미지(digest) → values 커밋 → Argo CD | GitOps의 핵심 흐름 |
| Helm 차트 템플릿 안의 가드레일 | 실수를 배포 전에 차단 |

| 버린다 (지금은) | 이유 |
|---|---|
| MSA 4개 서비스 분리, 서비스 간 snapshot 복제 | 서비스가 하나뿐 |
| RabbitMQ, Redis, Elasticsearch, Qdrant | 현재 기능에 불필요 |
| 팀원별 포크 + 개인 GHCR + gate.py 같은 수십 개 검사 스크립트 | 1인 프로젝트에 과함 |
| LLMOps, 평가 파이프라인, 모바일 | 범위 밖 |
| EKS | 로컬 kind로 원리를 익힌 뒤 선택 |

다음 문서: [ROADMAP.md](ROADMAP.md) — 이 내용을 market-board에 단계별로 적용하는 학습 진도표.
