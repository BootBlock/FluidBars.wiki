# Stopwatch

Stopwatch counts up from zero, providing a simple elapsed-time display with start, pause, reset, and lap timing controls. The compact panel shows the running time, and the flyout provides a larger display with optional lap records.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Compact |
| Flyout | Large elapsed-time display, start/pause/lap/reset buttons, and optional lap list |
| Works well with | [Focus Timer](Focus-Timer), [Countdown Timer](Countdown-Timer), [Clock](Clock) |

## What It Shows

The compact panel displays elapsed time in MM:SS or HH:MM:SS format (configurable). Clicking the panel toggles start/pause by default, or can be set to open the flyout instead. A visual distinction between running and paused states keeps the current mode clear at a glance.

The flyout provides:

- **Large elapsed-time display** — full-precision time with tenths of a second.
- **Start/Pause button** — toggle the stopwatch.
- **Lap button** — record a split time (only active while running).
- **Reset button** — clear elapsed time and all laps back to zero.
- **Lap list** — most-recent-first table showing lap number, optional split (delta) time, and cumulative total for each lap.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Compact Click Action** | Choice | startPause | What happens when you click the compact panel: `startPause` (toggle start/pause) or `flyout` (open the flyout). |
| **Show Milliseconds** | Boolean | Off | Show tenths of a second on the compact panel while the stopwatch is running. |
| **Show Laps** | Boolean | On | Enable the lap button and lap list in the flyout. |
| **Maximum Laps** | Number | 50 | Maximum number of lap records to keep. Oldest laps are discarded when the limit is reached. Range: 5–500. |
| **Persist State** | Boolean | Off | Save the stopwatch state (elapsed time, running status, and laps) across app restarts. |
| **Show Lap Delta** | Boolean | On | Show the split time between consecutive laps in the flyout list. |
| **Auto Start on Add** | Boolean | Off | Automatically start the stopwatch when the panel is first added to a bar. |
| **Compact Format** | Choice | auto | Compact time display format: `auto` (MM:SS under 1 hour, HH:MM:SS after), `short` (always MM:SS), or `full` (always HH:MM:SS). |

## Common Uses

- **Timing calls and meetings** — Start the stopwatch when a call begins to keep ambient awareness of duration without a formal countdown target.
- **Debugging and profiling** — Time manual test runs, reproduction steps, or build durations with lap splits for individual phases.
- **Cooking and household tasks** — Quick, disposable timing for anything that doesn't need a pre-set countdown.
- **Workout intervals** — Use laps to record set or interval times during exercise, with the split column showing per-set duration.
- **Pair with Focus Timer** — Use Stopwatch for ad-hoc timing alongside structured Pomodoro sessions from the Focus Timer.

## Tips

- When **Compact Click Action** is set to `startPause`, a single click on the panel starts or pauses the stopwatch. Use this for the fastest workflow when you don't need the flyout to start timing.
- Enable **Show Milliseconds** for precise timing. The compact panel updates at 100 ms intervals in this mode while running.
- The **Persist State** setting is off by default because most stopwatch uses are ephemeral. Enable it if you want the timer to survive across app restarts — elapsed time that passed while the app was closed is automatically accounted for.
- Laps display in most-recent-first order. The **Split** column shows the time between that lap and the previous one, which is useful for comparing interval consistency.
- When the stopwatch is paused, the display timer stops completely and CPU cost drops to zero.
- The `auto` compact format keeps the display compact by omitting hours until the stopwatch crosses the one-hour mark.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Focus Timer](Focus-Timer)
- [Countdown Timer](Countdown-Timer)
- [Clock](Clock)
