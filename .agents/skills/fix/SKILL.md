---
name: fix
description: Minimal fix + test in worktree, PR, automerge, cleanup.
---
Follow `AGENTS.md`.

Fix requested issue (ask once if missing).
- Create `.worktrees/fix-<slug>` (`fix/<slug>` from latest `main`). Never edit `main`.
- Minimal diff + tiny regression test if applicable. Run relevant tests.
- Update `README.md`/`AGENTS.md` only for major behavior change.
- Stage explicit files only (never `git add -A`); verify `git status` + `git diff --name-only` — no scratch/misc/`docs/<slug>/`.
- Commit, push, open PR (6-line body), merge (`gh pr merge --auto --squash --delete-branch`, or `--squash --delete-branch` if no required checks). Stop on fail.
- After merge: `git worktree remove`, `git branch -D`, `git worktree prune`, `git pull --ff-only` on `main`.

Out: PR URL, status, 1-line summary.
