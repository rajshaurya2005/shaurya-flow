# my-wf

Lean workflow skills in `.agents/skills/` (`/<name>`). All work runs in `.worktrees/`; `main` stays clean.

| Skill | Job | Next |
| --- | --- | --- |
| `/init` | Repo, remote, metadata, `.gitignore`, lean docs | `/clear` |
| `/research` | Subagent research → `docs/<slug>/research/` (gitignored) | `/consolidate` |
| `/consolidate` | Picked points → `docs/<slug>/context.md` | `/clear` |
| `/spec` | Grill → `docs/<slug>/plan.md` (+ `<part>.md`) in worktree | `/clear` |
| `/build` | Builder+reviewer loop in worktree(s) → PR | `/clear` |
| `/merge` | Batch-merge PRs in worktree, sync docs, full tests, cleanup | `/clear` |
| `/fix` | Fix + test in worktree → PR → automerge → cleanup | `/clear` |

Fast paths: `/spec` → `/clear` → `/build` | `/build <desc>` | `/fix <desc>`
