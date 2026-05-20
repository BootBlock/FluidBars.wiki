# Getting Started

FluidBars lets you place one or more configurable bars on any edge of any monitor, or keep them floating anywhere on the desktop. Each bar holds a selection of plugins — small, focused panels that display information, provide controls, or launch actions.

## First Launch

> **New here?** On first launch FluidBars opens the [Setup Wizard](Setup-Wizard) automatically — a 7-step guided walkthrough that handles theming, bar creation, and recommended plug-ins. The steps below describe the equivalent manual flow if you prefer to set everything up yourself, or if you skipped the wizard.

When you start FluidBars for the first time:

1. **Start FluidBars** — Run `FluidBars.App.exe`. A system tray icon appears.
2. **Open the Bar Manager** — Right-click the tray icon and choose **Manage Bars**, or use the keyboard shortcut if one is configured. The Bar Manager is where you create and edit all bars and their plugins.
3. **Create your first bar** — Click the **Add bar** button in the Bar Manager toolbar. A new floating bar is created with a default name.
4. **Choose the target monitor** — In the bar's **Layout** settings, select the monitor you want the bar to appear on. The default is the primary display.
5. **Choose docked or floating** — Set the dock mode to **Docked** (attached to a screen edge) or **Floating** (positioned freely). If docked, choose the edge: Top, Bottom, Left, or Right.
6. **Add plugins** — Expand the bar's **Panels** section and add a few plugins that match the purpose of the bar. Start small — you can always add more later.
7. **Adjust appearance** — Customise the bar's theme, background, transparency, and borders under the **Appearance** settings.
8. **Configure auto-hide** (optional) — If you want the bar to stay hidden until you hover near its edge, enable auto-hide in the Appearance → Behaviour settings.
9. **Bars are auto-saved** — Changes in the Bar Manager are auto-saved after a short debounce. There is no separate "Save" step required.

## Recommended First Plugins

These plugins work well as a starting set and give you a good feel for how bars and panels behave:

| Plugin | Why |
|---|---|
| [Clock](Clock) | Always-useful time display with customisable formats. |
| [Calendar and Date](Calendar-and-Date) | Current date, month-grid calendar flyout, and an optional Agenda panel for upcoming events. |
| [Quick Launch](Quick-Launch) | Pin shortcuts to apps, files, folders, or URLs. |
| [Media Controls](Media-Controls) | Play/pause, skip, and track info for the current media session. |
| [Network Status](Network-Status) | Connection type and status at a glance. |

## Suggested First Layouts

A few starting arrangements that demonstrate what FluidBars can do:

- **Minimal top bar** — Clock, Calendar and Date, Network Status. A clean status strip across the top of your primary monitor.
- **Utility edge bar** — Quick Launch, Clipboard History, Notes. Useful shortcuts and scratchpads docked to a side edge.
- **Media side bar** — Media Controls, Volume, Bluetooth. A compact media cluster on a secondary monitor.
- **Monitoring bar** — System Monitor, Hardware Info, Disk Activity, Network Bandwidth. Real-time system telemetry on a dedicated display.

## Good Next Steps

Once your first bar is working:

- **Create a second bar** — FluidBars supports as many bars as you need, on any monitor. Try a different edge or a floating bar on a secondary display.
- **Explore more plugins** — Browse the full plugin list in [Plugins Overview](Plugins-Overview).
- **Customise appearance** — Experiment with themes, background presets, acrylic effects, and typography. See [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds).
- **Export a backup** — Once your layout feels stable, export the bar or save a profile backup so you can restore it later. See [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export).
- **Set up keyboard shortcuts** — Assign global hotkeys in [Settings](Settings-Reference) to toggle bars, open the Bar Manager, or open Settings from any application.

## Key Concepts

- **Bar** — A window that docks to a screen edge or floats freely. Contains one or more panels.
- **Panel** — A single plugin instance inside a bar. Each panel has its own settings and layout options.
- **Profile** — A saved configuration containing all bars, panels, and appearance settings. FluidBars auto-saves and backs up your profile.
- **Flyout** — A popup that appears when you hover over or click a panel. Many plugins show additional detail or controls in their flyout.

## Related Pages

- [Create Your First Bar](Create-Your-First-Bar)
- [Bar Manager](Bar-Manager)
- [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds)
- [Plugins Overview](Plugins-Overview)
- [Installation and System Requirements](Installation-and-System-Requirements)