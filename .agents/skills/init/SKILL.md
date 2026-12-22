---
name: init
description: Init git/GitHub repo, metadata, .gitignore, lean README.md/AGENTS.md.
---
Follow `AGENTS.md`.

Ask missing only: name, visibility, description, topics, license, stack.
- `git init -b main` (if needed), `gh repo create`, set metadata.
- Write `.gitignore` (anchor `/build/`, ignore `.worktrees/`, `docs/*/research/`, `docs/*/context.md`, `docs/*/plan.md`), lean `README.md`, `AGENTS.md` (keep existing rules).
- Lint/test/CI config only if asked.
- Initial commit + push `main`.

Out: URL, files. Tell user: `/clear`.
