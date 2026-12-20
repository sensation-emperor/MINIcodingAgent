# Spec — UX & Visual (`spec-ux.md`)

> UX (CLI REPL primary, Qt GUI optional) and visual spec for MINIcodingAgent — combined. Source-informed; no runtime UI session performed.

## 1. CLI / REPL UX

- `CommandRegistry.cpp` (60 KB) — the UX backbone: slash-commands, tool dispatch, session commands.
- `LineReader` (12.9 KB): input editing/history; `TerminalRenderer` (15 KB): output rendering; `Repl*` client/server split (process-remote REPL).
- `NonInteractiveRunner`: scripting mode — CI-friendly surface.
- Strengths (source-informed): command surface is large; slash-commands typed; no GUI required.

## 2. Qt GUI (optional, BUILD_GUI=ON)

- `MainWindow` 11.7 KB + `ChatView` + `DiffViewer` + `TaskGraphView` + `FloatingIslandNavBar` + `CommandPillWidget` + `Theme` (6.8 KB).
- `ModelLibraryScreen` 28.3 KB + `ModelSettingsPanel` 20.7 KB — model management UI.
- Docs: `docs/GUI_GUIDE.md` (7.6 KB) + `docs/GUI_IMPLEMENTATION_PROGRESS.md` (8.6 KB) — **GUI progress is documented as in-progress**; treat feature claims there as status-report (some may lag code).
- Visual identity: custom Theme (palette); no screenshots in-repo.

## 3. UX gaps (source-informed)

| # | Gap |
| --- | --- |
| U1 | No CI ⇒ UX regressions invisible (spec-ci) |
| U2 | GUI default-off; docs describe both states — confusing for new users (GETTING_STARTED says GUI-) |
| U3 | No onboarding wizard for models (ModelLibraryManager exists; UX unverified) |
| U4 | Root doc sprawl confuses "what's the current status" — consolidated STATUS.md proposed (roadmap #3) |

## 4. Visual debt

- Qt Theme exists but no screenshots/design tokens docs; terminal renderer theming minimal.

## 5. Target UX (roadmap Phase 2)

CI-driven UX safety (e2e on CLI), GUI quickstart in GETTING_STARTED, model-setup wizard polish, consolidated status doc.

## Related
- Engine: [spec-engine.md](spec-engine.md) · Start: [spec-start.md](spec-start.md) · GUI docs: [docs/GUI_GUIDE.md](docs/GUI_GUIDE.md)