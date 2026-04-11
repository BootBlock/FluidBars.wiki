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

1. Click or activate the Colour Picker panel to start the eyedropper.
2. Move your cursor over any area of the screen — the eyedropper follows.
3. Click to sample the colour at the cursor position.
4. The sampled colour appears on the panel and in the flyout with all enabled format outputs.
5. If **Copy on pick** is enabled, the value is already on your clipboard.

> **Note:** Colour Picker uses screen capture to sample the pixel under the cursor. This is the same mechanism that Windows and other screen tools use for pixel-level colour reading.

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