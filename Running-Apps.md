# Running Apps

Running Apps shows the count of visible application windows, grouped by process, with individual window titles listed in the flyout. It provides a compact desktop activity summary directly from a bar.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Very compact |
| Flyout | Per-app window list with titles |
| Works well with | [Focused Window](Focused-Window), [Virtual Desktops](Virtual-Desktops), [Process Monitor](Process-Monitor) |

## What It Shows

The panel displays the total count of visible application windows (excluding configured exclusions). The flyout shows the list grouped by process, with individual window titles for each application.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Show count** | Boolean | On | Display the window count on the panel. |
| **Exclude processes** | Text | FluidBars.App | Comma-separated list of process names to exclude from the count and list. By default, FluidBars itself is excluded. |
| **Refresh interval (seconds)** | Number | 3 | How often the window list is refreshed. |

## Common Uses

- **Window count awareness** — Keep a visible count of open application windows. This is useful when you tend to accumulate many windows and need a reminder to clean up.
- **Window discovery** — Use the flyout to see exactly which windows are open across all applications. This is faster than Alt-Tab scrolling when you have many windows.
- **Workflow monitoring** — On setups where specific applications should always be running (e.g. a monitoring dashboard, a development server, a chat client), a glance at the count and list confirms everything is open.
- **Multi-desktop overview** — Pair with [Virtual Desktops](Virtual-Desktops) to see both which desktop you are on and how many windows are currently visible.

## Tips

- The default exclusion of `FluidBars.App` prevents the FluidBars windows themselves from inflating the count. Add other process names you want to exclude (e.g. `explorer, SearchHost`).
- Grouping by process keeps the flyout readable even when a single application (like a browser) has many windows open.
- The refresh interval of 3 seconds is responsive enough for most setups. Lower it if you need near-real-time tracking, or raise it on resource-constrained machines.
- Pair with [Focused Window](Focused-Window) for complementary information — Focused Window shows *which* window is active, while Running Apps shows *all* windows that exist.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Focused Window](Focused-Window)
- [Virtual Desktops](Virtual-Desktops)
- [Process Monitor](Process-Monitor)