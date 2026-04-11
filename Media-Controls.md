# Media Controls

Media Controls displays the current system media session — including track title, artist, and album art — with standard playback transport controls (previous, play/pause, next). The panel adapts its layout to the available bar space using configurable layout modes.

## At A Glance

| Detail | Value |
|---|---|
| Category | Media |
| Panel size | Medium to wide — adaptive layout |
| Flyout | Extended media session details |
| Works well with | [Volume](Volume), [Audio Visualiser](Audio-Visualiser), [Bluetooth](Bluetooth) |

## What It Shows

The panel shows the currently active media session as reported by the Windows System Media Transport Controls (SMTC). This includes:

- **Track title** — The current song, video, or podcast name.
- **Artist** — The artist or creator name (when available).
- **Album art** — A thumbnail image from the media session (when the source application provides it).
- **Transport controls** — Previous track, play/pause, and next track buttons.

Media Controls works with any application that registers a media session with Windows, including Spotify, web browsers playing videos or music, Windows Media Player, VLC, and many others.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Layout mode** | Choice | Auto | Controls how the metadata and transport controls are arranged. **Auto** chooses the best layout based on the available panel size. **Side** places controls and metadata side by side. **Stacked** places them vertically. |

## Common Uses

- **Background music control** — Pause, skip, or go back to the previous track without switching away from your current work. This is the single most common use of Media Controls.
- **Media-focused bar** — Create a dedicated bar with Media Controls, [Volume](Volume), and [Audio Visualiser](Audio-Visualiser) for a compact entertainment control strip.
- **Meeting prep** — Quickly pause media before joining a call without hunting for the media application.
- **Multi-screen workflow** — Place Media Controls on a secondary monitor so playback controls are always within reach regardless of which screen your media app is on.

## Tips

- **Auto** layout mode is recommended for most setups. It adjusts intelligently as bar sizes change — for example, it uses a compact layout in narrow bars and expands in wider ones.
- Not all media applications publish album art to SMTC. If art is missing, the panel still displays the track title and controls cleanly.
- Transport controls (play, pause, next, previous) only appear when the active media session supports them. Some podcasts or video players may only support play/pause.
- If no media session is active, the panel displays a clean idle state.
- This plugin reads from the Windows media session system. It does not communicate with any specific music service directly — it works with whatever application is currently playing media.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Volume](Volume)
- [Audio Visualiser](Audio-Visualiser)
- [Bluetooth](Bluetooth)