# Night Light

Night Light displays the current state of the Windows Night Light feature and provides a quick toggle to enable or disable blue-light reduction. The flyout can show schedule status, colour temperature, and a countdown to the next scheduled transition.

## At A Glance

| Detail | Value |
|---|---|
| Category | Power & Display |
| Panel size | Very compact |
| Flyout | Schedule status, temperature info, countdown, settings link |
| Works well with | [Brightness](Brightness), [Display Info](Display-Info), [Battery and Power](Battery-and-Power) |

## What It Shows

The panel shows an icon and optional label reflecting whether Night Light is currently on or off. The flyout provides richer detail including the current schedule status, colour temperature, and a countdown to the next scheduled transition.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Show state on compact** | Boolean | On | Display an on/off label alongside the icon on the panel. |
| **Toggle behaviour** | Choice | Toggle | What happens when you click the panel. **Toggle** switches Night Light on or off. **Open Settings** opens the Windows Night Light settings page instead. |
| **Show schedule** | Boolean | On | Show the Night Light schedule status (e.g. "Sunset to sunrise" or "Scheduled") in the flyout. |
| **Show temperature** | Boolean | Off | Show the current colour temperature value in the flyout. |
| **Show schedule countdown** | Boolean | Off | Show a countdown timer to the next scheduled on/off transition. |
| **Auto-refresh interval (seconds)** | Number | 30 | How often the plugin checks for Night Light state changes. |

## Common Uses

- **Evening comfort** — Toggle Night Light on when you start working in the evening without navigating through Windows settings.
- **Display control cluster** — Pair with [Brightness](Brightness) in a single bar to group both brightness control and blue-light reduction in one compact area.
- **Schedule awareness** — Enable the schedule countdown to see when Night Light will turn on or off automatically, which is useful if you want to manually override just before a transition.
- **Presentation prep** — Quickly disable Night Light before sharing your screen in a meeting to avoid showing a warm colour cast to your audience.

## Tips

- Night Light relies on the built-in Windows Night Light feature. Make sure Night Light is configured in Windows Display settings for the toggle to work.
- If you prefer to control Night Light from Windows settings rather than toggling directly, change **Toggle behaviour** to **Open Settings**.
- The colour temperature value is useful if you have configured a specific warmth level and want to verify it is applied.
- This plugin is very lightweight. It reads the Night Light state from the OS and applies a simple toggle — no background processing is involved.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Brightness](Brightness)
- [Display Info](Display-Info)