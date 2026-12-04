# Privacy Indicators

Privacy Indicators displays always-visible, colour-coded indicators for camera, microphone, screen capture, and location service usage. It also surfaces the current Windows Do Not Disturb state when available. When any capability is active, the indicator lights up at full opacity and the flyout lists exactly which applications are using it.

## At A Glance

| Detail | Value |
|---|---|
| Category | Privacy & Security |
| Panel size | Compact (up to four indicator icons) |
| Flyout | Per-capability active/inactive status with per-app details and Do Not Disturb state |
| Works well with | [Mic/Camera Controls](Mic-Camera-Controls), [Security Posture](Security-Posture), [Focused Window](Focused-Window) |

## What It Shows

The panel shows up to four capability icons, each colour-coded:

| Capability | Colour | Icon |
|---|---|---|
| Camera | Red | 📷 |
| Microphone | Orange | 🎤 |
| Screen Capture | Yellow | 🖥 |
| Location | Blue | 📍 |

It can also show a quiet-hours icon when Windows reports Do Not Disturb status support.

### Display Modes

- **Show All Indicators** (default) — All enabled indicators are always visible. Active capabilities appear at full opacity; inactive ones appear at reduced opacity (25%). This gives you a persistent visual baseline so you can spot changes at a glance.
- **Active Only** — Only capabilities with active usage are displayed. When nothing is active, a small shield icon is shown instead.

### Flyout Details

The flyout lists each enabled capability with its current state:

- **Status** — "Not in use" or "In use (N)" where N is the number of active apps.
- **Per-app list** — When a capability is active, the flyout shows the name of each application currently accessing it. For desktop (non-packaged) applications, the executable's full filesystem path is shown in muted text beneath the application name so you can identify exactly which binary is using the capability. Recognised applications (browsers, video-conferencing clients, broadcasting tools, Windows built-ins, peripheral utilities, and similar common consumers) show a hover **tooltip** with the application's display name, publisher, a short description, the typical reason it accesses the capability, and the executable path when known. Unknown applications are still listed, just without the descriptive tooltip.
- **Clickable app rows** — Each application row in the flyout is clickable. Clicking a recognised application opens its publisher's website in your default browser. Clicking an unrecognised application opens a DuckDuckGo search for that application's name so you can quickly identify what it is. Only HTTPS web links are launched; the browser is invoked through the system shell so your default browser is always used.
- **Open file location** — Right-click any desktop application row to reveal an *Open file location* command that opens Windows Explorer with the executable selected. The path is validated (must be absolute and exist on disk) and Explorer is launched with `/select` so the file is never executed directly.
- **Do Not Disturb state** — Shows whether Windows Do Not Disturb is enabled, disabled, or unavailable on the current OS build.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| Show Camera | Boolean | `true` | Include the camera indicator. |
| Show Microphone | Boolean | `true` | Include the microphone indicator. |
| Show Screen Capture | Boolean | `true` | Include the screen capture indicator. |
| Show Location | Boolean | `true` | Include the location services indicator. |
| Show Do Not Disturb State | Boolean | `true` | Show the current Windows Do Not Disturb state when supported. |
| Refresh Interval (seconds) | Number | `2` | How often to poll capability status. Range: 1–30 seconds. |
| Show All Indicators | Boolean | `true` | When enabled, all indicators are always visible at reduced opacity for inactive capabilities. When disabled, only active indicators are shown. |

## Common Uses

- **Meeting awareness** — See at a glance whether your camera and microphone are active during a video call. If you finish a meeting and the indicators stay lit, you know something is still accessing those devices.
- **Screen-sharing visibility** — The screen capture indicator turns on when any application is capturing the screen, including meeting apps, streaming software, or remote desktop tools. This helps you avoid accidentally sharing your screen after a presentation ends.
- **Unexpected access detection** — If a camera or microphone indicator lights up when you are not expecting it, open the flyout to see which application is responsible. This provides a lightweight privacy audit without opening Windows privacy settings.
- **Location-aware work** — The location indicator shows when apps are using location services. This is useful if you prefer to limit location access and want visibility when an app requests it.
- **Focus-session confidence** — Keep Do Not Disturb state visible so you can quickly confirm whether Windows quiet mode is active before calls, recording sessions, or focused work.
- **Control cluster** — Pair with [Mic/Camera Controls](Mic-Camera-Controls) so you have both visibility (which apps are using the camera/mic) and control (mute/unmute) in the same region of the bar.

## Tips

- The plugin reads from the Windows Capability Access Manager registry keys to detect which applications have active sessions. This is the same data source Windows uses for its own privacy indicators.
- Windows can leave a session marked as active when an application crashes or closes without releasing the device. The panel lists an application as in use only while it is still running, so such a leftover session does not keep an indicator lit. If the panel cannot check whether an application is running, it lists the application to be safe.
- A refresh interval of 2 seconds (the default) provides near-real-time visibility. If you find the polling too frequent, increase it to 5 or 10 seconds. Lower values (1 second) provide faster detection at a marginal CPU cost.
- If you only care about camera and microphone privacy (the most common concern), disable **Show Screen Capture** and **Show Location** to reduce visual clutter.
- The **Show All Indicators** mode is recommended because it gives you a stable visual reference — when an indicator suddenly brightens, you notice the change. In active-only mode, indicators pop in and out, which can be either more or less noticeable depending on your preference.
- The flyout avoids rebuilding while it is open to prevent accidental dismissal during a timer tick. If you want to see updated per-app details, close and reopen the flyout.
- On some Windows versions, Do Not Disturb state values may not be exposed through the same registry paths; in that case the panel shows the state as unavailable.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Mic/Camera Controls](Mic-Camera-Controls)
- [Security Posture](Security-Posture)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)