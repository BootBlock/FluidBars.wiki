# Settings Reference

The Settings window controls application-wide behaviour that applies across your entire FluidBars session. Open it from the system tray icon (right-click → **Settings**) or using a configured keyboard shortcut.

The Settings window has a left-side navigation with these sections:

- Startup
- Interface
- Profiles
- Automation
- Plugins
- Shortcuts
- Advanced
- LLM
- Debugging

## Startup

| Setting | Type | Default | Description |
|---|---|---|---|
| Start with Windows | Boolean | `false` | Register FluidBars to launch automatically when you sign in to Windows. Toggling this writes (or removes) a per-user entry at `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\FluidBars` that points at the current executable. No elevation is required and no system-wide changes are made; another user account on the same machine is unaffected. FluidBars also re-syncs this entry on every launch, so if the setting is on but the entry was removed externally it is restored automatically. |
| Show Tray Icon | Boolean | `true` | Show the FluidBars icon in the system notification area (tray). The tray icon provides access to the Bar Manager, Settings, and Exit. |
| Minimise to Tray | Boolean | `true` | When closing the main window, minimise to the tray instead of exiting. |
| Confirm on Exit | Boolean | `false` | Show a confirmation dialogue before exiting FluidBars. Useful if you do not want to accidentally close it. |

## Interface

| Setting | Type | Default | Description |
|---|---|---|---|
| Application Theme | Choice | `System` | The theme for the Settings window and Bar Manager UI. Options: **System** (follow Windows), **Light**, **Dark**. This does not affect individual bar themes — those are configured per-bar in the [Bar Manager](Bar-Manager). |
| Edge-Dock Snap | Boolean | `true` | When enabled, dragging an unlocked floating bar near a monitor edge snaps it to that edge and converts it to a docked bar with the correct orientation. Snap is evaluated only when you release the bar, not while you are still dragging. |
| Edge-Dock Snap Tolerance | Number (px) | `20` | How close (in pixels) the bar must be to a monitor's work-area edge before it snaps on release. Clamped to `0`–`200`. |
| Hold the Control key to enable panel dragging within a Bar | Boolean | `true` | While the Bar Manager is closed, a panel moves along its bar only when you hold **Ctrl** as you start the drag. Turn it off to drag panels freely. While the Bar Manager is open, panels can always be dragged. See [Moving Panels on the Bar](Panels-Layout-and-Alignment#moving-panels-on-the-bar). |

> Hold **Shift** while dropping a bar to temporarily disable edge-dock snap, even when the feature is turned on.

## Profiles

The Profiles section manages saved FluidBars layouts inside the current host configuration document.

| Action | Description |
|---|---|
| Saved Profiles | Shows the saved layouts currently available in the active configuration document. The currently effective profile is marked in the list. |
| New Blank | Create a new empty saved layout. |
| Duplicate | Create a copy of the selected saved layout. |
| Rename | Rename the selected saved layout. |
| Activate | Make the selected saved layout the manual default profile. |
| Delete | Remove the selected saved layout. At least one saved layout must remain. |

Profile activation updates the running bar set in place where possible, so switching profiles does not require an app restart.

## Automation

The Automation section adds deterministic profile and bar rules on top of the manually selected default profile.

### Rule Behaviour

- Rules are evaluated top to bottom.
- The first matching **Activate profile** rule selects the effective runtime profile.
- After the effective profile is chosen, the first matching **Set bar enabled** rule for each bar wins.
- Automation does not overwrite the saved manual active-profile choice. It applies a runtime effective-profile overlay instead.

### Available Conditions

- Foreground app process name and optional window-title text match.
- Power source match: AC power or battery.
- Minimum monitor count.
- Time window with optional day-of-week selection.

### Available Actions

| Action | Description |
|---|---|
| Activate profile | Switch the effective runtime profile when the rule matches. |
| Set bar enabled | Enable or disable a specific bar in the effective runtime profile while the rule matches. |

### Automation Controls

| Control | Description |
|---|---|
| Enable Automation Rules | Globally turns rule evaluation on or off. |
| Current Context | Shows the manual default profile, effective runtime profile, current evaluation summary, and last evaluation time. |
| Rules List | Displays saved rules in precedence order. |
| Move Up / Move Down | Reorder rules to control precedence. |
| Apply Rule | Apply the current editor state to the selected rule. |
| Save Automation | Persist the current automation configuration. |
| Reset Editor | Clear the editor back to the selected rule or default state. |

## Plugins

The Plugins section projects the live runtime plugin catalogue instead of a separate manual plugin state list.

| Control | Description |
|---|---|
| Install Folder | Copy a local plugin package folder into FluidBars managed installed-plugin storage. |
| Install Package | Install a local `.zip` plugin package into FluidBars managed installed-plugin storage. |
| Reload | Re-run plugin discovery across bundled, installed, and configured custom search roots. |
| Plugin List | Shows discovered packages, blocked packages, and other plugin-catalogue entries from the live runtime view. |
| Open Location | Open the selected plugin package location in File Explorer. |
| Support | Open the selected plugin's support link when the manifest exposes one. |
| Source | Open the selected plugin's source link when the manifest exposes one. |
| Remove Installed Copy | Remove a plugin package that was installed into host-managed local storage. Bundled plugins cannot be removed from here. |

The plugin details area also shows discovery state, execution mode, install kind, manifest path, package root, and any compatibility or packaging diagnostic surfaced by the runtime catalogue.

## Shortcuts

Global keyboard shortcuts that work from any application while FluidBars is running. Enter each shortcut as a modifier+key combination (e.g. `Ctrl+Shift+B`).

| Setting | Type | Default | Description |
|---|---|---|---|
| Toggle Bars | Hotkey | *(none)* | Show or hide all bars. |
| Open Bar Manager | Hotkey | *(none)* | Open the [Bar Manager](Bar-Manager) window. |
| Open Settings | Hotkey | *(none)* | Open this Settings window. |
| Open Plugin Hub | Hotkey | `Ctrl+Shift+M` | Open the [Plugin Hub](Plugin-Hub) window. |

Supported modifiers: `Ctrl` (or `Control`), `Alt`, `Shift`, `Win`. Hotkeys are registered with the operating system using `RegisterHotKey` and apply globally — they work even when another application has focus.

If a shortcut conflicts with another application's hotkey, the registration may fail silently. Try a different combination if the shortcut does not work.

Because a global shortcut takes its key from every other application, a shortcut field shows a warning when you bind a combination that other applications use for an everyday command, such as `Ctrl+X` (Cut), `Ctrl+C` (Copy), `Ctrl+V` (Paste), `Ctrl+Z` (Undo), `Ctrl+A` (Select all), `Ctrl+S` (Save), `F5` (Refresh) and the common tab and text-navigation keys. FluidBars still accepts the binding, but while FluidBars runs those applications cannot receive it. The same warning appears in every shortcut field, including command bindings, desktop surface toggles and plugin hotkeys.

## Advanced

| Setting | Type | Default | Description |
|---|---|---|---|
| Check for Updates | Boolean | `true` | Enable automatic release checks. The same card also shows the current version, last check result, and manual **Check now** action. When an update is found, **Download & install** downloads, verifies and installs it, then restarts FluidBars. See [Upgrading](Installation-and-System-Requirements#upgrading). |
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