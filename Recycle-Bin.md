# Recycle Bin

Recycle Bin shows the current item count and total size of the Windows Recycle Bin on the panel, with warning thresholds for item count and size. The flyout provides recent deletion details, an "Open Bin" shortcut, and an empty-bin action with optional confirmation.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panel size | Compact |
| Flyout | Recent deletions, open bin, empty bin with confirmation |
| Works well with | [Disk Activity](Disk-Activity), [System Monitor](System-Monitor) |

## What It Shows

The panel displays the Recycle Bin item count and/or total size. When warning thresholds are configured, the panel applies a visual warning style when the count or size exceeds the limit.

### Flyout Details

- **Last deleted file** — Name of the most recently deleted file.
- **Open Bin** — Shortcut to open the Recycle Bin in File Explorer.
- **Empty Bin** — Permanently delete all Recycle Bin contents (with optional confirmation prompt).

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Show item count** | Boolean | On | Display the number of items in the Recycle Bin on the panel. |
| **Show size** | Boolean | Off | Display the total size of Recycle Bin contents on the panel. |
| **Confirm empty** | Boolean | Off | Require confirmation before emptying the Recycle Bin. Because emptying is a destructive action, enabling this is recommended. |
| **Refresh interval (seconds)** | Number | 30 | How often the Recycle Bin state is checked. |
| **Size unit** | Choice | Auto | How Recycle Bin size is displayed. **Auto** scales dynamically (KB, MB, GB). **Binary** uses KiB/MiB/GiB. **Decimal** uses KB/MB/GB. |
| **Show last deleted file** | Boolean | On | Display the name of the most recently deleted file in the flyout. |
| **Show Open Bin action** | Boolean | On | Include an "Open Bin" button in the flyout that opens the Recycle Bin in File Explorer. |
| **Warning item count** | Number | 0 | Apply a visual warning when the Recycle Bin contains more than this many items. Set to 0 to disable. |
| **Warning size (MB)** | Number | 0 | Apply a visual warning when the Recycle Bin total size exceeds this value in megabytes. Set to 0 to disable. |

## Common Uses

- **Disk space awareness** — Enable size display and set a warning threshold to catch situations where deleted files are consuming significant disk space without you realising.
- **Cleanup reminders** — Use item-count or size-based warning thresholds to get a visual nudge when the Recycle Bin needs attention. This is especially useful on machines with smaller drives.
- **Quick cleanup** — Use the empty-bin action from the flyout for routine Recycle Bin maintenance without navigating to the desktop or File Explorer.
- **Accidental deletion recovery** — The "last deleted file" detail in the flyout gives you a quick check of what was most recently deleted, which might prompt you to restore it before it is forgotten.

## Tips

- Enable **Confirm empty** to protect against accidental permanent deletion. Emptying the Recycle Bin is irreversible.
- Set practical warning thresholds based on your drive size. For example, a warning at 500 MB on a 256 GB drive catches significant waste earlier than on a 2 TB drive.
- The refresh interval of 30 seconds is fine for most uses. Lower it if you are actively deleting many files and want the count to update faster.
- Pair with [Disk Activity](Disk-Activity) or [System Monitor](System-Monitor) for a complete storage health cluster.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Disk Activity](Disk-Activity)
- [System Monitor](System-Monitor)
- [Troubleshooting](Troubleshooting)