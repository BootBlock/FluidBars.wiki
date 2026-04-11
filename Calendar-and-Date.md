# Calendar and Date

Calendar and Date shows the current date using locale-aware formatting and provides a navigable month-grid calendar flyout with today highlighting, week numbers, and configurable first day of week.

## At A Glance

| Detail | Value |
|---|---|
| Category | Date & Time |
| Panel size | Compact to medium — depends on date format length |
| Flyout | Month-grid calendar with navigation controls |
| Works well with | [Clock](Clock), [Focus Timer](Focus-Timer), [Weather](Weather) |

## What It Shows

The panel displays the current date formatted with a configurable .NET date format string. By default the format is `ddd MMM d`, which produces output like "Fri Apr 11". Clicking or hovering on the panel opens a flyout with a full navigable month grid.

### Flyout Details

The calendar flyout shows:

- A full month grid for the current month with today clearly highlighted.
- Navigation arrows to move between months.
- Optional ISO week numbers in the left column of the grid.
- The first day of the week can follow the system locale or be overridden to any specific day.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Date format** | Text | `ddd MMM d` | A .NET date-time format string for the panel label. Examples: `dddd, d MMMM yyyy` (full date), `yyyy-MM-dd` (ISO format), `d/M/yy` (short numeric). |
| **Show week numbers** | Boolean | Off | When enabled, ISO week numbers appear in the left margin of the calendar grid. Useful for workplaces or regions that schedule by week number. |
| **First day of week** | Text | System | Override which day starts the week in the calendar grid. Options: System (follows OS locale), Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday. |

## Common Uses

- **Date-and-time cluster** — Place Calendar and Date next to [Clock](Clock) in a top-edge bar so both the current time and full date are always visible.
- **Quick calendar reference** — Open the flyout for a fast check of upcoming dates, day-of-week lookups, or week number references without leaving the desktop.
- **International workflows** — Use a locale-appropriate date format and set the first day of week to match regional conventions (e.g. Monday for most of Europe).
- **Week-number scheduling** — Enable week numbers in the calendar grid for organisations that plan work by ISO week.

## Tips

- The format string follows standard .NET date-time patterns. Use `ddd` for abbreviated day names, `dddd` for full day names, `MMM` for abbreviated month names, and `MMMM` for full month names.
- If you only need a minimal date label, a format like `d MMM` produces compact output such as "11 Apr".
- The first-day-of-week setting only changes the calendar grid layout. It does not affect the date format string.
- This plugin pairs naturally with [Clock](Clock) — together they cover both time and date in a small footprint.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Clock](Clock)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)