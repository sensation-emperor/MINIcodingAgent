# Research Log (`research-log.md`)

> Evidence trail for MINIcodingAgent. Part A = primary-source audit. Part B = web research. Part C = conclusions; Part D = limits.

## Part A — Primary-source audit (remote, via GitHub API)

### A.1 Repository shape
- Public (`sensation-emperor/MINIcodingAgent`), `main`, created 2026-06-28; pushed 2026-12-18.
- 299 blobs, not truncated; languages: C++ 1.44 MB, CMake 5 KB.
- Structure: `src/` (~190 files across cli/agents/core/context/database/embeddings/events/execution/filesystem/git/gui/kernel/knowledge/logging/lsp/memory/metrics/models/network/parser/planner/providers/rag/reflection/repository/sandbox/scheduler/services/settings/taskgraph/terminal/testing/tools/vector/verification/workspace/workflow), `tests/` (16 files incl. e2e/), `docs/` (8 files), root (README, LICENSE MIT, BUILD.md, 10+ DEVEL status md, PROJECT.md, ORIGINAL_REQUEST.md, TEST_INFRA/TEST_READY, vcpkg.json, CMakeLists.txt, aios_memory.db 61 B), `.agents/` (70+ files).
- Commits: ~19 PRs (2026-09-09 wave: #16–#18; earlier waves), cleanup `08a9451` (remove non-markdown docs), README showcase `c44d000` (#19), CONTRIBUTING/SECURITY/template (2026-12-18).

### A.2 Verified facts
- MIT LICENSE (1074 B, © 2026 sensation-emperor) + README badge.
- **Stub scan:** 108-byte files with "// Stub implementation - to be expanded" across ~23 module dirs (see [spec-engine.md](spec-engine.md) §3 for the real-vs-stub decode).
- **Real implementations** (sizes in [spec-engine.md](spec-engine.md) §2): CLI CommandRegistry 60 KB; ToolRegistry 41 KB; ModelLibraryManager 30 KB; RAGService 30/25 KB; ContextEngine 30 KB; MetricsCollector 30 KB; DiagnosticsEngine 29.5 KB; taskgraph 28 KB; ModelLibraryScreen 28 KB; WorkspaceProjectManager 24 KB; GitManager 23 KB; agents 21 KB; etc.
- **No CI:** `.github/` contains only `ISSUE_TEMPLATE/bug_report.yml`; Actions API runs list empty; no dependabot.
- `.agents/` briefings leak `c:\Users\kaush\Downloads\MINIcodingAgent\…`; `BUILD.md` uses `/workspace`.
- `vcpkg.json` pins builtin-baseline `cb2981c4e03d421fa03b9bb5044cd1986180e7e4`; deps fmt/spdlog/nlohmann-json/boost-system/boost-thread/gtest.
- `aios_memory.db` committed at 61 B.
- README's architecture diagram matches the module layout.

### A.3 Not verifiable
- Build/run (no C++ toolchain invocation; remote-first); test pass/fail status; GUI behavior; model-provider connectivity.

## Part B — Web research (1 round)

- **C++/CMake/vcpkg project template** — https://github.com/rutura/cpp23m — modern C++23 + CMake + vcpkg structure precedent (include/src/tests layout) matching this repo's shape.
- **CMake & vcpkg dependency management** — https://declaration-of-var.github.io guide (via search result) — manifest-mode baselines as the reproducibility mechanism; applied to [spec-ci.md](spec-ci.md) CI sketch.
- **Qt6 CMake integration** — https://www.wasilzafar.com/pages/series/cmake-mastery/cmake-mastery-lib-qt.html — AUTOMOC/AUTOUIC/QML patterns for Qt GUI builds; applied to `BUILD_GUI=ON` handling.
- **Multi-model LLM routing systems** — https://www.scalacode.com/blog/how-to-build-a-multi-model-llm-routing-system/ — routing/abstraction patterns; applied to [spec-engine.md](spec-engine.md) provider layer framing.

## Part C — Conclusions applied

1. This is a **real C++ agent kernel** with an explicit stub layer — the docs' central job is the real-vs-stub boundary.
2. The **test suite outguns the process**: 16 test files, no CI — the mismatch is the headline finding.
3. `.agents/` is a genuinely unique self-hosting artifact — document, preserve, and scrub paths.
4. Doc sprawl (10+ root status md) is generation-era residue — consolidation proposed.
5. MIT + vcpkg baseline = the healthiest legal/dependency base among the C++ repos.

## Part D — Limits

- No compilation/execution; stub/real classification is by file-size + content spot-check (108-byte files verified as stubs by sample read).
- Active window of claims in DEVEL docs not individually reconciled (that's roadmap #3's job).

## Related
- Findings land in: [spec-engine.md](spec-engine.md), [spec-ci.md](spec-ci.md), [security.md](security.md), [roadmap.md](roadmap.md)