# Battery and Power

Battery and Power displays battery percentage, charging state, estimated time remaining, power-saver status, and the current Windows power mode. The panel icon updates dynamically to reflect the charge level and charging state, and the flyout provides a quick link to Windows power settings.

## At A Glance

| Detail | Value |
|---|---|
| Category | Power & Display |
| Panel size | Compact |
| Flyout | Charge, status, time remaining, power mode, settings link |
| Works well with | [Idle Inhibitor](Idle-Inhibitor), [Display Info](Display-Info), [Brightness](Brightness) |

## What It Shows

The panel displays a battery glyph that adapts to the current charge level and charging state, alongside a percentage label. When charging, a lightning bolt indicator appears (e.g. `85% ⚡`). When the charge drops below the configured warning threshold, a warning marker is shown (e.g. `15% ⚠`).

### Flyout Details

The flyout provides a richer view of the current power state:

- **Charge** — Current battery percentage.
- **Status** — One of Charging, On battery, Fully charged, or Power saver.
- **Time Remaining** — Estimated time left on battery (shown only when discharging and enabled in settings).
- **Power Mode** — The current Windows energy saver or power plan state (shown only when enabled in settings).
- **Open power settings** — A button that opens the Windows `ms-settings:powersleep` page directly.

### Desktop Systems

On desktop PCs or other systems without a battery, the plugin detects the absence of battery hardware and shows an "AC Power" / "No battery detected" state instead of displaying an error.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| Show Time Remaining | Boolean | `true` | Display the estimated time remaining on battery in the flyout. Only visible when the device is discharging. |
| Show Power Mode | Boolean | `true` | Display the current Windows power mode or energy saver status in the flyout. |
| Warn at Percent | Number | `20` | Battery percentage at which the panel shows a visual low-battery warning. Set to `0` to disable the warning. |

## Common Uses

- **All-day laptop visibility** — Keep battery percentage and estimated time remaining visible on the desktop edge throughout the day so you always know when to plug in, without opening Windows Settings.
- **Meeting awareness** — Check remaining battery before a meeting or presentation. If time remaining is low, you can plug in before your laptop suspends mid-call.
- **Power-saver monitoring** — When Windows engages energy saver mode, the status field changes to reflect it. This makes it easy to confirm that power saver is active after you enable it manually or when the system triggers it automatically.
- **Low-battery alerts** — Set the warning threshold to a level that gives you comfortable lead time (e.g. `25` for a 25% warning). The panel visually highlights the percentage when it drops below this threshold.
- **Paired with Idle Inhibitor** — Place Battery and Power next to [Idle Inhibitor](Idle-Inhibitor) for a compact power-management cluster. You can watch battery drain while keeping the machine awake for a long download or render.

## Tips

- The plugin polls battery status every 30 seconds as a reliability fallback because Windows battery events can be inconsistent across hardware and driver versions. This means the displayed value may lag behind reality by up to 30 seconds.
- On desktop systems, the plugin still works — it simply shows that AC power is connected with no battery present. You do not need to remove it from a profile shared between a laptop and a desktop.
- If you only care about the percentage and do not need the extra flyout detail, you can disable both **Show Time Remaining** and **Show Power Mode** for a cleaner flyout.
- Setting **Warn at Percent** to `0` disables the warning indicator entirely if you find it distracting.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Idle Inhibitor](Idle-Inhibitor)
- [Display Info](Display-Info)
- [Brightness](Brightness)