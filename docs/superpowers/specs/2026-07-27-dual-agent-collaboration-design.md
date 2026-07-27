# VS Code Dual-Agent Collaboration Design

## Goal

Use Claude Code and Codex in the same VS Code workspace with clear role
boundaries, safe sequential handoffs, and a shared source of project status.

## Roles

- Claude Code owns requirements analysis, planning, risk review, and code review.
- Codex owns implementation, command execution, testing, and verification.
- Both tools read `PROJECT.md` before starting work and update its handoff log
  when they finish.

## Files

- `AGENTS.md`: durable execution rules for Codex.
- `CLAUDE.md`: durable analysis and review rules for Claude Code.
- `PROJECT.md`: shared goal, work board, file locks, decisions, and handoff log.

## Workflow

1. Claude Code turns a request into an implementation-ready plan.
2. Codex implements the approved plan and verifies the result.
3. Claude Code reviews the diff and records actionable findings.
4. Codex fixes accepted findings and reruns verification.

The default workflow is sequential. Parallel edits to the same working tree are
not allowed. Parallel work requires separate Git worktrees and VS Code windows.

## Conflict Prevention

- A tool must not edit a path listed as locked by the other tool.
- Only one tool owns an implementation file at a time.
- Decisions and handoffs must be written to `PROJECT.md`.
- Git should be initialized before substantive implementation work begins.

## Verification

The setup is complete when all three root files exist, reference `PROJECT.md`,
assign non-overlapping default roles, and define the same file-lock and handoff
rules without contradictions.
