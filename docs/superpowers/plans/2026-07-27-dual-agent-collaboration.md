# Dual-Agent Collaboration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create the three root-level instruction and coordination files needed for Claude Code and Codex to work safely in one VS Code workspace.

**Architecture:** `AGENTS.md` and `CLAUDE.md` define non-overlapping default roles for each tool. `PROJECT.md` is the shared coordination interface containing the goal, work board, file locks, decisions, and handoff history.

**Tech Stack:** Markdown, VS Code, Claude Code extension, Codex IDE extension

## Global Constraints

- Both tools must read `PROJECT.md` before starting work.
- Claude Code defaults to analysis, planning, risk review, and code review.
- Codex defaults to implementation, command execution, testing, and verification.
- The same file must not be edited concurrently.
- Parallel work requires separate Git worktrees and VS Code windows.
- Git should be initialized before substantive implementation begins.

---

### Task 1: Create the shared collaboration files

**Files:**
- Create: `AGENTS.md`
- Create: `CLAUDE.md`
- Create: `PROJECT.md`

**Interfaces:**
- Consumes: The approved workflow in `docs/superpowers/specs/2026-07-27-dual-agent-collaboration-design.md`.
- Produces: Durable Codex instructions, durable Claude Code instructions, and a shared project-state contract.

- [x] **Step 1: Create `AGENTS.md`**

Include Codex's execution role, required preflight checks, file-lock rules,
verification duties, and the exact handoff fields `changed`, `verified`,
`risks`, and `next`.

- [x] **Step 2: Create `CLAUDE.md`**

Include Claude Code's analysis and review role, default prohibition on direct
implementation edits, review-output expectations, file-lock rules, and the
same handoff fields used by Codex.

- [x] **Step 3: Create `PROJECT.md`**

Include these sections: `Goal`, `Success Criteria`, `Work Board`,
`Files Locked`, `Decisions`, `Handoff Protocol`, and `Handoff Log`. Seed the
board with a setup row marked complete and leave no active locks.

- [x] **Step 4: Verify required headings and cross-file references**

Run:

```powershell
rg -n "PROJECT.md|Files Locked|Handoff|changed|verified|risks|next" AGENTS.md CLAUDE.md PROJECT.md
```

Expected: all three files reference the shared coordination contract, and both
tool-specific files use the same handoff fields.

- [x] **Step 5: Check for incomplete placeholders and contradictory ownership**

Run:

```powershell
rg -n "TBD|TODO|PLACEHOLDER" AGENTS.md CLAUDE.md PROJECT.md
```

Expected: no matches. Claude Code is the default owner of planning and review;
Codex is the default owner of implementation and verification.

- [x] **Step 6: Inspect final changes**

Because this directory is not yet a Git repository, list and read the files
instead of committing:

```powershell
Get-Item AGENTS.md, CLAUDE.md, PROJECT.md
Get-Content -Raw AGENTS.md
Get-Content -Raw CLAUDE.md
Get-Content -Raw PROJECT.md
```
