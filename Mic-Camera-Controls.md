# Mic/Camera Controls

Mic/Camera Controls provides quick microphone mute and camera access controls directly from the desktop edge, with shortcuts to the relevant Windows privacy settings pages. The plugin shows the current recording device state and per-app accessibility information.

## At A Glance

| Detail | Value |
|---|---|
| Category | Media |
| Panel size | Compact |
| Flyout | Mute toggle, camera/mic access details, settings shortcuts |
| Works well with | [Privacy Indicators](Privacy-Indicators), [Volume](Volume), [Bluetooth](Bluetooth) |

## What It Shows

The panel displays an icon and optional status text reflecting the microphone mute state and camera accessibility. The flyout provides toggles and details for:

- **Microphone mute/unmute** — Toggle the recording device mute state with a single click.
- **Camera/microphone app access** — View which apps currently have access to the camera and microphone.
- **Settings shortcuts** — Jump directly to the Windows microphone privacy or camera privacy settings page.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Refresh interval (seconds)** | Number | 3 | How often the plugin checks for changes in device state and app access. |
| **Show status text** | Boolean | On | Display a text label (e.g. "Muted" or "Active") alongside the icon on the panel. Turn off for an icon-only display. |

## Common Uses

- **Meeting quick-mute** — Mute your microphone instantly before or during a video call without switching to the conferencing application. This is faster than finding the mute button in Teams, Zoom, or other meeting apps.
- **Privacy confidence** — Verify at a glance that your microphone is muted and your camera is not being accessed unexpectedly.
- **Presentation control** — Mute the mic quickly during a presentation when you need to cough, take a sip of water, or have a side conversation.
- **Settings access** — Use the flyout shortcuts to jump to Windows camera or microphone privacy settings when you need to grant or revoke app access.

## Tips

- This plugin controls the system-level recording device mute, which is separate from the per-application mute in meeting software. Both can be muted independently — check both if you are troubleshooting audio issues.
- Pair with [Privacy Indicators](Privacy-Indicators) for a combined view: Privacy Indicators shows *what is happening* (which apps are using camera/mic), and Mic/Camera Controls lets you *take action* (mute/unmute).
- The refresh interval can be reduced for quicker state detection, but the default of 3 seconds is responsive enough for most situations.
- Place this plugin in a bar that is always visible during meetings. A top-edge bar is ideal because it is visible even when the video call window is maximised.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Privacy Indicators](Privacy-Indicators)
- [Volume](Volume)
- [Bluetooth](Bluetooth)