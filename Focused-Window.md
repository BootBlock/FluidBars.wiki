# Focused Window

Focused Window displays the title of the currently active foreground window in real time. Title updates are event-driven so they appear instantly as you switch between windows and applications. The plugin supports configurable title truncation and an optional process name display in the flyout.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Medium to wide — depends on title length and truncation |
| Flyout | Process name and full title details |
| Works well with | [Running Apps](Running-Apps), [Virtual Desktops](Virtual-Desktops), [Process Monitor](Process-Monitor) |

## What It Shows

The panel shows the title text of the foreground window (e.g. "Document.docx - Word" or "GitHub — Mozilla Firefox"). When the active window changes, the displayed title updates immediately using Windows event hooks rather than polling.

### Flyout Details

The flyout can show:

- The full, untruncated window title (useful when the panel is too narrow to display the complete text).
- The process name of the owning application.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Max title length** | Number | 60 | Maximum number of characters shown on the panel. Longer titles are truncated with an ellipsis. Set to 0 to disable truncation and display the full title. |
| **Show process name** | Boolean | On | Show the process name (e.g. "firefox", "Code") in the flyout alongside the full window title. |
| **Exclude processes** | Text | *(empty)* | A comma-separated list of process names to exclude. When the foreground window belongs to an excluded process, the panel shows nothing (or the last non-excluded title). Useful for hiding your own desktop shell, screen savers, or other windows you do not want displayed. |

## Common Uses

- **Context awareness** — Always know which application and document is in front without looking at the taskbar. This is especially helpful on multi-monitor setups where the taskbar may not be on the same screen.
- **Activity tracking** — Keep a visible record of what you are currently working on at a glance, which can help with time management and task focus.
- **Window-switcher companion** — Pair with [Running Apps](Running-Apps) to see both the active window title and a count of all open windows in the same bar.
- **Desktop broadcasting** — On streaming or presentation setups, Focused Window provides a quick sanity check of which window your audience is seeing.

## Tips

- Set the **Max title length** based on how much bar space you can spare. A value of 40–60 characters works well for most layouts. Set it to 0 only if the bar has ample width.
- Use the **Exclude processes** field to filter out windows you never care about. For example, excluding `explorer` removes the desktop window and File Explorer from the display if desired.
- Because updates are event-driven (not polled), this plugin has extremely low overhead. It reacts to focus changes as they happen.
- Consider placing this plugin in the centre alignment area of a top-edge bar for maximum visibility, similar to how macOS displays the menu bar app name.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Running Apps](Running-Apps)
- [Virtual Desktops](Virtual-Desktops)