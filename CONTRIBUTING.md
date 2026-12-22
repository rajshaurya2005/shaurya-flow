# Contributing

## Setup
Full clone (for editing this repo):
```sh
git clone https://github.com/rajshaurya2005/shaurya-flow
cd shaurya-flow
git worktree add .worktrees/<name> -b <type>/<name> main
```
Never edit on `main`. Never edit `skills` directly (auto-synced from `main`).

## Rules
- Follow [AGENTS.md](AGENTS.md): ultra-low verbosity, zero filler, fewest lines.
- Skills live at `.agents/skills/<name>/SKILL.md` with YAML frontmatter:
  ```yaml
  ---
  name: <name>
  description: <1-line trigger summary>
  ---
  ```
- `name` must match the folder name.
- Stage explicit files only (never `git add -A`). Never commit `docs/`, `.worktrees/`, or scratch files.

## Checks
```sh
git status && git diff --name-only
```
CI validates `SKILL.md` frontmatter and rejects tracked scratch/docs paths.

## PRs
Use the 6-line PR template in `.github/pull_request_template.md`. Keep diffs small and focused.
