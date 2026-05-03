# Temperature

Temperature is retired from the shipped FluidBars surface. Current packaged builds ship [Hardware Info](Hardware-Info) instead.

## At A Glance

| Detail | Value |
|---|---|
| Category | System |
| Status | Retired from the packaged app |
| Replacement | [Hardware Info](Hardware-Info) |
| Migration path | Add a Hardware Info panel and choose the preset closest to your old layout |

## What Changed

- Hardware Info now covers the supported hardware-monitoring surface for current releases, including compact chips, curated flyout sections, thresholds, diagnostics, and the embedded rich settings editor.
- The packaged app no longer ships the Temperature manifest or runtime binaries.
- No automatic settings migration is provided as part of the packaged-surface replacement. Recreate the view you want in Hardware Info by applying a preset and adjusting items, thresholds, and hardware scopes.

## If You Previously Used Temperature

- Add a new Hardware Info panel from Bar Manager.
- Start from a shipped preset such as `System Overview` or `CPU Focus`.
- Adjust compact-panel items, flyout sections, thresholds, and labels in the Hardware Info `Settings` workspace.
- Use explicit unavailable-state and diagnostics feedback if your machine does not expose the same sensor families.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Hardware Info](Hardware-Info)
- [System Monitor](System-Monitor)
- [GPU Monitor](GPU-Monitor)
