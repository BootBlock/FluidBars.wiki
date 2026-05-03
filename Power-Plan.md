# Power Plan

Power Plan shows the active Windows power scheme on the compact panel and provides quick switching between available plans. It detects power-source transitions (AC/battery), can automatically switch plans when the source changes, and can expose confirmed quick Sleep, Restart, and Shut Down actions directly in the flyout.

## At A Glance

| Detail | Value |
|---|---|
| Category | Power & Display |
| Panel size | Compact |
| Flyout | Active plan details, power source, optional quick power actions, selectable plan list, and a link to Windows power settings |
| Works well with | [Battery and Power](Battery-and-Power), [Night Light](Night-Light), [Brightness](Brightness) |

## What It Shows

The compact panel displays:

- **Adaptive icon** — changes to match the active plan: leaf for Power Saver, scales for Balanced, bolt for High Performance, rocket for Ultimate Performance.
- **Plan name** — the friendly name of the active power scheme (optional).
- **Power source indicator** — AC or battery glyph (optional).

The flyout provides:

- **Active plan** — name and GUID of the current power scheme.
- **Power source** — whether the system is on AC power or battery.
- **Quick Actions** — optional Sleep, Restart, and Shut Down buttons. By default these require a second click within 8 seconds before the action is triggered.
- **Available plans** — a list of all registered plans with the active one highlighted. Click any plan to switch immediately.
- **Open Power Settings** — launches the Windows Power & Sleep settings page.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Compact Click Action** | Choice | flyout | What happens when you click the compact panel: `cycle` (rotate through plans), `flyout` (open the plan list), or `openSettings` (launch Windows power settings). |
| **Show Plan Name** | Boolean | On | Display the active power plan name next to the icon on the compact panel. |
| **Show Power Source** | Boolean | Off | Show an AC/Battery indicator on the compact panel. |
| **Show Quick Actions** | Boolean | On | Show Sleep, Restart, and Shut Down buttons in the flyout. |
| **Confirm Quick Actions** | Boolean | On | Require a second click within the flyout before a quick power action is triggered. |
| **Hidden Plans** | String | _(empty)_ | Comma-separated list of power plan GUIDs to exclude from the cycle and flyout list. |
| **Auto-Switch on Battery** | String | _(empty)_ | Power plan GUID to activate automatically when switching to battery power. Leave empty to disable. |
| **Auto-Switch on AC** | String | _(empty)_ | Power plan GUID to activate automatically when switching to AC power. Leave empty to disable. |
| **Icon Style** | Choice | adaptive | Compact panel icon style: `adaptive` (changes with the active plan) or `static` (always the same icon). |
| **Show All Plans** | Boolean | Off | Show all system-registered power plans including hidden or OEM plans. |

## Common Uses

- **Laptop power management** — Quickly switch between Balanced and Power Saver when moving between desk and travel without navigating through Windows Settings.
- **Gaming sessions** — Switch to High Performance or Ultimate Performance before launching a game, then back to Balanced afterwards.
- **Auto-switch on battery** — Configure `Auto-Switch on Battery` to a power-saver plan GUID so the system automatically conserves energy when unplugged.
- **Presentation mode** — Pin a performance plan while presenting, then cycle back to balanced when done.
- **End-of-day shutdown flow** — Use the flyout quick actions when you already have the power surface open and want to sleep, restart after updates, or shut down without opening the Start menu.

## Tips

- The **cycle** compact click action rotates through visible plans in order. Hidden plans are skipped.
- Use **Hidden Plans** to exclude OEM-specific or rarely used plans from the cycle and flyout list.
- The **Auto-Switch on Battery** and **Auto-Switch on AC** settings accept a power plan GUID. You can find GUIDs in the flyout next to each plan name, or by running `powercfg /list` in a terminal.
- The quick **Restart** and **Shut Down** actions intentionally respect normal Windows shutdown flow and do not force-close other applications.
- If you want the quick actions visible but safer on a shared machine, leave **Confirm Quick Actions** enabled.
- Power plan switching uses standard user privileges — no administrator elevation is required.
- On desktops without a battery, the **Show Power Source** setting will always show AC power.
- The panel listens to `PowerManager.PowerSupplyStatusChanged` for event-driven refresh, so it responds to power-source changes within seconds without polling.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Battery and Power](Battery-and-Power)
- [Night Light](Night-Light)
- [Brightness](Brightness)
