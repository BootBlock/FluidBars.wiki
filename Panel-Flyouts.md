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
- Width and height are persisted independently from position, so the flyout keeps the size you gave it the next time it is shown.

Some plugins choose not to allow resizing for very small or fixed-layout flyouts. In that case, the grips are hidden.

## Right-Click Context Menu

Right-click the drag bar to open the flyout's context menu. The menu opens at the **cursor position**, not at the flyout's edge, so it appears exactly where you clicked. The menu always contains:

| Item | What it does |
|---|---|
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

## Persistence Notes

Flyout position, width, height, and lock state are stored in the panel's settings under a dedicated subkey. Importing or exporting a profile carries this layout state with it. Resetting a panel's settings via the Bar Manager clears the saved flyout layout along with the rest of the panel's state.

## See Also

- [Bar Manager](Bar-Manager)
- [Popouts](Popouts) — for detaching flyout content into a separate, free-standing window
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)
