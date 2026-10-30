# Panel Flyouts

A *panel flyout* is the small floating popup that appears when you hover (or click) a panel on a bar. Most plugins use a flyout to show richer detail than the panel itself can fit — recent items, charts, controls, or a settings surface.

This page documents the chrome shared by every panel flyout: how to move, resize, lock, and reset it. Plugin-specific flyout content is documented on each plugin's own wiki page.

## At A Glance

| Detail | Value |
|---|---|
| Feature | Shared flyout chrome (move, resize, lock) |
| Managed from | The flyout itself — drag bar at the top, sizing grips at the bottom corners, right-click context menu |
| State persistence | Position, width, height, and lock state are restored on next show and across app restarts |
| Scope | Per-panel-instance — every panel remembers its own flyout layout |

## Settings and Pin Buttons

The **Settings** and **Pin** buttons at the top-right of a flyout stay hidden until the pointer enters the flyout. They fade in as the pointer enters and fade out as it leaves. They also show while one of them has the keyboard focus. On a desktop surface, every button at the top-right fades in the same way.

## Moving a Flyout

The thin strip across the top of every flyout is the **drag bar**. Press and hold the left mouse button on it, then drag to reposition the flyout anywhere on screen.

- The drag bar is intentionally subtle so it does not compete with the flyout's content. Hovering over it brightens it slightly.
- The cursor changes to the four-way move cursor while you are over the drag bar (and while a drag is in progress).
- A flyout that has been moved stays at its custom position the next time it is shown, even after the app restarts.

If a flyout has never been moved, it appears next to its panel using the default placement for that bar (above, below, or to the side, depending on the bar's edge).

## Resizing a Flyout

Two small triangular **sizing grips** sit in the bottom-left and bottom-right corners of every resizable flyout. Drag a grip to resize the flyout.

- The bottom-right grip resizes from the right and bottom edges — the top-left corner stays put.
- The bottom-left grip resizes from the left and bottom edges — the **top-right corner stays put**, so the right edge of the flyout does not jump while you drag.
- The cursor changes to the matching diagonal-resize cursor while hovering over a grip.
- There is no smallest or largest size: a flyout can be made as small or as large as you like.
- Width and height are persisted independently from position, so the flyout keeps the size you gave it the next time it is shown.

Some plugins choose not to allow resizing for very small or fixed-layout flyouts. In that case, the grips are hidden.

## Right-Click Context Menu

Right-click the drag bar to open the flyout's context menu. The menu opens at the **cursor position**, not at the flyout's edge, so it appears exactly where you clicked. The menu always contains:

| Item | What it does |
|---|---|
| **Customise…** | Opens the per-flyout customisation window — a live-preview settings surface for this single flyout. See [Customising a Flyout](#customising-a-flyout) below. |
| **Reset Position** | Clears the saved custom position so the flyout returns to its default placement next to its panel. Disabled if the flyout has not been moved, or if the flyout is locked. |
| **Reset Size** | Clears the saved custom width and height so the flyout returns to the size the plugin computes from its content. Disabled if the flyout has not been resized, or if the flyout is locked. |
| **Lock** | Toggle. When checked, the flyout cannot be moved or resized — the drag bar stops accepting drags and the sizing grips are hidden. The lock state is persisted and restored on next show. |

The context menu remains available even when the flyout is locked, so you can always uncheck **Lock** to regain control.

## Locking a Flyout

Locking is useful when you have arranged a flyout exactly where you want it and do not want to accidentally drag or resize it while interacting with its content.

- A locked flyout still opens, closes, and refreshes content normally.
- The drag bar stays visible but does not respond to mouse drags.
- The sizing grips are hidden so the corners cannot be grabbed.
- **Reset Position** and **Reset Size** are disabled while the flyout is locked.
- If you lock a flyout while a drag or resize is in progress, the in-progress interaction ends immediately and the current position and size are saved.

## Customising a Flyout

Choosing **Customise…** from the context menu opens the **flyout customisation window** — a settings surface dedicated to *this one flyout instance*. It is laid out like the Bar Manager: a navigation tree on the left, the selected section's editors on the right.

The window is **modeless and live**: the flyout it belongs to stays open while the window is up, and every change you make is applied to the flyout immediately and saved as you go. There is no separate "OK"/"Apply" step for individual fields — close the window when you are done.

### Inherit / reset model

Every setting in the window is an **override on top of the bar's appearance and behaviour defaults**. A field that you have not touched is *inherited* from the bar — its editor shows the inherited value and is labelled accordingly. As soon as you change a field it becomes an explicit override for this flyout and stops following the bar default.

- Each section has a **Reset all overrides** button that clears that section's overrides and returns those fields to inheriting from the bar.
- The window footer has a **Reset all overrides** button that clears *every* override for the flyout in one step, returning it to a pure bar-default flyout.
- Resetting never changes the bar's own appearance defaults; it only removes this flyout's overrides. Precedence is always: this flyout's override → bar default.

### Sections

| Section | What you can change |
|---|---|
| **General** | The flyout's display name (used in diagnostics and window titles). |
| **Appearance** | Backdrop material (Acrylic / Mica / Solid), background colour and opacity, and the other theme values, layered on top of the bar's appearance. |
| **Behaviour & Timing** | Hover open delay and close delay (in milliseconds). |
| **Geometry** | Repositioning and screen-constrain toggles, placement mode and gap, min/max width and height (any number of pixels, with 0 meaning no limit), and per-edge padding. Size and position changes preview live. |
| **Chrome** | Whether the flyout starts pinned, and whether the pin button and drag handle are shown. These apply the next time the flyout opens. |
| **Content** | Plugin-specific options, when the plugin supplies them. The section is hidden entirely for plugins that do not implement the customisation contract. (For example, the Stock Ticker flyout exposes toggles and counts here.) |

### Apply scopes

By default, changes apply to **this flyout only**. The window footer also lets you copy the current set of overrides outward:

| Scope | Effect |
|---|---|
| **This flyout** (default) | Overrides stay on this single flyout instance. |
| **Apply to this bar** | Copies this flyout's overrides onto every other flyout on the *same bar*. |
| **Apply to all flyouts** | Copies this flyout's overrides onto *every* flyout across all bars. |

Applying a scope copies the override bag onto the targeted flyouts and persists it for each — it does not change any bar's saved appearance defaults, so flyouts that you have not targeted keep inheriting as before.

## Collapsible Sections

Many flyouts group their content into sections with a header you can click to collapse or expand. Each panel remembers which of its sections you left collapsed, and restores them the next time the flyout opens and after a restart.

## Persistence Notes

Flyout position, width, height, and lock state are stored in the panel's settings under a dedicated subkey, and the collapsed sections alongside them. Importing or exporting a profile carries this layout state with it. Resetting a panel's settings via the Bar Manager clears the saved flyout layout along with the rest of the panel's state.

## See Also

- [Bar Manager](Bar-Manager)
- [Popouts](Popouts) — for detaching flyout content into a separate, free-standing window
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)
