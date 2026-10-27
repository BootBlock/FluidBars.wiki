# Installation and System Requirements

## System Requirements

| Requirement | Detail |
|---|---|
| Operating system | Windows 10 version 1809 (build 17763) or later |
| Architecture | x64 |
| Multi-monitor | Fully supported, including mixed-DPI setups |
| Virtual desktops | Supported — bars can respond to virtual desktop changes |
| Hot-plug monitors | FluidBars adjusts at runtime when monitors are connected or disconnected |

FluidBars is a self-contained application. It does not require a separate .NET runtime installation.

## Installation

FluidBars is distributed as an installer, `FluidBars-Setup-<version>.exe`, attached to each [release](https://github.com/BootBlock/FluidBars/releases). To install:

1. Download the installer from the latest release and run it.
2. Choose whether to install for your account only (no administrator rights needed) or for every account on the PC (Windows asks for administrator approval).
3. Accept the licence agreement, choose a folder and optional shortcuts, and finish. The last page offers to launch FluidBars.

If the Microsoft Edge WebView2 Runtime is missing, the installer downloads and installs it. Only the Claude.ai sign-in of the [Claude Analytics](Claude-Analytics#setting-up-claudeai-account-mode) plugin needs it, so FluidBars still installs if that step fails, and the installer says how to add the runtime later.

### Upgrading

Run a newer installer over the installed version. It reuses the same folder, install type and shortcuts, closes FluidBars if it is running, and removes the files of the earlier version before it installs the new ones, so nothing a newer version no longer ships is left behind. Your settings, profiles and plugin data are kept.

FluidBars can also update itself. When **Check for Updates** is on in [Settings](Settings-Reference) → Advanced, it checks for a new release at startup, and the **Check now** button checks at any time. Choose **Download & install** in the window that announces the update: FluidBars downloads the installer, checks it against the checksum published with the release (and, for a signed build, checks that the same publisher signed it), closes, installs the update with a progress window, and starts again.

If you run an installer that is older than the installed version, it asks before it replaces the newer version.

### Uninstalling

Uninstall FluidBars from **Settings → Apps → Installed apps** in Windows, or from its Start menu folder. The uninstaller asks whether to remove your personal data as well: your settings, profiles, plugin state and sign-in data in `%LOCALAPPDATA%\FluidBars`. Leave the box clear to keep them for a later reinstall.

### Optional: Start with Windows

To have FluidBars launch automatically when you sign in, enable **Start with Windows** in [Settings](Settings-Reference) → Startup. This registers a startup entry so FluidBars launches on each sign-in.

### System Tray

By default, FluidBars places an icon in the system notification area (tray). Right-click the tray icon to access:

- **Manage Bars** — Opens the [Bar Manager](Bar-Manager).
- **Settings** — Opens the [Settings](Settings-Reference) window.
- **Exit** — Closes FluidBars (with optional confirmation if enabled in settings).

Left-clicking the tray icon activates all bars.

## Before You Start Customising

Before diving into configuration, consider the following:

- **Monitor layout** — Decide which monitors and screen edges you want to use. A top-edge bar on your primary monitor is the most common starting point, but any edge of any monitor works.
- **Docked vs. floating** — Docked bars attach to a screen edge and optionally reserve screen space (like the Windows taskbar). Floating bars can sit anywhere. See [Docking, Floating, and Auto-Hide](Docking-Floating-and-Auto-Hide) for guidance.
- **Start small** — Begin with a small number of plugins so layout and sizing are easy to tune. You can always add more once the basics feel right.
- **Save early** — Save a known-good profile before making large experiments. FluidBars keeps automatic backups, but an explicit export gives you a clean snapshot to return to.

## Plugin Prerequisites

Most built-in plugins work out of the box. A few require additional setup:

| Plugin | Prerequisite |
|---|---|
| [Gmail](Gmail) | Google OAuth credentials file. See [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins). |
| [LLM Chat](LLM-Chat) | An LLM provider account configured in Settings. See [LLM Chat Setup and Storage](LLM-Chat-Setup-and-Storage). |
| [Brightness](Brightness) | A display that supports DDC/CI brightness control. |
| [Weather](Weather) | A configured location (city or postal code). |
| [Currency Exchange](Currency-Exchange) | Internet access for exchange rate data. |
| [Stock Ticker](Stock-Ticker) | Internet access for market data. |
| [RSS Feeds](RSS-Feeds) | Internet access and at least one feed URL configured. |

## Related Pages

- [Getting Started](Getting-Started)
- [Create Your First Bar](Create-Your-First-Bar)
- [Settings Reference](Settings-Reference)
- [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export)