# Cloud Storage Quota

Cloud Storage Quota adds a cloud-capacity panel to FluidBars and now supports all three built-in provider targets: OneDrive, Google Drive, and Dropbox.

## At A Glance

| Detail | Value |
|---|---|
| Category | Network, cloud, and services |
| Panel size | Compact cloud icon with used-percentage summary or state label |
| Flyout | Collapsible accounts and status sections, per-provider usage bars, setup helpers, sign-in and sign-out actions, and provider links |
| Works well with | [Host Info](Host-Info), [Network Status](Network-Status), [System Monitor](System-Monitor), [Calendar and Date](Calendar-and-Date) |

## Current Provider Support

| Provider | Status | Notes |
|---|---|---|
| OneDrive | Available now | Uses Microsoft Graph `GET /me/drive` with device-code sign-in and local DPAPI-protected token storage. |
| Google Drive | Available now | Uses the shared Google OAuth registration and reads quota data from the Google Drive API. |
| Dropbox | Available now | Uses a local Dropbox app-registration file, browser-based PKCE sign-in, and DPAPI-protected refresh tokens. |

## What It Shows

The compact panel focuses on one provider at a time. By default it picks the most-full configured provider and shows the current used percentage. If the active provider still needs setup or sign-in, the compact panel switches to a clear state label instead of stale or misleading numbers.

The flyout is split into collapsible sections:

- **Accounts** — Shows each configured provider with usage summary, remaining space, optional usage bar, connection state, cached-data warnings, and action buttons.
- **Status** — Shows the configured provider list, refresh interval, last successful check, and Microsoft tenant details when OneDrive is enabled.

If quota usage crosses the warning or critical thresholds, the compact panel changes colour so near-full storage stands out immediately.

When a refresh fails after data was previously loaded, the provider card keeps the last successful quota snapshot and adds a cached-data warning instead of silently clearing the account.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Providers** | Text | `["onedrive"]` | JSON array of providers to show. Supported tokens are `onedrive`, `googledrive`, and `dropbox`. |
| **Refresh interval (minutes)** | Number | 60 | How often to refresh provider quota data. Range: 15–1440. |
| **Compact provider** | Choice | `mostFull` | Show the most-full provider, the first configured provider, or a specific provider on the compact panel. |
| **Warning threshold (%)** | Number | 85 | Switch the compact panel into warning styling at or above this usage level. |
| **Critical threshold (%)** | Number | 95 | Switch the compact panel into critical styling at or above this usage level. |
| **Show usage bar** | Boolean | On | Show a usage bar for each provider in the flyout. |
| **Unit style** | Choice | `auto` | Show storage units as auto, binary (`GiB`), or decimal (`GB`). |
| **Show provider status** | Boolean | On | Show provider state text such as normal, sign-in required, or cached data in the flyout. |
| **Microsoft Public Client ID** | Text | Empty | Public desktop client ID used for OneDrive device-code sign-in. |
| **Microsoft Tenant** | Text | `common` | Tenant for OneDrive sign-in. Use `common`, `consumers`, or a specific tenant ID. |

## Provider Setup

### OneDrive

1. Register or reuse a Microsoft Entra app registration that can act as a public desktop client.
2. Add the delegated Microsoft Graph permission `Files.Read`.
3. Enable **Allow public client flows** under the app's authentication settings.
4. Add the panel, paste the client ID into **Microsoft Public Client ID**, and keep **Microsoft Tenant** as `common` unless you need a more specific tenant.
5. Open the flyout and select **Sign in**, then complete the device-code prompt in your browser.

FluidBars stores OneDrive tokens in `%LOCALAPPDATA%\FluidBars\CloudStorage\...` and protects them with DPAPI for the current Windows user.

### Google Drive

Google Drive uses the shared Google setup described in [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins).

1. Enable **Google Drive API** in your Google Cloud project.
2. Add `https://www.googleapis.com/auth/drive.metadata.readonly` to the consent screen scopes.
3. Make sure `%LOCALAPPDATA%\FluidBars\Auth\google-oauth.json` exists with your shared Google desktop client credentials.
4. Add `googledrive` to the panel's **Providers** setting.
5. Open the flyout and select **Sign in** on the Google Drive provider card.

Google Drive shares the same Google account and token cache used by [Gmail](Gmail) and Agenda in [Calendar and Date](Calendar-and-Date).

### Dropbox

Dropbox uses a local app-registration file so the panel can keep its shipped settings schema unchanged.

Create the file:

- `%LOCALAPPDATA%\FluidBars\Auth\dropbox-oauth.json`

Expected format:

```json
{
	"app_key": "YOUR_DROPBOX_APP_KEY"
}
```

Then:

1. Create or reuse a Dropbox scoped app in the Dropbox App Console.
2. Enable the `account_info.read` permission.
3. Make sure offline refresh tokens are enabled for the app.
4. Add `dropbox` to the panel's **Providers** setting.
5. Open the flyout and select **Sign in** on the Dropbox provider card.
6. Approve access in the browser and paste the returned authorization code back into FluidBars.

Dropbox refresh tokens are stored under `%LOCALAPPDATA%\FluidBars\CloudStorage\...` and protected with DPAPI for the current Windows user.

## Tips

- Use `mostFull` for the compact panel when you want the most constrained account to stay visible automatically.
- If you only care about one provider and want the shortest compact text, configure a single provider and select it explicitly as the compact provider.
- Google Drive sign-out also signs out the shared Google account used by [Gmail](Gmail) and Agenda in [Calendar and Date](Calendar-and-Date).
- For Google Drive, a temporary Google outage or rate limit does not ask you to sign in again. The provider card keeps its last snapshot with a warning, or shows **Unavailable** if nothing is cached yet, and asks for a new sign-in only when Google has refused the saved sign-in.
- The panel keeps the last good snapshot when a provider refresh fails, so cached-data warnings are usually more useful than removing the provider and re-adding it.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins)
- [Network Status](Network-Status)
- [Host Info](Host-Info)
- [System Monitor](System-Monitor)