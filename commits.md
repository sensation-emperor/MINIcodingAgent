# Commits (`commits.md`)

> History of MINIcodingAgent, grounded in commit data. Use with [changelog.md](changelog.md) and [roadmap.md](roadmap.md).

## Headline

Built across 2026-06→09 via ~19 PRs (an **AI-harness-driven development wave** — evidenced by the `.agents/` trail), then December 2026 grooming. The code history is rich but concentrated; the process trail is the unique artifact.

## Commit highlights (visible history)

| Commit | Date | Theme |
| --- | --- | --- |
| (PRs #1–#15) | 2026-06→09 | Core modules, agents, GUI, testing engine — dev waves |
| `af7392f`… | 2026-09-09 | Merge PRs #16–#17 (model library hardening) |
| `2449c95` | 2026-09-09 | "Complete implementation and hardening of model library manager…" |
| `4b4a137` / `328c272` | 2026-09-09 | PR #18 — .gitignore/CMake/header config updates |
| `08a9451` | 2026-12-18 | chore: remove non-markdown document files |
| `c44d000` | 2026-12-18 | PR #19 — README showcase |
| `468ab09`, `40b3a29`, `36ad70f` | 2026-12-18 | CONTRIBUTING, SECURITY, issue template |

Branch: `main`.

## What the commits did NOT include (verified)

- **No CI** — workflow files never entered history (Actions API empty).
- **No dependabot.**
- **`aios_memory.db`**, DEVEL doc sprawl, and `.agents/` trail entered with dev waves and remain (roadmap #3/#5).

## Observations for maintainers

1. **The `.agents/` trail mirrors the PR waves** — each worker/orchestrator paper corresponds to chunks of history; treat it as process metadata with path-scrub needs (ADR-007).
2. **"remove non-markdown documents"** (08a9451) shows prior hygiene intent — the remaining sprawl (markdown!) is the next cleanup.
3. **Tests arrived with the code** but never ran in automation — the single biggest process gap ([spec-ci.md](spec-ci.md)).

## Related
- What changed: [changelog.md](changelog.md) · Why it looks this way: [decisions.md](decisions.md) · Trail: [spec-engine.md](spec-engine.md) §5