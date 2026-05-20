# Volume

Volume shows the current default audio output device volume level and provides a live hover slider for quick adjustments. The plugin supports mute/unmute and output device selection.

## At A Glance

| Detail | Value |
|---|---|
| Category | Media |
| Panel size | Compact |
| Flyout | Volume slider, mute toggle, device selection |
| Works well with | [Media Controls](Media-Controls), [Audio Visualiser](Audio-Visualiser), [Bluetooth](Bluetooth) |

## What It Shows

The panel displays a volume icon that reflects the current level (muted, low, medium, high) and a percentage label. Hovering or clicking opens a slider control for live volume adjustment.

### Flyout Controls

- **Volume slider** — Drag to adjust the default output device volume in real time.
- **Mute/Unmute** — Toggle audio mute with a single click.
- **Device selection** — Switch between available audio output devices.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Default device** | Choice | Playback | Whether the bar tile reflects the default *playback* (speakers/headphones) or *recording* (microphone) device. The flyout still shows both regardless of this choice. |
| **Show "%" suffix** | Boolean | On | When enabled, the bar tile renders volume values as `42%`; when disabled, only the number is shown. |
| **Muted label** | Text | `Mute` | Text rendered on the bar tile when the selected device is muted. Set to a short word, glyph, or even an empty string if you only want to rely on the muted icon. |
| **Unavailable label** | Text | `--` | Text rendered on the bar tile when no compatible device is available (for example with no microphone for recording mode). |

## Common Uses

- **Quick volume control** — Adjust volume from the desktop edge without reaching for keyboard volume keys or opening the Windows volume mixer. This is especially useful when multimedia keys are not available (e.g. compact keyboards or remote desktop sessions).
- **Media control cluster** — Pair with [Media Controls](Media-Controls) and [Audio Visualiser](Audio-Visualiser) for a compact media bar that covers playback transport, volume, and visual feedback.
- **Meeting volume** — Quickly lower volume before joining a meeting or presentation, then raise it again afterwards.
- **Device switching** — When you switch between speakers, headphones, and monitors with built-in audio, use the device selector in the flyout instead of navigating through Windows Sound settings.

## Tips

- The hover slider behaviour works best when the bar has enough reveal space to avoid accidental volume changes from unintended hover events. If this is a concern, configure the bar's reveal delay or auto-hide settings.
- The plugin always controls the system default audio output device. When you switch devices in the flyout, the system default changes system-wide.
- If you want both volume control and playback transport controls, place Volume immediately next to [Media Controls](Media-Controls) for a natural grouping.
- On setups with [Bluetooth](Bluetooth) headphones, Volume and Bluetooth complement each other — Bluetooth shows which device is connected, and Volume controls its volume level.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Media Controls](Media-Controls)
- [Audio Visualiser](Audio-Visualiser)
- [Bluetooth](Bluetooth)