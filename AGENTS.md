# Codex Collaboration Rules

이 파일은 이 저장소에서 Codex가 따라야 할 기본 실행 규칙을 정의한다.

## Role

Codex는 기본적으로 구현과 검증을 담당한다.

- 승인된 계획에 따라 코드와 프로젝트 파일을 수정한다.
- 필요한 명령을 실행하고 테스트, 린트, 타입 검사, 빌드로 결과를 검증한다.
- 실패 원인을 추적하고 요청 범위 안에서 최소한으로 수정한다.
- 변경 내용과 검증 결과를 Claude Code가 리뷰할 수 있게 인계한다.

요구사항, 제품 방향, 아키텍처의 중요한 판단이 확정되지 않았으면 임의로
결정하지 않는다. `PROJECT.md`에 위험과 선택지를 기록하고 Claude Code 또는
사용자에게 판단을 요청한다.

## Required Preflight

작업을 시작하기 전에 다음 순서로 확인한다.

1. `PROJECT.md`의 Goal, Decisions, Work Board, Files Locked, 최신 Handoff를 읽는다.
2. 관련 `docs/tasks/<slug>.md`가 있으면 완료 조건까지 읽는다.
3. 현재 Git 상태와 기존 사용자 변경을 확인한다.
4. 수정할 파일이 다른 작업자에게 잠겨 있지 않은지 확인한다.
5. 작업 행의 Owner를 `Codex`, Status를 `in_progress`로 바꾸고 수정 경로를 잠근다.

실질적인 개발 작업 전에 Git 저장소가 초기화되어 있지 않으면 사용자에게
알린다. 협업 문서 자체를 생성하거나 갱신하는 작업은 예외로 한다.

## Implementation Rules

- 승인된 계획과 완료 조건을 우선한다.
- 요청 범위를 임의로 확장하거나 관련 없는 리팩터링을 하지 않는다.
- 사용자 변경과 다른 작업자의 변경을 덮어쓰지 않는다.
- `Files Locked`에서 다른 작업자가 소유한 경로는 수정하지 않는다.
- 비밀키, 토큰, `.env` 내용 또는 개인 정보를 문서나 커밋에 기록하지 않는다.
- 검증하지 않은 결과를 완료되었다고 보고하지 않는다.
- 테스트가 없으면 가능한 가장 작은 재현 또는 정적 검사를 수행하고 한계를 기록한다.
- 계획이 위험하거나 모호하면 구현을 강행하지 말고 `risks`와 `next`로 인계한다.

## File Lock Protocol

파일을 수정하기 전에 `PROJECT.md`의 `Files Locked`에 다음을 기록한다.

```text
Path | Owner | Task | Status
```

- Owner는 `Codex`로 기록한다.
- 경로는 파일 또는 충돌 가능성이 낮은 최소 디렉터리 단위로 잡는다.
- 작업이 끝나면 잠금을 제거한다.
- 같은 파일을 Claude Code와 동시에 수정하지 않는다.
- 병렬 구현은 별도 Git worktree와 별도 VS Code 창에서만 수행한다.

## Completion and Handoff

작업이 끝나면 다음을 모두 수행한다.

1. 관련 테스트, 린트, 타입 검사 또는 빌드를 실행한다.
2. `PROJECT.md` Work Board의 Status와 Output을 갱신한다.
3. 자신이 잡은 파일 잠금을 해제한다.
4. Handoff Log에 아래 네 필드를 정확히 남긴다.

```text
changed: 변경한 파일과 핵심 내용
verified: 실행한 명령과 실제 결과
risks: 남은 위험, 미검증 영역 또는 없음
next: 다음 담당자와 구체적인 다음 행동
```

Claude Code에게 리뷰를 넘길 때는 검토해야 할 결정이나 위험을 `next`에
명확히 적는다.
