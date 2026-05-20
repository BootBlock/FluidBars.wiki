# Disk Activity

Disk Activity displays real-time disk read and write throughput with auto-scaling units. The flyout expands to show per-drive breakdowns, queue depth, peak speeds during the session, and an optional throughput histogram.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panel size | Compact |
| Flyout | Per-drive breakdown, queue depth, peak speeds, histogram |
| Works well with | [System Monitor](System-Monitor), [Process Monitor](Process-Monitor), [Hardware Info](Hardware-Info) |

## What It Shows

The panel shows current read and/or write throughput in auto-scaled units (KB/s, MB/s, GB/s). The flyout provides a richer view with per-drive detail, current queue depth (how many I/O operations are waiting), peak read and write speeds since the session started, and an optional live throughput histogram.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Refresh interval (ms)** | Number | 1000 | How often the panel updates. Range: 500–10000 ms. Lower values give more responsive readings; higher values reduce CPU cost. |
| **Show read** | Boolean | On | Show read throughput on the panel. |
| **Show write** | Boolean | On | Show write throughput on the panel. |
| **Target drive** | Text | *(empty)* | Filter to a specific drive letter (e.g. `C`). Leave empty to aggregate all drives. |
| **Unit style** | Text | Auto | How throughput units are displayed. **Auto** scales dynamically, **Binary** uses KiB/MiB/GiB, **Decimal** uses KB/MB/GB. |
| **Show queue depth** | Boolean | On | Show the current I/O queue depth in the flyout. High queue depth indicates the disk is struggling to keep up with requests. |
| **Show peak speeds** | Boolean | On | Show the highest read and write speeds observed during the current session in the flyout. |
| **Warning threshold (MB/s)** | Number | 0 | When combined throughput exceeds this value, the panel applies a visual warning style. Set to 0 to disable. |
| **Show histogram** | Boolean | Off | Display a live throughput histogram in the flyout showing recent I/O activity over time. |

## Common Uses

- **Build and compile monitoring** — Watch disk activity during large compiles, installations, or file extraction operations to identify when storage is the bottleneck.
- **File transfer visibility** — Keep the panel visible during large file copies, network-to-local transfers, or backup operations so you can track progress at a glance.
- **Multi-drive awareness** — On machines with multiple physical drives (e.g. an OS SSD and a data HDD), use the target drive filter or check the per-drive flyout breakdown to see which drive is under load.
- **Queue depth monitoring** — High queue depth often explains why a machine feels sluggish even when CPU and memory are fine. The flyout makes it easy to spot this.

## Tips

- If you are only interested in a specific drive, set the **Target drive** field to the relevant drive letter. This keeps the panel focused and avoids noise from drives you do not care about.
- The warning threshold is useful when you want a visual alert during heavy I/O. Set it to a value that represents "unusually busy" for your system — for example, 200 MB/s on a SATA SSD or 1000 MB/s on an NVMe drive.
- The histogram gives a useful time-series view of recent activity, but it adds visual weight to the flyout. Enable it when you want to see patterns; leave it off when you just need current readings.
- Pair with [System Monitor](System-Monitor) for a complete machine-health overview covering CPU, memory, and disk in a compact bar.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [System Monitor](System-Monitor)
- [Process Monitor](Process-Monitor)