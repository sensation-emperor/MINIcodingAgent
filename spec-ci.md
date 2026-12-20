# Spec — CI (`spec-ci.md`)

> CI reality for MINIcodingAgent: **none** — despite ~16 test files and an e2e harness. `.github/` contains only an issue template (verified via tree + Actions API emptiness).

## 1. Facts

- `.github/ISSUE_TEMPLATE/bug_report.yml` only; no workflows; no dependabot.
- Actions API run list: **empty**.
- The repo has **more test infrastructure than any other restored repo** (unit + e2e + testing-engine tools) — and runs none of it automatically.

## 2. Proposed CI (roadmap #1) — sketch

```yaml
on: [push, pull_request]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: lukka/run-vcpkg@v11          # manifest mode; baseline from vcpkg.json
      - uses: lukka/get-cmake@v3
      - run: cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake
      - run: cmake --build build -j2
      - run: ctest --test-dir build --output-on-failure
```

Notes:
- vcpkg manifest mode + pinned baseline makes the dependency graph reproducible.
- e2e tests may be slow/flaky in CI (repo-relative fixtures) — label `e2e` tests and run them in a nightly job (roadmap #9).
- GUI job (BUILD_GUI=ON) needs Qt packages (`apt install qt6-base-dev`) — optional job, keep separate.
- Windows leg (MSVC 2022) recommended once build works on Linux CI.

## 3. What CI would immediately catch

- The stub modules compile (they do — they're trivial) but their *absence of behavior* is invisible; CI at least proves the real modules link.
- Dependency drift vs the vcpkg baseline.
- E2E fixture path assumptions breaking on fresh checkouts.

## 4. Success criteria

Push → build + unit tests green ≤ 15 min; nightly e2e job; badge in README.

## Related
- Tests inventory: [spec-engine.md](spec-engine.md) §4 · Roadmap: [roadmap.md](roadmap.md) #1 · Start: [spec-start.md](spec-start.md)