# Process Monitor

Process Monitor identifies and displays the top resource-consuming processes on the system. The panel shows the current top process name and usage percentage, while the flyout presents a ranked list of the heaviest processes sorted by CPU or memory usage.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panel size | Compact |
| Flyout | Ranked process list with CPU and memory columns |
| Works well with | [System Monitor](System-Monitor), [Hardware Info](Hardware-Info), [Disk Activity](Disk-Activity) |

## What It Shows

The panel highlights the single most resource-intensive process, showing its name and current CPU or memory usage percentage. The flyout opens a ranked list of the top processes with configurable columns and sorting.

### Flyout Details

- **Ranked process list** — Up to 20 of the heaviest processes, sorted by your chosen metric.
- **CPU column** — Current CPU usage percentage per process.
- **Memory column** — Current memory consumption per process.
- **Process ID** — Optional PID column for identification.
- **Grouping** — Optional grouping by process name to aggregate multiple instances (e.g. all Chrome processes into one row).

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Sort by** | Text | CPU | The metric used to rank processes. **CPU** sorts by processor usage; **Memory** sorts by memory consumption. |
| **Top count** | Number | 5 | Number of processes to display in the flyout list. Range: 3–20. |
| **Refresh interval (seconds)** | Number | 3 | How often the process list is updated. Range: 1–30. |
| **Exclude processes** | Text | *(empty)* | Comma-separated list of process names to exclude from the list (e.g. `Idle, System`). |
| **Show PID** | Boolean | Off | Display the process identifier for each entry in the flyout. |
| **Show memory column** | Boolean | On | Include memory usage in the flyout list. |
| **Show CPU column** | Boolean | On | Include CPU usage in the flyout list. |
| **Show percentage on compact** | Boolean | On | Display the usage percentage of the top process on the panel. |
| **Warning threshold (%)** | Number | 90 | When the top process exceeds this threshold, the panel applies a warning style. |
| **Group by name** | Boolean | Off | Aggregate multiple instances of the same process into a single entry. Useful for browsers and other multi-process applications. |

## Common Uses

- **Performance troubleshooting** — Instantly see which process is consuming the most CPU or memory when the machine feels sluggish.
- **Runaway process detection** — The warning threshold highlights when a single process is monopolising resources, helping you catch runaway builds, scripts, or browser tabs.
- **Browser memory tracking** — Enable **Group by name** to see combined resource usage from browser processes (Chrome, Firefox, Edge) instead of many individual entries.
- **Development monitoring** — Keep the plugin visible during builds, test runs, or server restarts to confirm the expected process is the one using resources.

## Tips

- Sort by **CPU** when investigating sluggishness or system responsiveness issues. Sort by **Memory** when investigating high memory usage or out-of-memory conditions.
- Use the exclusion list to remove noise from system processes you never care about (e.g. `Idle, System, svchost`).
- **Group by name** is especially useful for Chromium-based browsers, which spawn many processes. Without grouping, the list might be dominated by individual browser processes.
- Pair with [System Monitor](System-Monitor) for a complete picture: System Monitor shows overall CPU, memory, and disk percentages, while Process Monitor shows *which process* is responsible.
- Keep the refresh interval at 3 seconds for a good balance between responsiveness and CPU cost. Lower values (1 second) give near-real-time updates but use more resources.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [System Monitor](System-Monitor)
- [Hardware Info](Hardware-Info)
- [Disk Activity](Disk-Activity)