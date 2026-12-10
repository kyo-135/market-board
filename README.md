# market-board

개인 간 중고 물품 거래를 위한 웹 게시판입니다. 회원은 상품을 등록·수정하고, 다른 사람의 상품을 찜하거나 댓글·채팅으로 문의할 수 있습니다.

## 무엇인가

- **목적**: 인증·인가, CRUD, URL 라우팅, DB 관계 설계 같은 웹 서비스의 기본 동작을 직접 구현해 보고,
  같은 앱을 Docker → CI → Kubernetes → GitOps 순서로 배포하며 인프라를 익히는 학습 프로젝트입니다.
- **구성**: React(프론트엔드) → FastAPI(백엔드) → PostgreSQL, 인증은 JWT.

| 문서 | 내용 |
|---|---|
| [docs/design.md](docs/design.md) | 기획: 기능, 페이지·API URL, 테이블 설계 |
| [CLAUDE.md](CLAUDE.md) | 작업 규칙: 구조, 계층, 명명, 금지 규칙, 검증 명령 |
| [docs/study/ROADMAP.md](docs/study/ROADMAP.md) | 인프라 학습 진도표 (STEP 1~11) |

## 실행 방법

> 아직 실행할 서버가 없습니다. `GET /api/health`가 생기는 STEP 2에서 서버 실행 방법을 추가합니다.
> 지금은 개발 환경 준비까지만 할 수 있습니다. (Windows PowerShell 기준)

```powershell
git clone https://github.com/kyo-135/market-board.git
cd market-board
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env   # 그다음 .env에 실제 값을 채웁니다 (커밋되지 않음)
```

## 현재 상태

| 영역 | 상태 |
|---|---|
| 기획 | 완료 — [docs/design.md](docs/design.md) |
| 백엔드 | DB 연결 코드(`backend/app/database.py`)만 있음 |
| 프론트엔드 | 아직 없음 |
| 인프라 | STEP 1 진행 중 (규칙서, 환경변수 예시, Git 규칙) |

**알려진 문제**
- `requirements.txt`에 `sqlalchemy`, `python-dotenv`, PostgreSQL 드라이버, `uvicorn`이 빠져 있습니다. STEP 2에서 `backend/pyproject.toml` + `uv.lock`으로 바꿉니다.
