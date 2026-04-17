# Windows Update Status

Windows Update Status provides ambient awareness of pending Windows updates, reboot-required state, and installation history without navigating to Windows Settings.

## At A Glance

| Detail | Value |
|---|---|
| Category | System & Desktop Context |
| Panel size | Compact |
| Flyout | Status summary, pending update list with KB numbers, last checked time, last installed date, and a link to Windows Update settings |
| Works well with | [Security Posture](Security-Posture), [Host Info](Host-Info), [Battery and Power](Battery-and-Power) |

## What It Shows

The compact panel displays:

- **Status icon** — a Windows Update glyph that changes colour to reflect the current state: green for up to date, amber for pending updates, red for reboot required, grey for unknown.
- **Status text** — the number of pending updates, "Up to date", or "Reboot" depending on state.

The flyout provides:

- **Status summary** — a one-line description of the current update posture.
- **Last checked** — timestamp of the most recent update check (optional).
- **Last installed** — date of the last successfully installed update (optional).
- **Pending updates** — a list of updates awaiting installation, each showing its title and KB article number.
- **Optional tag** — updates flagged as optional or driver-only are tagged when the optional updates setting is enabled.
- **Open Windows Update** — a button to launch the Windows Update settings page directly.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Refresh Interval (minutes)** | Number | 60 | How often to check for update status. Minimum 15, maximum 1440 (24 hours). |
| **Show Update Count** | Boolean | On | Show the number of pending updates on the compact panel. |
| **Show Reboot Required** | Boolean | On | Highlight the compact panel when a reboot is pending. |
| **Show Last Checked** | Boolean | On | Show the time of the last update check in the flyout. |
| **Show KB Number** | Boolean | On | Show KB article numbers alongside update titles in the flyout. |
| **Show Last Success Date** | Boolean | On | Show the date of the last successfully installed update in the flyout. |
| **Open Settings Button** | Boolean | On | Include a button in the flyout to open Windows Update settings. |
| **Show Optional Updates** | Boolean | Off | Include optional and driver updates in the pending list. |

## Common Uses

- **Daily update awareness** — See at a glance whether your system has pending updates or needs a reboot, without opening Settings.
- **Reboot reminder** — The red reboot-required indicator makes it obvious when a restart is needed to complete an update installation.
- **IT and developer workstations** — Stay aware of pending patches before a surprise reboot interrupts a build or deployment.
- **Post-update verification** — After installing updates, confirm the panel returns to "Up to date" and check the last installed date.

## Tips

- The update check uses the Windows Update Agent COM API. The first check after the panel activates may take a few seconds while it queries the update service.
- If the COM API is unavailable or returns an error, the panel shows stale data and an error message rather than failing silently.
- The reboot-required flag is read from the Windows Registry independently of the COM search, so it responds quickly even if the full update check is slow.
- The **Refresh Interval** controls how often the panel re-queries Windows Update. Because the check involves network I/O, very frequent polling is discouraged; the minimum is 15 minutes.
- Click **Open Windows Update** in the flyout to jump directly to the `ms-settings:windowsupdate` page.
- The panel runs update searches on a background thread and caches results, so it does not block the bar UI during a slow check.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Security Posture](Security-Posture)
- [Host Info](Host-Info)
