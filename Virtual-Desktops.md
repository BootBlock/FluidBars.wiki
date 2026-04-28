# Virtual Desktops

Virtual Desktops displays the active virtual desktop number and total desktop count on the panel. The flyout shows a full desktop list with names, and supports live API-backed switching between desktops.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Very compact |
| Flyout | Desktop list with names and switch navigation |
| Works well with | [Focused Window](Focused-Window), [Running Apps](Running-Apps), [Quick Launch](Quick-Launch) |

## What It Shows

The panel displays a compact indicator such as "Desktop 2 / 4" showing which virtual desktop is currently active and how many exist in total. The flyout provides the full list of desktops with their names, and you can click to switch between them.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Show total count** | Boolean | On | Display the total number of virtual desktops alongside the current desktop number. When off, only the current desktop identifier is shown. |
| **Label template** | Text | `$name` | Template used for the panel label when **Show Label** is enabled in the panel presentation overrides. Supported tokens include `$name`, `$index`, `$total`, `$index0`, `$status`, and `$availability`. |

## Common Uses

- **Multi-workspace navigation** — If you organise different tasks on different virtual desktops (e.g. Desktop 1 for development, Desktop 2 for communication, Desktop 3 for research), this plugin gives you instant awareness of which workspace you are on.
- **Desktop switching** — Use the flyout to switch between virtual desktops without using keyboard shortcuts. This is especially useful when you have many desktops and want to jump to a specific one by name.
- **Desktop count awareness** — See how many desktops currently exist. If you tend to create temporary desktops and forget to close them, the total count serves as a reminder.
- **Workflow separation** — Pair with [Focused Window](Focused-Window) to see both which desktop and which window is active, giving full context of where you are.

## Tips

- Name your virtual desktops in Windows (right-click the desktop thumbnail in Task View) to make the flyout list more meaningful. Names like "Dev", "Comms", "Research" are much easier to navigate than "Desktop 1", "Desktop 2", "Desktop 3".
- Use the label template for compact context, such as `$index/$total` for a numeric counter or `$name` for the active desktop name.
- This plugin uses the Windows virtual desktop API for switching, so desktop changes happen instantly.
- The total count includes all open virtual desktops. If you see an unexpectedly high count, check Task View — you may have desktops you forgot to close.
- Virtual Desktops is one of the most compact plugins. It works well even in narrow bars or alongside many other plugins.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Focused Window](Focused-Window)
- [Running Apps](Running-Apps)