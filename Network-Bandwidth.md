# Network Bandwidth

Network Bandwidth shows real-time download and upload speeds with auto-scaling units on the panel. The flyout provides session totals, peak speeds, active adapter information, and unit style options for a comprehensive throughput overview.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panel size | Compact |
| Flyout | Session totals, peak speeds, adapter info |
| Works well with | [Network Status](Network-Status), [Host Info](Host-Info), [Disk Activity](Disk-Activity) |

## What It Shows

The panel displays live download and/or upload speeds in auto-scaling units (KB/s, MB/s, GB/s). The flyout expands to show:

- Session total bytes transferred (download and upload)
- Peak download and upload speeds observed during the current session
- Active network adapter information
- Unit style indicator

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Refresh interval (ms)** | Number | 1000 | How often the throughput reading updates. Range: 500–10000 ms. Lower values give more responsive readings. |
| **Show upload** | Boolean | On | Display upload speed on the panel. |
| **Show download** | Boolean | On | Display download speed on the panel. |
| **Show total transferred** | Boolean | On | Display cumulative session transfer totals in the flyout. |
| **Unit style** | Text | Auto | How throughput units are displayed. **Auto** scales dynamically between KB/s and GB/s. **Binary** uses KiB/MiB/GiB (base-1024). **Decimal** uses KB/MB/GB (base-1000). |
| **Preferred adapter** | Text | *(empty)* | Filter throughput readings to a specific network adapter. Leave blank to aggregate traffic across all adapters. |

## Common Uses

- **Download monitoring** — Watch transfer speeds during large downloads, operating system updates, or game installs to gauge progress and performance.
- **Upload awareness** — Keep upload throughput visible when uploading video, backing up to the cloud, or syncing large file sets.
- **Network health check** — Use peak speeds and session totals in the flyout to get a summary of network activity over time, especially useful on metered or bandwidth-limited connections.
- **Adapter-specific monitoring** — Use the preferred adapter filter to isolate traffic on a specific interface, such as your Wi-Fi adapter or a VPN tunnel.

## Tips

- If you only care about downloads (the most common use), turn off **Show upload** to keep the panel cleaner.
- The session totals reset when FluidBars restarts. They are useful for getting a rough sense of network consumption during a work session.
- Use the **Binary** unit style if you are comparing with tools that use 1024-based units (e.g. many file transfer utilities). Use **Decimal** if you are comparing with ISP-quoted speeds (which are typically base-1000).
- Pair with [Network Status](Network-Status) for a combined connectivity-and-throughput view. Network Status shows *what* you are connected to; Network Bandwidth shows *how fast* data is flowing.
- On machines with multiple adapters (Wi-Fi + Ethernet + VPN), the aggregated view sums all traffic. Use the adapter filter if you need to isolate one interface.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Network Status](Network-Status)
- [Host Info](Host-Info)