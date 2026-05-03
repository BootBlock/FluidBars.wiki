# Time Tracking

The **Time Tracking** panel shows your active time-tracking timer on the bar and gives you a flyout for starting, stopping, and reviewing recent entries without opening the provider's full app.

## At a glance

- **Provider** &mdash; Clockify is the active provider in this build. Toggl is reserved by the provider model and is not yet implemented.
- **Compact display** &mdash; Choose between elapsed time, the entry's description, the project name, or a generic status text on the bar.
- **Privacy mode** &mdash; Hides descriptions, project names, and recent-entry detail from the bar and flyout while still showing elapsed time.
- **Local-only secrets** &mdash; The Clockify API key is encrypted with Windows DPAPI and stored under your local profile; it never leaves your machine except when calling Clockify directly.

## What the panel shows

- The bar shows the active timer's elapsed time, the active entry's description or project, or a connection status (`Connect`, `Limited`, `Offline`, `Error`, `Idle`).
- The flyout exposes:
  - **Active section** &mdash; Either an API-key prompt, a "Start" form with an optional description, or the running timer with a stop button and a live elapsed counter.
  - **Recent section** &mdash; The last few completed entries with their duration and project label.
  - **Status section** &mdash; Provider, workspace, current status, last-checked timestamp, and any error message.

## Settings

| Setting | Default | Notes |
| --- | --- | --- |
| Provider | Clockify | Switching providers also re-creates the per-instance token cache. Toggl is reserved and currently reports as unsupported. |
| Refresh interval (minutes) | 2 | Clamped to 1&ndash;30. Controls how often Clockify is polled for status updates. The bar's elapsed counter updates every second from cached data while a timer is running. |
| Maximum recent entries | 5 | Clamped to 3&ndash;15. |
| Compact display | Elapsed | One of `elapsed`, `description`, `project`, or `status`. |
| Show provider name | Off | Prefixes the bar text with the active provider name. |
| Privacy mode | Off | Masks descriptions and project names in the bar and flyout. |

## Connecting to Clockify

1. In Clockify, open **Profile Settings** and generate an API key.
2. Open the panel's flyout and paste the key into the prompt.
3. Press **Save key**. The key is DPAPI-encrypted under `%LOCALAPPDATA%\FluidBars\TimeTracking\<profile>\<panel-instance>\clockify\clockify-token.bin` and is never copied to logs or the panel settings JSON.
4. Use **Sign out** in the flyout to clear the stored key for that panel instance.

## States and severities

- **Sign in required** &mdash; Shown when no API key is stored. The bar reads `Connect` and the flyout exposes the API-key prompt.
- **Permission denied** &mdash; The API key was accepted but lacks the required scope. The bar reads `Denied` with a critical highlight.
- **Rate limited** &mdash; Clockify returned HTTP 429. The bar reads `Limited` with a warning highlight; cached data continues to display when available.
- **Offline** &mdash; A network error occurred. The bar reads `Offline`; cached data continues to display.
- **Error** &mdash; Any other Clockify failure. The bar reads `Error` with a warning highlight.
- **Idle** &mdash; Authenticated, but no timer is currently running.
- **Tracking** &mdash; A timer is running. The bar shows the configured compact value.

## Privacy and security

- Time-entry descriptions and project names are only fetched from Clockify when the API key is present.
- Cached snapshots persist with the panel's settings JSON. Privacy mode does not redact the cached snapshot, only the rendered bar and flyout text. Use **Sign out** to clear the API key and stop fetching new data.

## Related

- [Tasks](Tasks)
- [Focus Timer](Focus-Timer)
- [Stopwatch](Stopwatch)
