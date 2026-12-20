# Spec — Delivery (`spec-delivery.md`)

> How MINIcodingAgent is delivered: **source-first, MIT-licensed, build-from-source** with vcpkg. No binaries, no releases, no packaging — and the build is not yet proven by CI.

## 1. Delivery model

| Aspect | State |
| --- | --- |
| Distribution | GitHub source (`sensation-emperor/MINIcodingAgent`, public, `main`) |
| Build | CMake + vcpkg manifest (pinned baseline) — user builds `mini_coding_agent` |
| GUI | Optional `BUILD_GUI=ON` (Qt6/Qt5) |
| Binary releases | ❌ None (no tags/artifacts) |
| CI | ❌ None |
| License | ✅ MIT |
| Packaging | ❌ None (no installer; vcpkg keeps it simple) |

## 2. What "delivery" should become (roadmap Phase 2)

1. CI builds prove the path (roadmap #1).
2. Tagged releases with linux/win binaries for `mini_coding_agent` (GUI variant separate).
3. Changelog discipline (currently the DEVEL status docs are the only "changelog", and they're sprawl).
4. Optional: CMake install target + vcpkg port for embedding as a library.

## 3. Reproducibility

- ✅ vcpkg pinned baseline + manifest → deterministic dependencies in principle.
- ✅ MIT → legal clarity.
- ❌ No CI to *prove* a clean configure/build/test on a fresh machine (spec-ci).

## 4. Delivery checklist (future)

- [ ] CI (build + ctest + optional GUI job)
- [ ] Consolidate status docs; BUILDS verified on Linux + Windows (MSVC)
- [ ] Tag v0.1.0 + release binaries + changelog
- [ ] Scrub paths; drop `aios_memory.db`
- [ ] Stub status table in-repo

## Related
- Start: [spec-start.md](spec-start.md) · CI: [spec-ci.md](spec-ci.md) · Roadmap: [roadmap.md](roadmap.md)