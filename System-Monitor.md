# System Monitor

System Monitor provides three dedicated panels — **CPU Usage**, **Memory Usage**, and **Disk Usage** — each with real-time percentage display, configurable warning thresholds, and optional histograms. Together they give a comprehensive system-health overview in a compact bar footprint.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panels | CPU Usage, Memory Usage, Disk Usage (each a separate panel) |
| Panel size | Compact (each) |
| Flyout | Extended details per panel |
| Works well with | [Process Monitor](Process-Monitor), [Hardware Info](Hardware-Info), [Disk Activity](Disk-Activity) |

## Panels

System Monitor is not a single panel — it provides three independent panels that you can add to any bar in any combination.

### CPU Usage

Shows the current overall CPU utilisation as a percentage. The flyout can show per-core details and an optional usage histogram over time.

**Settings:**

| Setting | Type | Default | Description |
|---|---|---|---|
| **Refresh interval (seconds)** | Number | 2 | How often the CPU reading updates. Range: 1–60. |
| **Warning threshold (%)** | Number | 90 | CPU usage above this value triggers a visual warning. |
| **Show histogram** | Boolean | Off | Display a time-series histogram of recent CPU usage in the flyout. |
| **Histogram refresh interval (seconds)** | Number | 2 | Sample interval for the histogram data points. |

### Memory Usage

Shows the current memory utilisation as a percentage. The flyout provides total, used, and available memory figures.

**Settings:**

| Setting | Type | Default | Description |
|---|---|---|---|
| **Refresh interval (seconds)** | Number | 2 | How often the memory reading updates. |
| **Warning threshold (%)** | Number | 90 | Memory usage above this value triggers a visual warning. |
| **Show histogram** | Boolean | Off | Display a time-series histogram of recent memory usage. |
| **Histogram refresh interval (seconds)** | Number | 2 | Sample interval for the histogram data points. |

### Disk Usage

Shows the used percentage of a specified drive. The flyout provides total capacity, used space, and free space.

**Settings:**

| Setting | Type | Default | Description |
|---|---|---|---|
| **Drive letter** | Text | C | The drive letter to monitor (e.g. `C`, `D`, `E`). |
| **Refresh interval (seconds)** | Number | 30 | How often the disk reading updates. Range: 5–300. Disk usage changes slowly, so a longer interval is appropriate. |
| **Warning threshold (%)** | Number | 90 | Disk usage above this value triggers a visual warning. |

## Common Uses

- **Always-on health dashboard** — Add all three panels to a top-edge bar for a persistent system health overview while you work. The warning thresholds will draw your attention only when something needs it.
- **Development workstation** — Keep CPU and Memory visible during builds, test runs, or container workloads to understand resource pressure at a glance.
- **Disk space monitoring** — Add a Disk Usage panel for your primary drive so you notice when free space is running low before it causes problems.
- **Targeted monitoring** — Add only the panels you care about. If you are only concerned about memory (e.g. running many browser tabs), you can add just the Memory Usage panel without the others.

## Tips

- Each panel is independent. You can add one, two, or all three to any bar. You can also add multiple Disk Usage panels targeting different drives.
- Warning thresholds are the most useful feature for passive monitoring. Set them to values that represent "something is wrong" for your system — e.g. 85% memory usage on a 32 GB machine is more concerning than on a 128 GB machine.
- The histogram is useful for spotting trends (e.g. gradually increasing memory usage) but adds visual weight to the flyout. Enable it when you need the time-series view; leave it off for simple current readings.
- Disk Usage polls less frequently (default: 30 seconds) because disk space changes slowly. CPU and Memory poll every 2 seconds for responsive readings.
- For process-level detail behind the system-level numbers, pair these panels with [Process Monitor](Process-Monitor). For I/O throughput detail, pair with [Disk Activity](Disk-Activity).

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Process Monitor](Process-Monitor)
- [Hardware Info](Hardware-Info)
- [Disk Activity](Disk-Activity)