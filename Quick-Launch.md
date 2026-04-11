# Quick Launch

Quick Launch provides a row of customisable launch buttons for programs, websites, files, and folders. Each button can be configured with a target, label, icon, and visual style, creating a fast-access launcher strip directly from a FluidBars bar.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Variable — depends on the number of buttons |
| Flyout | None — buttons launch directly |
| Works well with | [Web Search](Web-Search), [Clipboard History](Clipboard-History), [Notes](Notes) |

## What It Shows

The panel displays a row of launch buttons. Each button shows an icon and/or label representing its target. Clicking a button opens the configured program, website, file, or folder.

## Supported Targets

Quick Launch buttons can point to:

- **Programs** — Launch any executable (.exe) installed on the system.
- **Websites** — Open a URL in the default browser.
- **Files** — Open a document, spreadsheet, image, or any file in its default application.
- **Folders** — Open a directory in File Explorer.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Style** | Choice | Bordered | Visual style for the launch buttons. **Bordered** adds a visible border around each button. **Borderless** removes borders for a flatter look. **Glass** applies a semi-transparent glass effect. **Flat** uses a minimal flat style. |

Buttons are configured individually through the plugin's configuration interface, where you specify the target path/URL, display label, and icon for each button.

## Common Uses

- **Application launcher** — Create a row of buttons for your most-used applications (browser, editor, terminal, file manager) so they are always one click away from any bar.
- **Project shortcuts** — Set up buttons that open specific project folders, documentation files, or project-specific URLs to reduce context-switching time.
- **Web dashboard strip** — Add buttons for frequently visited web dashboards (email, calendar, analytics, CI/CD) to avoid hunting through browser bookmarks.
- **Task-specific toolbar** — Create a dedicated floating bar or side bar with Quick Launch buttons tailored to a specific workflow — for example, a music production bar with DAW, audio editor, and sample library shortcuts.

## Tips

- Keep the button set focused. Quick Launch is most effective with 3–8 buttons. If you need more than 10, consider splitting them across multiple bars or using a different approach.
- Choose the button style that matches your bar's overall appearance. **Borderless** and **Flat** work well in minimalist bars, while **Bordered** and **Glass** add more visual definition.
- Use descriptive labels or easily recognisable icons so each button's purpose is clear at a glance. A button with no label and a generic icon is harder to identify when you have several.
- Quick Launch pairs naturally with [Web Search](Web-Search) in a utility bar — together they cover both direct launches and web lookups.
- Each bar can have its own Quick Launch instance with different buttons, so you can have a development toolbar on one monitor and a communication toolbar on another.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Web Search](Web-Search)
- [Create Your First Bar](Create-Your-First-Bar)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)