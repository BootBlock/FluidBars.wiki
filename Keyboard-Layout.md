# Keyboard Layout

Keyboard Layout shows the active input language and optional indicators for Caps Lock, Num Lock, and Scroll Lock. Changes are detected via keyboard event hooks, so the display updates immediately when you switch input languages or toggle lock keys.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panel size | Very compact |
| Flyout | None |
| Works well with | [Focused Window](Focused-Window), [Host Info](Host-Info) |

## What It Shows

The panel displays the active input language label (e.g. "ENG", "DEU", "FRA") and optional lock-key indicators. Each enabled lock key shows its current state (on or off) as a compact badge or indicator next to the language label.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Show Caps Lock** | Boolean | On | Display a Caps Lock indicator on the panel. |
| **Show Num Lock** | Boolean | Off | Display a Num Lock indicator on the panel. |
| **Show Scroll Lock** | Boolean | Off | Display a Scroll Lock indicator on the panel. |
| **Compact label** | Text | *(empty)* | Override the displayed language label with custom text. Leave empty to use the system-provided language abbreviation. |

## Common Uses

- **Multilingual workflows** — If you regularly switch between two or more input languages (e.g. English and Japanese, or English and Arabic), the panel gives you instant confirmation of which layout is currently active.
- **Caps Lock awareness** — Avoid accidentally typing in all capitals by keeping the Caps Lock indicator visible. This is especially useful when working in applications that do not clearly show lock-key state.
- **Num Lock on external keyboards** — Some external keyboards do not have a Num Lock LED. The Num Lock indicator fills that gap.
- **Data entry** — In environments where lock-key state matters (e.g. numeric data entry, password fields), the indicators provide a reliable visual check.

## Tips

- If you only use one input language, the language label may not add much value. You can use this plugin purely for lock-key indicators by setting a space or short custom label in **Compact label**.
- Scroll Lock is rarely used on modern systems, so it is off by default. Enable it only if your workflow uses it (e.g. some spreadsheet applications or terminal emulators use Scroll Lock).
- The plugin uses keyboard event hooks, not polling, so it updates instantly when you press Caps Lock, Num Lock, or Scroll Lock, or switch input language.
- This plugin is very lightweight and takes minimal bar space, making it a good candidate for inclusion even in narrow utility bars.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Focused Window](Focused-Window)
- [Host Info](Host-Info)