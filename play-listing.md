# Play Listing (`play-listing.md`)

> Showcase listing for MINIcodingAgent (Brahma Coder) — an honest pitch for a **real C++ agent kernel with explicit stubs and zero CI**.

---

## Catalog entry

| Field | Value |
| --- | --- |
| **Title** | MINIcodingAgent (Brahma Coder) |
| **Repo** | `sensation-emperor/MINIcodingAgent` (public) |
| **Tagline** | A C++23 multi-model autonomous coding-agent harness — planning, agents, tools, memory, CLI, and optional Qt GUI. |
| **Type** | Developer tool / agent runtime (C++23, CMake, vcpkg, Qt) |
| **License** | ✅ MIT |
| **Status** | Active development — large real core + explicit stubs; tests exist, CI doesn't |
| **Runs** | Build via CMake+vcpkg; `./mini_coding_agent` |

### Short description (catalog blurb)

> Brahma Coder is a native C++23 coding agent: kernel + scheduler + event bus, task planner with task graphs, orchestrator with specialized agents and tool parsing, a 41 KB tool registry, multi-provider model routing (LM Studio local-first, cloud optional), repository indexing with AST parsing, SQLite/vector/knowledge memory with RAG, a rich CLI REPL, a testing engine (generator/runner/coverage/diagnostics), and an opt-in Qt GUI — all MIT-licensed with a pinned vcpkg baseline. The repo also ships its own AI-harness development trail (`.agents/`).

### What it demonstrates

- **Substantial native engineering** — ~190 source files, 1.44 MB C++: the biggest real-code C++ repo in this portfolio.
- **Deep agent architecture** — planning→agents→tools→memory wired with an event bus and workspace safety layer (path containment, snapshots, worktrees).
- **Self-hosting proof** — the `.agents/` papers document the harness building itself.
- **Test culture** — unit + e2e suites and a testing engine (once CI lands).

### Honest caveats

- **~11 stub modules** (embeddings, LSP, sandbox, workflow, verification, settings, cache, execution, filesystem, reflection, terminal) — boundaries documented, not hidden.
- **No CI** — 16 test files run nowhere ([spec-ci.md](spec-ci.md)).
- **`BUILD.md`/`.agents/` path leaks** (`/workspace`, `c:\Users\kaush\…`) — scrub planned ([roadmap.md](roadmap.md) #4).
- **DEVEL doc sprawl** — 10+ overlapping status reports ([roadmap.md](roadmap.md) #3).
- **Fully-autonomous tool execution is gated** — sandboxing is stub-level; containment exists, OS sandbox doesn't ([security.md](security.md) S1).

### What it is NOT

- Not a hosted service; not a completed product; not a guarantee of safe autonomous code modifications.

---

## Guided demo (≈20–40 min on a C++ machine; LM Studio optional)

```bash
git clone https://github.com/sensation-emperor/MINIcodingAgent.git && cd MINIcodingAgent
vcpkg install fmt spdlog nlohmann-json boost-system boost-thread gtest
mkdir build && cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=<vcpkg>/scripts/buildsystems/vcpkg.cmake
cmake --build . -j$(nproc)
ctest --test-dir . --output-on-failure     # the suite nothing runs in CI
./mini_coding_agent                         # REPL: try /help, plan a task
```

Then (optional) start LM Studio and follow `docs/LMSTUDIO_FEATURE_MAPPING.md` for live agent turns.

## Talking points

1. **"What is it?"** — A MIT-licensed C++23 coding agent with real planning/agents/tools/memory and a GUI option.
2. **"What's interesting?"** — The depth (1.44 MB C++), the safety-layer design, the testing engine, and the self-hosted `.agents/` build trail.
3. **"What's the catch?"** — Stub modules, zero CI despite tests, doc sprawl and path leaks — all documented with evidence ([plan.md](plan.md), [spec-ci.md](spec-ci.md)).
4. **"What's next?"** — CI on the existing tests, stub visibility table, path scrub, then stub closure in priority order ([roadmap.md](roadmap.md)).

## Media & assets

- None bundled. A REPL session GIF and a GUI screenshot would be the catalog assets (capture after a local build).

## Related
- Overview: [README.md](README.md) · Engine: [spec-engine.md](spec-engine.md) · CI: [spec-ci.md](spec-ci.md)
- Caveats: [security.md](security.md), [spec-errors.md](spec-errors.md) · Fixes: [roadmap.md](roadmap.md)