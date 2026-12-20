# Spec — Backend & Data (`spec-backend.md`)

> Server-side + data aspects of MINIcodingAgent. There is no server; the "backend" is the local agent runtime and its stores. Combined spec (backend + data) as with other repos lacking network services.

## 1. No server surfaces

| Aspect | State |
| --- | --- |
| Network server | ❌ None (CLI/GUI desktop app) |
| Outbound | ✅ Only LLM-provider calls (local LM Studio or configured cloud endpoint via `HttpClient.cpp`) |
| Persistence | SQLite (`aios_memory.db` — 61 B committed artifact) + VectorStore + KnowledgeGraph |

## 2. Data model (verified by module names/sizes)

- **DatabaseEngine** (SQLite): conversations/agent memory (schema files not scanned; docs/METRICS + DEVELOPMENT docs describe usage).
- **VectorStore** (16 KB): embedding-backed recall — note `embeddings` module is a **stub**, so actual embedding generation depends on provider-side embeddings or the stub's intended implementation (verify before relying on RAG).
- **KnowledgeGraph** (9 KB): entity/relation memory.
- **RepositoryIndex / ASTParser / ContextEngine**: codebase understanding data (index, parse trees, context windows).
- **MetricsCollector** (30 KB): runtime metrics (dashboard docs: `docs/METRICS_DASHBOARD_GUIDE.md`).

## 3. Model-provider data flows

```
User prompt → ContextEngine (repo context) → Router → Provider (LM Studio/cloud)
  → response → ConversationManager → DatabaseEngine/VectorStore (memory write)
  → ToolRegistry (if tool calls) → results appended → next turn
```

- Local provider = data stays on-device; cloud provider = **prompts + repo context leave the machine** (privacy split — [privacy-policy.md](privacy-policy.md)).
- LM Studio mapping documented (15 KB doc) — the primary local path.

## 4. Privacy classification

- No telemetry, no accounts, no analytics (verified: no telemetry modules).
- Local model use: fully offline capable (LLM + vector recall + tests).
- Cloud provider use: user-chosen; terms of that provider apply.
- `.agents/` trail contains **author workspace paths** (leak) — [security.md](security.md) S4.

## 5. Data lifecycle

- Memory grows in `aios_memory.db` without documented retention controls (follow the WAIFU pattern: recommend TTL/export/wipe — roadmap Phase 2 add).
- Repo index is rebuildable; no persistent caching concerns beyond the DB.

## Related
- Engine: [spec-engine.md](spec-engine.md) · Privacy: [privacy-policy.md](privacy-policy.md) · Model setup: [docs/MODEL_SETUP.md](docs/MODEL_SETUP.md)