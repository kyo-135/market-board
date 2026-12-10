# 참고 레포 2 분석: SKN34-FINAL-4TEAM(STORYFORK)의 작업 기반 — 훅·스킬·에이전트 설정 중심

> 대상: https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN34-FINAL-4TEAM
> 분석 범위: 첫 커밋 `4ea05265c`(2026-10-27) ~ 최신(2026-12-07), 전체 **3,545개 커밋**
> 첫 번째 참고 레포 분석은 [00-reference-analysis.md](00-reference-analysis.md). 이 문서는 **새로 배울 것** 위주로 정리했습니다.

---

## 0. 한 장 요약

| 영역 | 이 팀이 한 일 | 한 줄 핵심 | market-board 적용 STEP |
|---|---|---|---|
| 규칙 파일 | `AGENTS.md`가 정본, `CLAUDE.md`는 `@AGENTS.md` 한 줄로 불러옴. 서비스 폴더마다 하위 `AGENTS.md` | 규칙은 **짧게**, 폴더별로 나눠서 | 1.5, 2 |
| **훅** | `.agent-hooks/guard.py` 하나를 Claude Code·Codex·Hermes가 공유 | 글로 쓴 규칙을 **도구가 강제** | **1.5** |
| **스킬** | `.claude/skills` → `.agents/skills`에 ponytail 스킬을 저장소에 포함 | 팀 전원이 같은 작업 방식 | **1.5** |
| 개발 원칙 | TDD 필수, "로컬은 단위 테스트만, 나머지는 CI" | 빠른 로컬 + 철저한 CI | 2, 6 |
| Git 흐름 | `<type>/<영문-설명>` 브랜치, `<type>: <한국어>` 커밋, 이슈 → PR(`Closes #n`) | 훅이 형식을 검사 | 1.5, 6 |
| 결정 기록 | `docs/design/decisions.md`에 DEC-01, DEC-02 … | "문서에 없는 정책은 묻고, 정하면 기록" | 1.5 |
| 기능표 | `docs/feature-roadmap.md` 한 행 = 한 동작, ✅는 "PR 병합 + CI 성공"일 때만 | 완료 기준이 명확 | 앱 개발 |
| 코드 리뷰 봇 | `.coderabbit.yaml`: 한국어, 라벨 붙일 때만 리뷰, AGENTS.md 기준 | AI 리뷰도 규칙을 따름 | 6 |
| Compose | base + local/dev/prod overlay를 `include`로 조합 | 환경별 차이만 파일로 분리 | 5 |
| CI | 변경 경로로 job 선택 → 서비스별 빌드→단위→통합 → **`Required CI` 하나로 집계** | 필수 체크는 하나만 등록 | 6 |
| CD | CI 성공 후 GHCR 발행, **"아직 브랜치 최신인가" 확인**, 같은 소스면 재빌드 생략 | 오래된 실행이 배포를 되돌리지 못함 | 7 |

---

## 1. 이 레포는 어떻게 시작했나 — 첫 번째 레포와 반대

| | 참고 레포 1 (4th-1Team) | 참고 레포 2 (FINAL-4TEAM) |
|---|---|---|
| 첫 커밋 | 기존 프로젝트 2,385개 파일을 통째로 합침 | **골격만**: 서비스 3개의 `/health` API + 테스트 + Dockerfile + 잠금파일 |
| 다음 순서 | 인프라 자동화 → 기능 | 유스케이스 문서 → 에이전트 규칙 → 기능 → CI/CD → 훅 |

### 처음 이틀의 커밋 (기반 작업)

| 날짜 | 커밋 | 무엇을 했나 |
|---|---|---|
| 10-27 | `4ea05265c` | 서비스 3개의 골격. 각자 `health` 라우터와 테스트만 있음 |
| 10-27 | `6b941b034` | 사용자 유형과 유스케이스 문서 |
| 10-27 | `6c7c700b4` | `.impeccable/config.json` (UI 디자인 스킬 설정) |
| 10-27 | `429f7dfa8` | **공통 에이전트 지침** `AGENTS.md`·`CLAUDE.md`, 루트 `.env` 하나로 통합 |
| 10-27 | `bab0b6d9b` | "스킬이 없어도 TDD는 필수"라고 지침에 명시 |
| 10-28 | `3dc9593e7` | CodeRabbit 한국어 리뷰 설정, `develop` 브랜치 도입 |
| 11-03 | `59ad75d6e`, `8ad41dbba` | CI와 이미지 발행 분리, 변경 영향 기반 테스트 |
| 11-05 | `24d9fd20b` | Compose를 로컬·개발·운영으로 분리 |
| **11-08** | **`b492054bb`** | **에이전트 지침을 163줄에서 70줄로 줄이고, 줄인 만큼을 훅으로 강제** |
| 11-12 | `cf4e7f2c4` | 작업 종료 훅에 이슈·PR 점검 추가 |

**가장 중요한 교훈은 11-08 커밋입니다.** 규칙 파일이 길어지면 사람도 AI도 다 지키지 못합니다.
이 팀은 지침을 절반 이하로 줄이고, **반드시 지켜야 하는 것만 훅(코드)으로 옮겼습니다.**
지금 market-board의 `CLAUDE.md`도 길어지고 있으니, 같은 판단을 일찍 해 두면 좋습니다.

---

## 2. 규칙 파일 구조: 짧은 루트 + 폴더별 하위 규칙

```
AGENTS.md                         ← 정본. 목표, 강제 지침 5개, 아키텍처 요약, 권장 스킬 표 (70줄)
CLAUDE.md                         ← "@AGENTS.md" 한 줄로 불러오고 Claude 전용 안내 2줄만 추가
frontend/AGENTS.md                ← frontend/** 를 바꿀 때만 적용
backend/core-service/AGENTS.md    ← backend/core-service/** 를 바꿀 때만 적용
backend/ai-service/AGENTS.md
```

`CLAUDE.md` 전체:
```markdown
@AGENTS.md

# Claude 작업 지침

공통 규칙의 정본은 위에서 불러오는 `AGENTS.md`다. 변경 대상 서비스의 하위 `AGENTS.md`도 읽고 따른다.
훅은 `.claude/settings.json`, 저장소 스킬은 `.claude/skills`(→ `.agents/skills`)에서 불러온다.
```

- `@파일경로`는 Claude Code가 그 파일 내용을 불러오는 문법입니다. Codex(AGENTS.md를 읽음)와 Claude(CLAUDE.md를 읽음)를 같이 쓰는 팀이라서 정본을 하나로 두었습니다.
- Claude Code는 작업하는 폴더 안의 `CLAUDE.md`도 읽습니다. 그래서 `backend/CLAUDE.md`에 백엔드 규칙을 두면, 프론트를 고칠 때는 백엔드 규칙이 문맥을 차지하지 않습니다.

**AGENTS.md의 "강제 지침" 5개** (전부 짧습니다):
1. **TDD**: 로직 변경은 실패하는 테스트부터 (Red → Green → Refactor). 화면 연결만 바꾼 경우는 이유를 남김.
2. **설계 문서대로 개발**: 개발 전에 설계·결정·유스케이스 문서를 확인. 문서와 다르면 같은 작업에서 문서도 고침. **문서에 없는 정책은 임의로 정하지 않고 묻는다.**
3. **로컬은 단위 테스트만**: 통합·전체 테스트와 빌드는 CI가 함. 로컬에서는 요청할 때만.
4. **Git workflow**: 브랜치·커밋 형식, PR 본문 순서, `main`·`develop` 직접 푸시 금지.
5. **최소 안전**: 실제 `.env`·키 커밋 금지, **`VITE_*` 환경변수에 비밀값 금지**(프론트 번들에 그대로 들어가 누구나 볼 수 있음).

---

## 3. 훅(Hook) — 이 레포에서 가장 배울 만한 부분

### 3-1. 훅이란
Claude Code가 특정 시점에 **내가 지정한 명령을 자동 실행**하게 하는 설정입니다.
명령의 종료 코드와 출력에 따라 Claude의 행동을 **막거나, 사용자에게 묻게 하거나, 지시를 덧붙일** 수 있습니다.

| 시점(event) | 언제 | 이 팀의 사용 |
|---|---|---|
| `SessionStart` | 세션이 시작될 때 | 권장 스킬 안내를 문맥에 주입 |
| `PreToolUse` | 도구(Bash 등)를 실행하기 **직전** | Git 규칙 위반 명령 차단 |
| `Stop` | Claude가 답을 끝내려 할 때 | 코드가 바뀌었으면 "끝내기 전 점검 목록" 요청 |

### 3-2. 등록: `.claude/settings.json`
```json
{
  "hooks": {
    "SessionStart": [
      { "hooks": [ { "type": "command", "command": "python3 \"$CLAUDE_PROJECT_DIR/.agent-hooks/guard.py\" claude", "timeout": 10 } ] }
    ],
    "PreToolUse": [
      { "matcher": "Bash|Grep|Glob",
        "hooks": [ { "type": "command", "command": "python3 \"$CLAUDE_PROJECT_DIR/.agent-hooks/guard.py\" claude", "timeout": 10 } ] }
    ],
    "Stop": [
      { "hooks": [ { "type": "command", "command": "python3 \"$CLAUDE_PROJECT_DIR/.agent-hooks/guard.py\" claude", "timeout": 30 } ] }
    ]
  }
}
```
- `matcher`: 어떤 도구일 때만 실행할지 (정규식).
- `$CLAUDE_PROJECT_DIR`: 프로젝트 루트 경로. 어느 폴더에서 실행해도 스크립트를 찾을 수 있습니다.
- `.claude/settings.json`은 **커밋해서 팀이 공유**합니다. 개인 설정은 `.claude/settings.local.json`(커밋 안 함)에 둡니다.

### 3-3. 스크립트 하나로 세 가지 시점을 처리: `guard.py`
훅은 실행될 때 표준 입력(stdin)으로 JSON을 받습니다. 예를 들어 `PreToolUse`라면:
```json
{"hook_event_name": "PreToolUse", "tool_name": "Bash",
 "tool_input": {"command": "git commit -m \"feat: add login\""},
 "cwd": "C:/my_project/market-board", "session_id": "abc"}
```
`guard.py`는 `hook_event_name`을 보고 분기합니다.

**① PreToolUse — Git 규칙 검사** (실제 코드 일부)
```python
TYPES = "feat|fix|docs|refactor|test|style|perf|build|ci|chore|revert"
BRANCH_RE = re.compile(rf"^({TYPES})/[a-z0-9]+(-[a-z0-9]+)*$")   # feat/login-page
COMMIT_RE = re.compile(rf"^({TYPES})(\([^)]+\))?!?: .*[가-힣]")  # "feat: 로그인 추가" (한글 필수)
PROTECTED = {"main", "develop"}
```
| 명령 | 결과 | 방법 |
|---|---|---|
| `git switch -c myBranch` | **차단** | 종료 코드 `2` + 이유를 stderr에 출력 → Claude가 이유를 읽고 고쳐서 다시 시도 |
| `git commit -m "feat: add login"` | **차단** (한국어 설명 아님) | 위와 같음 |
| `git add .env` | **차단** | `git add --dry-run`으로 실제 추가될 파일까지 확인 |
| `git push origin main` | **사용자에게 확인** | `{"permissionDecision": "ask", ...}` JSON 출력 |
| `gh pr merge 12` | **사용자에게 확인** | 위와 같음 |

`git -C x commit`, `cd x && git push`, `-am "msg"`, heredoc 메시지처럼 **명령을 쓰는 여러 방식**을 다 파싱합니다.
우회가 쉬운 검사는 의미가 없기 때문입니다.

**② Stop — 끝내기 전 한 번만 점검**
```python
def check_stop(root, retry, session):
    paths = [... git status 로 바뀐 파일 ...]
    code = [p for p in paths if not is_doc(p)]          # 문서만 바뀌었으면 통과
    if not code:
        return None
    fp = sha256(git diff + 경로 목록)                       # 이번 변경의 "지문"
    if retry or fp == 지난번_지문:                          # 같은 변경으로 두 번 막지 않음
        return None
    steps = []
    if not any(is_test(p) for p in code):
        steps.append("TDD: 운영 코드만 바뀌었다. 실패하는 단위 테스트를 추가한다.")
    steps.append("변경 범위의 단위 테스트만 실행한다.")
    steps.append("설계 문서대로인지 점검하고 달라진 부분은 docs를 보완한다.")
    ...
    return "작업 종료 전 1회 점검:\n1. ...\n2. ..."
```
출력 `{"decision": "block", "reason": "작업 종료 전 1회 점검: ..."}` → Claude는 끝내지 못하고 점검 목록을 수행합니다.

**무한 반복 방지 장치가 핵심입니다.** Stop 훅이 매번 막으면 Claude가 영원히 끝내지 못합니다.
- `stop_hook_active`(이미 한 번 막혔다는 표시)가 오면 통과.
- 변경 내용의 해시(지문)가 지난번과 같으면 통과 → **변경마다 딱 한 번만** 점검.
- 상태 파일은 `.git/agent-hooks/` 아래에 저장 → Git에 커밋되지 않습니다.

**③ SessionStart — 문맥 주입**
```python
print(json.dumps({"hookSpecificOutput": {"hookEventName": "SessionStart",
                                         "additionalContext": "구현은 ponytail full 적용을 권장한다."}}))
```

### 3-4. 훅도 테스트한다: `test_guard.py`
```python
def test_branch_name_format(self):
    self.assertEqual(2, self.bash("claude", "git switch -c myBranch")[0])            # 차단
    self.assertEqual((0, "", ""), self.bash("claude", "git switch -c feat/42-work-registration"))  # 통과

def test_commit_message_format(self):
    self.assertEqual(2, self.bash("claude", 'git commit -m "feat: add login"')[0])
    self.assertEqual((0, "", ""), self.bash("claude", 'git commit -m "feat: 로그인 추가"'))
```
임시 폴더에 진짜 git 저장소를 만들고, 가짜 훅 JSON을 stdin으로 넣어 결과를 확인합니다.
Python 표준 라이브러리만 사용해서 설치할 것이 없습니다. 실행: `python3 -m unittest discover -s .agent-hooks -v`.

### 3-5. 설계에서 배울 점
1. **한 파일, 여러 도구**: Claude·Codex·Hermes의 JSON 형식 차이만 마지막에 분기합니다.
2. **저장소 밖에서는 아무것도 안 함**: `.agent-hooks/guard.py`가 있는 git 루트인지 먼저 확인합니다.
3. **차단과 확인을 구분**: 형식 오류는 차단(Claude가 스스로 고칠 수 있음), `main` 푸시·병합은 사람 확인(되돌리기 어려움).
4. **훅이 실패하면 조용히 통과하지 않게**: 파싱 실패 같은 경우의 처리를 테스트로 고정합니다.

---

## 4. 스킬(Skill) — 저장소에 포함한 작업 방식

### 4-1. 스킬이란
`SKILL.md` 파일 하나로 된 "작업 설명서"입니다. Claude가 상황에 맞으면 스스로 불러 쓰거나, 사용자가 `/스킬이름`으로 부릅니다.
```
.claude/skills/<스킬이름>/SKILL.md
---
name: <스킬이름>
description: 언제 이 스킬을 써야 하는지 한두 문장 (Claude가 이걸 보고 사용 여부를 판단)
---
(본문: 따라야 할 절차)
```

### 4-2. 이 팀의 구성
- `.agents/skills/ponytail/`, `ponytail-review/` — "가장 작은 변경으로 해결" 스킬. MIT 라이선스 사본을 **저장소에 포함**(팀원이 따로 설치하지 않아도 됨).
- `.claude/skills` → `../.agents/skills` **심볼릭 링크**로 Claude와 Codex가 같은 폴더를 봄.
- 권장 스킬 표 (AGENTS.md): ponytail, graphify(코드 탐색), code-review(CodeRabbit), aside-browser(화면 확인), impeccable(UI 디자인).
  **"설치되어 있으면 쓰고, 없으면 건너뛴다. 강제가 아니다."**

> ⚠️ Windows 주의: 이 레포를 Windows에서 clone하면 `.claude/skills`가 링크가 아니라
> `../.agents/skills`라는 글자만 든 **일반 파일**이 됩니다(이번 분석 중 실제로 확인). Git의 심볼릭 링크는 Windows에서 기본으로 꺼져 있기 때문입니다.
> market-board는 Claude만 쓰므로 링크 없이 `.claude/skills/`에 직접 둡니다.

### 4-3. 관련 설정 파일
| 파일 | 역할 |
|---|---|
| `.graphifyrc` | graphify(코드를 지식 그래프로 만드는 스킬) 설정. 훅이 "첫 검색은 graphify부터"로 유도 |
| `.impeccable/config.json` | impeccable(UI 디자인 스킬)의 검사 규칙 예외 목록. **예외마다 이유와 날짜를 기록** |
| `PRODUCT.md` | 사용자 유형·제품 목적. impeccable이 디자인 판단 기준으로 읽음 |
| `.coderabbit.yaml` | CodeRabbit 리뷰 봇 설정 (아래 6장) |

---

## 5. 문서·결정 관리

- **결정 기록** `docs/design/decisions.md`: 표 한 줄 = 결정 하나.
  ```
  | ID | 결정 | 상태와 이전 결정의 관계 |
  | DEC-17 | PostgreSQL + Flyway로 스키마 관리 | 부분 유지(DEC-26) |
  | DEC-22 | MVP 범위 축소. 이메일 인증 제외 | 확정(사용자 결정) |
  ```
  결정이 바뀌면 지우지 않고 새 번호를 추가하고 "대체(DEC-26)"처럼 관계를 적습니다. 코드·커밋에서 `DEC-51`처럼 인용합니다.
- **기능표** `docs/feature-roadmap.md`: 서비스 → 서브시스템 → 세부 동작 한 행. ✅는 "구현 PR이 병합되고 그 PR의 `Required CI`가 성공"일 때만.
- **유스케이스·요구사항·WBS**를 코드보다 먼저 작성(첫날 커밋들).

market-board 대응: design.md의 기능 표가 이미 기능표 역할을 합니다. `docs/decisions.md`만 추가하면 충분합니다.
(예: "DEC-01 상품 삭제 시 채팅 기록 보존 방식" — design.md의 '추가 고려사항'이 바로 결정이 필요한 항목입니다.)

---

## 6. Git·PR·리뷰 흐름

```
이슈 생성 (#42)
   └─▶ 브랜치 feat/42-product-list      ← 훅이 이름 형식 검사
          └─▶ 커밋 "feat: 상품 목록 조회 추가"   ← 훅이 형식 검사
                 └─▶ PR → develop  (본문에 "Closes #42")
                        ├─ CI: Required CI
                        ├─ CodeRabbit: review-ready 라벨을 붙이면 한국어 리뷰
                        └─ 사용자 확인 후 병합                ← 훅이 gh pr merge 를 "확인"으로 돌림
develop ─(개발 서버 자동 배포)─▶ main ─(시연 서버 자동 배포)
```

**PR 본문 순서**: 변경 → 동작 → 결정 → 한계 → 남은 일 → 검증 → 한 줄 요약.
"남은 일" 중 독립적으로 할 수 있는 것은 중복 확인 후 후속 이슈로 만듭니다.

**`.coderabbit.yaml` 요점**
```yaml
language: ko-KR
reviews:
  profile: chill                  # 사소한 스타일 지적 줄이기
  auto_review:
    enabled: false                # 푸시마다 리뷰하지 않음
    labels: ["review-ready"]      # 이 라벨을 붙였을 때만 한 번 리뷰
  path_instructions:
    - path: "**/*"
      instructions: >-
        루트 및 변경 경로의 AGENTS.md를 리뷰 기준으로 따른다. ... 가장 단순한 수정안을 우선한다.
```

market-board 대응: 1인 프로젝트라 `develop` 브랜치는 생략하고 `main` 하나로 갑니다. 이슈 → 브랜치 → PR → `Closes #n`은 그대로 가져옵니다.

---

## 7. 인프라에서 새로 배울 점

### 7-1. Compose 계층화
```yaml
# compose.yaml (루트) — 로컬 실행 진입점
name: storyfork-local
include:
  - path:
      - ./infrastructure/docker-compose.yaml        # base: 모든 환경 공통
      - ./infrastructure/docker-compose.local.yaml  # local: 소스 빌드, 내부 DB
```
| 환경 | 조합 | 이미지 |
|---|---|---|
| local | base + local | 소스에서 빌드 |
| dev 서버 | base + dev | GHCR `:develop` |
| prod 서버 | base + prod | GHCR `:main`, 외부 DB |
| CI | base + local + `ci/compose.test.yaml` | DB를 **tmpfs**(메모리)로, 포트는 loopback 임의 포트, AI 키는 빈 값 |

참고: 이 팀은 최종적으로 **Kubernetes가 아니라 Compose로 서버에 배포**했습니다. 규모에 맞는 선택입니다.
market-board는 학습 목표에 맞춰 Kubernetes까지 가되, Compose 계층화는 STEP 5에서 가져옵니다.

### 7-2. CI: 변경 선택 → 서비스별 단계 → 하나로 집계
```
changes (바뀐 경로로 실행할 job 결정)
  ├─▶ Service / backend   : 빌드 → 단위 → 통합  (앞 단계 실패 시 중단)
  ├─▶ Service / frontend
  ├─▶ configuration (compose config 검사)
  └─▶ system (CI 전용 compose로 실제 HTTP 시나리오)
            └─▶ Required CI  ← 브랜치 보호에는 이것 하나만 등록
```
- **`Required CI` 집계 job**: 문서만 바뀌어 backend job이 건너뛰어져도 브랜치 보호가 "필수 체크 대기"에 걸리지 않습니다.
  실패·취소·**예상 밖의 skip**은 실패로 처리합니다.
- 단위와 통합 테스트를 겹치지 않게 나누고(pytest 마커 `-m 'not integration'` / `-m integration`), 로컬은 단위만.
- CI 전용 값은 워크플로 `env`에 "ci-test-only" 같은 가짜 값으로. 실제 비밀값은 CI에서 쓰지 않음.
- 실패 시 컨테이너 로그를 **토큰·이메일을 가린 뒤** 7일만 보관.

### 7-3. CD: 오래된 실행이 배포를 되돌리지 못하게
```bash
# 늦게 끝난 이전 커밋의 CI가 서버를 과거로 되돌리지 않게 한다.
head=$(gh api "repos/$GITHUB_REPOSITORY/commits/$BRANCH" --jq .sha)
[[ "$head" == "$TARGET_SHA" ]] || { echo "::error::stale publish"; exit 1; }

# 빌드 컨텍스트 폴더의 git tree 해시가 같으면 이미 발행된 이미지를 재사용
tree=$(git rev-parse "$TARGET_SHA:backend/core-service")
docker manifest inspect "$image:tree-$tree" && continue
```
- 커밋 A, B를 연달아 병합했는데 A의 CI가 더 늦게 끝나면 A 이미지가 B를 덮어쓸 수 있습니다. 위 검사로 막습니다.
- 문서만 바뀐 커밋에서도 백엔드 이미지를 다시 빌드하지 않습니다.

---

## 8. market-board에 가져올 것 / 버릴 것

| 가져온다 | 어디에 |
|---|---|
| 훅으로 Git 규칙·`.env` 커밋·`main` 푸시 강제 (`guard.py` + `test_guard.py`) | **STEP 1.5** |
| Stop 훅: 코드 변경마다 한 번 "검증 표·테스트·ROADMAP 체크" 점검 | **STEP 1.5** |
| 프로젝트 스킬 `/step`(다음 STEP 진행), `/verify`(바뀐 범위의 검증만 실행) | **STEP 1.5** |
| 규칙 파일 다이어트: 루트 CLAUDE.md는 짧게, 강제할 것은 훅으로 | **STEP 1.5** |
| `docs/decisions.md` (DEC-01 …) + "정해지지 않은 정책은 묻는다" | **STEP 1.5** |
| 브랜치·커밋 형식을 Conventional 형식 + 한국어로 통일 | **STEP 1.5** |
| 폴더별 `backend/CLAUDE.md`, `frontend/CLAUDE.md` | STEP 2 |
| TDD 규칙, 단위/통합 테스트 마커 분리, `VITE_*` 비밀값 금지 | STEP 2~3 |
| Compose base + local 분리, CI 전용 override(tmpfs DB) | STEP 5 |
| `Required CI` 집계 job, 변경 경로 선택, PR 템플릿, CodeRabbit 설정(선택) | STEP 6 |
| 오래된 실행 차단(HEAD 확인), tree 해시로 재빌드 생략 | STEP 7 |

| 버린다 (지금은) | 이유 |
|---|---|
| Codex·Hermes 동시 지원, `AGENTS.md` 정본 + 심볼릭 링크 | Claude 하나만 사용. Windows 링크 문제 |
| `develop` 브랜치·개발/시연 서버 2개 | 1인 프로젝트. `main` 하나 |
| graphify 우선 검색 훅 | 코드가 작을 때는 이득이 적음 (커지면 재검토) |
| ponytail 스킬 저장소 포함 | 이미 전역으로 설치되어 있음 |
| 유스케이스·WBS 등 대형 문서 체계 | design.md 설계로 충분. 결정 기록만 추가 |
| 수백 줄짜리 CI 선택기(`ci.py`) | `paths` 필터와 집계 job이면 충분 |
