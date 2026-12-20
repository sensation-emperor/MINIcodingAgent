# Spec — Engine (`spec-engine.md`)

> The MINIcodingAgent engine surfaces — planning, agents, tools, memory, model routing — verified by file scan + spot reads. The README's architecture is accurate; this spec adds the **real-vs-stub boundary** and the process trail.

## 1. Core flow (architecture verified)

```
CLI/GUI → Kernel (src/kernel/) → Schedule (src/scheduler/) → TaskPlanner/TaskGraph
  → Orchestrator + SpecializedAgents (src/agents/) → ToolRegistry (src/tools/)
  → ModelRouter/ModelProvider (src/providers/) → ContextEngine/ASTParser/RepoIndex
  → DatabaseEngine/VectorStore/KnowledgeGraph (memory)
```

## 2. Real implementations (size-verified)

| Area | Files |
| --- | --- |
| CLI | `CommandRegistry.cpp` (60 KB — the largest), `LineReader` 12.9 KB, `TerminalRenderer` 15 KB, `Repl*`, `CliSession`, `SlashCommand` |
| Tools | `ToolRegistry.cpp` 41.6 KB + `ToolRegistry.h` 15 KB |
| Planning | `TaskPlanner.cpp` 20 KB, `taskgraph.cpp` 28.4 KB |
| Agents | `agents.cpp` 21.3 KB, `Orchestrator.cpp` 14 KB, `SpecializedAgents.cpp` 12.8 KB, `AgentToolParser.cpp` 14 KB |
| Models | `ModelProvider.cpp` 28.7 KB (+ `src/data/ModelProvider.cpp` 19.4 KB), `ModelRouter.cpp` 12.9/12.6 KB, `ModelLibraryManager.cpp` 30.7 KB |
| Context/Index | `ContextEngine.cpp` 30.7 KB, `ASTParser.cpp` 17 KB, `RepositoryIndex.cpp` 13.4 KB |
| Memory | `memory.cpp` 18.2 KB, `DatabaseEngine.cpp` 14.1 KB, `VectorStore.cpp` 16.2 KB, `KnowledgeGraph.cpp` 9.2 KB, RAG 30.3 KB |
| Testing engine | `DiagnosticsEngine` 29.5 KB, `TestRunner` 18 KB, `TestGenerator` 17 KB, `CoverageAnalyzer` 13.3 KB, `TestingManager` 10.6 KB |
| Workspace | `SnapshotManager` 24.8 KB, `GitManager` 23.7 KB, `BranchSandbox` 18 KB, `GitWorktree` 15.7 KB, `PathContainment` 10 KB |
| GUI | `ModelLibraryScreen` 28.3 KB, `ModelSettingsPanel` 20.7 KB, `MainWindow` 11.7 KB |
| Network | `HttpClient.cpp` 13.9 KB |

## 3. Stub-only modules (108-byte "Stub implementation - to be expanded")

`cache`, `embeddings`, `execution`, `filesystem`, `lsp`, `reflection`, `sandbox`, `settings`, `terminal`, `verification`, `workflow`, `metrics` (entry), `models` (entry), `context/database/git/knowledge/network/parser/providers/rag/repository/vector` (module entry-point stubs — these sit **alongside real siblings** and are just namespace markers; the *feature-gap* stubs are the first eleven).

**Decode:** several directories contain both a real implementation (`Xxx.cpp`) and a stub `<module>.cpp` entry; don't mistake a stub marker for missing feature — but **embeddings/LSP/sandbox/workflow/verification/settings/cache/execution/filesystem/reflection/terminal are net-new gaps** (R12).

## 4. The testing engine (notable)

`src/testing/*` is unusually complete for this portfolio: generator, runner, coverage analyzer, diagnostics engine, and `TestGenerator` — plus `tests/` with unit (memory, providers, repository, taskgraph, workspace, agents, cli) and **e2e** harnesses (cli, workspace, testing-engine, full-workflow). Nothing runs them in CI (spec-ci).

## 5. Process trail (`.agents/`)

The repo's own dev process is archived in `.agents/` — orchestrator/worker/explorer/spec-miner papers (BRIEFING/DISPATCH/handoff/progress/report, ~70 files). It is a **self-hosting demonstration** (an AI harness built this codebase) and a doc set of record — with path-leak liabilities ([security.md](security.md) S4).

## 6. Engine limitations (verified-by-scan)

1. Stub modules are silent gaps unless scanned (this doc set fixes that).
2. E2E tests depend on repo-relative fixtures — CI needs working-dir discipline.
3. `aios_memory.db` committed at 61 B — the DB engine's expected working artifact, not a repo asset.

## Related
- Build: [spec-start.md](spec-start.md) · Data: [spec-data.md](spec-data.md) · CI: [spec-ci.md](spec-ci.md)