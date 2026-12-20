# Spec — Errors (`spec-errors.md`)

> Failure behavior of MINIcodingAgent across build, runtime, and process layers. Heavily source-informed (no runtime run).

## 1. Build-time failures

| # | Scenario | Behavior / notes |
| --- | --- | --- |
| B1 | vcpkg baseline drift | Manifest mode pins `cb2981c4…` — install mismatch → configure errors; fix by using manifest mode only |
| B2 | Qt missing with BUILD_GUI=ON | Configure error — build CLI-only (default) |
| B3 | Stub modules linking | They compile (trivial) — no error *visible*; the risk is silent feature-gaps (R12) |
| B4 | Compiler too old for C++23 | CMake error at configure; README lists GCC 13+/Clang 16+/MSVC 2022+ |

## 2. Runtime failures (source-informed)

| # | Scenario | Notes |
| --- | --- | --- |
| R1 | LM Studio/cloud provider down | ModelRouter/provider errors — surfaced to REPL; retry logic unverified |
| R2 | Tool execution error | ToolRegistry returns error results into the conversation (structure exists) |
| R3 | DB open failure (`aios_memory.db`) | DatabaseEngine error path — logs; recovery manual |
| R4 | E2E fixture missing | Tests fail with path errors — CI working-dir discipline needed (spec-ci) |
| R5 | Empty agent handoff | `.agents/` papers track failures in progress.md/handoff.md — the harness's own error-logging |

## 3. Process-layer errors (the `.agents/` pattern)

The agent-harness trail **documents failures as part of development** (retries, victory audits, handoffs) — a genuinely useful pattern for a self-hosted build; the docs preserve it ([spec-engine.md](spec-engine.md) §5).

## 4. Gaps & targets

| Gap | Fix (roadmap) |
| --- | --- |
| No CI-error visibility | #1 (ctest) |
| Stub silence | #2 (status table) |
| Broken `/workspace` docs | #10 |
| No structured logs verified | Logger exists (2.5 KB) — extend if needed |

## Related
- CI: [spec-ci.md](spec-ci.md) · Engine: [spec-engine.md](spec-engine.md) · Start: [spec-start.md](spec-start.md)