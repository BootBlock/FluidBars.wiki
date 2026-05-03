# Hardware Info

Hardware Info is the built-in hardware dashboard for current FluidBars releases. It replaces the shipped Temperature panel and keeps the compact panel, flyout, and rich settings editor aligned on top of one shared LibreHardwareMonitor-backed snapshot pipeline.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panel size | Compact multi-item strip |
| Flyout | Curated summary plus collapsible hardware sections |
| Primary strength | One structured dashboard model shared by the panel, flyout, and embedded editor |

## What It Shows

- The compact panel renders multiple hardware chips at once and drops lower-priority items first when space is tight.
- The flyout shows a pinned summary area, named sections, collapse-state persistence, and unavailable-state placeholders instead of blank gaps.
- The editor inside Bar Manager `Settings` lets you apply presets, browse sensors, reorder compact and flyout items, preview the runtime surface, and inspect live diagnostics.
- Thresholds, formatting, labels, and visibility rules are configured once in the versioned settings document and reused across the panel and flyout.

## Settings

| Setting area | Current scope |
|---|---|
| Presets and layout | Compact-panel items, flyout summary items, named flyout sections, reorder, and section collapse defaults |
| Refresh policy | Base cadence, flyout-open cadence, diagnostics cadence, stable max interval, and stale timeout |
| Hardware scopes | CPU, GPU, motherboard, embedded controller, memory, storage, and other supported LibreHardwareMonitor groups |
| Item behaviour | Binding source, labels, formatting, thresholds, visibility, and unavailable-state handling |

## Release-Readiness Notes

- Settings remain a structured JSON document with unknown-field preservation, so newer schema fields survive round-trips through the editor.
- Sample history and diagnostics stay bounded and local to the running session. Faster polling is used only while the flyout or editor needs it.
- Warning and critical thresholds apply to both compact chips and flyout rows, so alert styling stays consistent across surfaces.
- Unsupported hardware does not silently disappear. The panel and flyout show explicit unavailable or access-failure states, and some sensor families still require elevation on certain machines.

## Common Uses

- Build a compact system-overview strip with CPU, GPU, memory, fan, or storage items side by side.
- Keep a richer flyout for deep sensor detail without forcing the bar surface to stay verbose.
- Create one reusable preset for a laptop or desktop and tune thresholds without hand-editing configuration files.
- Use the embedded editor preview and diagnostics cards to confirm cadence, unavailable-state handling, and preset changes before closing Bar Manager.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Bar Manager](Bar-Manager)
- [System Monitor](System-Monitor)
- [GPU Monitor](GPU-Monitor)