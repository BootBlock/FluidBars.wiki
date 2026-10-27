# FAQ

## General

### Can I create more than one bar?

Yes. FluidBars is designed for multiple bars. You can have as many bars as you want, spread across as many monitors as you have. Each bar is independently configured with its own plugins, appearance, and positioning.

### Do bars have to be docked to a screen edge?

No. Each bar can be **docked** (attached to a screen edge like Top, Bottom, Left, or Right) or **floating** (positioned freely anywhere on the desktop). See [Docking, Floating, and Auto-Hide](Docking-Floating-and-Auto-Hide).

### Can bars auto-hide?

Yes. Any bar — docked or floating — can auto-hide. When enabled, the bar disappears until you hover near its edge. You can configure the reveal delay, animation style, fade duration, and reduced-motion options per bar. See [Docking, Floating, and Auto-Hide](Docking-Floating-and-Auto-Hide).

### Can each bar have different plugins and styling?

Yes. Each bar has its own set of plugins, its own appearance settings (theme, background, borders, typography), and its own layout configuration. You can have a minimal status bar on one monitor and a feature-rich monitoring bar on another.

### Can I use the same plugin in multiple bars?

Yes. Each bar contains independent **panel instances**. You can add the same plugin to multiple bars, and each instance has its own settings. For example, you could have a Clock in a top bar showing 24-hour format and another Clock in a side bar showing 12-hour format.

### What happens if I start FluidBars while it is already running?

Only one copy of FluidBars runs in each Windows session, so two copies never write the same settings at once. Starting it again brings the running copy forward instead. From 0.40.0:

- If you start it while it is still starting, the running copy comes forward as soon as it is ready.
- If you start it while it is closing, the new launch waits for the old copy to finish, then starts. If FluidBars is closing because it is being updated, the launch closes instead, and the installer starts FluidBars again when it finishes.
- This works whether or not either copy runs as administrator.

## Configuration

### Where are my settings stored?

All configuration is stored locally at `%LOCALAPPDATA%\FluidBars\`. Profiles are in the `Profiles\` subdirectory, and automatic backups are in `Profiles\Backups\`. See [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security).

### How do backups work?

FluidBars automatically creates a timestamped backup of your profile before every save. The number of retained backups is configured in [Settings](Settings-Reference) → Advanced → **Configuration Backup Count** (default: 3). If the main profile file becomes corrupted, FluidBars automatically restores from the most recent valid backup. See [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export).

### Can I transfer bars between machines?

Yes. Use the **Export** button in the [Bar Manager](Bar-Manager) to save a bar as a standalone JSON file, then use **Import** on the other machine to add it. IDs are automatically de-duplicated on import.

### Do I need to click Save after making changes?

No. The Bar Manager auto-saves changes after a short debounce delay. The live bar updates in real time as you edit. A change made just before you close the Bar Manager or exit FluidBars is still saved.

### What happens to my changes when Windows shuts down or signs out?

From 0.40.0, FluidBars saves everything it is holding before Windows ends the session: open popouts and desktop surfaces, where each bar and window is, and what each panel and tray icon keeps, such as timer progress and note text. It does the same when an installer closes it to update it. While it saves, which usually takes well under a second, Windows lists FluidBars with the message "FluidBars is saving your settings."

If an installer closed FluidBars, FluidBars starts again once the installer has finished.

## Plugins

### Do all plugins share the same settings?

No. Each panel instance has its own settings. The same plugin in different bars can be configured independently. For example, one Clock instance could show UTC while another shows local time.

### Can I add third-party plugins?

Yes. FluidBars supports loading plugins from custom directories configured in [Settings](Settings-Reference) → Advanced → **Plugin Search Paths**. See [Custom Plugin Search Paths](Custom-Plugin-Search-Paths).

### Why is a plugin showing an error or empty content?

Some plugins have prerequisites — for example, [Gmail](Gmail) requires Google OAuth credentials, [Weather](Weather) requires a location, and [Brightness](Brightness) requires DDC/CI-capable hardware. See [Troubleshooting](Troubleshooting) for a full list of plugin-specific requirements.

### What plugins need internet access?

Most plugins work entirely offline. The ones that connect to external services are: [Weather](Weather) (Open-Meteo), [Gmail](Gmail) (Google API), [LLM Chat](LLM-Chat) (AI providers), [Currency Exchange](Currency-Exchange), [Stock Ticker](Stock-Ticker), and [RSS Feeds](RSS-Feeds). See [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security).

## Display and Monitors

### Does FluidBars support multiple monitors?

Yes. Each bar can target a specific monitor or the primary display. You can have different bars on different monitors, or multiple bars on the same monitor (on different edges or floating).

### What happens when I connect or disconnect a monitor?

FluidBars detects monitor changes at runtime. If a bar's target monitor is disconnected, it can optionally fall back to the primary display. If a monitor is reconnected, bars targeting it reappear automatically.

### Does FluidBars work with mixed-DPI monitors?

Yes. FluidBars handles mixed-DPI setups where each monitor has a different scaling factor.

### Does FluidBars work with virtual desktops?

Yes. Bars can respond to virtual desktop changes, and the [Virtual Desktops](Virtual-Desktops) plugin provides desktop navigation and workspace naming.

## Appearance

### Can I make bars transparent?

Yes. Adjust the **Opacity** under Appearance → Theme & Window to make the entire bar translucent. You can also use **Acrylic** tint settings for a transparency blur effect that shows the desktop behind the bar.

### What are background presets?

Background presets are built-in animated visual effects you can apply to a bar's background — for example, Aurora Gradient, Northern Lights, or Midnight Pulse. Each preset has configurable blend and animation speed. See [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds).

## Troubleshooting

### Where should I start if something feels wrong?

Start with the [Troubleshooting](Troubleshooting) page. The most common issues are: bar on the wrong monitor, auto-hide hiding the bar, or a plugin-specific prerequisite not met. Narrow the issue to one bar, one plugin, or one monitor.

### How do I reset everything?

Close FluidBars, then delete or rename the profile file at `%LOCALAPPDATA%\FluidBars\Profiles\`. On next launch, FluidBars creates a fresh default profile.

### How do I enable diagnostic logging?

Open [Settings](Settings-Reference) → Debugging and enable **Log to File**. Optionally set a custom log file path. Reproduce the problem, then review the log file.

## Related Pages

- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
- [Settings Reference](Settings-Reference)
- [Plugins Overview](Plugins-Overview)