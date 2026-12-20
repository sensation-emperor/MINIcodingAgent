# Plan — `MINIcodingAgent`

> Scope, objectives, boundaries, and per-requirement status. The defining fact: a **large real core plus an explicit stub layer**, developed by an agent harness, with no CI to prove the whole.

## 1. Original vision

A native C++23 "Brahma Coder": an autonomous multi-model coding agent harness — plan tasks, orchestrate specialized agents, index repositories, reason with memory (SQLite + vectors + knowledge graph), and execute via CLI REPL or an optional Qt GUI — orchestrating local and cloud LLM providers.

## 2. Objectives

1. Modular kernel + scheduler + event bus (AIOS-style core).
2. Task planner + task graph + multi-agent orchestration with tool parsing.
3. Repository indexing, AST parsing, context engine, RAG/memory.
4. CLI REPL + non-interactive runner + optional Qt GUI.
5. Rich testing infrastructure (unit + e2e + testing-engine tools).
6. Local/cloud multi-provider model routing (LM Studio mapping documented).

## 3. Boundaries

**In scope:** the harness as built, docs.

**Out of scope (needs a decision):** cloud-hosted serving, IDE plugins beyond the CLI/GUI, mobile, packaging/distribution, enterprise support.

## 4. Requirements & status

Legend: ✅ real implementation (file-size verified) · ⚠️ stub/partial · ❌ absent · 🔬 proposed.

| # | Requirement | Status | Evidence |
| --- | --- | --- | --- |
| R1 | Kernel/scheduler/event bus | ✅ | `Kernel.cpp` 5 KB, `scheduler.cpp` 15 KB, `EventBus.cpp` 1.4 KB |
| R2 | Task planner + task graph | ✅ | `TaskPlanner.cpp` 20 KB, `taskgraph.cpp` 28 KB |
| R3 | Multi-agent orchestration (Orchestrator, SpecializedAgents, tool parsing) | ✅ | `Orchestrator.cpp` 14 KB, `SpecializedAgents.cpp` 12.8 KB, `AgentToolParser.cpp` 14 KB, `agents.cpp` 21 KB |
| R4 | Tool registry + execution | ⚠️ | `ToolRegistry.cpp` 41 KB ✅; `execution` module **stub-only** |
| R5 | Model provider/routing (LM Studio + cloud; library manager) | ✅ | `ModelProvider.cpp` 28 KB, `ModelRouter.cpp` 12.6 KB, `ModelLibraryManager.cpp` 30 KB, `HttpClient.cpp` 13.8 KB |
| R6 | Context engine + AST parser + repo index | ✅ | `ContextEngine.cpp` 30.7 KB, `ASTParser.cpp` 17 KB, `RepositoryIndex.cpp` 13.4 KB |
| R7 | Memory: SQLite + vector + knowledge graph | ✅ | `DatabaseEngine.cpp` 14 KB, `VectorStore.cpp` 16 KB, `KnowledgeGraph.cpp` 9.2 KB, `memory.cpp` 18 KB |
| R8 | RAG service | ✅ | `RAGService.cpp` (30 KB core + 25 KB services) |
| R9 | CLI REPL + non-interactive + TerminalRenderer | ✅ | `CommandRegistry.cpp` 60 KB, `Repl*.cpp`, `LineReader` 12.9 KB, `TerminalRenderer` 15 KB, `NonInteractiveRunner` |
| R10 | Qt GUI (optional) | ✅ | `MainWindow` 11.7 KB, `ModelLibraryScreen` 28 KB, `ModelSettingsPanel` 20.7 KB, `ChatView`, `Theme`, `TaskGraphView` |
| R11 | Testing infra (generator/runner/coverage/diagnostics) | ✅ | `TestingManager`, `TestRunner` 18 KB, `TestGenerator` 17 KB, `CoverageAnalyzer` 13 KB, `DiagnosticsEngine` 29.5 KB |
| R12 | **Stub modules** (embeddings, lsp, sandbox, workflow, settings, cache, execution, filesystem, reflection, terminal, verification, metrics, models) | ⚠️ | 108-byte stubs "to be expanded" ([README.md](README.md) stub list) |
| R13 | Tests exist (unit + e2e) | ✅ | 16 test files + e2e/ (harness, cli, workspace, testing engine, full workflow) |
| R14 | CI runs them | ❌ | No workflow files; zero runs |
| R15 | LICENSE | ✅ | MIT |
| R16 | Security/contributing docs | ✅ | SECURITY.md, CONTRIBUTING.md, issue template |
| R17 | Reproducible deps | ✅ | `vcpkg.json` + pinned builtin-baseline `cb2981c4…` |
| R18 | Doc hygiene | ⚠️ | 10+ overlapping root DEVEL docs; BUILD.md `/workspace` residue |
| R19 | Secret/path hygiene | ⚠️ | `.agents/` briefings leak `c:\Users\kaush\…`; `aios_memory.db` committed |

## 5. Functional summary

**Real and deep:** a serious C++ agent kernel with planning, agents, tools, memory, RAG, CLI, GUI, and a testing engine — plus MIT licensing and pinned vcpkg deps.

**Gaps:** stub modules misreadable as complete; no CI despite a test suite; doc sprawl; path leaks; committed empty DB.

## 6. Success criteria

All 22 files on `main`; the real-vs-stub split explicit; CI absence + test-suite richness documented together (the mismatch is the headline); nothing claimed beyond file-size/scan verification.

## 7. Related

- [roadmap.md](roadmap.md) · [spec-engine.md](spec-engine.md) · [spec-ci.md](spec-ci.md) · [security.md](security.md)