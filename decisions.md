# Decisions (`decisions.md`)

> Architecture/decision records for MINIcodingAgent. Status: ✅ Accepted · ⏳ Pending · 🔬 Proposed.

## ADR-001 — Native C++23 over a scripted agent stack
- **Status:** ✅ Accepted
- **Context:** The harness is C++23/CMake/vcpkg rather than Python/TS.
- **Decision:** Keep native C++; it's the repo's identity and performance story.
- **Consequences:** Steeper contribution curve; the vcpkg baseline makes deps reproducible; CI must provide toolchains.

## ADR-002 — Modular AIOS-style architecture with optional GUI
- **Status:** ✅ Accepted
- **Context:** Kernel/scheduler/planner/agents/tools/memory split; Qt GUI optionally compiled.
- **Decision:** Keep the layered architecture and `BUILD_GUI=ON` opt-in.
- **Consequences:** CLI is the guaranteed surface; GUI is a bonus — doc claims must not conflate them ([spec-ux.md](spec-ux.md) U2).

## ADR-003 — Stub modules ship in-tree (accepted with ⏳ visibility fix)
- **Status:** ✅ Accepted (⏳ status table)
- **Context:** ~11 net-new stub modules exist beside real code.
- **Decision:** Accept stubs in-tree for now; make them visible (roadmap #2) so readers/users don't assume existence.
- **Consequences:** Honest boundaries; autonomous mode must not claim sandboxing ([security.md](security.md) S1).

## ADR-004 — Multi-provider routing with local-first default
- **Status:** ✅ Accepted
- **Context:** ModelRouter supports LM Studio (local) + cloud endpoints.
- **Decision:** Local-first posture; cloud is explicit user choice.
- **Consequences:** Privacy split documented ([privacy-policy.md](privacy-policy.md) §2); provider mapping doc exists (LMSTUDIO_FEATURE_MAPPING).

## ADR-005 — Workspace safety as a first-class layer
- **Status:** ✅ Accepted
- **Context:** PathContainment/BranchSandbox/GitWorktree/SnapshotManager exist; sandbox+execution stubs remain.
- **Decision:** Keep safety architecture; gate fully-autonomous runs until sandbox is real (S1).
- **Consequences:** The "trust boundary" of the agent is explicit in docs.

## ADR-006 — CI (pending decision; overwhelmingly recommended)
- **Status:** 🔬 Proposed (roadmap #1)
- **Context:** 16 test files; zero automation.
- **Decision (proposed):** CMake+ctest CI with vcpkg cache.
- **Consequences:** Turns the strongest repo asset (tests) into value.

## ADR-007 — `.agents/` trail retention (pending)
- **Status:** ⏳ Pending
- **Context:** 70+ process files, personal paths inside.
- **Options:** keep as documented process history (scrub paths); archive to `docs/agent-trail/`; delete.
- **Recommendation:** keep + scrub (it's a unique self-hosting demo).

## Decision index

| ADR | Topic | Status |
| --- | --- | --- |
| 001 | Native C++23 | ✅ |
| 002 | Modular + optional GUI | ✅ |
| 003 | In-tree stubs | ✅/⏳ |
| 004 | Multi-provider local-first | ✅ |
| 005 | Workspace safety layer | ✅ (⏳ sandbox) |
| 006 | CI | 🔬 |
| 007 | `.agents/` retention | ⏳ |

## Related
- [roadmap.md](roadmap.md) · [plan.md](plan.md) · [security.md](security.md)