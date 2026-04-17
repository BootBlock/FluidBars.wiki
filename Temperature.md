# Temperature

Temperature monitors CPU and GPU temperatures in real time using [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor). The compact panel shows a configurable summary (CPU, GPU, both, or highest) with optional trend arrows and threshold warnings. The flyout expands into detailed per-sensor breakdowns including per-core temperatures, fan speeds, voltages, power draw, and clock speeds.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panel size | Compact |
| Flyout | Per-sensor detail grouped by hardware or category |
| Works well with | [System Monitor](System-Monitor), [GPU Monitor](GPU-Monitor), [Process Monitor](Process-Monitor) |

## What It Shows

The compact panel displays a temperature reading using a configurable format template. By default it shows the CPU temperature, but it can be set to show GPU, both, or whichever sensor reports the highest value. Warning and critical thresholds apply colour-coded highlights and a ⚠ indicator when temperatures exceed configured limits. An optional trend arrow (↑/↓) shows whether the temperature is rising or falling over recent samples.

The flyout provides a full sensor breakdown:

- **Summary** — CPU and GPU headline temperatures at the top.
- **Favourites** — Pinned sensors appear in a dedicated section above everything else.
- **Hardware groups** — Sensors grouped by hardware component (CPU, GPU, Motherboard, Super I/O, Embedded Controller) with per-group collapsible sections, or optionally displayed flat by category (Temperatures, Fans, Voltages, Power, Clocks).
- **Min/Max tracking** — Optional minimum and maximum values recorded since the panel was activated.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Display Metric** | Choice | cpu | Which temperature to show on the compact panel: `cpu`, `gpu`, `both`, or `highest`. |
| **Temperature Unit** | Choice | celsius | Display in Celsius or Fahrenheit. Thresholds adjust automatically when switching. |
| **Refresh Interval (ms)** | Number | 2000 | Sensor polling interval in milliseconds. Range: 500–10 000. |
| **Warning Threshold** | Number | 80 (°C) / 176 (°F) | Temperature that triggers an orange warning highlight. Set to 0 to disable. |
| **Critical Threshold** | Number | 95 (°C) / 203 (°F) | Temperature that triggers a red critical highlight and ⚠ icon. Set to 0 to disable. |
| **Show Per-Core Temperatures** | Boolean | On | Show individual CPU core temperatures in the flyout. |
| **Show GPU in Flyout** | Boolean | On | Show GPU temperature sensors in the flyout even when the compact panel shows CPU only. |
| **Show Package Temperature** | Boolean | On | Show the CPU package (or Tctl/Tdie on AMD) temperature in the flyout. |
| **Show Fan Speeds** | Boolean | On | Show fan RPM sensors in the flyout. |
| **Show Voltages** | Boolean | Off | Show voltage sensors in the flyout. |
| **Show Power Draw** | Boolean | Off | Show power draw sensors in the flyout. |
| **Show Clock Speeds** | Boolean | Off | Show clock speed sensors in the flyout. |
| **Favourite Sensors** | Text | `[]` | JSON array of sensor identifier strings to pin to the top of the flyout. Example: `["/intelcpu/0/temperature/0"]`. |
| **Group by Hardware** | Boolean | On | Group sensors by hardware component. When off, sensors are grouped by category (Temperatures, Fans, etc.). |
| **Show Min/Max** | Boolean | Off | Show minimum and maximum recorded values per sensor since activation. |
| **Compact Format** | Text | `{cpu}°{unit}` | Format template for the compact label. Supports `{cpu}`, `{gpu}`, and `{unit}` placeholders. |
| **Show Trend Indicator** | Boolean | Off | Show an up/down arrow on the compact panel based on recent temperature change direction. |

## Common Uses

- **Gaming sessions** — Monitor CPU and GPU temperatures during gaming to spot thermal throttling. Set the warning threshold to your processor's thermal limit minus a safety margin.
- **Overclocking** — Keep per-core temperatures visible while stress testing. Enable min/max tracking to see peak temperatures after a test run.
- **Quiet desktop** — Use fan speed monitoring to correlate acoustic noise with specific hardware load. If fans ramp unexpectedly, the temperature panel shows which component is running hot.
- **Laptop thermal awareness** — Laptops throttle aggressively at high temperatures. A visible temperature reading helps you decide when to pause heavy workloads or improve ventilation.
- **System health dashboard** — Pair with [System Monitor](System-Monitor) and [GPU Monitor](GPU-Monitor) for a complete performance-and-thermal overview bar.

## Tips

- The panel uses [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) for sensor access. Some sensors (especially voltage and fan sensors on certain motherboards) may require running FluidBars as administrator. If sensor data is unavailable, the panel shows an "Elevated" message as a hint.
- Use the **Compact Format** setting to customise the panel text. For example, `{cpu}/{gpu}°{unit}` shows both temperatures side by side, while `{gpu}°{unit}` shows GPU only.
- **Favourite Sensors** uses LibreHardwareMonitor sensor identifiers (e.g. `/intelcpu/0/temperature/0`). You can find these identifiers by inspecting the flyout or by running LibreHardwareMonitor directly.
- Voltages, power draw, and clocks are hidden by default to keep the flyout focused. Enable them individually if you need a comprehensive hardware dashboard.
- Threshold colours (orange for warning, red for critical) apply to both the compact panel and individual sensor rows in the flyout.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [System Monitor](System-Monitor)
- [GPU Monitor](GPU-Monitor)
- [Process Monitor](Process-Monitor)
