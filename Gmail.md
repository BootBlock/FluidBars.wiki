# Gmail

Gmail shows your unread Gmail message count on the panel and provides a flyout with a message list where you can read, archive, and delete individual messages. The plugin connects to your Gmail account through the shared Google OAuth registration used by all Google-enabled FluidBars plugins.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | Compact — shows unread message count |
| Flyout | Message list with sender, subject, preview, and per-message actions |
| Works well with | [Clock](Clock), [Calendar and Date](Calendar-and-Date), [Notes](Notes) |

## Prerequisites

Gmail requires a working Google OAuth setup. If you have not configured this yet, follow the [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins) guide first. Once the credentials file is in place, the plugin will prompt you to sign in on first use.

## What It Shows

The panel displays the unread message count from your Gmail inbox. The flyout opens a list of recent messages showing sender name (or full sender details), subject line, and a brief preview. Each message in the list has actions for reading, archiving, and deleting.

### Flyout Actions

- **Read** — Open the full message content within the flyout.
- **Archive** — Remove the message from your inbox (it moves to All Mail).
- **Delete** — Move the message to the Trash.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Max messages** | Number | 20 | Maximum number of messages to display in the flyout list. Range: 5–50. |
| **Refresh interval (minutes)** | Number | 2 | How often the plugin checks for new messages. Set to 0 to disable auto-refresh (manual refresh only). Range: 0–60. |
| **Show sender only** | Boolean | On | When enabled, the flyout shows just the sender's display name. When off, it shows the full sender address. |

## Common Uses

- **Inbox awareness** — Keep a visible unread count on the desktop so you know when new mail arrives without keeping a browser tab or mail client open.
- **Quick triage** — Scan incoming messages in the flyout and archive or delete obvious low-priority items (newsletters, notifications) without opening the full Gmail interface.
- **Meeting prep** — Check for last-minute emails before meetings or presentations from a compact panel rather than switching to a browser.
- **Focus protection** — Set the refresh interval higher (e.g. 15–30 minutes) to reduce notification frequency while still maintaining periodic awareness.

## Tips

- If the plugin shows a sign-in prompt, make sure your Google OAuth credentials file is correctly placed at `%LOCALAPPDATA%\FluidBars\Auth\google-oauth.json` and that the Gmail API is enabled in your Google Cloud project.
- The archive and delete actions in the flyout are real — they modify your Gmail inbox immediately. Archive moves the message out of your inbox but it remains in All Mail; delete moves it to Trash.
- Set a longer refresh interval if you find frequent polling distracting. You can always manually refresh from the flyout when you want an immediate check.
- Pair with [Calendar and Date](Calendar-and-Date) and [Clock](Clock) in a productivity bar for a compact command centre.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)