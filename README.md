# market-board

개인 간 중고 물품 거래를 위한 웹 게시판입니다. 회원은 상품을 등록·수정하고, 다른 사람의 상품을 찜하거나 댓글·채팅으로 문의할 수 있습니다.

## 무엇인가

- **목적**: 인증·인가, CRUD, URL 라우팅, DB 관계 설계 같은 웹 서비스의 기본 동작을 직접 구현해 보고,
  같은 앱을 Docker → CI → Kubernetes → GitOps 순서로 배포하며 인프라를 익히는 학습 프로젝트입니다.
- **구성**: React(프론트엔드) → Kotlin + Spring Boot(백엔드, Spring Data JPA·Flyway) → PostgreSQL, 인증은 JWT.

| 문서 | 내용 |
|---|---|
| [docs/design.md](docs/design.md) | 기획: 기능, 페이지·API URL, 테이블 설계 |
| [CLAUDE.md](CLAUDE.md) | 작업 규칙: 구조, 계층, 명명, 금지 규칙, 검증 명령 |
| [docs/study/ROADMAP.md](docs/study/ROADMAP.md) | 인프라 학습 진도표 (STEP 1~11) |

## 실행 방법

> 아직 실행할 서버가 없습니다. Spring Boot 프로젝트와 `GET /api/health`가 생기는 STEP 2에서 실행 방법을 추가합니다.

필요한 도구 (STEP 2부터): JDK 21, Node.js, Docker Desktop. 설치 여부는 PowerShell에서 확인합니다.

```powershell
java -version
node -v
docker --version
```

저장소 받기와 환경변수 준비:

```powershell
git clone https://github.com/kyo-135/market-board.git
cd market-board
Copy-Item .env.example .env   # 그다음 .env에 실제 값을 채웁니다 (커밋되지 않음)
```

## 현재 상태

| 영역 | 상태 |
|---|---|
| 기획 | 완료 — [docs/design.md](docs/design.md) |
| 백엔드 | 아직 없음. FastAPI로 시작했던 시험 코드(`backend/app/database.py`, `requirements.txt`)만 남아 있음 |
| 프론트엔드 | 아직 없음 |
| 인프라 | STEP 1 완료 (규칙서, 환경변수 예시, GitHub flow). 다음은 STEP 1.5 (Claude Code 훅·스킬) |

**알려진 문제**
- 백엔드를 FastAPI에서 Kotlin + Spring Boot로 바꾸기로 했습니다(2026-12-10). 남아 있는 Python 시험 코드는 STEP 2에서 Spring Boot 프로젝트로 교체하며 삭제합니다.
