# Roadmap — `MINIcodingAgent`

> Sequenced improvements. Priority: **make the real-vs-stub boundary visible, run the existing tests, and clean the trail** — the code is ahead of its process.

## Phase 0 — Truth & hygiene (do first)

| # | Item | Plan ref | Notes |
| --- | --- | --- | --- |
| 1 | **Add CI** — CMake configure + build (vcpkg, cached) + ctest across the 16 test files; the tests **already exist** and nothing runs them | R14 | Biggest gap-to-effort win in this repo |
| 2 | **Stub visibility** — track stub modules in BUILD.md/PROJECT.md (or an `IMPLEMENTATION_STATUS.md` table) so readers can't mistake stubs for features | R12 | This doc set does it; the repo files should too |
| 3 | **Consolidate root status docs** — 10+ overlapping `DEVELOPMENT_*/TEST_*/FEATURES_/PROJECT/MASSIVE_*` markdown → one `STATUS.md` + archive the rest | R18 | Claims there are generation-stamped and some stale |
| 4 | **Scrub personal paths** — `.agents/**` briefings and BUILD.md: replace `c:\Users\kaush\…` and `/workspace` with placeholders; decide `.agents/` fate (keep as process-history README, or move to `docs/agent-trail/`) | R19 | Public-repo hygiene |
| 5 | **Drop or justify `aios_memory.db`** (61 B committed) | R19 | Add to .gitignore or remove |

## Phase 1 — Close the stub module gaps (or declare them)

| # | Item | Notes |
| --- | --- | --- |
| 6 | Prioritized stub list with owners: `embeddings` (blocks RAG quality), `sandbox` (blocks safe execution), `workflow`, `lsp`, `verification`, `settings`, `terminal` | R12 |
| 7 | Wire `execution` module into ToolRegistry (or document why tools bypass it) | R4 |
| 8 | Unit tests per stub when implemented (pytest-of-C++: gtest is already a dep) | R13 |

## Phase 2 — Robustness & polish

| # | Item |
| --- | --- |
| 9 | CTest integration for e2e harness (label slow-tests; run nightly) |
| 10 | Fix BUILD.md `/workspace` paths; add Windows build notes (MSVC 2022 + vcpkg toolchain) |
| 11 | GUI: document BUILD_GUI=ON prerequisites (Qt6 vs Qt5) in GETTING_STARTED/GUI_GUIDE |
| 12 | Release process: tag + binaries (linux/win) + changelog discipline |

## Deferred (needs decision)

- LSP server integration, sandboxing backend choice (bwrap/Win32 restricted tokens), model-download UX beyond ModelLibraryManager, packaging.

## Dependency view

```
Phase 0 (CI + hygiene) ──► Phase 1 (stub closure) ──► Phase 2 (robustness)
```

## Related
- [plan.md](plan.md) · [spec-ci.md](spec-ci.md) · [decisions.md](decisions.md)