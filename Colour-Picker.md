# Colour Picker

Colour Picker provides a screen-wide eyedropper tool that samples any pixel colour from anywhere on your display and shows the result in multiple formats including hex, RGB, HSL, and HSV. It maintains a colour history for recent picks and can automatically copy the sampled value to the clipboard.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | Compact — shows a colour swatch and/or value |
| Flyout | Colour details with all enabled formats and history |
| Works well with | [Clipboard History](Clipboard-History), [Notes](Notes) |

## What It Shows

The panel can display a colour swatch of the last picked colour and/or its value in the selected default format. The flyout shows all enabled colour formats for the current pick and a scrollable history of recent colours.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Default format** | Choice | Hex | The primary colour format displayed on the panel and used for auto-copy. Options: Hex, RGB, HSL. |
| **History count** | Number | 10 | How many recently picked colours to keep in the history list. |
| **Show format labels** | Boolean | On | Show labels like "HEX", "RGB", etc. alongside the colour values in the flyout. |
| **Show hex** | Boolean | On | Include hex format (e.g. `#FF6B35`) in the flyout details. |
| **Show RGB** | Boolean | On | Include RGB format (e.g. `rgb(255, 107, 53)`) in the flyout details. |
| **Show HSL** | Boolean | On | Include HSL format (e.g. `hsl(19, 100%, 60%)`) in the flyout details. |
| **Show HSV** | Boolean | On | Include HSV format in the flyout details. |
| **Uppercase hex** | Boolean | On | Render hex values in uppercase (`#FF6B35`) rather than lowercase (`#ff6b35`). |
| **Include hash** | Boolean | On | Include the `#` prefix in hex values. Turn off if you need bare hex values like `FF6B35`. |
| **Copy on pick** | Boolean | On | Automatically copy the picked colour in the default format to the clipboard immediately after sampling. |
| **Show swatch on compact** | Boolean | On | Display a small colour swatch on the panel showing the last picked colour. |
| **Show value on compact** | Boolean | On | Display the colour value in the default format on the panel. |

## How to Pick a Colour

1. Hover over the Colour Picker panel to open its flyout, then select **Pick Colour from Screen**.
2. The flyout closes and the screen holds still while you pick. The pointer becomes a crosshair, and a readout beside it shows the colour under the pointer in your default format.
3. Move the pointer to the colour you want and click. The pick is made when you release the button, and the readout stops following the pointer as soon as you press it.
4. The picked colour appears on the panel and in the flyout, in every format you have turned on. If **Copy on pick** is on, the value is already on your clipboard.

To cancel, press **Esc**, or click the right or middle mouse button. Switching to another window also cancels the pick. If the flyout was pinned, it comes back pinned when the pick is over.

> **Note:** While you pick, Colour Picker shows a still picture of your screen, taken the moment you start. Your click samples that picture and is never passed to the window underneath, so picking a colour cannot also press a button, close a window or send a message. Anything that moves during the pick, such as a video, is sampled as it looked when the pick began.

### Limitations

- A window that blocks screen capture, such as a protected video player, is sampled as black.
- When the Colour Picker panel sits on a desktop surface rather than on a bar, it stays on screen while you pick, so you cannot sample the pixels behind it.
- If the screen cannot be captured, the flyout says so and no pick starts.

## Common Uses

- **Design work** — Sample colours from mockups, websites, or reference images to get exact values for your CSS, design tokens, or theme files.
- **UI inspection** — Check the actual rendered colour of a UI element to verify it matches your design specification.
- **Theme building** — When customising [FluidBars appearance](Appearance-Themes-and-Backgrounds), use Colour Picker to sample colours from your wallpaper, existing UI, or brand materials for a coordinated look.
- **Colour comparison** — Use the history list to compare recently sampled colours side by side.

## Tips

- If you need hex values without the `#` prefix (common when pasting into certain tools or config files), turn off **Include hash**.
- The colour history persists for the current session. Use it to build a quick palette from multiple picks.
- Disable formats you never use (e.g. HSV) to keep the flyout cleaner.
- Pair with [Clipboard History](Clipboard-History) so you can re-copy earlier colour values even after picking new ones.
- When picking colours from thin UI elements or small icons, zoom in on the target first for more precise sampling.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds)
- [Clipboard History](Clipboard-History)