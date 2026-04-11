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

FluidBars is distributed as a self-contained build. To install:

1. Extract the distribution archive to a folder of your choice.
2. Run `FluidBars.App.exe` from the extracted folder.

There is no traditional installer — the application runs directly from the extracted directory.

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