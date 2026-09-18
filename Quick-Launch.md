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

## Targets Quick Launch Will Not Run

A bar can be exported to a file, shared, and imported on another machine, and its Quick Launch buttons travel with it. Every button is therefore checked before it is run, and three kinds of button are refused:

- **Network and device paths.** A target written as a network share (`\\server\share\...`, or the same path written with forward slashes) or as a Windows device path is not run, so an imported bar cannot silently start a program held on another machine. A drive letter you have mapped yourself is not affected, so a shortcut to a document on a work drive still works.
- **Protocol addresses on the wrong kind of button.** A **Website** button must open an `http` or `https` address, and nothing else. A **Music** button may open one too, so an internet radio stream still works. A **Program**, **File** or **Music** button must otherwise point at a file or folder on this machine, or at one of the Windows shell addresses that name a location rather than carrying a command: `mailto:`, `ms-settings:`, and `shell:` addresses such as `shell:AppsFolder\…` for a Store app. A target such as `some-app://command` is not run, because Windows would otherwise hand it to whichever application is registered for that protocol, together with the button's arguments and its **Run as administrator** setting.
- **A working directory off this machine.** The **Working directory** setting must name a folder on this machine. Windows looks for the program there before it looks anywhere else, so a remote folder could start a remote program even when the target itself reads as local. Windows also looks there for the libraries a program loads, so a remote folder matters even when the target names its own full path.

Bar Manager applies the same three rules while you edit an item, so you find out at the point you type a target rather than at the point you click the button. A target that will not run is reported under the **Path** box, and a working directory that will not run is reported under the **Working directory** box, each with the reason. The item still saves either way, so you can write a path for a machine or a drive you have not connected yet and come back to it.

A refused button does nothing when you click it. Hover it to see the reason in its tooltip. The reason is also written to the diagnostic log when logging is enabled, along with the target that was refused.

Change the button's target in Bar Manager to a program or file held on this machine, or delete the button.

These rules govern what a button points at, not what it then does. A button that starts a program on this machine can still pass that program any arguments it likes, so treat an imported bar's buttons as you would any other file someone sends you.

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