# Appearance, Themes, and Backgrounds

Every bar in FluidBars can be styled independently, so each monitor or workflow can have a distinct visual identity. Appearance settings are found under each bar's **Appearance** node in the [Bar Manager](Bar-Manager), which expands into nine child pages.

## Theme & Window

| Setting | Type | Default | Description |
|---|---|---|---|
| Theme | Choice | `System` | Follow the Windows system theme, or force **Light** or **Dark** mode for this bar. |
| Opacity | Decimal | `1.0` | Overall window opacity. `1.0` is fully opaque; lower values make the entire bar translucent. |
| Always On Top | Boolean | `true` | Keep the bar above other windows. Disable if you want the bar to go behind full-screen or maximised windows. |
| Corner Radius | Number | `14` | Radius in pixels for rounded window corners. Set to `0` for sharp corners. |
| Window Frame Shape | Choice | `Rounded` | **Rounded** or **Rectangular**. Rectangular forces sharp corners regardless of the corner radius value. |

## Acrylic & Tint

Acrylic is a translucent blur effect that lets the desktop behind the bar show through. Tint colours the translucent surface.

| Setting | Type | Default | Description |
|---|---|---|---|
| Tint Opacity | Decimal | `0.0` | How strongly the tint colour covers the bar surface. `0.0` is no tint; `1.0` is a solid tint. |
| Luminosity Opacity | Decimal | `0.3` | Controls the brightness of the acrylic blur. Higher values make the blur brighter. |
| Flyout Opacity | Decimal | `0.8` | Opacity for flyout popups attached to this bar's panels. |
| Allow Flyout Repositioning | Boolean | `true` | Let flyouts reposition themselves to stay on-screen rather than clipping at monitor edges. |
| Tint Colour | Colour | `#FF000000` | The ARGB colour used for the window tint. |
| Surface Tint Strength | Decimal | `0.0` | Additional tint strength applied to the bar surface beyond the base tint. |

## Border

| Setting | Type | Default | Description |
|---|---|---|---|
| Border Type | Choice | `Standard` | The visual weight of the border. Options: **Hidden**, **Hairline**, **Standard**, **Thick**, **Double Line**, **Groove**. |
| Border Style | Choice | `Solid` | The line pattern. Options: **Solid**, **Dashed**, **Dotted**, **Dash-Dot**, **Dash-Dot-Dot**. |
| Border Opacity | Decimal | `0.4` | Opacity of the border. `1.0` is fully visible; `0.0` is invisible. |
| Border Colour | Colour | *(theme default)* | Custom border colour. Leave empty to follow the current theme. |

### Border Type Reference

| Type | Description |
|---|---|
| Hidden | No visible border. |
| Hairline | A single-pixel border for a subtle edge. |
| Standard | The default border weight — visible but not heavy. |
| Thick | A heavier border for high contrast or emphasis. |
| Double Line | Two parallel lines for a classic framing effect. |
| Groove | A recessed or etched appearance. |

## Background

FluidBars offers a library of built-in animated background presets, plus support for custom gradients and background images.

### Background Presets

| Preset | Description |
|---|---|
| None | No background effect — the bar uses only the theme and tint settings. |
| Custom Gradient | Define your own gradient using configurable colour stops (see below). |
| Aurora Gradient | A shifting, multi-colour aurora effect. |
| Ambient Orbs | Floating, soft-edged orbs that drift across the bar. |
| Sunset Bloom | Warm, shifting sunset colours. |
| Chrome Reflect | Reflective bands and glints with a polished surface feel. |
| Neon Edge | Thin neon lines that move around the bar surface. |
| Cinematic Drift | Long lens-flare streaks that slide slowly across the background. |
| Prism Flux | Bright angular colour bands with faster animated motion. |
| Ember Trace | Small warm dashes that move like ember trails. |
| Waveform Glow | Layered pulse lanes inspired by audio or signal waveforms. |
| Pixel Current | Pixel-like blocks that drift across the bar. |
| Starfield | Animated stars, nebula clouds, and comet streaks. |
| Snow | Falling snowflakes with wind, gust, and swirl controls. |
| Block Fall | A GPU-composited falling-block simulation with metallic glass blocks, visible rotations, line flashes, row removal, and gravity. |

### Background Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| Style Preset | Choice | `None` | Select one of the presets listed above. |
| Style Blend | Decimal | `0.6` | How strongly the preset blends over the bar surface. `1.0` is fully visible; `0.0` is invisible. |
| Animation Speed | Decimal | `1.0` | Playback speed for animated presets. `0.5` is half speed; `2.0` is double speed. |

### Style Customisation

All built-in style presets can be tuned from the same Background page. These settings affect compositor-drawn visuals, so the presets continue to animate on the GPU-accelerated composition layer.

| Setting | Type | Default | Description |
|---|---|---|---|
| Accent Colour | Colour | *(preset default)* | Optional primary colour used by preset highlights, particles, lines, or clouds. |
| Secondary Accent Colour | Colour | *(preset default)* | Optional secondary colour used by supporting preset details. |
| Style Intensity | Decimal | `1.0` | Brightness and opacity multiplier for preset visuals. |
| Style Scale | Decimal | `1.0` | Size multiplier for animated shapes, bands, particles, and glints. |
| Motion Drift | Decimal | `1.0` | Movement range multiplier. Set near `0.0` for almost-static motion. |
| Visual Detail | Decimal | `1.0` | Amount of repeated detail drawn by the preset, such as pulses, pixels, and glints. |

### Starfield

The **Starfield** preset adds extra controls:

| Setting | Type | Default | Description |
|---|---|---|---|
| Motion Direction | Choice | `Horizontal` | Choose whether stars and comets travel horizontally or vertically. |
| Star Density | Decimal | `1.0` | Number of star sprites in the field. |
| Nebula Strength | Decimal | `0.55` | Opacity of the soft nebula clouds behind the stars. |
| Comet Activity | Decimal | `0.45` | Number and brightness of comet streaks. |

### Block Fall

The **Block Fall** preset runs a non-interactive falling-block sequence behind the bar. It uses seven four-cell piece shapes, visible rotations, a shuffled seven-piece bag for colour variety, full-row clears, and naive row gravity where blocks above cleared rows move down by the number of cleared rows beneath them. The animation is rendered with compositor visuals and keyframes, so the falling blocks, fast line flash, disappearance, and settling motion stay on the GPU composition layer.

| Setting | Type | Default | Description |
|---|---|---|---|
| Block Activity | Decimal | `0.65` | Density and pace of the falling-block sequence. Lower values keep the effect subtle. |
| Block Colour Mode | Choice | `Classic-inspired` | Choose **Classic-inspired**, **Accent-tinted**, or **Monochrome metal** block colours. |

For a quieter bar, keep **Style Blend** and **Block Activity** low. For a stronger arcade-like surface, increase **Style Blend**, **Animation Speed**, and **Block Activity** together.

### Custom Gradient

When using the **Custom Gradient** preset, you define your own gradient stops:

| Setting | Type | Default | Description |
|---|---|---|---|
| Gradient Stops | List | *(empty)* | Each stop has a **Colour** (ARGB) and an **Offset** (0.0–1.0 along the gradient axis). |
| Vertical Gradient | Boolean | `false` | When enabled, the gradient runs top-to-bottom. When disabled, it runs left-to-right. |

### Background Images

You can also overlay a background image on the bar:

| Setting | Type | Default | Description |
|---|---|---|---|
| Image Path | File path | *(none)* | Path to a local image file. |
| Image Blend | Decimal | `0.35` | How strongly the image shows through the bar surface. Lower values make it more subtle. |

## Typography

| Setting | Type | Default | Description |
|---|---|---|---|
| Font Family | Text | `Segoe UI` | The font used for all text in the bar's panels. |
| Font Size | Number | `13` | Base font size in pixels. |
| Font Weight | Choice | `Normal` | Font weight (e.g. Normal, SemiBold, Bold). |
| Panel Icon Size | Number | `16` | Size of plugin icons in pixels. |

## Display Name

Each bar can show a semi-transparent display name overlay, useful for identifying bars in multi-bar setups:

| Setting | Type | Default | Description |
|---|---|---|---|
| Show Display Name | Boolean | `true` | Show the bar's display name as a watermark overlay. |
| Display Name Opacity | Decimal | `0.25` | Opacity of the display name text. |
| Display Name Font Size | Number | `12` | Font size for the display name. |
| Display Name Font Weight | Choice | `SemiBold` | Font weight for the display name. |

## Spacing

| Setting | Type | Default | Description |
|---|---|---|---|
| Spacing | Number | `8` | Gap between panels in pixels. |
| Panel Padding | Number | `4` | Internal padding within each panel in pixels. |

## Behaviour (Auto-Hide)

| Setting | Type | Default | Description |
|---|---|---|---|
| Auto-Hide | Boolean | `false` | Hide the bar when the pointer is not near it. |
| Reveal Delay | Number (ms) | `300` | How long the pointer must hover near the bar's edge before it reveals. |
| Reveal Animation | Choice | `Ease Out` | Animation style: **Instant**, **Ease Out**, or **Ease In/Out**. |
| Fade Duration | Number (ms) | `220` | How quickly the bar fades in and out. |
| Reduced Motion | Boolean | `false` | Disable all reveal animations for accessibility. The bar appears instantly. |

## Foreground

| Setting | Type | Default | Description |
|---|---|---|---|
| Text Colour | Colour | *(theme default)* | Custom foreground colour for all text in the bar. Leave empty to follow the theme. |
| Icon Colour | Colour | *(theme default)* | Custom foreground colour for all icons in the bar. Leave empty to follow the theme. |

## Practical Advice

- **Start with readability** — Choose a theme, tint, and background that keeps text legible. Add visual flair after the content is easy to read.
- **Stronger contrast for dense bars** — Bars with many information-heavy plugins (System Monitor, Network Bandwidth, etc.) benefit from higher contrast and simpler backgrounds.
- **Keep typography consistent** — Unless a bar has a special purpose, use the same font family and size across your bars for a cohesive desktop appearance.
- **Use background presets sparingly** — A subtle preset at a low blend value can add personality. A fully opaque animated background on every bar will be visually noisy.
- **Acrylic is context-dependent** — Acrylic looks best when the desktop behind the bar has colour variation. On a solid-colour wallpaper, acrylic has little visible effect — tint is more useful in that scenario.

## Related Pages

- [Bar Manager](Bar-Manager)
- [Block Fall Background](Block-Fall-Background)
- [Docking, Floating, and Auto-Hide](Docking-Floating-and-Auto-Hide)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)
- [Create Your First Bar](Create-Your-First-Bar)