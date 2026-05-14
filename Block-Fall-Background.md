# Block Fall Background

**Block Fall** is an animated bar background preset. It is a visual effect, not a playable game: FluidBars simulates falling four-cell blocks behind the bar, then renders the sequence on the compositor layer so the motion remains GPU accelerated.

## What It Shows

- Seven four-cell block shapes falling into a bar-sized grid.
- Visible rotations while the active piece descends.
- A full-row clear sequence where the completed row flashes quickly with easing, disappears, and lets blocks above settle downward.
- Metallic glass block materials with diagonal highlights and darker polished edges.
- Horizontal and vertical bar layouts. Horizontal bars use the long bar span as the row width; vertical bars use the narrow bar width as the row width.

## Settings

Open [Bar Manager](Bar-Manager), select a bar, then go to **Appearance > Background** and choose **Block Fall** from **Style Preset**.

| Setting | Default | Description |
|---|---|---|
| Style Blend | `0.6` | Overall visibility of the background preset. Lower values make Block Fall more ambient. |
| Animation Speed | `1.0` | Playback speed for the compositor keyframes. |
| Style Intensity | `1.0` | Brightness and opacity multiplier for the block visuals and line flashes. |
| Style Scale | `1.0` | Size treatment for the block material details. |
| Motion Drift | `1.0` | Movement range multiplier used by animated style presets. |
| Visual Detail | `1.0` | Amount of supporting visual detail. |
| Block Activity | `0.65` | Density and pace of the falling-block sequence. The default is intentionally subtle. |
| Block Colour Mode | `Classic-inspired` | Choose **Classic-inspired**, **Accent-tinted**, or **Monochrome metal**. |

## Colour Modes

| Mode | Description |
|---|---|
| Classic-inspired | Distinct piece colours with a metal/glass material treatment. |
| Accent-tinted | Uses the bar's accent and secondary accent colours as the basis for piece colours. |
| Monochrome metal | Keeps the material feel but reduces hue variation for quieter bars. |

## Practical Tips

- Use **Classic-inspired** when you want the falling-block shapes to be immediately readable.
- Use **Accent-tinted** when the bar already has a strong theme colour and you want the effect to match it.
- Use **Monochrome metal** for dense information bars where motion is welcome but saturated colour would compete with panel content.
- For small or narrow bars, keep **Block Activity** moderate and increase **Style Blend** only after checking readability.

## Related Pages

- [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds)
- [Bar Manager](Bar-Manager)