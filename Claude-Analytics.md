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

FluidBars cannot see your user name, password, two-factor code or anything else you type into the sign-in window. It keeps only the session cookie and the organisation and device identifiers that claude.ai sets after sign-in. The status line under the button shows when the session was saved. When claude.ai ends the session, the status says *Session expired — sign in again to refresh* and the button changes to **Sign in again**. **Sign out** clears the stored session.

If your claude.ai login belongs to more than one organisation, an **Organisation** selector appears in the flyout. Choose an organisation to see its limits.

## What It Shows

### Compact Panel

In **Admin API Key** mode, the panel shows today's API spend in US dollars, for example `$4.27`. Settings can add today's tokens, the top model and the percentage of your monthly budget, separated by ` · `. When the budget percentage is on, the text turns amber at 75% of the budget and red at 90%.

In **Claude.ai Account** mode, the panel shows the session and weekly usage percentages, and the weekly Opus percentage when your plan has that limit. With **Show Extra Usage & Credits** on, it also shows your extra usage or prepaid balance. The **Panel Text** settings can add the time until each limit resets, or show the time on its own. With the percentage and the reset time both on, the session reads `100% (3h 45m)`.

The panel shows `—` until it has data, and a short error message if a refresh fails.

### Flyout: Admin API Key Mode

- **Summary** — Today's spend, today's tokens (input, output and cache tokens combined) and the top model. When you set a monthly budget, a ring shows this month's spend against the budget instead of today's spend. The ring turns amber at 75% and red at 90%.
- **Usage Trend (30 days)** — Daily token and cost usage for the last 30 days, as a sparkline or a bar chart.
- **Model Breakdown** — Tokens and cost per model. Use the **Today**, **7 days**, **30 days** and **Month** buttons to change the period. *Today* is the UTC day.
- **Workspaces** — Usage per Anthropic workspace for the current calendar month. This section appears only when your account has workspace data.
- **Rate Limits** — The remaining requests and tokens in the current rate-limit window, as Anthropic reported them at the last successful refresh.

### Flyout: Claude.ai Account Mode

- **Plan usage limits** — **Current session** (the 5-hour rolling window) with a ring and the time until it resets, then **Weekly (all models)**, and **Weekly (Opus only)** and **Weekly (Sonnet only)** where your plan has those separate limits.
- **Daily routine runs** — Claude Code routine runs today against your plan's daily limit.
- **Extra Usage** — Extra-usage spend against your monthly extra-usage cap, and any prepaid credit balance. Shown when **Show Extra Usage & Credits** is on.
- **Usage History** — A chart of your session usage, one value per day, in the **Chart Style** you choose. It appears once FluidBars has at least two days of history.

When the 5-hour session resets, the panel plays a short ring-burst animation, unless **Session Reset Effect** is off.

### Flyout: Local Claude Code Analysis

These cards appear in both modes. FluidBars builds them from the Claude Code session logs on this PC (under `%USERPROFILE%\.claude\projects`). Nothing is sent anywhere, and usage on other devices or on claude.ai is not included. The cards are hidden when Claude Code has never run on this PC.

- **What's contributing?** — An approximate breakdown of your usage for the last 24 hours or the last 7 days: usage by model, the cache hit rate, the top projects, and the share of usage from skills (slash commands) and subagents.
- **Token usage over time** — Tokens per day for the last 7 or 30 days, with the total, daily average, busiest day, active days and an estimated cost.

Estimated costs use Anthropic's public list prices. They are an approximation, not a bill.

### Flyout Actions

- **Refresh** — Refresh the usage data now. FluidBars also refreshes in the background.
- **Insights** — Open the Insights window.
- **Account** — Open your claude.ai usage and plan settings in your browser.

With no Admin API key, the flyout asks you to enter one in the settings. With no claude.ai session, it shows **Open Settings**. After a failed refresh it shows **Retry**, together with **Configure API Key** when the key was rejected. When the claude.ai session has expired, it shows **Re-authenticate**. These buttons open the panel's settings in the Bar Manager.

## The Insights Window

Select **Insights** in the flyout to open **Claude Analytics — Insights**, a separate window that analyses the same local Claude Code sessions in more detail. It never contacts a server.

| Page | Contents |
|---|---|
| **Overview** | Total tokens, estimated cost, sessions, active days, cache hit rate and daily average, with daily tokens, the token composition (input, output, cache read and cache creation), the top projects and usage by model. |
| **Projects** | Usage for each Claude Code working folder. Select a project under **Projects** in the navigation tree to see its daily tokens and models. Right-click a project to open its folder or copy its path or name. |
| **Models** | Tokens and estimated cost for each Claude model family. |
| **Daily timeline** | Tokens per day, with the busiest day marked. |
| **Skills & subagents** | The share of usage from each slash-command skill, and the number of runs of each subagent type. |

Choose a 7-day or 30-day window at the top of the window. **Rescan** reads the session logs again. The export buttons save the current report as a CSV, TSV or Markdown file. You can drag the edge of the navigation tree to resize it, and FluidBars remembers the width.

## The Claude Session Usage Tray Icon

**Claude Session Usage** shows your Claude.ai usage percentage as an icon in the Windows notification area. To add it, open the Bar Manager, right-click the **System Tray** group (or select its **＋ Add tray icon** tile), and choose it under **Information**.

The tray icon does not fetch data itself. It shows the data of the profile's Claude Analytics account, so add a Claude Analytics panel in **Claude.ai Account** mode and sign in first. Until then, the icon's tooltip asks you to sign in.

Click the icon to refresh it, and double-click it to open the Bar Manager. Right-click it to choose a metric under **Show metric**, to **Refresh now**, or to **Open Manager**. Once data arrives, the tooltip shows the percentage used and when the limit resets.

| Setting | Type | Default | Description |
|---|---|---|---|
| **Metric** | Choice | Session | The usage to show: **Session** (the 5-hour window), **Weekly** (all models) or **Weekly Opus**. You can also change it from the icon's right-click menu. |
| **Notify on Session Reset** | Boolean | On | Show a notification when the 5-hour session resets. |
| **When Fully Used (100%)** | Choice | Ring | What the icon shows when the metric reaches 100%: **ring** draws a countdown ring that empties as the reset approaches, **text** shows the time until the reset (for example `1:23`), and **percent** keeps showing the number. |

## Settings

The panel's settings are in the **Plugin Settings** card in the Bar Manager. The card shows different settings for each mode.

### Admin API Key Mode

| Setting | Type | Default | Description |
|---|---|---|---|
| **Admin API Key** | Masked text | Empty | Your Anthropic Admin API key, stored encrypted. **Test API Key** checks it. Leave it empty to keep the panel inactive. |
| **Refresh Interval (minutes)** | Number | 0 | How often to refresh. 0 chooses an automatic interval for the mode. A value from 5 to 60 sets your own interval, and FluidBars varies each refresh slightly around it. This setting applies in both modes and, when it is above 0, replaces the **Polling Interval** range. |
| **Show Today's Spend** | Boolean | On | Show today's API cost on the panel. |
| **Show Today's Tokens** | Boolean | Off | Show today's total tokens on the panel. |
| **Show Top Model** | Boolean | Off | Show today's most-used model on the panel. |
| **Show Budget %** | Boolean | Off | Show this month's spend as a percentage of the monthly budget on the panel. Needs **Monthly Budget (USD)**. |
| **Monthly Budget (USD)** | Number | 0 | Your monthly spending limit. 0 turns budget tracking off. |
| **Chart Style** | Choice | sparkline | The style of the **Usage Trend** chart (Admin API Key mode) and the **Usage History** chart (Claude.ai Account mode): **sparkline** or **bar**. |
| **Default Date Range** | Choice | today | The period the model breakdown shows first: **today**, **sevenDays**, **thirtyDays** or **thisMonth**. You can also change it in the flyout. |
| **Pause While Away** | Boolean | On | Pause background refreshes while your PC is locked or you have been idle for several minutes, and refresh as soon as you return. Applies in both modes. |
| **Show Extra Usage & Credits** | Boolean | Off | Show extra-usage spend and the prepaid credit balance on the panel and in the flyout. Claude.ai Account mode only. |
| **Session Reset Effect** | Boolean | On | Play the ring-burst animation when the 5-hour session resets. Claude.ai Account mode only. |

**Refresh Interval**, **Chart Style**, **Pause While Away**, **Show Extra Usage & Credits** and **Session Reset Effect** also affect Claude.ai Account mode, but the card shows them only while **Admin API Key** is selected. To change one for Claude.ai Account mode, select **Admin API Key**, change the setting, and select **Claude.ai Account** again. Your claude.ai session is kept.

### Claude.ai Account Mode

| Setting | Type | Default | Description |
|---|---|---|---|
| **Sign in to Claude.ai** / **Sign out** | Button | Not signed in | Store or clear your claude.ai session. Available after you accept the disclaimer. |

### Both Modes

| Setting | Type | Default | Description |
|---|---|---|---|
| **Authentication Mode** | Choice | Admin API Key | **Admin API Key** or **Claude.ai Account**. See [Choosing a Mode](#choosing-a-mode). |
| **Polling Interval** | Number range | 5–15 minutes | The minimum and maximum time between background refreshes in Admin API Key mode. FluidBars picks a random time between them for each refresh, so they must differ. The range shows in Claude.ai Account mode too, but it has no effect there. |
| **Show "Daily routine runs"** | Boolean | On | Show the daily routine runs card in the flyout. Claude.ai Account mode only. |
| **Show "What's contributing?"** | Boolean | On | Show the local usage contributors card in the flyout. |
| **Show "Token usage over time"** | Boolean | On | Show the local per-day token chart in the flyout. |
| **Show "Usage history"** | Boolean | On | Show the session usage history chart in the flyout. Claude.ai Account mode only. |
| **Show session usage percentage** | Boolean | On | Show the 5-hour session usage percentage on the panel. Claude.ai Account mode only. |
| **Show session reset countdown** | Boolean | Off | Show the time until the 5-hour session resets on the panel. Claude.ai Account mode only. |
| **Show weekly (all models) usage percentage** | Boolean | On | Show the weekly usage percentage on the panel. Claude.ai Account mode only. |
| **Show weekly (all models) reset countdown** | Boolean | Off | Show the time until the weekly limit resets on the panel. Claude.ai Account mode only. |

A hidden flyout card is not built or refreshed, so it uses no resources.

### Refresh Timing

When **Refresh Interval** is 0, Admin API Key mode refreshes at a random time within the **Polling Interval** range, and Claude.ai Account mode refreshes every 5 to 10 minutes. In the last 15 minutes before the session resets, Claude.ai Account mode refreshes more often, so that it shows the reset promptly. Opening the flyout refreshes data that is more than five minutes old.

## Data and Privacy

- **Admin API Key mode** sends requests to the Anthropic Admin API with your key. FluidBars encrypts the key for your Windows account, both in the profile with the panel's settings and in the `account.json` file of the Claude Analytics folder, and leaves it out of every exported file. A key that an earlier version stored unencrypted is encrypted the first time 0.40.0 starts. (From 0.40.0.)
- **Claude.ai Account mode** reads your plan usage from claude.ai through a hidden embedded browser that uses your stored session. FluidBars encrypts the stored session for your Windows account.
- **Local Claude Code analysis** reads the Claude Code session logs on this PC and sends nothing.
- The account, the usage history (up to 90 days of API trend data and 30 days of Claude.ai snapshots) and the claude.ai session are kept under `%LOCALAPPDATA%\FluidBars\Profiles\{profileId}\ClaudeAnalytics\`.

See [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security).

## Tips

- If **Test API Key** reports that authentication failed, check that the key starts with `sk-ant-admin` and that it belongs to an organisation in which you have the admin role.
- If **Today's spend** shows `—` in the flyout, hover over it. When the tooltip says that cost data is not available, the Admin API key cannot read billing data.
- The **Rate Limits** section stays empty until the panel has made a successful API call.
- If the Claude.ai sign-in window does not open, install the Microsoft Edge WebView2 Runtime. See [Installation and System Requirements](Installation-and-System-Requirements).
- The local analysis covers only this PC. Usage from Claude Code on another PC, or from claude.ai in a browser, counts towards your plan limits but does not appear in the local cards or the Insights window.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Installation and System Requirements](Installation-and-System-Requirements)
- [Panel Flyouts](Panel-Flyouts)
- [Bar Manager](Bar-Manager)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)
