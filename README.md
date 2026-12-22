# shaurya-flow

Lean workflow skills in `.agents/skills/` (`/<name>`). All work runs in `.worktrees/`; `main` stays clean.

## Install (skills only)
Drop `.agents/skills/` into a project (no OSS docs, no `.git/`):
```sh
curl -sL https://github.com/rajshaurya2005/shaurya-flow/archive/refs/heads/skills.tar.gz | tar -xz --strip-components=1
```
Clone skills only:
```sh
git clone -b skills --single-branch https://github.com/rajshaurya2005/shaurya-flow
```
Sparse checkout from `main`:
```sh
git clone --depth 1 --filter=blob:none --no-checkout https://github.com/rajshaurya2005/shaurya-flow && cd shaurya-flow && git sparse-checkout set .agents/skills && git checkout
```

## Full repo (contributing)
```sh
git clone https://github.com/rajshaurya2005/shaurya-flow
```

## Skills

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

## OSS
[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [License (MIT)](LICENSE)
