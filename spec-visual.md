# Spec — Visual & i18n (`spec-visual.md`, `spec-i18n.md` combined page)

> Visual + localization facts for MINIcodingAgent — both small enough to share one pair of compact specs (kept as separate files per the 22-file contract).

## spec-visual.md

1. **CLI:** terminal-rendered output (`TerminalRenderer.cpp` 15 KB) — monochrome/ANSI, no rich theming verified.
2. **GUI (optional):** Qt widgets with a custom `Theme.cpp` (6.8 KB) — palette/tokens; no screenshots; `FloatingIslandNavBar` suggests a glass-style nav (source-informed); Matplotlib-less charts (metrics dashboard GUI documented in docs/METRICS_DASHBOARD_GUIDE).
3. **Docs identity:** README badges (MIT), mermaid architecture; no logo.
4. **Debt:** no GUI screenshots in README (add after local build); Theme undocumented in GUI_GUIDE.

## spec-i18n.md

1. **Strings:** CLI commands/messages + GUI labels are English; docs English.
2. **Locale behavior:** none implemented (no number/date formatting surfaces; no RTL).
3. **Unicode:** terminal renderer should handle UTF-8; not audited.
4. **Recommendation:** English-only; C++ i18n (gettext/Qt tr()) only if a real audience appears.
5. **Note:** `.agents/` briefings contain mixed-language dev notes? — English; personal paths are the only "leak", not localization.

## Related
- UX: [spec-ux.md](spec-ux.md) · Research: [research-log.md](research-log.md)