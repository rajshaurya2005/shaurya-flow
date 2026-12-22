# Agents

## Style
- Minimum words. Zero filler, fluff, narration, or boilerplate in replies, docs, actions.
- Direct, high-signal. No extra words.
- Code: fewest lines, no bloat, keep all behavior.
- Never leak secrets. Never touch outside scope.

## Worktrees
- Never edit on `main`. Always use `.worktrees/<name>` (branch `<type>/<name>` from `origin/main` or `main`).
- Never stage/push scratch, logs, temp files, or `docs/<slug>/` (`research/`, `context.md`, `plan.md`, `<part>.md`). Stage explicit files only (never `git add -A`). Run `git status` + `git diff --name-only` before commit.
- Post-merge cleanup: delete `docs/<slug>/` (worktree + root), `git worktree remove`, `git branch -D`, `git worktree prune`.

## Subagents
- Paste `Style` verbatim into every subagent prompt.
- Match requested count, roles, debate, or review topology.

## Docs
- Keep `README.md`, `AGENTS.md` ultra-lean; update only for major changes.
- Never read `docs/*/research/` outside `/research`, `/consolidate`.

## PR Body (6 lines max)
```
slug: <slug|fix>
summary: <1 line>
files: <comma-separated>
deps: <PRs/branches or none>
docs: <updated files or none>
tests: <cmd -> pass/fail>
```
