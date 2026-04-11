# Display Info

Display Info shows the current monitor's resolution, refresh rate, and DPI scaling on the panel, and provides a multi-monitor details flyout with colour depth, orientation, device names, and primary display identification.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Panel size | Compact to medium — configurable format template |
| Flyout | Per-monitor details list |
| Works well with | [Brightness](Brightness), [Night Light](Night-Light), [Host Info](Host-Info) |

## What It Shows

The panel displays a summary of the target monitor using a configurable format template. The default format is `{width}×{height} @ {hz}Hz`, which produces output like "1920×1080 @ 144Hz". The flyout lists every connected monitor with extended detail.

### Flyout Details

For each connected monitor the flyout can show:

- Display device name
- Resolution (width × height)
- Refresh rate (Hz)
- DPI scaling percentage
- Colour depth (bits per pixel)
- Orientation (landscape or portrait)
- Whether it is the primary display

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Show refresh rate** | Boolean | On | Include the refresh rate in the panel display. |
| **Show scaling** | Boolean | Off | Include the DPI scaling percentage on the panel. |
| **Show resolution** | Boolean | On | Include the resolution on the panel. |
| **Compact monitor** | Text | Primary | Which monitor to show on the panel. Set to "primary" to follow the system primary, or specify a monitor name to pin to a specific display. |
| **Show colour depth** | Boolean | On | Show colour depth (e.g. "32-bit") for each monitor in the flyout. |
| **Show monitor name** | Boolean | On | Show the display device name for each monitor in the flyout. |
| **Show primary flag** | Boolean | On | Mark the primary display in the flyout. |
| **Show orientation** | Boolean | Off | Show whether each monitor is in landscape or portrait orientation. |
| **Compact format** | Text | `{width}×{height} @ {hz}Hz` | A template string for the panel label. Available placeholders: `{width}`, `{height}`, `{hz}`, `{scale}`. |

## Common Uses

- **Monitor configuration check** — Quickly verify resolution, refresh rate, and scaling without opening Windows Display Settings. Useful after connecting to a projector, docking station, or new monitor.
- **Multi-monitor awareness** — On setups with two or more displays, the flyout gives a comprehensive view of every monitor's configuration in one place.
- **Gaming and creative work** — Confirm that your display is running at the expected refresh rate (e.g. 144 Hz or 240 Hz) after driver updates or when connecting a new cable.
- **DPI scaling verification** — Check that scaling is set correctly on high-DPI displays, especially when moving between monitors with different pixel densities.

## Tips

- Customise the **Compact format** to show exactly the information you care about. For example, `{width}×{height} {scale}%` focuses on resolution and scaling, while `{hz}Hz` shows only the refresh rate.
- If you have a single monitor and find the full format template too wide, simplify it to just `{hz}Hz` or `{width}×{height}`.
- Enable **Show orientation** in the flyout if you use a portrait-mounted monitor — it helps confirm that the OS has detected the orientation correctly.
- Pair with [Brightness](Brightness) and [Night Light](Night-Light) for a complete display-control cluster in one bar.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Brightness](Brightness)
- [Night Light](Night-Light)
- [Host Info](Host-Info)