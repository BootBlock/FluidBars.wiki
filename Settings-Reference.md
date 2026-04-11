# Settings Reference

The Settings window controls application-wide behaviour that applies across your entire FluidBars session. Open it from the system tray icon (right-click → **Settings**) or using a configured keyboard shortcut.

The Settings window has a left-side navigation with six sections.

## Startup

| Setting | Type | Default | Description |
|---|---|---|---|
| Start with Windows | Boolean | `false` | Register FluidBars to launch automatically when you sign in to Windows. |
| Show Tray Icon | Boolean | `true` | Show the FluidBars icon in the system notification area (tray). The tray icon provides access to the Bar Manager, Settings, and Exit. |
| Minimise to Tray | Boolean | `true` | When closing the main window, minimise to the tray instead of exiting. |
| Confirm on Exit | Boolean | `false` | Show a confirmation dialogue before exiting FluidBars. Useful if you do not want to accidentally close it. |

## Interface

| Setting | Type | Default | Description |
|---|---|---|---|
| Application Theme | Choice | `System` | The theme for the Settings window and Bar Manager UI. Options: **System** (follow Windows), **Light**, **Dark**. This does not affect individual bar themes — those are configured per-bar in the [Bar Manager](Bar-Manager). |

## Shortcuts

Global keyboard shortcuts that work from any application while FluidBars is running. Enter each shortcut as a modifier+key combination (e.g. `Ctrl+Shift+B`).

| Setting | Type | Default | Description |
|---|---|---|---|
| Toggle Bars | Hotkey | *(none)* | Show or hide all bars. |
| Open Bar Manager | Hotkey | *(none)* | Open the [Bar Manager](Bar-Manager) window. |
| Open Settings | Hotkey | *(none)* | Open this Settings window. |

Supported modifiers: `Ctrl` (or `Control`), `Alt`, `Shift`, `Win`. Hotkeys are registered with the operating system using `RegisterHotKey` and apply globally — they work even when another application has focus.

If a shortcut conflicts with another application's hotkey, the registration may fail silently. Try a different combination if the shortcut does not work.

## Advanced

| Setting | Type | Default | Description |
|---|---|---|---|
| Check for Updates | Boolean | `true` | Periodically check whether a newer version of FluidBars is available. |
| Configuration Backup Count | Number | `3` | Number of automatic profile backups to retain. Range: 0–50. FluidBars creates a timestamped backup before every save. Older backups beyond this count are automatically deleted. See [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export). |
| Plugin Search Paths | Multi-line text | *(empty)* | Additional directories where FluidBars should look for plugins, one path per line. See [Custom Plugin Search Paths](Custom-Plugin-Search-Paths). |

## LLM

The LLM section manages provider accounts and policies for the [LLM Chat](LLM-Chat) plugin. It is organised into collapsible cards:

### Policy

| Setting | Description |
|---|---|
| Cloud Policy Mode | Controls whether LLM requests can use cloud-hosted providers. |
| Persistence Mode | Whether conversations are persisted to disk or kept in memory only. |
| Response Render Mode | How responses are displayed (e.g. rendered markdown vs. plain text). |
| Preload Providers | Pre-fetch provider catalogues at startup for faster model discovery. |
| Allow Copied Attachments | Allow attachments to be copied into the conversation workspace. |
| Allow Linked Attachments | Allow attachments to be linked from their original file path. |

### Account Management

- **Add account** — Register a new LLM provider account (supports Google, Azure, and other providers).
- **Edit account** — Change account details or credentials.
- **Remove account** — Delete an account and its associated data.
- **Sign in / Sign out** — Authenticate with provider-specific flows.
- **Model listing** — Browse available models for the selected account, with a refresh button to re-fetch the catalogue.

Accounts configured here are shared across all LLM Chat panel instances. Individual panels select which account and model to use.

## Debugging

| Setting | Type | Default | Description |
|---|---|---|---|
| Enable Instrumentation | Boolean | `false` | Enable runtime instrumentation for performance and diagnostic data collection. |
| Enable Diagnostic Logging | Boolean | `false` | Enable detailed diagnostic logging. |
| Log to Debug Output | Boolean | `true` | Write log entries to the Visual Studio debug output window (useful for developers). |
| Log to File | Boolean | `false` | Write log entries to a file on disk. |
| Diagnostic Log File Path | Text | *(default location)* | Custom file path for the diagnostic log. Leave blank to use the default location. |

### Command-Line Overrides

Instrumentation and logging can also be controlled via command-line arguments when launching FluidBars:

| Argument | Effect |
|---|---|
| `--enable-instrumentation` | Enable instrumentation for this session. |
| `--disable-instrumentation` | Disable instrumentation for this session. |
| `--enable-logging` | Enable diagnostic logging for this session. |
| `--disable-logging` | Disable diagnostic logging for this session. |

Command-line overrides take precedence for the current session and are shown as notices in the Debugging settings panel so you know a session override is active.

### Per-Profile Diagnostics

In addition to the application-level debugging settings, each profile has its own diagnostics configuration:

| Setting | Type | Default | Description |
|---|---|---|---|
| Retention Days | Number | `7` | How many days of diagnostic data to retain. |
| Enable Local Crash Dumps | Boolean | `false` | Capture local crash dump files when unhandled errors occur. |
| Repeated Fault Threshold | Number | `3` | Number of repeated faults before a panel is automatically suspended. |
| Expose Per-Panel Metrics | Boolean | `true` | Collect and expose activation, fault, and state change metrics per panel. |

## Related Pages

- [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export)
- [Custom Plugin Search Paths](Custom-Plugin-Search-Paths)
- [Troubleshooting](Troubleshooting)
- [Bar Manager](Bar-Manager)
- [LLM Chat](LLM-Chat)