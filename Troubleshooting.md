# Troubleshooting

This page covers common FluidBars issues and how to resolve them.

## Bar Not Visible

| Symptom | Check |
|---|---|
| Bar is not showing at all | Confirm the bar is **enabled** in the [Bar Manager](Bar-Manager). Disabled bars are not displayed. |
| Bar is on the wrong monitor | Open the bar's **Layout** settings and check the **Target Display**. If set to a specific monitor that is disconnected, enable **Fallback to Primary Display** or change the target. |
| Bar seems to have disappeared | Check whether **auto-hide** is enabled under Appearance → Behaviour. The bar may be hidden and waiting for a hover near its edge to reveal. |
| Bar is behind other windows | Check whether **Always On Top** is enabled under Appearance → Theme & Window. If disabled, other windows may overlap the bar. |
| Bar is off-screen | For floating bars, the saved position may be off-screen if your monitor layout changed. Open the bar's Layout settings and reset the **Floating Bounds** to bring it back to a visible area. |
| Bar is docked but invisible | If the bar is on the same edge as the Windows taskbar and **Allow Taskbar Overlap** is disabled, the bar may be pushed off the visible area. Enable taskbar overlap or change the dock edge. |

## Plugin Not Working

| Symptom | Check |
|---|---|
| Plugin panel is empty | Confirm the plugin is **enabled** in its panel settings. Check the plugin's specific requirements (see below). |
| A panel shows its name dimmed with a yellow warning sign | The panel could not start. Click the warning sign to see what went wrong. The details also say whether you can fix it yourself, for example by updating FluidBars or reinstalling the plugin, or whether it needs a fix in FluidBars or in the plugin. To report it, click **Report problem**. This copies the details to the clipboard and opens the page to report it on, so you can paste them in. Use **Copy details** to copy them without opening the page, and **Open in Bar Manager** to go to the panel. The same sign appears on desktop surfaces. |
| A panel says its saved settings are larger than FluidBars accepts | FluidBars does not start a panel whose saved settings pass its size limit, and it refuses any change that would take them past it. This protects the rest of FluidBars. To use the panel again now, remove it and add it again in Bar Manager. This clears the panel's settings. Then report the problem from the warning sign, so the cause can be fixed. |
| A panel's warning sign says the panel took too long to start, or a plugin's tray icon never appears | FluidBars gives each plugin 30 seconds to start. If a plugin is still starting after that, FluidBars stops waiting for it and asks it to stop, so it cannot keep its panel from closing or FluidBars from exiting. Its panel shows a warning sign in place of the plugin, and its tray icon is left out of the notification area. The cause is usually a network service the plugin waits for, or a fault in the plugin itself. Check that service, then restart FluidBars to try again. If it keeps happening, report it to the plugin's author. |
| Plugin shows stale data | Some plugins refresh on a configurable interval. Check the plugin's refresh setting and reduce the interval if needed. Or close and reopen the flyout to trigger a refresh. |
| Plugin is not listed in the Add Panel menu | The plugin may require a custom search path. See [Custom Plugin Search Paths](Custom-Plugin-Search-Paths). |
| No plugin at all is listed, or one folder's plugins are missing | Open Settings → Plugins and look for a blocked entry naming a folder. FluidBars reports a search path it cannot use, and still loads every plugin it did find. See [Custom Plugin Search Paths](Custom-Plugin-Search-Paths). |

### Plugin-Specific Requirements

| Plugin | Prerequisite |
|---|---|
| [Brightness](Brightness) | The monitor must support DDC/CI brightness control. Not all displays support this — laptop built-in screens typically do, but some external monitors do not. |
| [Gmail](Gmail) | A valid Google OAuth credentials file must be configured. See [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins). |
| [LLM Chat](LLM-Chat) | At least one LLM provider account must be configured in [Settings](Settings-Reference) → LLM. See [LLM Chat Setup and Storage](LLM-Chat-Setup-and-Storage). |
| [Weather](Weather) | A location must be configured in the plugin settings. The plugin cannot fetch data without a location. |
| [Currency Exchange](Currency-Exchange) | Requires internet access for exchange rate data. |
| [Stock Ticker](Stock-Ticker) | Requires internet access for market data. |
| [RSS Feeds](RSS-Feeds) | At least one feed URL must be configured, and the feed server must be reachable. |
| [Bluetooth](Bluetooth) | The device must have a Bluetooth radio. |
| [Privacy Indicators](Privacy-Indicators) | Reads Windows Capability Access Manager data. If registry access is restricted by policy, the plugin may not detect active sessions. |

## Configuration Issues

| Symptom | Check |
|---|---|
| Changes are not saved | Bar Manager changes auto-save after a short debounce. If you close FluidBars very quickly after making a change, the save may not have completed. Wait a moment before closing. |
| Configuration seems corrupted | FluidBars automatically falls back to the most recent valid backup if the main profile file fails to load. If all backups are also corrupted, you can import a previously exported bar to rebuild your setup. See [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export). |
| Imported bar has wrong IDs | IDs are automatically de-duplicated on import. If you see unexpected behaviour after importing, check the imported bar's settings in the Bar Manager. |

## Startup Failure On Launch

If FluidBars opens a startup failure window instead of your bar layout, read the **startup phase** and the **startup log** path shown in the window before changing files. That information tells you whether the failure came from configuration loading, plug-in discovery, or another launch phase.

| Symptom | Check |
|---|---|
| The startup window says the plug-in catalogue or plug-in loader failed | Close FluidBars and inspect `%LOCALAPPDATA%\FluidBars\startup.log`. If the message mentions `Reflection-based serialization has been disabled`, the build on disk is out of sync with the packaged plug-in metadata reader. Rebuild or reinstall FluidBars so the executable and packaged `plugins\` folder come from the same build. |
| Launch fails after you installed or updated a plug-in | Temporarily move the newest folder out of `%LOCALAPPDATA%\FluidBars\Plugins\InstalledPackages\` and relaunch. If you use [Custom Plugin Search Paths](Custom-Plugin-Search-Paths), also remove any recently added path until launch succeeds. |
| The startup window says configuration could not be loaded | Restore the newest valid backup from `%LOCALAPPDATA%\FluidBars\Profiles\Backups\{profileId}\` over the active profile file, or rename the active profile file in `%LOCALAPPDATA%\FluidBars\Profiles\` and relaunch to create a fresh starter layout. |
| You are not sure what to send with a bug report | Include the full `%LOCALAPPDATA%\FluidBars\startup.log` file, the exact startup phase shown in the failure window, and whether the issue started after a rebuild, reinstall, or plug-in change. |

### Launch Recovery Checklist

1. Close FluidBars fully.
2. Open `%LOCALAPPDATA%\FluidBars\startup.log` and note the first failing startup phase.
3. If the failing phase is **initialise plugin loader**, rebuild or reinstall FluidBars first, then remove newly installed plug-ins from `%LOCALAPPDATA%\FluidBars\Plugins\InstalledPackages\` if needed.
4. If the failing phase is **load configuration**, restore the newest valid JSON backup or rename the active profile file to force a clean layout.
5. Relaunch FluidBars only after finishing the change you picked, so you can tell which recovery step actually fixed the problem.

## Auto-Hide Issues

| Symptom | Check |
|---|---|
| Bar reveals too easily | Increase the **Reveal Delay** under Appearance → Behaviour. The default is 300 ms; try 500 ms or higher. |
| Bar does not reveal | Check that auto-hide is enabled and that you are hovering near the correct edge. For docked bars, hover near the screen edge where the bar is docked. |
| Bar flickers on reveal | Try increasing the **Fade Duration** or switching the reveal animation to **Ease In/Out** for smoother transitions. |
| Animations are distracting | Enable **Reduced Motion** to disable all reveal animations. |

## Appearance Issues

| Symptom | Check |
|---|---|
| Bar looks different from expected | Confirm the bar's theme is set correctly (System, Light, or Dark). Remember that the bar theme is independent of the application interface theme set in Settings. |
| Acrylic effect not visible | Acrylic is a transparency blur of the desktop behind the bar. On a solid-colour wallpaper, the effect may not be noticeable. Try adjusting the **Tint Colour** and **Tint Opacity** instead. |
| Background preset not showing | Check the **Background Blend** value. If it is `0.0`, the preset is not visible. Increase it to see the effect. |
| Text is hard to read | Increase contrast by adjusting the tint, background blend, or foreground colour. For dense information bars, use a simpler background preset or none at all. |

## Recovery

- **Revert to a backup** — FluidBars keeps automatic profile backups. If you need to go back, navigate to `%LOCALAPPDATA%\FluidBars\Profiles\Backups\` and copy a timestamped backup file over the main profile file (while FluidBars is closed).
- **Import a saved bar** — If you previously exported a bar, import it back via the Bar Manager toolbar.
- **Start fresh** — Close FluidBars, delete or rename the profile file at `%LOCALAPPDATA%\FluidBars\Profiles\`, and relaunch. FluidBars will create a new default profile.
- **Reduce complexity** — When isolating an issue, reduce a complex bar to a small number of plugins. If the problem disappears, add plugins back one at a time to identify the cause.
- **Enable diagnostic logging** — In [Settings](Settings-Reference) → Debugging, enable **Log to File** and reproduce the problem. The log file will contain detailed output that can help diagnose the issue.

## Related Pages

- [FAQ](FAQ)
- [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export)
- [Settings Reference](Settings-Reference)
- [Google Setup for Google-Enabled Plugins](Google-Setup-for-Google-Enabled-Plugins)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)