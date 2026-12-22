---
name: merge
description: Batch-merge open PRs in worktree, reconcile docs, full tests, cleanup worktrees.
---
Follow `AGENTS.md`.

- Read open PRs + 6-line bodies (`gh pr list`, `gh pr view`). Full diffs only on overlap/conflict.
- Create `.worktrees/merge` (`merge/batch` from latest `main`). Never edit root `main`.
- Spawn 2 subagents (inject `Style`):
  - **Integrator**: order (foundational first, conflicting last). Merge/rebase one-by-one; resolve preserving both intents. Reconcile `README.md`/`AGENTS.md`. Run affected tests per PR.
  - **Verifier**: run full test suite; verify `README.md`/`AGENTS.md` match code and prior features hold.
- Delete merged `docs/<slug>/` (worktree + root repo) and any stray/misc files.
- Push green result to `main` (ff-only local `main` via `git pull --ff-only`). If unsafe/failing, stop that PR and report.
- Cleanup: `git worktree remove` merged worktrees + `.worktrees/merge`, `git branch -D` merged branches, `git push origin --delete` merged remote branches, `git worktree prune`.

Out: order, conflicts, skipped/blocked, tests, cleaned worktrees.
