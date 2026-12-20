# MINIcodingAgent (Brahma Coder)

**A C++23 multi-model autonomous AI coding agent harness** (MIT licensed): modular kernel, task planner, repository indexer, SQLite/vector memory, CLI REPL, and an optional Qt GUI.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Status: Active Development — substantial real code, honest stub layer, no CI.** Verified (2026-12-20, main): the repo has a **real, large C++ core** (299 files, ~1.44 MB; e.g. CommandRegistry 60 KB, ToolRegistry 41 KB, RAGService 30 KB, ContextEngine 30 KB, ModelLibraryManager 30 KB), a rich test tree (unit + e2e), MIT LICENSE, and SECURITY/CONTRIBUTING. **But**: ~20 modules are **explicit stubs** ("Stub implementation - to be expanded", 108-byte files); a 70+-file `.agents/` trail documents the AI-harness that *built the repo itself* (with personal path leaks); a pile of overlapping root-level `DEVELOPMENT_*.md` status docs; **no CI and no Dependabot**; `BUILD.md` carries `/workspace` residue; and `aios_memory.db` (61 B) is a committed empty DB.

## Architecture (README-verified, module split confirmed)

```mermaid
flowchart TB
    CLI["CLI / REPL (src/cli/)"] --> Kernel["Kernel & Scheduler (src/kernel/, src/scheduler/)"]
    GUI["Optional Qt GUI (BUILD_GUI=ON, src/gui/)"] --> Kernel
    Kernel --> Planner["TaskPlanner & TaskGraph (src/planner/, src/taskgraph/)"]
    Planner --> Agents["Orchestrator & SpecializedAgents (src/agents/)"]
    Agents --> Tools["ToolRegistry (src/tools/)"]
    Agents --> Router["ModelRouter & ModelProvider (src/providers/)"]
    Kernel --> Context["ContextEngine, ASTParser, RepoIndex (src/context/, src/parser/, src/repository/)"]
    Context --> Storage["DatabaseEngine, VectorStore, KnowledgeGraph (src/database/, src/vector/, src/knowledge/)"]
```

## Implemented vs stub (verified file scan)

**Real implementations (large, substantive):** CLI (`CommandRegistry.cpp` 60 KB, `LineReader`, `TerminalRenderer`, `Repl*`), tools (`ToolRegistry.cpp` 41 KB), core (`ModelLibraryManager` 30 KB, `MetricsCollector` 30 KB, `ModelRouter`, `ConversationManager`, `TaskPlanner`, `WorkspaceProjectManager`), context (`ContextEngine` 30 KB, `RepositoryIndex`), memory (`memory.cpp` 18 KB), RAG (dual `RAGService.cpp` 30/25 KB), taskgraph (28 KB), agents (`agents.cpp` 21 KB, `Orchestrator`, `SpecializedAgents`, `AgentToolParser`), testing engine (`TestingManager`, `TestRunner`, `TestGenerator`, `CoverageAnalyzer`, `DiagnosticsEngine` 29 KB), workspace (`BranchSandbox`, `GitWorktree`, `SnapshotManager`, `PathContainment`), GUI (`ModelLibraryScreen` 28 KB, `ModelSettingsPanel` 20 KB, `MainWindow`, `ChatView`, `Theme`, `TaskGraphView`), database (`DatabaseEngine`), vector (`VectorStore` 16 KB), knowledge (`KnowledgeGraph`), network (`HttpClient` 13 KB), scheduler (15 KB), providers (`ModelProvider` 28 KB).

**Stub-only modules (~108-byte files, "to be expanded"):** `cache`, `context` (entry), `database` (entry), `embeddings`, `execution`, `filesystem`, `git` (entry), `knowledge` (entry), `lsp`, `metrics` (entry), `models` (entry), `network` (entry), `parser` (entry), `providers` (entry), `rag` (entry), `reflection`, `repository` (entry), `sandbox`, `settings`, `terminal`, `vector` (entry), `verification`, `workflow`. → **Embeddings, LSP, sandboxing, workflow engines, settings/reflection/terminal services are not implemented yet** (some are entry-point stubs beside real siblings; several are feature-gaps).

## The `.agents/` trail (unique artifact)

`.agents/` contains 70+ files — briefings, dispatches, handoffs, progress/reports from **orchestrator, workers m0–m4, explorers, sentinel, spec-miners** — the development history of the repo itself, driven by an agent harness ("Build and integrate the Full Developer Suite…"). Notable: **personal paths leak** in briefings (`c:\Users\kaush\Downloads\MINIcodingAgent\…`) and BUILD.md uses `/workspace` (generation residue). This trail is a feature (process transparency) and a liability (scrub needed).

## Repository hygiene facts

| # | Item | Detail |
| --- | --- | --- |
| H1 | **Doc sprawl** | 10+ root-level `DEVELOPMENT_*/TEST_*/FEATURES_*/PROJECT/MASSIVE_*` markdown with overlapping, generation-stamped claims (some stale by commit history) ([roadmap.md](roadmap.md) #3) |
| H2 | **No CI** | `.github/` = issue template only; 70+ tests exist but nothing runs them ([spec-ci.md](spec-ci.md)) |
| H3 | **Committed runtime/agent junk** | `aios_memory.db` (61 B), `.agents/` (intentional? decide), `/workspace` refs in BUILD.md, personal paths in briefings |
| H4 | **Stub/build status opaque** | README's "Implemented Modules" table includes real files honestly, but stub modules are invisible without a scan — this doc set makes the split explicit |

## Quickstart (full: [spec-start.md](spec-start.md))

```bash
# vcpkg deps: fmt spdlog nlohmann-json boost-system boost-thread gtest (vcpkg.json baseline pinned)
mkdir build && cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake [-DBUILD_GUI=ON]
cmake --build . -j$(nproc)
./mini_coding_agent
```

## Documentation index (this 22-file system)

README · [plan](plan.md) · [roadmap](roadmap.md) · [changelog](changelog.md) · [play-listing](play-listing.md) · [spec-start](spec-start.md) · [spec-data](spec-data.md) · [spec-ux](spec-ux.md) · [spec-delivery](spec-delivery.md) · [spec-visual](spec-visual.md) · [spec-errors](spec-errors.md) · [spec-i18n](spec-i18n.md) · [spec-backend](spec-backend.md) · [spec-ci](spec-ci.md) · [spec-engine](spec-engine.md) · [security](security.md) · [privacy-policy](privacy-policy.md) · [terms-of-service](terms-of-service.md) · [research-log](research-log.md) · [glossary](glossary.md) · [decisions](decisions.md) · [commits](commits.md)

**Pre-existing docs (preserved):** `docs/` (AGENT_WORKFLOW, GETTING_STARTED, GUI_GUIDE, GUI_IMPLEMENTATION_PROGRESS, LMSTUDIO_FEATURE_MAPPING, METRICS_DASHBOARD_GUIDE, MODEL_SETUP, DEVELOPMENT_PROGRESS_REPORT) — cross-linked from the specs.

## License

**MIT** (© 2026 sensation-emperor) — see [LICENSE](LICENSE). Dependencies via vcpkg (fmt/spdlog/nlohmann-json/Boost/gtest, each under its own license; Qt optional).