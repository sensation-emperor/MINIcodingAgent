# Spec — Start & Build (`spec-start.md`)

> Build and run MINIcodingAgent (Brahma Coder). The build is vcpkg + CMake; **not executed in this restoration** (remote-first, no C++ toolchain invocation) — instructions below are source-verified, follow BUILD.md/README with the corrections noted.

## 1. Prerequisites

| Requirement | Detail |
| --- | --- |
| CMake | 3.20+ (README claims; CMakeLists 5 KB in-repo) |
| Compiler | C++23: GCC 13+, Clang 16+, or MSVC 2022+ |
| vcpkg | Dependency manager; `vcpkg.json` pinned builtin-baseline `cb2981c4e03d421fa03b9bb5044cd1986180e7e4` |
| Packages | fmt, spdlog, nlohmann-json, boost-system, boost-thread, gtest (Qt6/Qt5 optional with `BUILD_GUI=ON`; CPR optional per README) |

## 2. Build (corrected)

```bash
git clone https://github.com/sensation-emperor/MINIcodingAgent.git && cd MINIcodingAgent
vcpkg install fmt spdlog nlohmann-json boost-system boost-thread gtest
mkdir build && cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=<vcpkg>/scripts/buildsystems/vcpkg.cmake [-DBUILD_GUI=ON]
cmake --build . -j$(nproc)
./mini_coding_agent
```

> **Correction:** `BUILD.md` shows `cd /workspace` — that's generation residue (roadmap #10); build from your clone root.

## 3. Run & test

```bash
./mini_coding_agent                    # CLI/REPL entry
ctest --test-dir build                 # run the unit + e2e suites (16 test files)
```

GUI: configure with `-DBUILD_GUI=ON` and a Qt6/Qt5 dev package installed.

## 4. Model setup (multi-provider)

- `docs/LMSTUDIO_FEATURE_MAPPING.md` (15 KB) maps LM Studio integration; `docs/MODEL_SETUP.md` (12 KB) covers model configuration; ModelLibraryManager handles downloads/library.
- Providers: local (LM Studio-style OpenAI-compatible) + cloud; routing via ModelRouter.

## 5. Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| vcpkg baseline mismatch | Use the pinned baseline (`vcpkg.json`); `vcpkg install` with the same baseline (vcpkg manifest mode) |
| Qt not found with BUILD_GUI=ON | Install Qt6 dev packages; or build CLI-only (default) |
| `fmt`/`spdlog` conflicts | Manifest mode resolves versions via baseline — avoid hand-installing different versions |
| Tests fail to find build dir | Run from `build/` (`ctest`); e2e tests may need fixtures (harness reads repo paths — check `tests/e2e/test_e2e_harness.h`) |
| No model responses | LM Studio not running / model not imported; `docs/MODEL_SETUP.md` |

## 6. First reads after building

[README.md](README.md) → [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) → [docs/GUI_GUIDE.md](docs/GUI_GUIDE.md) → [plan.md](plan.md) — and the stub list in [README.md](README.md) so you know what's real.