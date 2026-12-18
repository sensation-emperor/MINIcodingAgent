# MINIcodingAgent (Brahma Coder)

**A C++23 multi-model autonomous AI coding agent harness featuring a modular kernel, task planner, repository indexer, SQLite/vector memory, CLI REPL, and optional Qt GUI.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Status:** Active Development · **Language:** C++23 · **Build System:** CMake 3.20+

---

## Overview

**MINIcodingAgent** (also branded in project docs as **UnnatSystems Brahma Coder**) is a native C++23 coding agent runtime designed to orchestrate local and cloud LLM providers across repository indexing, planning, tool execution, and interactive CLI or optional Qt6/Qt5 GUI workflows.

## Architecture

```mermaid
flowchart TB
    CLI["CLI / REPL (src/cli/)"] --> Kernel["Kernel & Scheduler (src/kernel/, src/scheduler/)"]
    GUI["Optional Qt GUI (BUILD_GUI=ON, src/gui/)"] --> Kernel
    Kernel --> Planner["TaskPlanner & TaskGraph (src/planner/, src/taskgraph/)"]
    Planner --> Agents["Orchestrator & SpecializedAgents (src/agents/)"]
    Agents --> Tools["ToolRegistry & Execution (src/tools/, src/execution/)"]
    Agents --> Router["ModelRouter & ModelProvider (src/providers/)"]
    Kernel --> Context["ContextEngine, ASTParser & RepoIndex (src/context/, src/parser/, src/repository/)"]
    Context --> Storage["DatabaseEngine, VectorStore & KnowledgeGraph (src/database/, src/vector/, src/knowledge/)"]
```

## Implemented Modules (`src/`)

| Subsystem | Directory / Key Files | Responsibility |
|---|---|---|
| **Kernel & Scheduling** | `src/kernel/Kernel.cpp`, `src/scheduler/scheduler.cpp`, `src/events/EventBus.cpp` | Core lifecycle, task scheduling, and event bus |
| **Planning & Agents** | `src/planner/`, `src/taskgraph/`, `src/agents/Orchestrator.cpp`, `SpecializedAgents.cpp` | Task decomposition, tool parsing, and multi-agent orchestration |
| **Model Routing** | `src/providers/ModelProvider.cpp`, `src/providers/ModelRouter.cpp`, `src/network/HttpClient.cpp` | Unified provider abstraction and routing |
| **Code Intelligence & Memory** | `src/parser/ASTParser.cpp`, `src/repository/RepositoryIndex.cpp`, `src/database/DatabaseEngine.cpp`, `src/vector/VectorStore.cpp`, `src/knowledge/KnowledgeGraph.cpp` | AST/repo indexing, SQLite persistence, vector store, and knowledge graph |
| **CLI & REPL** | `src/cli/Repl.cpp`, `CliSession.cpp`, `CommandRegistry.cpp`, `SlashCommand.cpp`, `TerminalRenderer.cpp` | Interactive and non-interactive terminal workflows |
| **Optional Qt GUI** | `src/gui/Theme.cpp` (enabled via `-DBUILD_GUI=ON`) | Optional Qt6 / Qt5 desktop interface |

## Quickstart

### Prerequisites
- CMake 3.20+
- C++23 compiler (GCC 13+, Clang 16+, or MSVC 2022+)
- Dependencies (via `vcpkg` or system packages): `fmt`, `spdlog`, `nlohmann_json`, `Boost` (`system`, `thread`), and optionally `CPR` and `Qt6`/`Qt5` (when `BUILD_GUI=ON`)

### Build from Source

```bash
git clone https://github.com/sensation-emperor/MINIcodingAgent.git
cd MINIcodingAgent
mkdir build && cd build

# Configure (CLI + tests enabled by default; add -DBUILD_GUI=ON for Qt GUI)
cmake .. -DCMAKE_TOOLCHAIN_FILE=[vcpkg-root]/scripts/buildsystems/vcpkg.cmake
cmake --build .

# Run CLI binary
./mini_coding_agent
```

For full dependency and platform build notes, see [`BUILD.md`](BUILD.md) and [`docs/GETTING_STARTED.md`](docs/GETTING_STARTED.md).

## Documentation

- [`BUILD.md`](BUILD.md) — CMake, vcpkg, and system package build instructions
- [`docs/GETTING_STARTED.md`](docs/GETTING_STARTED.md) — Setup and usage guide
- [`docs/MODEL_SETUP.md`](docs/MODEL_SETUP.md) — Local and cloud model configuration
- [`docs/AGENT_WORKFLOW.md`](docs/AGENT_WORKFLOW.md) — Agent orchestration workflow
- [`docs/GUI_GUIDE.md`](docs/GUI_GUIDE.md) — Qt GUI usage and progress notes

## License

MIT License — see [`LICENSE`](LICENSE) for details.