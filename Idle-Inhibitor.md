# Idle Inhibitor

Idle Inhibitor prevents the system from sleeping or turning off the display with a one-click toggle. It supports two inhibit modes (keep display on or keep system awake), an optional auto-off timer with a configurable warning, and session persistence so the inhibit state can survive application restarts.

## At A Glance

| Detail | Value |
|---|---|
| Category | Power & Display |
| Panel size | Compact |
| Flyout | Mode selection, timer controls, session stats |
| Works well with | [Battery and Power](Battery-and-Power), [Brightness](Brightness), [Focus Timer](Focus-Timer) |

## What It Shows

The panel shows whether idle inhibition is currently active, and optionally displays the active elapsed time and mode label. The flyout provides mode selection and auto-off timer configuration.

## Inhibit Modes

| Mode | What It Does |
|---|---|
| **Keep Display** | Prevents the display from turning off due to inactivity. The system may still sleep. |
| **Keep Awake** | Prevents both sleep and display-off. The machine stays fully on. |

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Default mode** | Choice | Keep Display | Which inhibit mode activates when you toggle the inhibitor on. |
| **Auto-off (minutes)** | Number | 0 | Automatically turn off inhibition after this many minutes. Set to 0 for indefinite (no auto-off). |
| **Show active timer** | Boolean | On | Display the elapsed time since inhibition was activated on the panel. |
| **Show mode label** | Boolean | Off | Display the current mode name (e.g. "Display" or "Awake") on the panel. |
| **Remember state across restarts** | Boolean | Off | When enabled, the inhibit state persists and is restored when FluidBars starts. When off, the inhibitor starts in the off state each session. |
| **Warn before auto-off (minutes)** | Number | 5 | When auto-off is configured, show a warning this many minutes before the inhibitor turns itself off. Set to 0 to disable the warning. |
| **Show total inhibited time** | Boolean | On | Display the cumulative total time the inhibitor has been active during this session in the flyout. |

## Common Uses

- **Long-running tasks** — Keep the system awake during lengthy downloads, file transfers, batch processing, or software installations that would fail or stall if the machine sleeps.
- **Presentations and demos** — Prevent the display from turning off during a presentation or live demo. Use auto-off so you don't forget to re-enable idle behaviour afterwards.
- **Dashboard displays** — On machines used as information displays, kiosks, or monitoring dashboards, keep the display permanently on.
- **Video and media sessions** — Prevent sleep while watching long videos or during background media playback that does not itself inhibit idle.
- **Temporary override** — Use the auto-off timer when you need a short keep-awake window (e.g. 30 minutes) and want the system to return to normal idle behaviour automatically.

## Tips

- Use **Keep Display** mode when you only need the screen to stay on (e.g. reading or passive monitoring). Use **Keep Awake** when the machine itself must not sleep (e.g. background downloads or remote access).
- The auto-off timer is one of the most useful features — it prevents the common mistake of enabling "keep awake" and forgetting to turn it off, which drains battery on laptops.
- Enable **Remember state across restarts** on kiosk or dashboard machines where the inhibitor should always be active. Leave it off on regular workstations.
- The cumulative session time in the flyout gives you a sense of how long you have been overriding idle behaviour, which is useful for laptop battery planning.
- Pair with [Battery and Power](Battery-and-Power) on laptops so you can see both the inhibit state and remaining battery at a glance.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Battery and Power](Battery-and-Power)
- [Brightness](Brightness)
- [Focus Timer](Focus-Timer)