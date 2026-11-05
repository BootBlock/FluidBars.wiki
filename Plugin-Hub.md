# Plugin Hub

Plugin Hub (previously *Marketplace*) is a first-party FluidBars feature plugin that opens a dedicated window for discovering, installing, updating, and managing plugins without using the Bar Manager tree directly.

## What It Does

The Plugin Hub window provides plugin catalogue operations across dedicated navigation nodes:

- Browse
- Staff Picks
- Installed
- Updates
- Sources

The window is single-instance. Reopening Plugin Hub activates the existing window instead of creating a duplicate.

## How To Open It

You can open Plugin Hub from the built-in command route `plugins.marketplace.open` (route name retained for backwards compatibility).

No global shortcut opens Plugin Hub by default. You can set one in [Settings Reference](Settings-Reference) under the **Shortcuts** section. A profile saved by an earlier release keeps `Ctrl+Shift+M` until you change or clear it there.

## Current Behaviour

Plugin Hub currently supports:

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

Plugin Hub uses host-managed installation/removal and then refreshes the plugin catalogue so UI state reflects runtime state.

## Package Verification

Every plugin package that Plugin Hub installs or updates is verified before it is unpacked. Since 0.40.0:

- The package is downloaded only over HTTPS. An entry whose download address is not an absolute `https://` URL cannot be installed, and a download that is redirected to a non-HTTPS address is refused.
- The package must match the checksum its source publishes. The downloaded archive is hashed as it arrives and compared with the entry's checksum. On a mismatch, nothing is installed and the error shows both the expected and the received checksum.
- An entry that publishes no checksum, or a malformed one, cannot be installed, because there is nothing to verify it against.
- A package download that does not finish within 60 seconds is abandoned.

### For feed publishers

Each feed entry names its package with two fields:

| Field | Required | Format |
| --- | --- | --- |
| `downloadUri` | Yes | An absolute `https://` URL for the package archive. |
| `packageHash` | Yes | `sha256:` followed by the 64 hexadecimal digits of the SHA-256 hash of the archive file, for example `sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08`. |

The hash covers the exact bytes of the archive that `downloadUri` serves. Publish a new checksum whenever the archive changes. On Windows, `Get-FileHash -Algorithm SHA256 <archive>` gives the digits to use.

## Notes

- Plugin Hub is built in and not removable.
- Plugin Hub is a **Feature** plugin rather than a bar panel, so it opens in its own window instead of appearing directly on a bar.
- Plugin Hub sources must be absolute `https://` URLs.
- Each source can be enabled or disabled from the Sources view; disabled sources are excluded from refresh.
- Source URLs can be edited in place from Sources. Updates are validated with the same HTTPS + normalization rules as adding sources.
- Source order defines feed precedence when multiple sources publish the same plugin ID; higher rows win.
- Use Up/Down controls in Sources to adjust source priority while preserving persistence and refresh behavior.
- Bulk enable/disable applies source state updates and immediately refreshes catalogue data.
- Clearing diagnostics removes the stored per-source refresh status until the next refresh run.
- While a source operation is running, source edit/list controls are temporarily locked to avoid overlapping operations; use the Sources toolbar **Cancel** action to stop long-running source work.
- Sources includes a **Recent Source Operations** history card with newest-first entries and a **Clear History** action.
- Recent source operation history is persisted in app settings and restored when Plugin Hub is reopened in a new app session.
- Source diagnostics history keeps a bounded recent timeline per source and is restored from persisted source state.
- Use Sources toolbar **Export State** to copy a compact JSON snapshot to clipboard and **Import State** to apply a previously exported snapshot.
