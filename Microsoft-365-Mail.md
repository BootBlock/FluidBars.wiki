# Microsoft 365 Mail

Microsoft 365 Mail shows the unread mail count from your Microsoft 365 (Outlook) inbox on the panel and provides a flyout that lists recent unread messages with sender, subject, received time, and quick open-in-Outlook actions. It signs in through Microsoft Graph using the device-code flow and the delegated `Mail.Read` permission.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | Compact — shows unread mail count |
| Flyout | Unread message list with sender, subject, received time, and open-in-Outlook actions |
| Works well with | [Clock](Clock), [Calendar and Date](Calendar-and-Date), [Tasks](Tasks), [Gmail](Gmail) |

## Prerequisites

Microsoft 365 Mail needs a Microsoft Entra public desktop client registration with the delegated Microsoft Graph permission `Mail.Read` and **Allow public client flows** enabled. The repository's main `README.md` has a step-by-step **Microsoft Setup for Microsoft 365 Mail** section that walks through creating the app registration. You only need the **Microsoft Public Client ID** — there is no client secret to configure.

## What It Shows

The compact panel shows the unread mail count for the inbox returned by Microsoft Graph. When **Focused Inbox Only** is enabled, the count reflects only messages classified as Focused. The flyout opens a recent-unread list showing each message's subject, sender, received time, and a short body preview.

### Flyout Actions

- **Refresh** — Re-query Microsoft Graph immediately, even when auto-refresh is disabled.
- **Sign in** / **Sign out** — Run the Microsoft device-code sign-in or clear the locally stored token.
- **Open Outlook** — Launch the Outlook on the web inbox (`outlook.office.com/mail/inbox`) in your default browser.
- **Reveal** / **Hide** — When **Privacy Mode** is enabled, temporarily reveal hidden subjects and previews while the flyout is open.
- **Settings** — Jump straight to the panel's settings page in Bar Manager.
- **Per-message** — Click any message to open it in Outlook on the web.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Microsoft Public Client ID** | Text | _empty_ | Microsoft Entra public desktop application (client) ID. Required to enable polling. |
| **Microsoft Tenant** | Text | `common` | Use `common` for most setups, `consumers` for personal Microsoft accounts only, `organizations` for work or school only, or a specific tenant ID. |
| **Max Messages** | Number | 20 | Maximum number of unread messages to show in the flyout. Range: 5–50. |
| **Refresh Interval (minutes)** | Number | 5 | How often to poll Microsoft Graph. Set to 0 to disable auto-refresh. Range: 0–60. |
| **Focused Inbox Only** | Boolean | Off | Show only messages classified as Focused. Disable to include Other-classified mail. |
| **Show Sender Only** | Boolean | On | Display only the sender's display name in the flyout. Disable to also show the email address. |
| **Privacy Mode** | Boolean | Off | Hide subjects and previews on the compact panel and in the flyout by default. The unread count and timestamps stay visible. Useful for screen sharing. |
| **Show Count** | Boolean | On | Show the unread mail count on the compact panel. Disable to keep only the icon visible. |

## Common Uses

- **Inbox awareness** — Keep a small, accurate unread count visible without leaving Outlook open in a browser tab.
- **Focused-only triage** — Pair **Focused Inbox Only** with a short refresh interval to surface only Microsoft 365's Focused classification.
- **Meeting and screen-share hygiene** — Enable **Privacy Mode** so subject lines do not leak during presentations; reveal them on demand from the flyout.
- **Multi-mailbox setups** — Add the panel multiple times to track different Microsoft 365 mailboxes; each panel keeps its own DPAPI-encrypted token cache under `%LOCALAPPDATA%\FluidBars\Outlook\<profileId>\<panelInstanceId>\`.

## Tips

- Tokens are encrypted per Windows user with DPAPI, never written in plaintext, and never shared with the Calendar Agenda or OneDrive panels.
- If you see a "sign-in expired" message, click **Sign in** again — Microsoft has invalidated the refresh token (for example after a password change or admin policy update).
- A blank inbox after sign-in usually means the **Focused Inbox Only** filter is active and all unread mail is currently classified as **Other**. Toggle the setting off to confirm.
- The flyout always shows the last successful data when a refresh fails, with a banner explaining what went wrong, so the panel stays useful while you fix configuration or connectivity issues.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Calendar and Date](Calendar-and-Date)
- [Gmail](Gmail)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)
