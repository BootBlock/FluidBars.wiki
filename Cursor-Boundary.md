# Cursor Boundary

Cursor Boundary is a background feature plugin that resists accidental cross-monitor cursor jumps across edges where your bars are docked. It is designed for multi-monitor setups where slight over-travel can move the pointer onto another display.

## At A Glance

| Detail | Value |
|---|---|
| Category | System and Desktop Context |
| Plugin type | Feature |
| Window | Dedicated settings window |
| Works well with | [Docking, Floating, and Auto-Hide](Docking-Floating-and-Auto-Hide), [Focused Window](Focused-Window), [Running Apps](Running-Apps) |

## How It Works

- The feature watches cursor movement continuously when enabled.
- If the cursor crosses onto another monitor through a blocked dock edge, movement is temporarily resisted.
- Keep moving in the same direction and once the configured threshold is reached, the cursor is released and can cross normally.
- After release, an optional cooldown prevents immediate re-blocking.

This gives you a small "intent check" before crossing monitors.

## Settings Window

Use the **Open cursor boundary settings** shortcut from Settings > Shortcuts to open the dedicated feature window.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Enable cursor boundary** | Boolean | Off | Turns cursor-boundary behaviour on or off. |
| **Top threshold (pixels)** | Number | 50 | Required upward travel before release when crossing from the top edge. |
| **Right threshold (pixels)** | Number | 50 | Required rightward travel before release when crossing from the right edge. |
| **Bottom threshold (pixels)** | Number | 50 | Required downward travel before release when crossing from the bottom edge. |
| **Left threshold (pixels)** | Number | 50 | Required leftward travel before release when crossing from the left edge. |
| **Polling interval (ms)** | Number | 8 | Cursor sampling cadence. Lower values react faster but use more CPU. |
| **Release cooldown (ms)** | Number | 180 | Delay before the same direction can block again after a release. |
| **Block Top / Right / Bottom / Left** | Boolean (per edge) | On | Per-edge opt-in. Blocking only applies when a bar is actually docked on that edge. |

## Live Diagnostics

The settings window includes a live diagnostics strip to help tune thresholds:

- **Status**: current runtime state (monitoring, blocking, released, cooldown)
- **Docked edges**: edges currently active from your docked bars
- **Active blocked edges**: overlap of docked edges and enabled edge toggles
- **Last blocked**: direction and travel progress at the most recent block
- **Last released**: direction and timestamp of the most recent release

## Behavior Notes

- Blocking is edge-aware: only edges that currently have docked bars are considered active.
- If no bars are docked on an edge, that edge is ignored even if enabled in the feature settings.
- The feature is profile-aware because docked bar edges come from the active runtime profile.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Docking, Floating, and Auto-Hide](Docking-Floating-and-Auto-Hide)
- [Settings Reference](Settings-Reference)
