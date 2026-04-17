# Calendar and Date

Calendar and Date now covers two related panels in the same built-in plugin:

- **Calendar and Date** for the current date and month-grid flyout.
- **Agenda** for upcoming Google Calendar events using shared Google sign-in.

## At A Glance

| Detail | Value |
|---|---|
| Category | Date & Time |
| Panel size | Compact to medium |
| Flyout | Month-grid calendar for the date panel, upcoming-events list for the agenda panel |
| Works well with | [Clock](Clock), [Gmail](Gmail), [Cloud Storage Quota](Cloud-Storage-Quota), [Weather](Weather) |

## Panels

### Calendar and Date

The date panel displays the current date formatted with a configurable .NET date format string. By default the format is `ddd MMM d`, which produces output like "Fri Apr 11". Hovering or clicking opens a flyout with a full navigable month grid.

The date flyout shows:

- A full month grid for the current month with today clearly highlighted.
- Navigation arrows to move between months.
- Optional ISO week numbers in the left column of the grid.
- The first day of the week can follow the system locale or be overridden to any specific day.

### Agenda

The agenda panel uses the shared Google OAuth registration to load upcoming events from the signed-in user's primary Google Calendar.

The compact panel focuses on the next upcoming event when data is available. When setup or sign-in is still required, it shows a short state label instead of stale data.

The agenda flyout shows:

- Upcoming events within the configured look-ahead window.
- Timed events and optional all-day events.
- Location details when the event exposes them.
- Explicit **Setup required**, **Sign in required**, **Unavailable**, and **Cached agenda** states.
- Quick links to open Google Calendar, create the shared credentials template, reload setup, or sign out.

## Settings

### Calendar and Date Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Date format** | Text | `ddd MMM d` | A .NET date-time format string for the panel label. Examples: `dddd, d MMMM yyyy` (full date), `yyyy-MM-dd` (ISO format), `d/M/yy` (short numeric). |
| **Show week numbers** | Boolean | Off | When enabled, ISO week numbers appear in the left margin of the calendar grid. Useful for workplaces or regions that schedule by week number. |
| **First day of week** | Text | System | Override which day starts the week in the calendar grid. Options: System (follows OS locale), Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday. |

### Agenda Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Maximum events** | Number | `5` | Maximum number of upcoming events shown in the agenda flyout. Range 1-12. |
| **Look-ahead window (hours)** | Number | `72` | How far ahead the agenda panel queries Google Calendar. Range 1-336. |
| **Refresh interval (minutes)** | Number | `15` | How often the agenda panel refreshes event data. Range 5-240. |
| **Show all-day events** | Boolean | On | Include all-day events in the agenda list. |
| **Show location** | Boolean | On | Show event location text in the flyout when available. |

## Setup

The agenda panel uses the shared Google OAuth registration described on [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins).

To enable Agenda:

1. Enable **Google Calendar API** in your Google Cloud project.
2. Make sure `%LOCALAPPDATA%\FluidBars\Auth\google-oauth.json` exists with your shared desktop client credentials.
3. Add the **Agenda** panel.
4. Open the flyout and select **Sign in**.

Agenda shares the same Google account and token cache used by [Gmail](Gmail) and the Google Drive provider in [Cloud Storage Quota](Cloud-Storage-Quota).

## Common Uses

- **Date-and-time cluster** — Place Calendar and Date next to [Clock](Clock) in a top-edge bar so both the current time and full date are always visible.
- **Quick calendar reference** — Open the date flyout for a fast check of upcoming dates, day-of-week lookups, or week number references without leaving the desktop.
- **Workday heads-up** — Use Agenda to keep the next meeting visible without dedicating space to a full calendar app.
- **International workflows** — Use a locale-appropriate date format and set the first day of week to match regional conventions (e.g. Monday for most of Europe).
- **Week-number scheduling** — Enable week numbers in the calendar grid for organisations that plan work by ISO week.

## Tips

- The format string follows standard .NET date-time patterns. Use `ddd` for abbreviated day names, `dddd` for full day names, `MMM` for abbreviated month names, and `MMMM` for full month names.
- If you only need a minimal date label, a format like `d MMM` produces compact output such as "11 Apr".
- The first-day-of-week setting only changes the calendar grid layout. It does not affect the date format string.
- Agenda sign-out also signs out the shared Google account used by [Gmail](Gmail) and Google Drive in [Cloud Storage Quota](Cloud-Storage-Quota).
- This plugin pairs naturally with [Clock](Clock) — together they cover both time and date in a small footprint.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Clock](Clock)
- [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)