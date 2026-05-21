# Docking, Floating, and Auto-Hide

FluidBars supports three positioning modes: docked bars that attach to a screen edge, floating bars that sit anywhere on the desktop, and auto-hide which keeps any bar hidden until you hover near it.

## Docked Bars

Docked bars attach to the **Top**, **Bottom**, **Left**, or **Right** edge of a monitor. The bar stretches to fill the full length of that edge.

### Docked Settings

| Setting | Description |
|---|---|
| **Edge** | Which screen edge the bar attaches to: Top, Bottom, Left, or Right. |
| **Docking Order** | When multiple bars dock to the same edge of the same monitor, this integer controls their stacking order. Lower numbers are closer to the screen edge. |
| **Docked Thickness** | The height (for horizontal bars) or width (for vertical bars) in pixels. Leave blank for the default of 48 px. You can also set separate thicknesses for horizontal and vertical orientations if the bar switches between them. |
| **Reserve Screen Space** | When enabled, the bar reserves screen real estate — maximised windows will not overlap it, similar to the Windows taskbar. When disabled, maximised windows extend behind the bar. |
| **Allow Taskbar Overlap** | When enabled, the bar can overlap the Windows taskbar area. This is useful when docking to the same edge as the taskbar. |

### When to Use Docked

- You want a consistent, always-available surface anchored to a screen edge.
- You have information or controls that should be visible at all times (clock, system monitors, media controls).
- You want the bar to feel like a natural extension of the desktop, similar to a taskbar.

## Floating Bars

Floating bars can be positioned anywhere on the desktop. They preserve their saved window position and size between sessions.

### Floating Settings

| Setting | Description |
|---|---|
| **Floating Bounds** | The X, Y, Width, and Height of the bar on the desktop. You can set these numerically or simply drag the bar to the desired position. |
| **Per-Orientation Bounds** | If the bar switches between horizontal and vertical orientations, separate floating bounds can be stored for each orientation so the bar returns to the correct position when switching. |

### When to Use Floating

- You want a widget-like panel that sits on the desktop rather than claiming an entire screen edge.
- You have a secondary monitor where a floating bar in a corner is more appropriate than a full-edge dock.
- You want to position the bar near a specific region of the screen — for example, a small media controller near the bottom-right corner.

### Edge-Dock Snap (Drag-to-Dock)

When a floating bar is **unlocked** (the layout is not locked), dragging it close to a monitor edge will snap it to that edge and convert it to a docked bar with the correct orientation. The snap only fires when you release the bar, not while you are still dragging.

- The tolerance (in pixels) is configurable in **Settings → Interface → Edge-Dock Snap Tolerance**. The default is 20 px.
- Edge-dock snap can be disabled entirely from the same Interface settings page.
- Hold **Shift** while dropping the bar to temporarily disable snap, even when the feature is enabled. This is useful when you want to park a floating bar near an edge without docking it.
- Snap is suppressed automatically when the layout is locked, when the bar is already docked, or when window placement editing is not available for the bar's host window.

## Auto-Hide

Auto-hide works with both docked and floating bars. When enabled, the bar is hidden from view until you hover the pointer near its edge (for docked bars) or its position (for floating bars). The bar then slides or fades into view.

### Auto-Hide Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| Auto-Hide | Boolean | `false` | Enable or disable auto-hide for this bar. |
| Reveal Delay | Number (ms) | `300` | How long the pointer must hover near the bar's edge before it reveals. A higher value prevents accidental reveals; a lower value makes the bar more responsive. |
| Reveal Animation | Choice | `Ease Out` | The animation curve for the reveal transition. **Instant** shows the bar immediately. **Ease Out** starts fast and slows down. **Ease In/Out** accelerates and decelerates smoothly. |
| Fade Duration | Number (ms) | `220` | How quickly the bar fades in when revealing and fades out when hiding. |
| Reduced Motion | Boolean | `false` | Disables all reveal animations. The bar appears and disappears instantly, which is useful for accessibility or if you find animations distracting. |

### When to Use Auto-Hide

- You want information available on demand without permanently reserving visible desktop space.
- You have a dense multi-monitor setup and screen space is at a premium.
- You want a bar to be available for occasional use (e.g. a media bar or quick-launch bar) but do not need it visible at all times.

### Auto-Hide Tips

- A **reveal delay** of 300 ms (the default) provides a comfortable balance between responsiveness and accidental activation. If you find the bar appearing when you do not intend it, increase the delay to 500 ms or more.
- If you use auto-hide on a docked bar that **reserves screen space**, the reserved space remains claimed even when the bar is hidden. This means maximised windows still stop short of the edge. If you want windows to reclaim the full screen when the bar is hidden, disable **Reserve Screen Space**.
- **Reduced motion** is recommended if you use a screen reader or prefer no animations. The bar simply appears and disappears without transitions.
- When multiple bars auto-hide on the same edge, their docking order determines which bar is closest to the edge and reveals first.

## Choosing the Right Mode

| Scenario | Recommended mode |
|---|---|
| Primary monitor status bar (clock, system info) | Docked, top or bottom edge |
| Always-visible media controls | Docked, side edge or bottom |
| Occasional-use utility bar | Docked or floating with auto-hide |
| Widget-like floating panel on a secondary monitor | Floating |
| Space-constrained setup | Any mode with auto-hide |
| Full-screen gaming or video | Auto-hide (reveals on hover) |

## Orientation

Bars have an **Orientation** setting that interacts with the dock mode:

- **Auto** (default) — Horizontal for top/bottom edges and floating; vertical for left/right edges.
- **Horizontal** — Force horizontal layout regardless of dock edge.
- **Vertical** — Force vertical layout regardless of dock edge.

When a bar has per-orientation settings (separate thickness or floating bounds for horizontal vs. vertical), switching orientation automatically uses the corresponding values.

## Related Pages

- [Create Your First Bar](Create-Your-First-Bar)
- [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)
- [Bar Manager](Bar-Manager)