# Launcher

Launcher provides a command-palette style search surface for installed apps, built-in FluidBars actions, and a small set of common Windows targets. It keeps a compact icon or label on the bar and opens an input-focused flyout that is designed for keyboard-first use.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Compact on the bar; medium flyout while searching |
| Flyout | Yes - search box with ranked result list |
| Works well with | [Quick Launch](Quick-Launch), [Web Search](Web-Search), [App Menu](App-Menu) |

## What It Shows

The compact panel surface shows a launcher icon and an optional short label. Opening the flyout shows a search box and a ranked result list that can include:

- Installed apps discovered from packaged app registrations and Start Menu shortcuts.
- Built-in FluidBars actions such as opening Settings, Profiles, or Bar Manager.
- A curated set of Windows shell targets including File Explorer, Downloads, Documents, Task Manager, and Windows Settings.

## Keyboard Workflow

- Type to filter results immediately.
- The search box holds up to 256 characters. A longer paste is trimmed to that length.
- Use the Up and Down arrow keys to move through the result list.
- Press Enter to launch the selected result.
- Press Escape to close the flyout.
- Optionally assign a global focus hotkey so the launcher opens ready for typing from anywhere.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Surface Label** | Text | Launch | Short text shown beside the launcher icon on the bar surface. Leave it empty for an icon-only panel. |
| **Placeholder Text** | Text | Search apps, commands, and folders... | Watermark text shown in the flyout search box. |
| **Focus Hotkey** | Text | Empty | Optional global hotkey that opens and focuses the launcher. |
| **Maximum Results** | Number | 12 | Limits how many ranked results are shown at once. |
| **Show Secondary Text** | Boolean | True | Shows category and detail text below each result label. |

## Common Uses

- **Keyboard launcher** - Open apps without dedicating a wide button strip to them.
- **FluidBars control hub** - Jump straight into Settings, Profiles, or Bar Manager without hunting through menus.
- **System access point** - Open File Explorer, Task Manager, or common folders from any monitor.
- **Compact utility bar** - Pair Launcher with [Quick Launch](Quick-Launch) so fixed favorites and broader search live side by side.

## Tips

- Use **Launcher** when you want broad discovery and **Quick Launch** when you want a fixed set of always-visible buttons.
- Keep **Maximum Results** fairly low if you mostly navigate with the keyboard; it reduces visual noise and makes arrow-key selection faster.
- Leave **Surface Label** empty on narrow or vertical bars to keep the launcher footprint small.
- Assign a global hotkey that does not overlap with app-wide shortcuts you already depend on.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Quick Launch](Quick-Launch)
- [Web Search](Web-Search)
- [Bar Manager](Bar-Manager)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)