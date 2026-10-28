# Docking, Floating, and Auto-Hide

FluidBars supports three positioning modes: docked bars that attach to a screen edge, floating bars that sit anywhere on the desktop, and auto-hide which keeps any bar hidden until you hover near it.

## Choosing Which Displays a Bar Appears On

Every bar has a **Target Display** setting on its Layout page. It decides which monitor — or monitors — the bar appears on.

| Target Display | What you get |
|---|---|
| **Primary Display** | One bar on whichever monitor Windows currently treats as primary. Change the primary display and the bar follows. |
| **Specific Monitor** | One bar pinned to a named monitor. If that monitor is disconnected, **Use Fallback** decides whether the bar moves to the primary display or disappears until the monitor is back. |
| **Span All Displays** | One bar stretched across every display, as though they were a single wide screen. |
| **Clone To All Displays** | A copy of the bar on every display, each one docked to that display's own edge. The copies share a single configuration, so editing the bar changes all of them at once. |

**Span All Displays** and **Clone To All Displays** both need a docked bar, so they are unavailable while the bar's Dock Mode is Floating. A floating bar has one explicit position, which neither option can mean anything for.

A few things worth knowing about the two multi-display options:

- **Cloned bars share everything except position.** Panels, appearance, auto-hide and hotkeys are one configuration. A hotkey that shows, hides or toggles the bar acts on every copy at once.
- **A spanned bar covers the whole desktop rectangle.** If your displays are not aligned in a neat row — one sitting higher than the other, or of different heights — a spanned bar will run through desktop space that no display occupies, and those parts of it are simply off-screen. Clone To All Displays is usually the better choice for a staggered arrangement.
- **A spanned bar cannot reserve screen space while more than one display is connected.** Windows reserves work area one display at a time, and a window can hold only one reservation, so **Reserve Screen Space** has no effect on a bar spanning several displays, and maximised windows extend behind it. Use **Clone To All Displays** when you need every display's maximised windows to stop short of the bar, because each copy reserves space on its own display. On a single display there is nothing to span, so the bar reserves space normally.
- **Spanned and per-display bars stack together.** A spanned bar and a bar docked to one display's matching edge share a single docking order along that edge, so they sit behind one another rather than overlapping.
- **A spanned bar keeps clear of every taskbar it crosses.** One window cannot dodge a taskbar on one display and not on another, so a spanned bar stops short of the worst case on each side. On a setup where only one display has a taskbar, that leaves a matching strip unused on the others.

## Layout Memory Across Display Changes

FluidBars remembers where your bars sit under each display arrangement it has seen. Undock a laptop and the bars rearrange for the built-in screen; dock it again and they go back to where you had them, rather than piling onto the primary display.

- An **arrangement** is the set of monitors present, their positions and sizes, and which one is primary. Changing a monitor's resolution or moving it in Windows' display settings makes a new arrangement.
- FluidBars remembers the sixteen most recent arrangements. The least recently used one is forgotten when a new one arrives.
- The memory covers where each bar sits: its target display, dock mode, edge, order, thickness and partial-span settings. Panels, appearance and behaviour settings are not affected, because they do not change with the displays.
- An arrangement you have never used before starts from wherever your bars already are, so nothing moves unexpectedly the first time.
- A bar you added since an arrangement was last used keeps its current position when that arrangement returns.

## Docked Bars

Docked bars attach to the **Top**, **Bottom**, **Left**, or **Right** edge of a monitor. The bar stretches to fill the full length of that edge.

### Docked Settings

| Setting | Description |
|---|---|
| **Edge** | Which screen edge the bar attaches to: Top, Bottom, Left, or Right. |
| **Docking Order** | When multiple bars dock to the same edge of the same monitor, this integer controls their stacking order. Lower numbers are closer to the screen edge. |
| **Docked Thickness** | The height (for horizontal bars) or width (for vertical bars) in pixels, at any size from 1 px up. The top and bottom edges share one thickness and the left and right edges share another, so a bar you move between a horizontal and a vertical edge keeps the thickness you gave each. A bar takes 48 px on the top or bottom edge and 104 px on the left or right edge until you change it. |
| **Reserve Screen Space** | When enabled, the bar reserves screen real estate — maximised windows will not overlap it, similar to the Windows taskbar. When disabled, maximised windows extend behind the bar. |
| **Allow Taskbar Overlap** | When enabled, the bar can overlap the Windows taskbar area. This is useful when docking to the same edge as the taskbar. |

### Resizing a Docked Bar on the Desktop

Drag the inner edge of a docked bar (the edge away from the screen edge) to make it thicker or thinner. The outer edge stays on the screen edge. The bar can be any thickness up to the size of its monitor, and the thickness you leave the bar at is saved and restored when FluidBars starts again. You can drag a bar as thin as 1 px: the grip then takes the inner half of the bar, so you can still drag it thicker.

### When to Use Docked

- You want a consistent, always-available surface anchored to a screen edge.
- You have information or controls that should be visible at all times (clock, system monitors, media controls).
- You want the bar to feel like a natural extension of the desktop, similar to a taskbar.

## Floating Bars

Floating bars can be positioned anywhere on the desktop. They preserve their saved window position and size between sessions.

Drag any edge or corner of a floating bar to resize it. There is no smallest or largest size: a bar can be larger than its monitor, and it keeps that size when FluidBars starts again. If the monitor arrangement changes so that the bar is no longer on screen, FluidBars moves it back onto its monitor without changing its size.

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

When a floating bar is **unlocked** (see [Locking a Bar](#locking-a-bar)), dragging it close to a monitor edge will snap it to that edge and convert it to a docked bar with the correct orientation. The snap only fires when you release the bar, not while you are still dragging.

- The tolerance (in pixels) is configurable in **Settings → Interface → Edge-Dock Snap Tolerance**. The default is 20 px.
- Edge-dock snap can be disabled entirely from the same Interface settings page.
- Hold **Shift** while dropping the bar to temporarily disable snap, even when the feature is enabled. This is useful when you want to park a floating bar near an edge without docking it.
- Snap is suppressed automatically when the bar is locked, when the bar is already docked, or when window placement editing is not available for the bar's host window.

## Locking a Bar

Right-click a bar and choose **Layout > Lock** to lock it. A locked bar cannot be dragged, resized or docked by dragging, and its panels cannot be reordered or resized. Choose **Layout > Lock** again to unlock it.

The lock belongs to the bar, so each bar locks on its own, and it is saved: a locked bar stays locked when FluidBars starts again. The **Layout > Dock** and **Layout > Orientation** menu items still apply to a locked bar, because they are deliberate choices rather than accidental drags.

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

## When a Bar Runs Out of Room

A bar has a fixed length, and its panels can ask for more room than it has. The **Panel Overflow** setting on the Layout page decides what happens then.

| Panel Overflow | What you get |
|---|---|
| **Clip Overflowing Panels** | The panels are squeezed into the room available, and whatever still does not fit is cut off at the end of the bar. This is the default. |
| **Scroll Along The Bar** | Every panel keeps the size it asked for, and the bar scrolls along its length so you can reach the ones past the end. A slim scrollbar appears along the bar when there is more to see. |

Use **Scroll Along The Bar** when you have more panels than a screen edge can hold and you would rather reach them than lose them. The bar's thickness is unaffected either way — a scrolling bar is exactly as thick as a clipping one.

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