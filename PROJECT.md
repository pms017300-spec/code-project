# Project Board

Claude Code와 Codex가 같은 VS Code 워크스페이스에서 안전하게 역할을 나누고
순차적으로 작업하기 위한 공유 상태판이다.

## Goal

Claude Code는 분석·계획·리뷰를, Codex는 구현·실행·검증을 담당한다. 두 도구는
이 파일을 기준으로 작업 상태와 파일 소유권을 확인하고 충돌 없이 인계한다.

## Success Criteria

- 두 도구가 작업 전에 이 파일의 최신 상태를 읽는다.
- 모든 활성 작업에 Owner, Status, Output, Next가 기록된다.
- 수정 중인 경로는 Files Locked에 한 명의 소유자만 가진다.
- 완료된 작업에는 실제 검증 결과가 남는다.
- 같은 파일을 두 도구가 동시에 수정하지 않는다.
- 실질적인 개발 작업 전 Git 저장소가 초기화된다.

## Work Board

| Task | Owner | Status | Locked Paths | Output | Next |
|---|---|---|---|---|---|
| VS Code 이중 에이전트 협업 파일 생성 | Codex | completed | 없음 | `AGENTS.md`, `CLAUDE.md`, `PROJECT.md` | Git 초기화 후 첫 개발 작업을 Claude Code에 계획 요청 |
| Git 저장소 연결 | Codex | completed | 없음 | `origin/main` 연결 및 기준 커밋 `2318cd8` 푸시 | Claude Code에 첫 개발 작업의 계획 요청 |

Status는 `pending`, `in_progress`, `blocked`, `review`, `completed` 중 하나를
사용한다.

## Files Locked

현재 활성 잠금 없음.

## Decisions

- Claude Code의 기본 역할은 요구사항 분석, 계획, 위험 검토, 코드 리뷰다.
- Codex의 기본 역할은 구현, 명령 실행, 테스트, 검증이다.
- Claude Code는 사용자가 명시적으로 구현을 요청하지 않는 한 구현 파일을 수정하지 않는다.
- 두 도구는 작업 시작 전 `PROJECT.md`를 읽고 작업 종료 후 갱신한다.
- 같은 작업 트리에서는 순차 인계를 기본으로 하며 같은 파일을 동시에 수정하지 않는다.
- 병렬 작업이 필요하면 별도 Git worktree와 별도 VS Code 창을 사용한다.
- 실질적인 구현을 시작하기 전에 Git 저장소를 초기화하고 기준 커밋을 만든다.
- 비밀키, 토큰, `.env` 내용과 개인 정보는 이 파일에 기록하지 않는다.

## Handoff Protocol

작업 종료 시 Handoff Log에 다음 형식을 사용한다.

```markdown
### YYYY-MM-DD HH:mm — <task> — <owner>

- changed: 변경하거나 검토한 파일과 핵심 내용
- verified: 실행한 명령, 확인한 증거와 실제 결과
- risks: 남은 위험, 미검증 영역, 열린 결정 또는 없음
- next: 다음 담당자와 구체적인 다음 행동
```

인계 전에 Work Board를 갱신하고 자신이 소유한 파일 잠금을 해제한다. 다음
담당자는 최신 Handoff와 Decisions를 확인한 뒤 작업을 시작한다.

## Handoff Log

### 2026-07-27 22:11 +09:00 — VS Code 이중 에이전트 협업 파일 생성 — Codex

- changed: `AGENTS.md`, `CLAUDE.md`, `PROJECT.md`를 생성하고 역할, 파일 잠금, 순차 인계 규칙을 통일
- verified: `rg`로 세 파일의 `PROJECT.md`, Files Locked, Handoff 및 `changed/verified/risks/next` 참조를 확인했고 미완성 표시가 없음을 확인
- risks: 현재 폴더가 Git 저장소가 아니므로 실질적인 개발 전 Git 초기화 필요
- next: 사용자가 Git 저장소를 초기화한 뒤 첫 개발 요청을 Claude Code에 전달해 계획과 완료 조건을 작성한다.

### 2026-07-27 22:18 +09:00 — Git 저장소 연결 — Codex

- changed: 현재 폴더에 `main` 브랜치의 로컬 Git 저장소를 초기화하고 협업 문서 5개를 스테이징
- verified: `git status --short --branch`에서 `No commits yet on main`과 스테이징된 5개 파일을 확인
- risks: Git 작성자 이름·이메일과 원격 저장소 URL이 설정되지 않아 첫 커밋과 원격 연결은 아직 수행하지 못함
- next: 사용자가 작성자 이름·이메일과 연결할 원격 저장소 URL을 제공하면 Codex가 첫 커밋을 만들고 `origin`을 연결한다.

### 2026-07-27 22:25 +09:00 — Git 저장소 연결 완료 — Codex

- changed: `origin`을 `https://github.com/pms017300-spec/code-project.git`로 연결하고 저장소 전용 Git 작성자 정보를 GitHub 비공개 이메일로 설정
- verified: 기준 커밋 `2318cd8`을 생성하고 `git push -u origin main`으로 새 `origin/main` 브랜치와 추적 관계를 생성
- risks: 없음
- next: Claude Code가 `CLAUDE.md`와 `PROJECT.md`를 읽고 첫 개발 작업의 계획과 완료 조건을 작성한다.
