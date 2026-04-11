# Focus Timer

Focus Timer provides a Pomodoro-style countdown timer with configurable focus and break durations, long break scheduling, auto-start options, and compact transport controls. It displays the current phase and remaining time directly on the panel with an optional progress bar in the flyout.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Compact — shows phase and countdown |
| Flyout | Timer controls and progress bar |
| Works well with | [Clock](Clock), [Calendar and Date](Calendar-and-Date), [Notes](Notes) |

## What It Shows

The panel shows the current phase (Focus, Short Break, or Long Break) and a countdown of the remaining time. Quick controls for start, pause, skip, and reset are available from the panel and flyout interfaces. The flyout can also display a visual progress bar.

## How It Works

1. **Focus phase** — A timed work session (default: 25 minutes). You are expected to concentrate on a single task.
2. **Short break** — A brief rest (default: 5 minutes) after each focus session.
3. **Long break** — A longer rest (default: 15 minutes) that triggers after a configurable number of focus/break cycles.

The timer cycles through these phases. You can configure each duration and whether the next phase starts automatically when the previous one ends.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Focus duration (minutes)** | Number | 25 | Length of each focus session. The classic Pomodoro technique uses 25 minutes, but you can set this to any value that suits your workflow. |
| **Short break (minutes)** | Number | 5 | Length of the short break between focus sessions. |
| **Long break (minutes)** | Number | 15 | Length of the longer break that occurs periodically. |
| **Long break every** | Number | 4 | Number of completed focus sessions before a long break is triggered. For example, the default of 4 means you get a long break after every fourth focus session. |
| **Auto-start break** | Boolean | Off | Automatically begin the break timer when a focus session ends. When off, the timer pauses and waits for you to start the break manually. |
| **Auto-start next focus** | Boolean | Off | Automatically begin the next focus session when a break ends. When off, you must start the next focus session yourself. |
| **Show progress bar** | Boolean | On | Display a visual progress bar in the flyout showing how much of the current phase has elapsed. |

## Common Uses

- **Deep work sessions** — Use the default 25/5/15 Pomodoro cycle to maintain structured focus during knowledge work, writing, or coding.
- **Meeting prep** — Set a short focus timer (10–15 minutes) before a meeting to stay productive in the gap without losing track of time.
- **Study sessions** — Students can use longer focus durations (45–50 minutes) with proportionally longer breaks for sustained study.
- **Creative workflows** — Pair with [Notes](Notes) in the same bar so you can capture quick ideas during focus sessions without switching context.

## Tips

- If you are new to the Pomodoro technique, start with the defaults (25/5/15). Adjust durations after a few sessions based on how your concentration patterns feel.
- Turning on **Auto-start break** and **Auto-start next focus** creates a fully hands-off cycle — useful when you want the rhythm to continue without manual intervention.
- Skip the current phase (focus or break) at any time using the skip control. This is handy when a focus session concludes naturally before the timer runs out.
- The progress bar in the flyout gives a visual sense of how far through the current phase you are, which is helpful when you prefer not to watch the countdown numbers.
- Position the Focus Timer in a bar that stays visible during work so the countdown is always in your peripheral vision.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Clock](Clock)
- [Notes](Notes)
- [Calendar and Date](Calendar-and-Date)