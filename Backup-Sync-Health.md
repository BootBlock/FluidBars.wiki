# Backup / Sync Health

Backup / Sync Health adds a reliability-focused panel that surfaces local backup and sync signals which matter when they quietly stop moving. The current MVP keeps the wording conservative: it only reports states that can be inferred from local Windows-visible activity.

## At A Glance

| Detail | Value |
|---|---|
| Category | Network, cloud, and services |
| Panel size | Compact provider-aware health summary |
| Flyout | Provider cards, recent activity timestamps, setup-required states, and quick open actions |
| Works well with | [Cloud Storage Quota](Cloud-Storage-Quota), [Windows Update Status](Windows-Update-Status), [Host Info](Host-Info) |

## Current Provider Support

| Provider | Status | Notes |
|---|---|---|
| OneDrive | Available now | Uses locally visible configuration, OneDrive process state, and recent log activity timestamps. |
| File History | Available now | Uses locally visible File History storage activity. |

## What It Shows

The compact panel highlights the first provider that needs attention, or a healthy summary when all enabled providers look locally recent.

The flyout splits state per provider so each one can be honest about what is actually known:

- **Not configured** when no local setup signal exists.
- **Healthy** when recent local activity is visible inside the configured stale threshold.
- **Stale** when the last local activity signal has aged past the threshold.
- **Sync client not running** when OneDrive looks configured but the local sync process is not active.

This panel intentionally does not pretend to know remote cloud-provider health when only local Windows-side signals are available.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Refresh Interval (minutes)** | Number | 30 | How often to refresh local provider signals. Range: 15–360. |
| **Stale Threshold (minutes)** | Number | 180 | How old a local activity signal can be before the provider is treated as stale. Range: 60–1440. |
| **Compact Display** | Choice | `summary` | Prefer summary text, age, or provider name on the compact panel. |
| **Show Provider Name** | Boolean | On | Include the provider name in compact text when possible. |
| **Track OneDrive** | Boolean | On | Track locally visible OneDrive activity. |
| **Track File History** | Boolean | On | Track locally visible File History activity. |

## Notes

- This panel is intentionally separate from [Cloud Storage Quota](Cloud-Storage-Quota); quota and sync-health are different workflows.
- Local file timestamps and process presence are treated as signals, not perfect truth. The flyout wording stays conservative for that reason.
- If you only care about one provider, disable the other to keep the compact panel shorter and the flyout denser.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Cloud Storage Quota](Cloud-Storage-Quota)
- [Host Info](Host-Info)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)