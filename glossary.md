# Glossary (`glossary.md`)

> Terms used across the MINIcodingAgent documentation, defined as used here.

## Architecture

- **Kernel** — core lifecycle (`src/kernel/Kernel.cpp`) ([spec-engine.md](spec-engine.md) §1).
- **Scheduler / EventBus** — task scheduling + event pub-sub (`src/scheduler/`, `src/events/`) ([spec-engine.md](spec-engine.md) §1).
- **TaskPlanner / TaskGraph** — decomposition + dependency graph (`src/planner/`, `src/taskgraph/`) ([spec-engine.md](spec-engine.md) §1).
- **Orchestrator / SpecializedAgents / AgentToolParser** — multi-agent orchestration and tool-call parsing (`src/agents/`) ([spec-engine.md](spec-engine.md) §2).
- **ToolRegistry** — the 41 KB tool implementation surface ([spec-engine.md](spec-engine.md) §2).
- **ModelRouter / ModelProvider / ModelLibraryManager** — unified multi-provider abstraction + library management ([spec-engine.md](spec-engine.md) §2).
- **ContextEngine / ASTParser / RepositoryIndex** — codebase understanding ([spec-engine.md](spec-engine.md) §2).
- **DatabaseEngine / VectorStore / KnowledgeGraph / RAGService** — memory systems ([spec-engine.md](spec-engine.md) §2).
- **Testing engine** — TestGenerator/TestRunner/CoverageAnalyzer/DiagnosticsEngine ([spec-engine.md](spec-engine.md) §4).
- **Workspace safety** — PathContainment, BranchSandbox, GitWorktree, SnapshotManager ([security.md](security.md) §1).

## Precise status vocabulary

- **Real implementation** — substantive file (≥9 KB) implementing the module's behavior.
- **Stub module** — 108-byte "Stub implementation - to be expanded" marker; **embeddings, lsp, sandbox, workflow, verification, settings, cache, execution, filesystem, reflection, terminal** are net-new gaps ([spec-engine.md](spec-engine.md) §3).
- **Entry-point stub** — tiny `<module>.cpp` beside a real sibling (namespace marker only) — not a gap.
- **`.agents/` trail** — the archived AI-harness development process (BRIEFING/DISPATCH/handoff/progress/report) ([spec-engine.md](spec-engine.md) §5).
- **vcpkg baseline** — pinned dependency graph hash (`cb2981c4…`) ([spec-start.md](spec-start.md) §1).
- **DEVEL doc sprawl** — the 10+ root `DEVELOPMENT_*/TEST_*/FEATURES_*` status files pending consolidation ([roadmap.md](roadmap.md) #3).

## Shared vocabulary

- **Implemented / Defective / Absent / Proposed** — [plan.md](plan.md) §4.
- **Source-informed** — claims mapped from source, not executed ([research-log.md](research-log.md) A.3).

## Related
- Deep dives: [spec-engine.md](spec-engine.md), [spec-ci.md](spec-ci.md), [security.md](security.md)