# Countdown Timer

Countdown Timer counts down to specific future dates and times. The compact panel shows the time remaining to the next active countdown, and the flyout lists all configured countdowns with their names, remaining time, and target dates.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Compact |
| Flyout | All countdowns with remaining time, target date, and optional progress bars |
| Works well with | [Clock](Clock), [Calendar and Date](Calendar-and-Date), [Focus Timer](Focus-Timer) |

## What It Shows

The compact panel displays the time remaining to a countdown target. By default it shows the nearest active countdown, but it can cycle through all countdowns on a configurable interval. The display format is configurable: short (2d 14h), medium (2d 14h 32m), or full (2d 14h 32m 15s). An optional name label can be shown alongside the remaining time.

The flyout provides a full list of all configured countdowns:

- **Active countdowns** — sorted by nearest target, showing name, time remaining, and target date/time.
- **Completed countdowns** — shown as "Complete ✓" or with an overdue duration depending on the configured behaviour.
- **Progress bars** — optional visual progress indicator for each active countdown.
- **Summary** — header showing the count of active and completed countdowns.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Countdowns** | Text (JSON) | `[]` | JSON array of countdown objects. Each has `name` (string), `targetDateTime` (ISO 8601), and `notify` (bool). |
| **Show Name on Compact Panel** | Boolean | Off | Show the countdown name alongside the remaining time on the compact panel. |
| **Compact Target** | Choice | nearest | Which countdown to display: `nearest` (closest active) or `cycle` (rotate through all). |
| **Cycle Interval (seconds)** | Number | 10 | Seconds between rotating countdowns when using cycle mode. Range: 3–60. |
| **Completed Behaviour** | Choice | flash | What to do when a countdown reaches zero: `flash` (highlight), `remove` (hide immediately), or `showOverdue` (show elapsed overdue time). |
| **Compact Format** | Choice | medium | Display format: `short` (2d 14h), `medium` (2d 14h 32m), or `full` (2d 14h 32m 15s). |
| **Show Progress Bar** | Boolean | Off | Show a progress bar for each countdown in the flyout. |
| **Expired Retention (minutes)** | Number | 60 | How long completed countdowns stay visible before being removed. 0 for immediate removal. Range: 0–1440. |
| **Refresh Interval (seconds)** | Number | 1 | How often the display updates. Range: 1–60. |

## Common Uses

- **Meetings and deadlines** — Set countdowns for upcoming meetings, project deadlines, or deliverables. The compact panel provides ambient awareness of how much time remains.
- **Events and holidays** — Count down to birthdays, holidays, product launches, or any significant date. Use the overdue display to see how long ago an event occurred.
- **Time-boxed tasks** — Pair with [Focus Timer](Focus-Timer) for structured work intervals while counting down to an absolute deadline.
- **Multiple tracking** — Configure several countdowns and use cycle mode to rotate through them on the compact panel, keeping all targets visible.

## Tips

- Countdown targets use ISO 8601 format (e.g. `2026-12-25T00:00:00`). Include a timezone offset (e.g. `+00:00`) for timezone-aware targets, or omit it for local time.
- When **Completed Behaviour** is set to `showOverdue`, expired countdowns display a negative duration (e.g. "-2h 15m") so you can see how far past the target you are.
- The **Expired Retention** setting controls how long completed countdowns remain visible. Set it to 0 for immediate removal, or 1440 (24 hours) to keep them around for a full day.
- If **notify** is enabled on a countdown entry, a Windows notification appears when the countdown reaches zero. The alert follows Windows Do Not Disturb: while Do Not Disturb is on, the session is locked, or you are presenting or running a full-screen app, FluidBars holds the alert back, and it is not shown later.
- For short countdowns (under an hour), the `full` format shows seconds for precise tracking. For long countdowns (days away), `short` keeps the display clean.
- Use a 1-second refresh for countdowns measured in minutes, or increase to 60 seconds for date-distant countdowns to reduce overhead.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Clock](Clock)
- [Calendar and Date](Calendar-and-Date)
- [Focus Timer](Focus-Timer)
