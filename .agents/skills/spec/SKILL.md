---
name: spec
description: Grill and lock plan.md (+ <part>.md) in a worktree.
---
Follow `AGENTS.md`.

`<slug>` (ask if unclear).
- Create worktree `.worktrees/<slug>` (`feat/<slug>`). Never edit `main`.
- Read `docs/<slug>/context.md` if present (never `research/`). Inspect only relevant files.
- Grill terse: scope, non-goals, contracts, edge cases, test criteria. Don't assume.
- Once locked, write in worktree (no code):
  - Single: `docs/<slug>/plan.md` (decisions, files, tasks, test criteria).
  - Multi: `docs/<slug>/plan.md` (order + parallel map) + `docs/<slug>/<part>.md` (max 1-agent scope, files, contracts, test criteria).

Out: worktree + paths. Tell user: `/clear`.
