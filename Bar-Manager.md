# Bar Manager

The Bar Manager is the main configuration surface for creating, editing, and organising bars and their plugin instances in FluidBars. It uses a two-column layout: a hierarchical tree on the left for navigation, and an editor panel on the right for the selected item.

## Opening the Bar Manager

- Right-click the FluidBars system tray icon and choose **Manage Bars**.
- Use the **Open Bar Manager** keyboard shortcut, once you set one in [Settings](Settings-Reference) → Shortcuts. FluidBars sets none by default.

## Layout

### Left Column — Navigation Tree

The left column contains:

- **Toolbar** — Four buttons: Add bar (➕), Remove bar (🗑), Import bar (📥), Export bar (📤).
- **Search / Filter** — A text box at the top for filtering the tree. Press `Ctrl+F` to focus the search box. Press `Escape` to clear the filter.
- **Tree View** — A hierarchical tree listing every bar and its settings. Select an item to open its editor in the right column.

### Right Column — Editor

The right column shows the editor page for the currently selected tree item, with smooth slide transitions when navigating between pages.

## Tree Structure

Each bar in the tree expands into the following structure:

| Node | What it controls |
|---|---|
| **Bar Root** | Summary view showing the bar ID, enabled state, panel count, dock mode, and target display. |
| **Identity** | Bar ID (read-only) and display name. |
| **Layout** | Target display, dock mode, dock edge, orientation, docking order, thickness, floating bounds, reserve screen space, taskbar overlap. |
| **Appearance** | Parent node with child pages: Theme & Window, Acrylic & Tint, Border, Background, Typography, Display Name, Spacing, Behaviour, Foreground. |
| **Panels** | Parent node listing each plugin instance. Each panel has sub-pages: Detail, Settings, Items (conditional), Advanced. |

### Panel Sub-Pages

| Sub-Page | What it shows |
|---|---|
| **Detail** | Sizing mode (fixed, auto-stretch, auto-size), preferred length, horizontal and vertical position, horizontal and vertical content alignment, edge borders. |
| **Settings** | Plugin-specific configuration rendered from the plugin's settings schema. |
| **Items** | Shown only for plugins with managed item lists (e.g. Quick Launch shortcuts, RSS Feed URLs). |
| **Advanced** | Read-only instance IDs (panel instance, plugin, panel type) and a raw JSON editor for direct settings editing. |

## Toolbar Actions

| Action | Description |
|---|---|
| **Add bar** | Creates a new floating bar with a unique ID and selects it in the tree. |
| **Remove bar** | Removes the selected bar after a confirmation dialogue. |
| **Import bar** | Opens a file picker for a `.json` file containing a previously exported bar. The bar is added with de-duplicated IDs so it does not conflict with existing bars. |
| **Export bar** | Opens a save dialogue to export the selected bar as a standalone `.json` file. Useful for backup, sharing, or transferring to another machine. |

Right-click a bar or panel in the tree for additional context-menu actions:

- **Duplicate bar** — Creates a copy of the bar with new unique IDs.
- **Duplicate panel** — Creates a copy of a panel within the same bar.

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+F` | Focus the search / filter box. |
| `Ctrl+1` through `Ctrl+9` | Jump to a bar by its ordinal position in the tree. |
| `Escape` | Clear the search filter. |

## Auto-Save and Live Preview

Changes made in the Bar Manager are **auto-saved** after a short debounce delay. There is no separate "Save" button. The live bar updates in real time as you edit, so you can see the effect of your changes immediately.

If a validation error is detected, an info bar appears at the top of the editor to alert you.

## Tree State Persistence

The expanded and collapsed state of each node in the tree is automatically saved, so the tree looks the same the next time you open the Bar Manager. Tree state is stored locally at `%LOCALAPPDATA%\FluidBars\UiState\bar-manager-tree-state.json`.

## Tips

- **One bar, one job** — Keep each bar focused on a single purpose (e.g. system monitoring, media controls, utility shortcuts) rather than combining everything into one bar. This makes layout easier and keeps the tree manageable.
- **Make one category of changes at a time** — If you are adjusting both appearance and plugin layout, do them in separate passes so issues are easier to spot.
- **Save a profile snapshot first** — Before major redesigns, export the affected bar or note that FluidBars automatically backs up your profile. See [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export).
- **Use the search box** — In profiles with many bars and panels, the filter box (`Ctrl+F`) helps you find specific items quickly.
- **Raw JSON editor** — The Advanced sub-page for each panel instance includes a raw JSON editor. This is useful for debugging or making bulk changes to plugin settings, but be careful — invalid JSON will be flagged on blur.

## Related Pages

- [Create Your First Bar](Create-Your-First-Bar)
- [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)
- [Docking, Floating, and Auto-Hide](Docking-Floating-and-Auto-Hide)
- [Profiles, Backup, Import, and Export](Profiles-Backup-Import-and-Export)