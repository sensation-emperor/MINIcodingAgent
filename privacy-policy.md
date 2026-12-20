# Privacy Policy (`privacy-policy.md`)

> Data practices of MINIcodingAgent. Facts: **no telemetry, no accounts, no analytics**; prompts/code context go only to the model provider you configure (local = on-device; cloud = egress).

## 1. What the software is

A local C++23 coding-agent harness (CLI REPL + optional Qt GUI) with repository indexing, memory stores, and multi-provider model routing.

## 2. Data flows

| Data | Destination | Notes |
| --- | --- | --- |
| Prompts, repository context, tool results | **Configured LLM provider**: local LM Studio (OpenAI-compatible) — stays on-device ✅; or cloud endpoint — **egress off-machine** | Router/provider config governs this; [docs/LMSTUDIO_FEATURE_MAPPING.md](docs/LMSTUDIO_FEATURE_MAPPING.md) documents the local path |
| Conversations / memory | Local SQLite (`aios_memory.db`) + VectorStore + KnowledgeGraph | On-disk; no retention/wipe controls yet (roadmap Phase 2) |
| Repo index / AST | Local runtime caches | Rebuildable |
| Metrics | Local (`MetricsCollector` + dashboards) | No egress |
| Telemetry / analytics | **None** (verified no telemetry modules) | — |

## 3. Third parties

- The **model provider you select** (LM Studio local; or whichever cloud endpoint you configure — that vendor's terms and data practices apply to prompts/context).
- vcpkg package registries at build time (dependencies only).

## 4. Retention & deletion

- Memory persists in the local DB indefinitely; no export/wipe UI (recommended addition).
- No cloud storage by the software itself; no accounts.

## 5. Legal framing

- You are the operator/controller of your prompts and repo content. Cloud-provider use implies that provider processes your code context.
- No PII collection by the harness itself (beyond your local memory of your own conversations).
- `.agents/` trail discloses the author's workspace paths — that's a repo hygiene matter ([security.md](security.md) S4), not a data-collection issue.

## 6. Children

Developer tool; not directed at children; no UGC platform.

## 7. Changes

Provider defaults, telemetry, or retention changes require updating this policy in the same change ([changelog.md](changelog.md), [decisions.md](decisions.md)).

## 8. Contact

GitHub issues / Security Advisories on `sensation-emperor/MINIcodingAgent`.

## Related
- Security: [security.md](security.md) · Data: [spec-data.md](spec-data.md) · Terms: [terms-of-service.md](terms-of-service.md)