# Panels, Layout, and Alignment

Each plugin instance (panel) inside a bar has its own layout settings, so the same plugin can look and behave differently in different bars. Panel layout is configured by selecting a panel in the [Bar Manager](Bar-Manager) tree and opening its **Detail** sub-page.

## Sizing Modes

Every panel uses one of three sizing modes:

| Mode | Description |
|---|---|
| **Fixed Preferred Length** | The panel has a specific width (horizontal bars) or height (vertical bars) in pixels. Default: 120 px. Use this when you want a panel to occupy a known amount of space. |
| **Auto Stretch** | The panel expands to fill any remaining space in the bar. If multiple panels have auto-stretch enabled, they share the remaining space equally. Use this for panels that benefit from extra room, such as [Media Controls](Media-Controls) or a search box. |
| **Auto Size to Content** | The panel resizes itself to fit its content. The panel grows and shrinks dynamically as its content changes (e.g. a clock label that varies in length). Use this when you want the panel to take only as much space as it needs. |

### Preferred Length

When using **Fixed Preferred Length** mode, you set the preferred length in pixels. This is the width for horizontal bars and the height for vertical bars. The default is 120 px. If the bar is too short to accommodate all panels at their preferred lengths, panels may be compressed.

## Position

You can control where a panel sits within the bar's layout:

| Setting | Options | Description |
|---|---|---|
| **Horizontal Position** | Default, Start, End | Where the panel is placed along the horizontal axis. Use Start to push it to the left, End to push it to the right. |
| **Vertical Position** | Default, Start, End | Where the panel is placed along the vertical axis. Use Start to push it to the top, End to push it to the bottom. |

**Default** places the panel in its natural order alongside other panels. **Start** and **End** let you anchor panels to specific sides of the bar — for example, placing a clock at the right end of a horizontal bar.

## Content Alignment

The **Content Alignment** setting controls how the plugin's content is aligned within its panel boundary:

| Option | Description |
|---|---|
| Default | The plugin decides its own alignment (most plugins centre their content). |
| Start | Content aligns to the left (horizontal bars) or top (vertical bars). |
| Centre | Content is centred within the panel. |
| End | Content aligns to the right (horizontal bars) or bottom (vertical bars). |

This is useful when a panel has more space than its content needs (e.g. an auto-stretch panel displaying a short label).

## Edge Borders

Edge borders add visible dividers between panels:

| Option | Description |
|---|---|
| None | No dividers. |
| Start | A divider on the left (horizontal) or top (vertical) edge of the panel. |
| End | A divider on the right (horizontal) or bottom (vertical) edge of the panel. |
| Both | Dividers on both edges. |

Edge borders are useful for visually separating groups of related panels without adding spacing.

## Layout Tips

- **Group related plugins together** — Place plugins that serve the same purpose adjacent to each other (e.g. Clock + Calendar, System Monitor + Hardware Info). Use edge borders or spacing to separate groups.
- **Mix sizing modes carefully** — A bar with all auto-stretch panels distributes space evenly, which may not be what you want. Typically, one or two panels should auto-stretch while others use fixed or auto-size.
- **Reserve the centre for at-a-glance info** — If you have a long horizontal bar, push status-type plugins (clock, network status) toward the centre where they are easy to scan, and action-type plugins (quick launch, media controls) toward the edges.
- **Use auto-size for variable content** — Plugins that display dynamic text (clock, weather, stock tickers) work well with auto-size so the panel is never too wide or too narrow for the content.
- **Start small, then adjust** — Add a few panels, check the live preview, and tune sizing. It is easier to get a good layout with fewer panels first and add more incrementally.
- **Panel padding and bar spacing** — These are configured in the bar's Appearance → Spacing settings, not per-panel. They apply globally to all panels in the bar. See [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds).

## Related Pages

- [Create Your First Bar](Create-Your-First-Bar)
- [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds)
- [Bar Manager](Bar-Manager)
- [Plugins Overview](Plugins-Overview)