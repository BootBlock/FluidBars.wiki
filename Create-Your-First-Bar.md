# Create Your First Bar

This guide walks through creating a clean first bar from scratch in the [Bar Manager](Bar-Manager).

## Step-by-Step Setup

### 1. Open the Bar Manager

Right-click the FluidBars tray icon and choose **Manage Bars**, or use your configured keyboard shortcut.

### 2. Add a New Bar

Click the **Add bar** button (➕) in the Bar Manager toolbar. A new bar is created with default settings and selected in the tree.

### 3. Choose a Monitor

Expand the bar in the tree and select **Layout**. Under **Target Display**, choose which monitor should host the bar:

- **Primary Display** — Always targets whichever monitor Windows considers primary. If you rearrange displays, the bar follows.
- **Specific Monitor** — Targets a named monitor by its device ID. If the monitor is disconnected, the bar can optionally fall back to the primary display.
- **Span All Displays** — One bar stretched across every display, as though they were a single wide screen. Docked bars only.
- **Clone To All Displays** — A copy of the bar on every display, each docked to that display's own edge. Docked bars only.

### 4. Set the Dock Mode

Still under Layout, choose how the bar is positioned:

- **Docked** — Attaches to a screen edge. Choose the edge: Top, Bottom, Left, or Right. The bar stretches to fill the full length of that edge.
- **Floating** — Sits at a custom position on the desktop. Drag the bar to move it, or set exact coordinates in the floating bounds fields.

For docked bars, you can also configure:

| Option | What it does |
|---|---|
| Docking Order | When multiple bars dock to the same edge, this controls their stacking order. Lower numbers are closer to the edge. |
| Docked Thickness | The height (for horizontal bars) or width (for vertical bars) in pixels. Leave blank for the default (48 px). |
| Reserve Screen Space | When enabled, the bar claims screen real estate like the Windows taskbar — maximised windows will not overlap it. |
| Allow Taskbar Overlap | When enabled, the bar can overlap the Windows taskbar area. |

### 5. Set the Orientation

Choose **Auto**, **Horizontal**, or **Vertical**:

- **Auto** (default) — The orientation follows the docked edge. Top and bottom edges produce horizontal bars; left and right edges produce vertical bars. Floating bars default to horizontal.
- **Horizontal** / **Vertical** — Force a specific orientation regardless of dock edge.

### 6. Add Plugins

Expand the bar's **Panels** section. Add your first few plugins. Some good starting combinations:

| Purpose | Plugins |
|---|---|
| Minimal status bar | [Clock](Clock), [Calendar and Date](Calendar-and-Date), [Network Status](Network-Status) |
| Utility bar | [Quick Launch](Quick-Launch), [Clipboard History](Clipboard-History), [Notes](Notes) |
| Media bar | [Media Controls](Media-Controls), [Volume](Volume), [Bluetooth](Bluetooth) |
| System monitoring | [System Monitor](System-Monitor), [Hardware Info](Hardware-Info), [Disk Activity](Disk-Activity) |

Each plugin appears as a sub-item under the Panels node in the tree. Select a plugin to configure its specific settings, layout, and sizing.

### 7. Adjust Appearance

Expand the **Appearance** node in the tree. Key areas you may want to customise:

- **Theme & Window** — Follow system theme, or force light or dark. Adjust window opacity and corner radius.
- **Background** — Choose from built-in presets (Aurora Gradient, Northern Lights, Sunset Bloom, and more) or set a custom gradient or background image.
- **Acrylic & Tint** — Control the transparency blur effect and tint colour.
- **Border** — Choose border type, style, colour, and opacity.
- **Typography** — Set font family, size, weight, and icon size.

See [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds) for full details on all options.

### 8. Configure Auto-Hide (Optional)

Under Appearance → **Behaviour**, enable **Auto-Hide** if you want the bar to disappear when not in use. When you hover near the bar's edge, it slides into view. Configure:

- **Reveal Delay** — How long you must hover before the bar appears (default: 300 ms).
- **Animation Style** — Instant, Ease Out, or Ease In/Out.
- **Fade Duration** — How quickly the bar fades in/out (default: 220 ms).
- **Reduced Motion** — Disable animations entirely for accessibility.

### 9. Done

Changes are auto-saved. Close the Bar Manager and interact with your live bar.

## After Setup

- **Auto-hide** — If the bar is in the way, enable auto-hide under Appearance → Behaviour.
- **Create a second bar** — Add another bar targeting a different monitor or edge. Each bar is fully independent.
- **Export your layout** — Once you are happy with the bar, use the **Export** button (📤) in the Bar Manager toolbar to save the bar as a standalone JSON file. This is useful for backup or for transferring the bar to another machine.
- **Duplicate** — Right-click a bar in the tree to duplicate it as a starting point for a second bar with similar settings.

## Related Pages

- [Bar Manager](Bar-Manager)
- [Docking, Floating, and Auto-Hide](Docking-Floating-and-Auto-Hide)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)
- [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds)
- [Plugins Overview](Plugins-Overview)