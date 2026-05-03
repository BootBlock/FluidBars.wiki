# Work Communication Status

Work Communication Status adds a provider-backed work-chat panel to FluidBars. The current built-in provider is Slack, and the panel shape is intentionally kept provider-neutral so Microsoft Teams and Zoom can land later without replacing the panel contract.

## At A Glance

| Detail | Value |
|---|---|
| Category | Time and productivity |
| Panel size | Compact unread, presence, or state summary |
| Flyout | Provider status, unread conversation cards, privacy-aware labels, quick open actions |
| Works well with | [Microsoft 365 Mail](Microsoft-365-Mail), [Tasks](Tasks), [Clock](Clock), [Calendar and Date](Calendar-and-Date) |

## Current Provider Support

| Provider | Status | Notes |
|---|---|---|
| Slack | Available now | Uses a user token stored with DPAPI under `%LOCALAPPDATA%\FluidBars\WorkStatus\<profileId>\<panelInstanceId>\slack\`. |
| Microsoft Teams | Reserved | Provider slot exists, but the Teams implementation is not shipped in this build. |
| Zoom | Reserved | Provider slot exists, but the Zoom implementation is not shipped in this build. |

## What It Shows

The compact panel can prioritize provider status, unread count, or presence text. The flyout keeps the scope intentionally glanceable: provider state, unread conversations, and quick open actions.

When the provider is not configured or the stored token expires, the panel shows a signed-out or setup-required state instead of stale counts. If Slack returns an auth or scope error after a successful refresh, the last good snapshot stays visible with explicit cached-data messaging so the panel stays useful while you fix the token.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Provider** | Choice | `slack` | Communication provider for this panel instance. Current shipped support is Slack. |
| **Refresh Interval (minutes)** | Number | 5 | How often to refresh presence and unread state. Range: 1–60. |
| **Max Conversations** | Number | 8 | Maximum unread conversations to show in the flyout. Range: 3–20. |
| **Compact Display** | Choice | `status` | Prefer status, count, or presence on the compact panel. |
| **Show Unread Count** | Boolean | On | Show unread count on the compact panel when the provider exposes it. |
| **Show Presence** | Boolean | On | Show presence state on the compact panel. |
| **Show Provider Name** | Boolean | Off | Prefix compact text with the provider name. |
| **Privacy Mode** | Boolean | Off | Hide conversation names in the flyout while keeping counts and state visible. |

## Slack Setup

Slack setup is described in the repository README under **Slack Setup for Work Communication Status**.

In short:

1. Create or reuse a Slack app for the workspace account you want to monitor.
2. Add the read scopes required for `users.getPresence` and `users.conversations`.
3. Install the app, copy the user token, and paste it into the flyout.
4. Save the token and verify that presence plus unread conversations appear.

## Tips

- Use one panel instance per provider or per Slack workspace if you want separate unread summaries.
- Turn on **Privacy Mode** before presentations or stream capture.
- If the provider card reports a scope or permission error, rotate the token after fixing the Slack app scopes.
- The provider architecture intentionally reserves Teams and Zoom without pretending they are usable today.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Microsoft 365 Mail](Microsoft-365-Mail)
- [Tasks](Tasks)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)