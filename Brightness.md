# Brightness

Brightness displays the current monitor brightness level and provides a slider flyout for real-time brightness adjustment using DDC/CI (Display Data Channel / Command Interface) or built-in display driver APIs.

## At A Glance

| Detail | Value |
|---|---|
| Category | Power & Display |
| Panel size | Compact |
| Flyout | Brightness slider with live adjustment |
| Works well with | [Display Info](Display-Info), [Night Light](Night-Light), [Battery and Power](Battery-and-Power) |

## What It Shows

The panel displays the current brightness percentage of the target monitor. When the flyout is opened, a slider allows you to adjust brightness up or down in real time. Changes take effect immediately on supported displays.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Show percentage** | Boolean | On | Display the brightness percentage as a numeric label on the panel. Turn this off if you prefer the icon alone. |
| **Refresh interval (seconds)** | Number | 5 | How often the plugin polls the display for the current brightness value. Lower values catch external changes faster but use slightly more resources. |
| **Allow control** | Boolean | On | When enabled, the flyout slider is interactive and can change brightness. Turn this off if you want the panel to be read-only (display brightness without allowing changes). |

## Hardware Requirements

Brightness control depends on the monitor supporting DDC/CI or equivalent display driver APIs.

- **External monitors** connected via DisplayPort or HDMI usually support DDC/CI, but some budget or older panels may not. If your monitor does not support it, the plugin will display a graceful "not supported" state.
- **Laptop built-in displays** are typically controlled through the display driver rather than DDC/CI, and are generally well supported.
- **USB or virtual displays** rarely support brightness control.

If you are unsure whether your monitor supports DDC/CI, check the monitor's OSD (on-screen display) menu for a DDC/CI toggle — some monitors ship with it disabled by default.

## Common Uses

- **Quick brightness adjustment** — Change external monitor brightness from the bar without reaching for the monitor's physical buttons or navigating its OSD menu.
- **Multi-monitor brightness control** — On multi-monitor setups, add a Brightness instance to different bars targeting different monitors so each screen's brightness is independently accessible.
- **Display comfort cluster** — Pair with [Night Light](Night-Light) in a single bar to group blue-light and brightness controls together for evening or low-light work.
- **Presentation mode** — Quickly raise brightness before a presentation and lower it again afterwards, all from the desktop edge.

## Tips

- If the slider does not change brightness, check whether your monitor has DDC/CI enabled in its own settings menu.
- Setting the refresh interval higher (e.g. 10–15 seconds) is fine for most setups. Only lower it if you frequently change brightness from the monitor's physical controls and want the panel to reflect those changes quickly.
- On laptop displays, brightness changes are usually instant. On external monitors using DDC/CI, there can be a brief delay as the monitor processes the command.
- Disable **Allow control** if you want to use the plugin purely as a brightness indicator — useful when you prefer physical buttons for adjustments but still want to see the level at a glance.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Display Info](Display-Info)
- [Night Light](Night-Light)
- [Battery and Power](Battery-and-Power)