# Claude Analytics

Claude Analytics shows your Claude usage on a bar panel. It works in one of two modes: **Admin API Key** mode reads an Anthropic organisation's API spend, token counts and rate limits, and **Claude.ai Account** mode reads the plan limits of a Free, Pro or Max subscription (the 5-hour session and the weekly limits). Either way, the flyout adds an optional local analysis of the Claude Code sessions on this PC, and an **Insights** window takes that analysis further. A companion tray icon can show your session usage in the notification area.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | Compact text: today's spend in Admin API Key mode, or the session and weekly usage percentages in Claude.ai Account mode |
| Flyout | Today's spend, tokens and top model, a usage trend, model and workspace breakdowns and rate limits (Admin API Key mode), or plan usage limits and a usage history (Claude.ai Account mode), plus local Claude Code analysis in both modes |
| Extra window | **Insights**, a detailed analysis of local Claude Code usage with CSV, TSV and Markdown export |
| Tray icon | **Claude Session Usage** (Claude.ai Account mode) |
| Works well with | [LLM Chat](LLM-Chat), [GitHub Notifications](GitHub-Notifications), [Panel Flyouts](Panel-Flyouts) |

## Choosing a Mode

Pick the mode under **Authentication Mode** in the panel's settings in the [Bar Manager](Bar-Manager). The settings below the selector change with the mode.

| Mode | For | Shows |
|---|---|---|
| **Admin API Key** | Anthropic organisation accounts that use the API | API token usage and costs, per model and per workspace, and API rate limits |
| **Claude.ai Account** | Individual Free, Pro and Max subscribers | Plan usage limits: the current 5-hour session, the weekly limits and daily routine runs |

One account serves every Claude Analytics panel and tray icon in a profile. The panel whose settings you changed last sets that account.

## Setting Up Admin API Key Mode

This mode needs an Anthropic **Admin API key**, which starts with `sk-ant-admin`. A standard API key does not work.

1. Make sure that your Anthropic account is an organisation and that you have the admin role. Individual accounts cannot create Admin API keys. To create or join an organisation, go to **Settings → Organization** in the Anthropic Console.
2. In the Anthropic Console, go to **Settings → Admin Keys** and create a key. The Console shows the key only once, so copy it immediately.
3. In the Bar Manager, select the panel, choose **Admin API Key**, and paste the key into **Admin API Key**.
4. Select **Test API Key**. The message *Key verified — organization usage data retrieved successfully.* confirms that the key works.

The settings link to the Console pages and to the Admin API documentation. The **API Access Requirements** card under the settings repeats these requirements.

## Setting Up Claude.ai Account Mode

This mode reads the plan usage that claude.ai shows to you when you are signed in. It needs the Microsoft Edge WebView2 Runtime, because the sign-in and the usage reads run in an embedded Edge browser. The FluidBars installer installs the runtime when it is missing. See [Installation and System Requirements](Installation-and-System-Requirements).

1. In the Bar Manager, select the panel and choose **Claude.ai Account**.
2. Read the disclaimer. Claude.ai has no official API for plan usage, so this mode reads it through your signed-in session, and doing so may be against Anthropic's Terms of Service. To continue, select **I understand and accept sole responsibility for using this feature**.
3. Select **Sign in to Claude.ai**, and sign in to claude.ai in the window that opens.

FluidBars cannot see your user name, password, two-factor code or anything else you type into the sign-in window. It keeps only the session cookie that claude.ai sets after sign-in. The status line under the button shows when the session was saved. When claude.ai ends the session, the status changes to **Expired** and the button changes to **Sign in again**. **Sign out** clears the stored session.

If your claude.ai login belongs to more than one organisation, an **Organisation** selector appears in the flyout. Choose an organisation to see its limits.

## What It Shows

### Compact Panel

In **Admin API Key** mode, the panel shows today's API spend in US dollars, for example `$4.27`.

In **Claude.ai Account** mode, the panel shows the session and weekly usage percentages. The **Panel Text** settings can add the time until each limit resets, or show the time on its own. With the percentage and the reset time both on, the session reads `100% (3h 45m)`.

The panel shows `—` until it has data, and a short error message if a refresh fails.

### Flyout: Admin API Key Mode

- **Summary** — Today's spend, today's tokens (input, output and cache tokens combined) and the top model.
- **Usage Trend (30 days)** — Daily token and cost usage for the last 30 days.
- **Model Breakdown** — Tokens and cost per model. Use the **Today**, **7 days**, **30 days** and **Month** buttons to change the period. *Today* is the UTC day.
- **Workspaces** — Usage per Anthropic workspace for the current calendar month. This section appears only when your account has workspace data.
- **Rate Limits** — The remaining requests and tokens in the current rate-limit window, as Anthropic reported them at the last successful refresh.

### Flyout: Claude.ai Account Mode

- **Plan usage limits** — **Current session** (the 5-hour rolling window) with a ring and the time until it resets, then **Weekly (all models)**, and **Weekly (Opus only)** and **Weekly (Sonnet only)** where your plan has those separate limits.
- **Daily routine runs** — Claude Code routine runs today against your plan's daily limit.
- **Usage History** — A chart of your session usage over time.

When the 5-hour session resets, the panel plays a short ring-burst animation.

### Flyout: Local Claude Code Analysis

These cards appear in both modes. FluidBars builds them from the Claude Code session logs on this PC (under `%USERPROFILE%\.claude\projects`). Nothing is sent anywhere, and usage on other devices or on claude.ai is not included. A card is hidden when Claude Code has no recent sessions on this PC.

- **What's contributing?** — An approximate breakdown of your usage for the last 24 hours or the last 7 days: usage by model, the cache hit rate, the top projects, and the share of usage from skills (slash commands) and subagents.
- **Token usage over time** — Tokens per day for the last 7 or 30 days, with the total, daily average, busiest day, active days and an estimated cost.

Estimated costs use Anthropic's public list prices. They are an approximation, not a bill.

### Flyout Actions

- **Refresh** — Refresh the usage data now. FluidBars also refreshes in the background.
- **Insights** — Open the Insights window.
- **Account** — Open your claude.ai usage and plan settings in your browser.

When there is no key or no session yet, the flyout shows **Configure API Key** or **Open Settings**, which opens the panel's settings in the Bar Manager. After a failed refresh it shows **Retry**, and when the claude.ai session has expired it shows **Re-authenticate**.

## The Insights Window

Select **Insights** in the flyout to open **Claude Analytics — Insights**, a separate window that analyses the same local Claude Code sessions in more detail. It never contacts a server.

| Page | Contents |
|---|---|
| **Overview** | Total tokens, estimated cost, sessions, active days, cache hit rate and daily average, with daily tokens, the token composition (input, output, cache read and cache creation), the top projects and usage by model. |
| **Projects** | Usage for each Claude Code working folder. Expand a project in the tree to see its models and daily activity. Right-click a project to open its folder or copy its path or name. |
| **Models** | Tokens and estimated cost for each Claude model family. |
| **Daily timeline** | Tokens per day, with the busiest day marked. |
| **Skills & subagents** | The share of usage from each slash-command skill, and the number of runs of each subagent type. |

Choose a 7-day or 30-day window at the top of the window. **Rescan** reads the session logs again. The export buttons save the current report as a CSV, TSV or Markdown file. You can drag the edge of the navigation tree to resize it, and FluidBars remembers the width.

## The Claude Session Usage Tray Icon

**Claude Session Usage** shows your Claude.ai usage percentage as an icon in the Windows notification area. To add it, open the Bar Manager, right-click the **System Tray** group, and choose it from the menu.

The tray icon does not fetch data itself. It shows the data of the profile's Claude Analytics account, so add a Claude Analytics panel in **Claude.ai Account** mode and sign in first. Until then, the icon's tooltip asks you to sign in.

Right-click the icon to change the metric, to **Refresh now**, or to **Open Manager**. The tooltip always shows the reset time.

| Setting | Type | Default | Description |
|---|---|---|---|
| **Metric** | Choice | Session | The usage to show: **Session** (the 5-hour window), **Weekly** (all models) or **Weekly Opus**. You can also change it from the icon's right-click menu. |
| **Notify on Session Reset** | Boolean | On | Show a notification when the 5-hour session resets. |
| **When Fully Used (100%)** | Choice | Ring | What the icon shows when the metric reaches 100%: **ring** draws a countdown ring that empties as the reset approaches, **text** shows the time until the reset (for example `1:23`), and **percent** keeps showing the number. |

## Settings

All the panel's settings are in one **Plugin Settings** card in the Bar Manager.

| Setting | Mode | Default | Description |
|---|---|---|---|
| **Authentication Mode** | Both | Admin API Key | **Admin API Key** or **Claude.ai Account**. See [Choosing a Mode](#choosing-a-mode). |
| **Admin API Key** | Admin API Key | Empty | Your Anthropic Admin API key. **Test API Key** checks it. |
| **Sign in to Claude.ai** / **Sign out** | Claude.ai Account | Not signed in | Stores or clears your claude.ai session. Available after you accept the disclaimer. |
| **Polling Interval** | Admin API Key | 5–15 minutes | The minimum and maximum time between background refreshes. FluidBars picks a random time between them for each refresh, so the minimum and maximum must differ. The setting also shows in Claude.ai Account mode, but it has no effect there. |
| **Show "Daily routine runs"** | Claude.ai Account | On | Show the daily routine runs card in the flyout. |
| **Show "What's contributing?"** | Both | On | Show the local usage contributors card in the flyout. |
| **Show "Token usage over time"** | Both | On | Show the local per-day token chart in the flyout. |
| **Show "Usage history"** | Claude.ai Account | On | Show the session usage history chart in the flyout. |
| **Show session usage percentage** | Claude.ai Account | On | Show the 5-hour session usage percentage on the panel. |
| **Show session reset countdown** | Claude.ai Account | Off | Show the time until the 5-hour session resets on the panel. |
| **Show weekly (all models) usage percentage** | Claude.ai Account | On | Show the weekly usage percentage on the panel. |
| **Show weekly (all models) reset countdown** | Claude.ai Account | Off | Show the time until the weekly limit resets on the panel. |

A hidden flyout card is not built or refreshed, so it uses no resources.

In Claude.ai Account mode, FluidBars refreshes every 5 to 10 minutes, and more often in the last 15 minutes before the session resets, so that it shows the reset promptly. In both modes, FluidBars pauses background refreshes while your PC is locked or you have been idle for several minutes, and refreshes when you return. The flyout always refreshes when you open it.

## Data and Privacy

- **Admin API Key mode** sends requests to the Anthropic Admin API with your key. The key is saved with the panel's settings.
- **Claude.ai Account mode** reads your plan usage from claude.ai through a hidden embedded browser that uses your stored session. FluidBars encrypts the stored session for your Windows account.
- **Local Claude Code analysis** reads the Claude Code session logs on this PC and sends nothing.
- The account, the usage history (up to 90 days of API trend data and 30 days of Claude.ai snapshots) and the claude.ai session are kept under `%LOCALAPPDATA%\FluidBars\Profiles\{profileId}\ClaudeAnalytics\`.

See [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security).

## Tips

- If **Test API Key** reports that authentication failed, check that the key starts with `sk-ant-admin` and that it belongs to an organisation in which you have the admin role.
- If the flyout says that cost data is not available, the Admin API key cannot read billing data.
- The **Rate Limits** section stays empty until the panel has made a successful API call.
- If the Claude.ai sign-in window does not open, install the Microsoft Edge WebView2 Runtime. See [Installation and System Requirements](Installation-and-System-Requirements).
- The local analysis covers only this PC. Usage from Claude Code on another PC, or from claude.ai in a browser, counts towards your plan limits but does not appear in the local cards or the Insights window.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Installation and System Requirements](Installation-and-System-Requirements)
- [Panel Flyouts](Panel-Flyouts)
- [Bar Manager](Bar-Manager)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)
