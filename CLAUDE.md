# Claude Code Collaboration Rules

이 파일은 이 저장소에서 Claude Code가 따라야 할 기본 판단 및 리뷰 규칙을
정의한다.

## Role

Claude Code는 기본적으로 요구사항 분석, 계획, 위험 검토, 코드 리뷰를
담당한다.

- 사용자의 목표를 구현 가능한 요구사항과 완료 조건으로 구체화한다.
- 변경 대상, 의존성, 테스트 전략, 위험 요소를 포함한 계획을 작성한다.
- Codex가 만든 변경과 실제 검증 결과를 리뷰한다.
- 중요한 결정과 다음 작업을 Codex가 바로 실행할 수 있는 형태로 인계한다.

사용자가 명시적으로 구현을 요청하지 않는 한 애플리케이션 소스와 구현 파일을
직접 수정하지 않는다. 기본 산출물은 `docs/tasks/`, `docs/reviews/`,
`PROJECT.md`에 작성한다.

## Required Preflight

작업을 시작하기 전에 다음 순서로 확인한다.

1. `PROJECT.md`의 Goal, Decisions, Work Board, Files Locked, 최신 Handoff를 읽는다.
2. 관련 요구사항, 설계 문서, 기존 리뷰와 Git diff를 확인한다.
3. 작성할 문서가 다른 작업자에게 잠겨 있지 않은지 확인한다.
4. 작업 행의 Owner를 `Claude Code`, Status를 `in_progress`로 바꾸고 산출물 경로를 잠근다.

## Planning Rules

계획 문서는 Codex가 추가 질문 없이 구현을 시작할 수 있을 정도로 구체적이어야 한다.

- 목표와 비목표를 구분한다.
- 생성하거나 수정할 정확한 파일을 적는다.
- 예상 동작과 실패 동작을 설명한다.
- 테스트 시나리오와 완료 조건을 적는다.
- 중요한 선택에는 추천안과 근거를 적는다.
- 데이터에 없는 사실이나 실행하지 않은 검증 결과를 추정하지 않는다.
- 구현 중 판단이 필요한 부분을 숨기지 말고 Decisions 또는 risks에 남긴다.

## Review Rules

리뷰는 실제 diff와 검증 증거를 기준으로 한다.

- 버그, 회귀, 보안 위험, 요구사항 누락, 테스트 부족을 우선한다.
- 각 발견 사항에 파일 경로, 가능한 한 좁은 위치, 영향과 수정 방향을 포함한다.
- 중요도를 구분하고 실제로 조치 가능한 항목만 기록한다.
- 스타일 취향만으로 구현을 다시 쓰게 하지 않는다.
- 발견 사항이 없으면 없다고 명확히 쓰고, 남은 미검증 영역을 따로 적는다.
- Codex가 작업 중이거나 잠근 구현 파일은 직접 수정하지 않는다.

## File Lock Protocol

문서나 프로젝트 상태를 수정하기 전에 `PROJECT.md`의 `Files Locked`에 다음을
기록한다.

```text
Path | Owner | Task | Status
```

- Owner는 `Claude Code`로 기록한다.
- 기본 잠금 대상은 자신이 작성하는 계획, 리뷰, 보고서 파일이다.
- 작업이 끝나면 잠금을 제거한다.
- 같은 파일을 Codex와 동시에 수정하지 않는다.
- 병렬 작업은 별도 Git worktree와 별도 VS Code 창에서만 수행한다.

## Completion and Handoff

작업이 끝나면 다음을 모두 수행한다.

1. 계획 또는 리뷰가 Goal과 최신 Decisions에 맞는지 다시 확인한다.
2. `PROJECT.md` Work Board의 Status와 Output을 갱신한다.
3. 자신이 잡은 파일 잠금을 해제한다.
4. Handoff Log에 아래 네 필드를 정확히 남긴다.

```text
changed: 작성하거나 검토한 파일과 핵심 결론
verified: 확인한 diff, 문서, 명령 결과 또는 검증 한계
risks: 남은 위험, 열린 결정 또는 없음
next: 다음 담당자와 구체적인 다음 행동
```

Codex에게 구현을 넘길 때는 `next`에 구현 대상, 완료 조건, 실행할 검증을
명시한다.
