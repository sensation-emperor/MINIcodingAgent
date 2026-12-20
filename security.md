# Security (`security.md`)

> Threat review of MINIcodingAgent. A **local coding agent that can execute tools on your machine** — the trust model matters; this repo is healthier than the earlier agent tools (MIT ✅, no telemetry, sandbox-ish workspace code, containment checks) but has real gaps.

## 1. Findings (ranked)

### S1 — Tool execution without enforced sandboxing — High (by design, partially mitigated)
- `ToolRegistry` (41 KB) executes agent tools; `workspace/` has `PathContainment.cpp` (10 KB) and sandbox-ish modules (`BranchSandbox`, `GitWorktree`, `SnapshotManager`) — good foundations. But the **`sandbox` module is a stub** (108 B) and `execution` is a stub: there is no verified OS-level sandbox around tool runs.
- **Fix:** implement/verify sandbox + containment for shell/file tools before recommending autonomous runs (roadmap #6); run the existing workspace tests in CI.

### S2 — LLM prompt injection surface — Medium
- Repo index + context + tool results flow into prompts; a malicious repo can attempt prompt injection. Mitigations not verified (system-prompt hardening). Document + test (extend DiagnosticsEngine tests).

### S3 — Cloud provider egress — Medium (privacy)
- Router supports cloud endpoints: prompts + repo context leave the machine when a cloud model is selected ([privacy-policy.md](privacy-policy.md) §2). Local (LM Studio) = offline ✅. Document per-provider; default-local recommended.

### S4 — Personal-path leaks in committed docs — Low–Medium (hygiene)
- `.agents/**` briefings contain `c:\Users\kaush\Downloads\…`; `BUILD.md` has `/workspace`. Public-repo info disclosure (author username/layout) — scrub (roadmap #4).

### S5 — No CI — Medium (process)
- Security-relevant tests (workspace containment, memory) exist but never run ([spec-ci.md](spec-ci.md)).

### S6 — Committed DB + status-doc sprawl — Low
- `aios_memory.db` (61 B) and ~82 KB root status docs — hygiene, not vulns (roadmap #3/#5).

### S7 — Dependency supply chain — Low
- vcpkg pinned baseline ✅ (good); keep it current; gtest/fmt/spdlog/Boost are mainstream.

## 2. Strengths

- MIT license + SECURITY.md (GitHub advisories) ✅.
- No telemetry/analytics modules (verified) ✅.
- `PathContainment` + workspace snapshot/git-worktree machinery = deliberate safety design ✅.
- Rich test suite incl. workspace/e2e ✅ (once CI runs it).
- Pinned vcpkg baseline ✅.

## 3. Posture summary

| Scenario | Posture |
| --- | --- |
| Local CLI with manual approval per tool | Acceptable once workspace tests pass in CI |
| Fully autonomous runs | **Not yet** — sandbox/execution stubs must be implemented (S1) |
| Cloud model use | Privacy-flagging required (S3) |

## 4. Prioritized actions (roadmap Phase 0–1)

1. CI runs the existing suite (S5).
2. Stub visibility table (S1 boundary; roadmap #2).
3. Implement sandbox/execution or restrict autonomous mode (S1).
4. Path scrub (S4); doc consolidation (S6).
5. Prompt-injection hardening + tests (S2).

## 5. Reporting

Per SECURITY.md: private report via GitHub Security Advisories.

## Related
- Engine: [spec-engine.md](spec-engine.md) · Privacy: [privacy-policy.md](privacy-policy.md) · CI: [spec-ci.md](spec-ci.md)