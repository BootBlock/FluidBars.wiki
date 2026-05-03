# App / Package Updates

App / Package Updates gives FluidBars a software-lifecycle panel separate from Windows Update. It tracks locally installed package managers and Store updates so you can spot pending application upgrades without opening a shell or the Store UI first.

## At A Glance

| Detail | Value |
|---|---|
| Category | System and desktop context |
| Panel size | Compact total-update or top-provider summary |
| Flyout | Per-provider cards, version deltas, cached-data messaging, and quick handoff actions |
| Works well with | [Windows Update Status](Windows-Update-Status), [Security Posture](Security-Posture), [Host Info](Host-Info) |

## Current Provider Support

| Provider | Status | Notes |
|---|---|---|
| winget | Available now | Uses `winget upgrade` output and treats missing command support as an explicit unsupported state. |
| Microsoft Store | Available now | Reuses `winget`'s `msstore` source and opens the Store updates page directly. |
| Chocolatey | Available now | Uses `choco outdated --limit-output --ignore-pinned`. |
| Scoop | Available now | Uses `scoop status`. |

## What It Shows

The compact panel can show the total update count, the most urgent provider, or a short summary label. The flyout lists each enabled provider separately so unsupported tools, stale data, and provider-specific failures stay explicit instead of collapsing into a vague single count.

When a provider refresh fails after previously succeeding, the panel keeps the last successful snapshot and marks it as cached data. That keeps the panel informative without silently hiding failure state.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Refresh Interval (minutes)** | Number | 240 | How often to refresh enabled providers. Range: 15–720. |
| **Max Updates Per Provider** | Number | 12 | Maximum number of update rows to show for each provider. Range: 3–30. |
| **Compact Display** | Choice | `total` | Prefer total count, top provider, or summary text on the compact panel. |
| **Show Provider Name** | Boolean | On | Include the top provider name on the compact panel where possible. |
| **Track winget** | Boolean | On | Query the Windows Package Manager source. |
| **Track Microsoft Store** | Boolean | On | Query Microsoft Store updates through `winget`'s `msstore` source. |
| **Track Chocolatey** | Boolean | On | Query Chocolatey updates when Chocolatey is installed. |
| **Track Scoop** | Boolean | On | Query Scoop updates when Scoop is installed. |

## Notes

- This panel complements [Windows Update Status](Windows-Update-Status); it does not duplicate OS patch visibility.
- Provider shells are opened as handoff actions, not as silent background installers.
- Missing providers show as unsupported rather than pretending the system is fully up to date.
- The current parser set focuses on the read-only command shapes that were verified for MVP delivery; if a package manager changes its console format later, the panel will show an actionable error instead of stale counts without context.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Windows Update Status](Windows-Update-Status)
- [Security Posture](Security-Posture)
- [Host Info](Host-Info)