# Gmail

Gmail shows your unread Gmail message count on the panel and provides a flyout with category tabs and a message list where you can read, mark as read, star, archive, delete, and open individual messages. The plugin connects to your Gmail account through the shared Google OAuth registration used by all Google-enabled FluidBars plugins.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | Compact — shows unread message count |
| Flyout | Category tabs, message list with sender, subject, preview, and per-message actions |
| Works well with | [Clock](Clock), [Calendar and Date](Calendar-and-Date), [Notes](Notes) |

## Prerequisites

Gmail requires a working Google OAuth setup. If you have not configured this yet, follow the [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins) guide first. Once the credentials file is in place, the plugin will prompt you to sign in on first use.

## What It Shows

The panel displays the unread message count for your Gmail inbox. The flyout opens a list of recent messages showing sender name (or full sender details), subject line, and a brief preview. Each message can be opened to read its full content, and the flyout's top-right action buttons let you act on the open message.

### Category Tabs

At the top of the flyout, a row of tabs lets you filter unread mail by Gmail's standard categories — **Primary**, **Social**, **Promotions**, **Updates**, and **Forums**. The tabs are discovered directly from your mailbox rather than hardcoded, so if Google changes the available categories the tabs update automatically. Each tab shows the number of unread messages in that category, and the currently selected tab is highlighted. Selecting a tab loads that category's unread messages into the list.

The panel's unread count badge reflects your inbox-wide unread total, while each tab's count reflects the unread messages within that specific category.

### Flyout Action Buttons

The flyout's chrome (top-right corner) hosts action buttons. Hover any button for a tooltip describing exactly what it does:

- **Refresh** — Re-check your mailbox for new messages and refresh category counts.
- **Sign out** — Disconnect the plugin from your Google account.

When you open a message to read it, additional action buttons appear for that message:

- **Mark as read** — Remove the unread flag without leaving your inbox.
- **Star / Unstar** — Toggle Gmail's star so the message appears in (or leaves) your Starred view. The button shows a filled star when the message is starred.
- **Archive** — Remove the message from your inbox. It remains in All Mail.
- **Delete** — Move the message to Trash. Gmail permanently deletes trashed mail after 30 days.
- **Open in Gmail** — Open the message in Gmail in your default browser.

The first time you use an action that changes a message (mark as read, star, archive, or delete), the plugin requests Gmail's modify permission through Google's incremental authorization.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Max messages** | Number | 20 | Maximum number of messages to display in the flyout list. Range: 5–50. |
| **Refresh interval (minutes)** | Number | 2 | How often the plugin checks for new messages. Set to 0 to disable auto-refresh (manual refresh only). Range: 0–60. |
| **Show sender only** | Boolean | On | When enabled, the flyout shows just the sender's display name. When off, it shows the full sender address. |

## Common Uses

- **Inbox awareness** — Keep a visible unread count on the desktop so you know when new mail arrives without keeping a browser tab or mail client open.
- **Category triage** — Switch to the Promotions or Social tab to clear low-priority mail in bulk, while keeping an eye on the Primary tab for messages that matter.
- **Quick triage** — Scan incoming messages in the flyout and archive, delete, or mark obvious low-priority items (newsletters, notifications) as read without opening the full Gmail interface.
- **Meeting prep** — Check for last-minute emails before meetings or presentations from a compact panel rather than switching to a browser.
- **Focus protection** — Set the refresh interval higher (e.g. 15–30 minutes) to reduce notification frequency while still maintaining periodic awareness.

## Tips

- If the plugin shows a sign-in prompt, make sure your Google OAuth credentials file is correctly placed at `%LOCALAPPDATA%\FluidBars\Auth\google-oauth.json` and that the Gmail API is enabled in your Google Cloud project.
- The archive and delete actions in the flyout are real — they modify your Gmail inbox immediately. Archive moves the message out of your inbox but it remains in All Mail; delete moves it to Trash, which Gmail empties after 30 days.
- Category tabs only appear once you are signed in and your mailbox reports category labels. If you do not see tabs, your account may have categories disabled in Gmail's inbox settings.
- Set a longer refresh interval if you find frequent polling distracting. You can always manually refresh from the flyout when you want an immediate check.
- Pair with [Calendar and Date](Calendar-and-Date) and [Clock](Clock) in a productivity bar for a compact command centre.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)