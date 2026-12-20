# Spec — i18n (`spec-i18n.md`)

> Localization posture of MINIcodingAgent: **English-only**, no i18n framework, no locale-sensitive behavior — small and honest.

## 1. Strings

- CLI commands, REPL prompts, slash-command names, GUI labels: English (source-verified naming conventions).
- Docs, `.agents/` trail, status reports: English.

## 2. Locale-sensitive behavior

- None: no money/date formatting, no numeric-grouping displays (MetricsCollector dashboards render raw numbers).
- RTL: not relevant (terminal + LTR Qt defaults).
- Unicode: terminal rendering assumed UTF-8; Windows console (cp1252) risk exists for any emoji in output (none verified — follow the VideoGenerator D3 lesson if emoji is ever added).

## 3. Recommendation

English-only is right. If a GUI audience appears later, Qt's `tr()` + TS catalogs are the standard path — not an action item now.

## Related
- UX: [spec-ux.md](spec-ux.md) · Visual: [spec-visual.md](spec-visual.md)