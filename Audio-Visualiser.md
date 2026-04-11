# Audio Visualiser

Audio Visualiser renders a live equaliser-style bar display driven by FFT-based frequency analysis of the default audio output device. It captures audio via loopback so it reflects exactly what you hear through your speakers or headphones.

## At A Glance

| Detail | Value |
|---|---|
| Category | Media |
| Panel size | Compact — configurable bar count and width |
| Flyout | None |
| Works well with | [Media Controls](Media-Controls), [Volume](Volume), [Bluetooth](Bluetooth) |

## What It Shows

The panel displays a set of vertical bars that rise and fall in real time, each representing a frequency band from the audio spectrum. Peak-hold markers briefly linger at the highest recent level for each bar, giving a visual sense of both current and recent audio energy.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Bar count** | Number | 5 | The number of frequency bars to display. More bars give finer frequency resolution but need more horizontal space. |
| **Frequency range mode** | Choice | Focused Range | Controls which part of the audio spectrum is mapped to bars. **Focused Range** (20 Hz – 12 kHz) covers the most perceptible audio. **Fixed Range** uses your custom min/max values. **Auto Focus** dynamically adjusts to where audio energy is concentrated. |
| **Fixed minimum frequency (Hz)** | Number | 20 | Lower bound of the frequency range when using Fixed Range mode. |
| **Fixed maximum frequency (Hz)** | Number | 20000 | Upper bound of the frequency range when using Fixed Range mode. |
| **Bar width** | Number | 4 | Width of each bar in pixels. Increase for a bolder look or decrease for a tighter, denser visualiser. |
| **Refresh interval (ms)** | Number | 16 | How often the visualiser redraws. The default of 16 ms targets approximately 60 frames per second. Higher values reduce CPU cost at the expense of smoothness. |
| **Peak hold (ms)** | Number | 800 | How long peak-hold markers remain at their highest position before decaying. Set to 0 to disable peak markers entirely. |
| **Bar start colour** | Colour | `#FF4F8CFF` | The colour at the bottom of each bar. Combined with the end colour, this creates a gradient that fills each bar from bottom to top. |
| **Bar end colour** | Colour | `#FFFF8A3D` | The colour at the top of each bar. |
| **Peak indicator colour** | Colour | `#FFFFD166` | The colour of the peak-hold marker that floats above each bar. |

## Common Uses

- **Media feedback strip** — Place Audio Visualiser in a media-focused bar alongside [Media Controls](Media-Controls) and [Volume](Volume) to create a compact entertainment control surface with live visual feedback.
- **Stream or recording monitor** — Keep the visualiser visible during live-streaming or recording sessions so you can see at a glance whether audio output is active without switching windows.
- **Aesthetic accent** — Use a larger bar count with vivid colour gradients in a floating bar to add motion and visual interest to the desktop.
- **Audio troubleshooting** — A quick way to confirm that the default audio output device is actually producing sound when you cannot hear anything (e.g. headphones might be unplugged).

## Tips

- If the animation feels jerky, lowering the refresh interval closer to 16 ms (60 fps) usually helps. Going below 16 ms provides diminishing returns.
- The colour gradient runs from the start colour at the base of each bar to the end colour at the peak. Choose high-contrast colours for readability or similar hues for a subtler look.
- On machines where CPU usage matters, reduce the bar count and increase the refresh interval. Five bars at 33 ms is a good low-cost starting point.
- Audio Visualiser only captures audio from the default output device. If you switch output devices (e.g. from speakers to headphones), the visualiser follows automatically.
- Pairing this with [Volume](Volume) gives you both visual feedback and quick volume control in the same bar.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Media Controls](Media-Controls)
- [Volume](Volume)