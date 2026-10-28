# Data Storage, Privacy, and Security

FluidBars stores all application data locally under the user profile. No data is sent to remote servers unless a specific feature explicitly connects to an external service (e.g. Weather, Gmail, LLM Chat).

## Local Data Location

All FluidBars data is stored under:

```
%LOCALAPPDATA%\FluidBars\
```

### Directory Structure

| Path | Contents |
|---|---|
| `Profiles\` | Main configuration documents (one JSON file per profile). |
| `Profiles\Backups\{profileId}\` | Timestamped automatic backups of each profile, created before every save. |
| `Profiles\{profileId}\ClaudeAnalytics\` | The [Claude Analytics](Claude-Analytics) account, usage history and encrypted claude.ai session for a profile. |
| `Plugins\{pluginId}\` | Per-plugin data directories for plugins that need local storage (e.g. LLM conversation data, clipboard history). |
| `UiState\` | Transient UI state such as the Bar Manager tree expanded/collapsed state. |

### What Is Stored Locally

- **Profiles** — All bar configurations, panel settings, appearance profiles, and command bindings. Stored as JSON.
- **Automatic backups** — Timestamped copies of profiles, rotated based on the configured backup count (default: 3).
- **Plugin data** — Plugins that maintain local state (Clipboard History contents, LLM conversations and attachments, Notes content, etc.) store their data in per-plugin subdirectories.
- **UI state** — Minor UI preferences like which tree nodes are expanded in the Bar Manager.
- **Google OAuth registration** — If you use Google-enabled plugins (e.g. Gmail), the OAuth credentials file is stored locally. See [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins).
- **LLM data** — LLM Chat conversations, transcripts, attachments, and scheduled prompts are stored in the plugin data area. See [LLM Chat Setup and Storage](LLM-Chat-Setup-and-Storage).

## External Service Connections

Most plugins operate entirely locally with no network access. The following plugins connect to external services:

| Plugin | Service | What is sent |
|---|---|---|
| [Weather](Weather) | Open-Meteo | Latitude and longitude of your configured location. |
| [Gmail](Gmail) | Google API | OAuth-authenticated requests to retrieve email metadata. |
| [LLM Chat](LLM-Chat) | LLM providers | Prompts and attachments sent to the configured AI provider. |
| [Currency Exchange](Currency-Exchange) | Exchange rate API | Currency pair queries. |
| [Stock Ticker](Stock-Ticker) | Market data API | Ticker symbol queries. |
| [RSS Feeds](RSS-Feeds) | Feed servers | HTTP requests to configured RSS/Atom feed URLs. |
| [Claude Analytics](Claude-Analytics) | Anthropic Admin API or claude.ai | Admin API key requests for usage and cost reports, or plan-usage reads through your signed-in claude.ai session. Its local Claude Code analysis sends nothing. |

No telemetry, usage data, or analytics are collected by FluidBars itself.

## Security Principles

- **Credentials are protected and never exported** — A credential you type into a panel's settings, such as the Claude Analytics Admin API key or the GitHub personal access token, is stored encrypted for your Windows account, in the profile and in its backups alike. Pinned Clipboard History entries and the Agenda panel's ICS feed address are stored the same way. None of these is written into an exported bar, profile or settings file, so after an import you enter them again. Sign-in tokens for accounts such as Gmail, Outlook and OneDrive are kept outside the profile altogether. (From 0.40.0.)
- **Plugin search path safety** — Custom plugin search paths are validated to prevent path traversal. See [Custom Plugin Search Paths](Custom-Plugin-Search-Paths).
- **Local-first design** — All configuration and plugin data defaults to local storage. Features that need network access are opt-in and per-plugin.
- **Crash-safe writes** — Every file FluidBars and its plug-ins save, from profiles and window positions to feed lists, card states and sign-in tokens, is written to a temporary file, flushed to the disk, and only then renamed over the old file. A crash, a blue screen or a power cut leaves either the old version or the new one, never an empty or zero-filled file. FluidBars keeps no settings file open while it runs. (From 0.40.0.)
- **Automatic recovery** — If a profile file is corrupted, FluidBars automatically falls back to the most recent valid backup.
- **Files from another version are kept, never overwritten** — A configuration or window-state file written by a different version of FluidBars is renamed rather than replaced, and a notification names the file. See [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export).

## Privacy Considerations

- **All data stays local** unless you explicitly use a plugin that connects to an external service.
- **Weather** stores only your configured city name or postal code. Open-Meteo receives latitude/longitude, not your full address.
- **Gmail** uses OAuth authentication with Google. FluidBars stores only the OAuth token locally — it does not store your Google password.
- **LLM Chat** sends your prompts and attachments to the configured AI provider. Conversation data is stored locally. Review your provider's privacy policy for how they handle prompts.
- **Clipboard History** stores clipboard content locally. If you copy sensitive data, it will appear in the clipboard history until it is cleared or ages out. Content that the copying application marks as excluded is the exception: password managers mark a copied password so that clipboard history tools leave it alone, and Clipboard History honours those marks in the same way Windows' own clipboard history does. See [Clipboard History](Clipboard-History) for what is and is not covered.
- **Claude Analytics** stores only the claude.ai session cookie and the organisation and device identifiers claude.ai sets, encrypted for your Windows account. It never sees your claude.ai password or two-factor code. See [Claude Analytics](Claude-Analytics#data-and-privacy).
- **Privacy Indicators** reads Windows Capability Access Manager registry keys to detect camera, microphone, screen capture, and location usage. No data is sent externally.

## Tips

- To find your data folder, open File Explorer and navigate to `%LOCALAPPDATA%\FluidBars\`.
- To remove all FluidBars data from a machine, delete the `%LOCALAPPDATA%\FluidBars\` directory after closing the application.
- If you are using Google-enabled plugins, keep the OAuth credentials file secure. See [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins) for details.
- Review the configured backup count in [Settings](Settings-Reference) → Advanced. A higher count retains more recovery points but uses more disk space.

## Related Pages

- [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export)
- [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins)
- [LLM Chat Setup and Storage](LLM-Chat-Setup-and-Storage)
- [Settings Reference](Settings-Reference)
- [Privacy Indicators](Privacy-Indicators)