# Clock

Clock displays the current time using a configurable format string, optional time zone override, and a dedicated font family setting. It is one of the most compact plugins in FluidBars and a natural anchor for any bar layout.

## At A Glance

| Detail | Value |
|---|---|
| Category | Date & Time |
| Panel size | Compact — typically fits in 80–150 pixels |
| Flyout | None |
| Works well with | [Calendar and Date](Calendar-and-Date), [Weather](Weather), [Focus Timer](Focus-Timer) |

## What It Shows

The panel displays the formatted current time. The time updates continuously so the display is always live. When a non-local time zone is selected, the panel shows that zone's current time instead of the local system clock.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Time format** | Time format | `hh:mm:ss` | A .NET time format string that controls how the time is rendered. Common patterns include `HH:mm` (24-hour without seconds), `hh:mm tt` (12-hour with AM/PM), and `HH:mm:ss` (24-hour with seconds). |
| **Time zone** | Time zone | Local | Choose between the local system time zone or any specific IANA/Windows time zone. Useful when you need a second clock for a remote office or travel destination. |
| **Font family** | Font family | Cascadia Mono | The typeface used for the time display. Monospaced fonts such as the default Cascadia Mono keep character widths consistent so the panel does not visually jitter as digits change. |

## Common Uses

- **Primary desktop clock** — Place a single Clock instance in a top-edge bar with a clean `HH:mm` format for an unobtrusive always-visible time display.
- **Multi-timezone setup** — Add two Clock instances to the same bar, each targeting a different time zone and labelled with the city or region name via the panel display name setting.
- **Large statement clock** — Create a dedicated floating bar with a single Clock instance, increase the bar font size and thickness, and use a distinctive font family for a bold desktop clock.
- **Seconds-precision timing** — Use a format that includes seconds (`HH:mm:ss`) when you need precise time awareness during live events, recordings, or scheduled meetings.

## Tips

- If the panel width seems to fluctuate, switch to a monospaced font. Proportional fonts cause width changes because digits like `1` are narrower than `0`.
- The format string follows standard .NET date-time formatting rules. You can include literal text by wrapping it in single quotes — for example, `HH'h' mm'm'` produces output like `14h 30m`.
- Pair Clock with [Calendar and Date](Calendar-and-Date) in the same bar for a complete date-and-time cluster.
- When using multiple Clock instances for different time zones, give each instance a descriptive display name (such as "London" or "New York") so the panel labels make the zones obvious at a glance.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Calendar and Date](Calendar-and-Date)
- [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)