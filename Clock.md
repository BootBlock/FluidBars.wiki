# Clock

Clock displays the current time using a configurable format string, optional time zone override, and a dedicated font family setting. Its hover flyout can also show additional world clocks plus optional sunrise, sunset, daylight, and moon-phase details.

## At A Glance

| Detail | Value |
|---|---|
| Category | Date & Time |
| Panel size | Compact — typically fits in 80–150 pixels |
| Flyout | World clocks, astronomy, and status |
| Works well with | [Calendar and Date](Calendar-and-Date), [Weather](Weather), [Focus Timer](Focus-Timer) |

## What It Shows

The panel displays the formatted current time. The time updates continuously so the display is always live. When a non-local time zone is selected, the panel shows that zone's current time instead of the local system clock.

The hover flyout extends that compact surface with three sections:

- **World Clocks** — Shows the panel's primary time zone plus any additional zones you list in the settings.
- **Astronomy** — Shows the current moon phase and illumination, and optionally sunrise, sunset, and daylight length when you provide latitude and longitude.
- **Status** — Summarises the active time zone, format, astronomy location, and how many extra clocks are configured.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Time format** | Time format | `hh:mm:ss` | A .NET time format string that controls how the time is rendered. Common patterns include `HH:mm` (24-hour without seconds), `hh:mm tt` (12-hour with AM/PM), and `HH:mm:ss` (24-hour with seconds). |
| **Time zone** | Time zone | Local | Choose between the local system time zone or any specific IANA/Windows time zone. Useful when you need a second clock for a remote office or travel destination. |
| **Font family** | Font family | Cascadia Mono | The typeface used for the time display. Monospaced fonts such as the default Cascadia Mono keep character widths consistent so the panel does not visually jitter as digits change. |
| **World clocks** | Text | *(empty)* | Additional time zones to show in the flyout. Separate entries with commas, semicolons, or new lines. Use either a raw time-zone ID (`Tokyo Standard Time`) or `Label=TimeZoneId` (`London=GMT Standard Time`). |
| **Astronomy location label** | Text | *(empty)* | Optional label shown beside the sunrise and sunset coordinates in the flyout. |
| **Latitude** | Coordinate | *(empty)* | Optional decimal latitude (−90 to 90) used for sunrise and sunset calculations. Edited with a number spinner; clear the field to disable solar calculations. |
| **Longitude** | Coordinate | *(empty)* | Optional decimal longitude (−180 to 180) used for sunrise and sunset calculations. Edited with a number spinner; clear the field to disable solar calculations. |

## Common Uses

- **Primary desktop clock** — Place a single Clock instance in a top-edge bar with a clean `HH:mm` format for an unobtrusive always-visible time display.
- **Multi-timezone setup** — Keep one main Clock instance on the bar, then use the flyout's world-clock list for remote offices, trading sessions, or travel planning without adding extra panels.
- **Large statement clock** — Create a dedicated floating bar with a single Clock instance, increase the bar font size and thickness, and use a distinctive font family for a bold desktop clock.
- **Seconds-precision timing** — Use a format that includes seconds (`HH:mm:ss`) when you need precise time awareness during live events, recordings, or scheduled meetings.
- **Sunrise and sunset glanceability** — Enter a latitude and longitude to turn the flyout into a lightweight day-length and solar-times reference for a home office, travel destination, or observatory bar.
- **Moon-phase awareness** — Use the flyout's moon-phase summary for photography, stargazing, or simply keeping lunar context near the bar clock.

## Tips

- If the panel width seems to fluctuate, switch to a monospaced font. Proportional fonts cause width changes because digits like `1` are narrower than `0`.
- The format string follows standard .NET date-time formatting rules. You can include literal text by wrapping it in single quotes — for example, `HH'h' mm'm'` produces output like `14h 30m`.
- Pair Clock with [Calendar and Date](Calendar-and-Date) in the same bar for a complete date-and-time cluster.
- When using the world-clock list, prefer explicit `Label=TimeZoneId` entries so the flyout stays readable even when Windows time-zone names are long.
- Sunrise and sunset are calculated locally from the coordinates you enter. If the flyout shows them as unavailable, re-check the latitude, longitude, and chosen time zone.
- Moon phase does not require coordinates; only sunrise, sunset, and daylight length do.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Calendar and Date](Calendar-and-Date)
- [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)