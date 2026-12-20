# Spec — Data (`spec-data.md`)

> Data spec for MINIcodingAgent — kept separate from spec-backend as promised by this doc-set pattern: runtime data stores, repo-state artifacts, and the committed-data hygiene facts.

## 1. Runtime stores

| Store | File | Contents | Committed? |
| --- | --- | --- | --- |
| SQLite | `aios_memory.db` (61 B) | conversations/memory schema bootstrap | ⚠️ **yes** (61 B stub) |
| Vector store | in-DB (VectorStore module) | semantic embeddings | no |
| Knowledge graph | in-DB | entities/relations | no |
| Repo index | runtime | parsed repo structure | no |

## 2. Repo-state artifacts (committed, intentional-ish)

| Artifact | Size | Assessment |
| --- | --- | --- |
| `.agents/**` (~70 files) | ~260 KB | **Process trail of the build itself** — unique, but contains personal paths (S4 scrub) |
| Root status docs (`DEVELOPMENT_*`, `TEST_*`, `FEATURES_*`, `PROJECT.md`, `MASSIVE_DEVELOPMENT_SUMMARY.md`, `DEVELOPMENT_SPRINT_*`) | ~82 KB | Overlapping generation-stamped status reports — consolidate (roadmap #3) |
| `docs/` (8 files) | ~75 KB | Legit reference docs (GETTING_STARTED, GUI_GUIDE, MODEL_SETUP, LMSTUDIO_FEATURE_MAPPING, METRICS_DASHBOARD_GUIDE, AGENT_WORKFLOW…) — keep |
| `aios_memory.db` | 61 B | Drop or gitignore (roadmap #5) |

## 3. Model/data privacy split

- Local (LM Studio / local OpenAI-compatible): **code stays on-device** ✅.
- Cloud provider: prompts + repository context **egress** to that provider — document per-provider; [privacy-policy.md](privacy-policy.md) §2.

## 4. Data-quality notes

- `embeddings` module stub ⇒ vector recall depends on provider-side or future embeddings; RAG quality unproven until implemented.
- No retention/wipe controls for `aios_memory.db` (recommend adding, mirroring WAIFU roadmap).
- MetricsCollector data: in-memory + DB; dashboards documented.

## Related
- Backend: [spec-backend.md](spec-backend.md) · Engine stubs: [spec-engine.md](spec-engine.md) §3 · Hygiene: [roadmap.md](roadmap.md) Phase 0