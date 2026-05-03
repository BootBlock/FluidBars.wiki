# Marketplace

Marketplace is a first-party FluidBars feature plugin that opens a dedicated window for discovering, installing, updating, and managing plugins without using the bar manager tree directly.

## What It Does

The Marketplace window provides plugin catalogue operations across dedicated navigation nodes:

- Browse
- Staff Picks
- Installed
- Updates
- Sources

The window is single-instance. Reopening Marketplace activates the existing window instead of creating a duplicate.

## How To Open It

You can open Marketplace from the built-in command route `plugins.marketplace.open`.

By default, the global shortcut is `Ctrl+Shift+M`. You can change or clear this in [Settings Reference](Settings-Reference) under the **Shortcuts** section.

## Current Behaviour

Marketplace currently supports:

- Searching plugin entries by display name, description, publisher, plugin ID, and tags
- Source management in the Sources node (add/remove/edit HTTPS feed URLs)
- Source priority management in the Sources node (move sources up/down)
- Manual source refresh from Sources node toolbar
- Bulk source enable/disable actions from Sources toolbar
- Clear source diagnostics action from Sources toolbar
- Cancellable source operations with in-progress busy state and conflict prevention
- Recent source operation history panel (outcome, completion time, duration, details)
- Per-source diagnostics in Sources (last refresh status, timestamp, and message)
- Per-source diagnostics timeline snippets in Sources (recent refresh outcomes)
- Feed refresh and browse listing across configured enabled sources
- Installed and updates views based on local runtime catalogue + feed metadata
- Install and remove operations through host-managed plugin package flows
- Persisting configured source URLs in app settings
- Sources state export/import via clipboard JSON (sources, diagnostics state, recent operations)

Marketplace uses host-managed installation/removal and then refreshes the plugin catalogue so UI state reflects runtime state.

## Notes

- Marketplace is built in and not removable.
- Marketplace is a **Feature** plugin rather than a bar panel, so it opens in its own window instead of appearing directly on a bar.
- Marketplace sources must be absolute `https://` URLs.
- Each source can be enabled or disabled from the Sources view; disabled sources are excluded from refresh.
- Source URLs can be edited in place from Sources. Updates are validated with the same HTTPS + normalization rules as adding sources.
- Source order defines feed precedence when multiple sources publish the same plugin ID; higher rows win.
- Use Up/Down controls in Sources to adjust source priority while preserving persistence and refresh behavior.
- Bulk enable/disable applies source state updates and immediately refreshes catalogue data.
- Clearing diagnostics removes the stored per-source refresh status until the next refresh run.
- While a source operation is running, source edit/list controls are temporarily locked to avoid overlapping operations; use the Sources toolbar **Cancel** action to stop long-running source work.
- Sources includes a **Recent Source Operations** history card with newest-first entries and a **Clear History** action.
- Recent source operation history is persisted in app settings and restored when Marketplace is reopened in a new app session.
- Source diagnostics history keeps a bounded recent timeline per source and is restored from persisted source state.
- Use Sources toolbar **Export State** to copy a compact JSON snapshot to clipboard and **Import State** to apply a previously exported snapshot.
- Built-in plugins are shown as installed but cannot be removed.
- Update actions currently reuse the install flow for the selected plugin entry.

## See Also

- [Plugins Overview](Plugins-Overview)
- [Settings Reference](Settings-Reference)
- [Custom Plugin Search Paths](Custom-Plugin-Search-Paths)
