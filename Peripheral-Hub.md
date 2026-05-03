# Peripheral Hub

The **Peripheral Hub** panel brings together two device surfaces that matter in day-to-day desktop use but are easy to forget until something goes wrong: Bluetooth accessory batteries and removable-drive state. The compact bar stays quiet when everything looks fine, and the flyout exposes the details and actions when you need them.

## At a glance

- **Two-provider design** &mdash; The shipped providers are **Bluetooth Accessories** and **Removable Storage** inside one cohesive plugin rather than separate battery and eject panels.
- **Low-noise compact states** &mdash; The bar can prioritise warning state, combined counts, lowest visible battery percentage, or the first removable drive depending on your compact-display preference.
- **Safe-eject actions** &mdash; Removable-drive cards expose explicit open and safe-eject actions from the flyout.
- **Explicit device states** &mdash; Unsupported, setup-required, offline, and cached-data states are surfaced distinctly instead of collapsing into a generic error.

## What the panel shows

- The bar shows one of the configured compact values, such as `1 low`, `2 devices`, `1 usb`, `12%`, `Setup`, `Offline`, or `Cached`.
- The flyout exposes:
  - **Accessories section** &mdash; Connected BLE accessories that expose the standard Battery Service, with battery percentage, connection status, and low-battery highlighting.
  - **Storage section** &mdash; Removable drives with label, file system, capacity summary, and direct open or safe-eject actions.
  - **Status section** &mdash; Overall display state, severity, provider-specific refresh status, last-refresh timestamps, and cached or setup guidance when live data is unavailable.

## Settings

| Setting | Default | Notes |
| --- | --- | --- |
| Enable Bluetooth Accessories | On | Reads connected BLE accessory batteries via the standard Battery Service when available. |
| Enable Removable Storage | On | Shows removable drives and exposes safe-eject actions in the flyout. |
| Refresh interval (minutes) | 2 | Clamped to 1&ndash;30. Controls how often providers refresh in the background. |
| Low battery threshold (%) | 20 | Clamped to 5&ndash;60. Accessories at or below this value are highlighted as warnings. |
| Maximum visible accessories | 6 | Clamped to 1&ndash;12. Lowest battery percentages are shown first. |
| Maximum visible drives | 4 | Clamped to 1&ndash;12. Drives are ordered by drive letter. |
| Compact display | Alerts | One of `alerts`, `counts`, `batteries`, or `storage`. |

## Actions and safety

- **Open** launches the removable drive in Explorer.
- **Eject** requests a Windows volume lock, dismount, and eject sequence. Success is only reported when the underlying Windows eject request succeeds.
- If Windows reports the drive is busy, the panel surfaces that directly instead of claiming the device was removed.

## States and severities

- **Checking** &mdash; Initial startup state before the first provider refresh completes.
- **Setup required** &mdash; No supported BLE accessory or removable drive is currently available, or both providers have been disabled for the panel instance.
- **Offline** &mdash; Bluetooth is currently off, so accessory battery reads cannot run.
- **Cached data** &mdash; A live refresh failed after a previous successful refresh. The flyout preserves the last known device snapshot and marks it as stale.
- **Warning** &mdash; One or more accessory batteries are at or below the configured low-battery threshold.
- **Healthy** &mdash; Live provider data is available and no low-battery warning is active.
- **Unsupported** &mdash; Windows cannot service the requested provider path in the current environment.

## Privacy and security

- This panel does not store remote tokens or cloud credentials.
- Runtime snapshots persist with the panel settings JSON so cached-data fallback stays explicit after transient failures.
- Safe-eject actions stay local to the machine and do not call any third-party service.

## Current scope and limitations

- Bluetooth battery readouts currently require a connected BLE device that exposes the standard Bluetooth Battery Service.
- Removable-storage coverage is limited to drives Windows reports as removable volumes.
- Safe-eject availability still depends on the device and any open handles allowing Windows to lock and dismount the volume.

## Related

- [Bluetooth](Bluetooth)
- [Battery and Power](Battery-and-Power)
- [Disk Activity](Disk-Activity)