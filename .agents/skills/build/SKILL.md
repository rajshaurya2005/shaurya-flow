---
name: build
description: Builder+reviewer loop in worktree(s), open PR with 6-line body.
---
Follow `AGENTS.md`.

Input: `docs/<slug>/plan.md`, `<part>.md`, or inline desc (ask 1-3 terse Qs only if ambiguous).
- Reuse `.worktrees/<slug>` if exists, else create `.worktrees/<name>` (`feat/<name>`). Multi-part: 1 worktree per `<part>`. Never touch `main`.
- Spawn 2 subagents (inject `Style`):
  - **Builder**: min code in scoped files only. Update lean `README.md`/`AGENTS.md` only for major changes.
  - **Reviewer**: write/run tests from criteria; inspect `git diff` + doc accuracy only. Return `PASS` or terse fail list.
- Max 5 loops; escalate if stuck.
- Pre-commit: stage explicit scoped files only (never `git add -A`); verify `git status` + `git diff --name-only` — drop scratch/temp/`docs/<slug>/`.
- On `PASS`: commit, push, open PR (6-line body from `AGENTS.md`).

Out: PR URL(s) + 1-line summary.
