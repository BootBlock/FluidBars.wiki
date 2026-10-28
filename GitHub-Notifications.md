# GitHub Notifications

GitHub Notifications shows your unread GitHub notification count on the panel and provides a flyout with recent notification threads, repository context, and quick mark-as-read behaviour. It is designed for developers who want GitHub awareness without keeping the notifications inbox open in a browser tab all day.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | Compact bell icon with optional unread count |
| Flyout | Recent notification list, filter summary, refresh status, and mark-all-as-read action |
| Works well with | [Custom Command Runner](Custom-Command-Runner), [App Menu](App-Menu), [LLM Chat](LLM-Chat) |

## Prerequisites

GitHub Notifications requires a **classic GitHub personal access token**. Fine-grained tokens do not currently work with GitHub's notifications REST API.

Recommended token scopes:

- `notifications` for standard notification access.
- `repo` if you also want notifications for private repositories and commits that GitHub treats as repo-scoped.

Save the token in the panel settings in Bar Manager. The field is masked, and FluidBars stores the token encrypted for your Windows account and leaves it out of exported files. The panel remains offline until the token is configured.

## What It Shows

The compact panel shows a bell icon and, by default, your unread notification count. The flyout lists recent unread threads with the subject title and optional metadata for repository, GitHub thread type, and last-updated time.

### Flyout Actions

- **Refresh** — Poll GitHub immediately instead of waiting for the next timer tick.
- **Mark all read** — Mark the unread notifications as read for the current account.
- **Manage panel** — Jump straight to the panel's settings from the flyout.
- **Click a notification** — Open the thread in your default browser and optionally mark it as read at the same time.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Personal access token** | Masked text | Empty | Classic GitHub personal access token with the `notifications` scope, stored encrypted. Leave empty to keep the panel disabled. |
| **Refresh interval (minutes)** | Number | 5 | How often the panel polls GitHub. Range: 1–60. |
| **Show count** | Boolean | On | Show the unread notification count on the compact panel. |
| **Max notifications** | Number | 20 | Maximum number of filtered notifications to show in the flyout. Range: 5–100. |
| **Filter types** | Text | `[]` | JSON array of GitHub notification types to include, such as `Issue`, `PullRequest`, or `Discussion`. Empty means all types. |
| **Filter repositories** | Text | `[]` | JSON array of repository full names to include, such as `octo-org/example`. Empty means all repositories. |
| **Show repository name** | Boolean | On | Show the repository name for each notification row. |
| **Show type** | Boolean | On | Show the GitHub notification type for each row. |
| **Show timestamp** | Boolean | On | Show the updated timestamp for each row. |
| **Mark read on click** | Boolean | On | Mark a thread as read when you click it in the flyout. |
| **Open in browser** | Boolean | On | Open the thread target in your default browser when you click it in the flyout. |

## Common Uses

- **Pull request awareness** — Keep review requests visible on a development-focused bar without leaving GitHub open all day.
- **Repository triage** — Filter the flyout to only the repos or notification types that matter during focused work.
- **Private-work monitoring** — Combine `notifications` and `repo` scopes on the token when you also need private-repository thread coverage.

## Tips

- GitHub's notifications API returns a server-specified poll interval. FluidBars honours that and will never poll faster than either your configured refresh interval or GitHub's requested minimum.
- If GitHub is unreachable, the panel keeps the last successful notification snapshot and shows a clear stale-data error instead of going blank.
- If you disable both **Mark read on click** and **Open in browser**, notification rows remain informational only. In most cases, leaving one of those actions enabled makes the panel more useful.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Custom Command Runner](Custom-Command-Runner)
- [App Menu](App-Menu)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)