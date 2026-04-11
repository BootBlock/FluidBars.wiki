# System Tray Mirror

System Tray Mirror reflects Windows notification area (system tray) icons into a FluidBars panel, replicating left-click and right-click activation so you can interact with tray-based applications without relying on the Windows taskbar.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panel size | Variable — depends on the number of icons displayed |
| Flyout | None — icons are interactive directly on the panel |
| Works well with | [Running Apps](Running-Apps), [Quick Launch](Quick-Launch), [Volume](Volume) |

## What It Shows

The panel displays a row of icons mirrored from the Windows notification area. Each icon responds to left-click and right-click just like the original tray icon would, including opening context menus and activating application windows. Tooltips are preserved so you can hover over an icon to see the same information the original tray icon provides.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Max icons** | Number | 10 | Maximum number of tray icons to display. Icons beyond this limit are hidden. |
| **Exclude apps** | Text | FluidBars.App | Comma-separated list of application names to exclude from the mirrored set. |
| **Include apps** | Text | *(empty)* | Comma-separated list of application names to include exclusively. When set, only these apps' tray icons are shown. Leave empty to show all (minus excludes). |
| **Show tooltips** | Boolean | On | Display tooltips when hovering over mirrored icons. |
| **Icon spacing** | Number | 4 | Spacing between icons in pixels. |
| **Sort order** | Choice | Arrival | How icons are arranged. **Arrival** maintains the order they appeared. **Alphabetical** sorts by application name. |
| **Right-click behaviour** | Choice | Context Menu | What happens on right-click. **Context Menu** opens the application's tray context menu. **None** disables right-click. |
| **Refresh interval (seconds)** | Number | 5 | How often the icon list is refreshed to pick up new or removed tray icons. |

## Common Uses

- **Taskbar-free desktop** — If you hide the Windows taskbar entirely, System Tray Mirror preserves access to tray icons from a FluidBars bar. This is one of the key plugins for a complete taskbar replacement setup.
- **Selective tray access** — Use the include/exclude filters to show only the tray icons you actually need (e.g. your VPN, backup software, and cloud sync) while hiding the rest.
- **Consolidated control surface** — Place System Tray Mirror alongside [Volume](Volume), [Network Status](Network-Status), and [Bluetooth](Bluetooth) in a single bar for an all-in-one system controls area.
- **Multi-monitor convenience** — Move tray access to a bar on a secondary monitor so you do not need to switch back to the primary monitor to interact with tray applications.

## Tips

- The **Include apps** filter is an allowlist. When you set it, only icons from listed applications appear. This is useful when you want a curated set of tray icons.
- When both **Include apps** and **Exclude apps** are set, the include list takes priority. The exclude list only applies when the include list is empty.
- If a tray icon's context menu does not appear, it may be because the source application handles right-click differently or requires the icon to be in the actual system tray. Most well-behaved tray applications work correctly.
- **Alphabetical** sort order makes it easier to find a specific icon when you have many tray applications. **Arrival** order keeps icons in the order they registered, which may be more familiar.
- Increase the refresh interval (e.g. to 10–15 seconds) if you do not need immediate detection of new tray icons. This reduces polling overhead.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Running Apps](Running-Apps)
- [Quick Launch](Quick-Launch)
- [Volume](Volume)