# GPU Monitor

GPU Monitor displays real-time GPU utilisation using Windows performance counters. The panel shows the overall GPU usage percentage based on the busiest GPU engine, and the flyout breaks down usage by individual engine (3D, Video Decode, Video Encode, Compute, etc.).

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panel size | Compact |
| Flyout | Per-engine usage breakdown |
| Works well with | [System Monitor](System-Monitor), [Process Monitor](Process-Monitor), [Disk Activity](Disk-Activity) |

## What It Shows

The panel shows a single aggregate GPU usage percentage representing the busiest GPU engine at any given moment. The flyout expands this into a per-engine breakdown so you can see whether the load is coming from 3D rendering, video decoding, compute workloads, or other GPU engines.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Refresh interval (seconds)** | Number | 2 | How often the GPU usage reading is updated. Range: 1–30 seconds. |
| **Warning threshold (%)** | Number | 90 | When GPU usage exceeds this percentage, the panel applies a visual warning style to draw attention. |
| **Show status text** | Boolean | On | Display a text label (e.g. "72%") on the panel alongside the icon. Turn off for an icon-only compact display. |

## Common Uses

- **Gaming performance** — Keep GPU utilisation visible during gaming sessions. If the GPU is not reaching high utilisation, it may indicate a CPU bottleneck. If it is consistently at 99–100%, the GPU is the limiting factor.
- **Rendering and compute** — Monitor GPU load during video rendering, 3D work, or machine learning tasks to verify the GPU is being utilised effectively.
- **Thermal awareness** — High sustained GPU usage often correlates with increased heat and fan speed. The warning threshold gives an early visual signal.
- **Idle verification** — Confirm that unexpected GPU activity is not occurring when the machine should be idle (which can indicate background tasks, mining software, or runaway processes).

## Tips

- The panel shows the busiest engine, not the average across all engines. This means if 3D rendering is at 90% but video decode is at 5%, the panel shows 90%.
- For a complete system-health bar, pair GPU Monitor with [System Monitor](System-Monitor) (CPU, memory, disk usage) and optionally [Disk Activity](Disk-Activity) and [Process Monitor](Process-Monitor).
- Set the warning threshold to a value appropriate for your use case. For gaming, 90% is normal and you may want to set it higher or disable it. For workstations that should normally be idle, a lower threshold (e.g. 50%) helps catch unexpected load.
- GPU Monitor uses Windows performance counters and works with any GPU that exposes these counters, which includes most modern NVIDIA, AMD, and Intel GPUs.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [System Monitor](System-Monitor)
- [Process Monitor](Process-Monitor)
- [Disk Activity](Disk-Activity)