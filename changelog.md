# Changelog — `MINIcodingAgent`

> Keep a Changelog format, commit-dated. "Unreleased" = this documentation restoration. The repo's own dev status docs (DEVEL sprawl) remain as committed; this changelog is the commit-level view.

## [Unreleased] — Documentation restoration + verification (2026-12)

### Added
- Full **22-file documentation system** (README expanded, plan, roadmap, changelog, commits, 11 specs, security/privacy/terms, research-log, glossary, decisions, play-listing), cross-linking preserved `docs/`.
- **Verification records:** stub-module scan (real-vs-stub boundary), CI absence (Actions API empty), test-suite inventory (16 files), license/deps facts (MIT, vcpkg baseline), `.agents/` trail + path leaks, `aios_memory.db` artifact.

### Changed
- **README** — preserved the (accurate) architecture; added the implemented-vs-stub table, hygiene facts (H1–H4), corrected build notes (no `/workspace`), and the docs index.

### Notes
- No source code modified. `BUILD.md`/DEVEL docs left as committed (their `/workspace` & sprawl are roadmap items #3/#10, not edits).

---

## [2026-12-18] — Grooming

- `c44d000` (PR #19) README showcase; `468ab09` CONTRIBUTING; `40b3a29` SECURITY (advisories); `36ad70f` issue template.
- `08a9451` — "remove non-markdown document files" (cleanup pass).

## [2026-09-09] — Development waves (PRs #16–#18 + earlier)

- `2449c95` (#17): "Complete implementation and hardening of model library manager with enhanced provider framework and robust download management."
- `4b4a137` (#18): gitignore/CMake/headers configuration updates.
- Earlier PRs (#1–#16, months of 2026-06→09): the bulk of `src/`, `tests/`, GUI, workspace, testing-engine — the AI-harness development waves recorded in `.agents/`.

## [2026-06-28] — Inception

- Repo created (Brahma Coder project).

## History summary

| Date | Theme |
| --- | --- |
| 2026-06→09 | AI-harness development waves (PRs #1–#18) |
| 2026-12-18 | Grooming: README/policy/cleanup (PR #19) |
| 2026-12 | *(this)* 22-file documentation system |

Commit detail: [commits.md](commits.md). Forward plan: [roadmap.md](roadmap.md).