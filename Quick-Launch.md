# Quick Launch

Quick Launch provides a row of customisable launch buttons for programs, websites, files, and folders. Each button can be configured with a target, label, icon, and visual style, creating a fast-access launcher strip directly from a FluidBars bar. Buttons can also be grouped into folders, which open a list of further buttons when you hover over or click them.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Variable — depends on the number of buttons |
| Flyout | One per folder button — lists the items in that folder |
| Works well with | [Web Search](Web-Search), [Clipboard History](Clipboard-History), [Notes](Notes) |

## What It Shows

The panel displays a row of launch buttons. Each button shows an icon and/or label representing its target. Clicking a button opens the configured program, website, file, or folder.

## Folders

A Quick Launch folder groups related buttons under one button on the bar. For example, a **Web** folder can hold the websites you open most, so they take up one place on the bar instead of five.

- Hover over a folder button, or click it, to open its flyout. The flyout lists the items in the folder, each with its icon and label. Click an item to launch it, and the flyout closes.
- A folder can hold other folders. A folder inside the flyout shows a chevron (›); click it to show its items in the same flyout. The row at the top returns to the folder that holds it.
- A folder can be keyboard-driven too: focus the folder button and press **Enter** or **Space** to open it.
- An empty folder still shows on the bar, so you can add items to it later. Its flyout says the folder is empty.

The folder flyout follows the same appearance settings as the other panel flyouts on the bar.

Folders are available from FluidBars 0.40.0.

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

Buttons are configured in Bar Manager, on the panel's **Items** tab, where you specify the target path/URL, display label, and icon for each button.

## Editing Items in Bar Manager

The **Items** tab lists the panel's buttons and folders. Items inside a folder are indented under it; click the chevron beside a folder, or select the folder and press **Left** or **Right**, to hide or show its items.

- **+** adds a new item. **New Item** is selected in the **Label** box, so you can type the name straight away. The drop-down arrow beside **+** offers applications detected on this PC.
- **Add folder** adds a new folder, also ready for you to type its name.
- A new item or folder goes where the selection says: inside the selected folder, after the selected item, or at the end of the list when nothing is selected.
- **Move up** and **Move down** reorder an item within its folder. **Move to folder** moves the selected item or folder into another folder, or back out to the top level.
- **Remove** deletes the selected item. Removing a folder that still holds items asks you to confirm first, because its items are removed with it.

A folder has only a **Label** and a **Glyph**. The launch settings (**Type**, **Path**, **Arguments** and the launch options) apply to the items inside it.

Changes show on the bar as you make them. The list updates as you type a label, and only the button you are editing changes on the bar.

## Common Uses

- **Application launcher** — Create a row of buttons for your most-used applications (browser, editor, terminal, file manager) so they are always one click away from any bar.
- **Project shortcuts** — Set up buttons that open specific project folders, documentation files, or project-specific URLs to reduce context-switching time.
- **Web dashboard strip** — Add buttons for frequently visited web dashboards (email, calendar, analytics, CI/CD) to avoid hunting through browser bookmarks.
- **Task-specific toolbar** — Create a dedicated floating bar or side bar with Quick Launch buttons tailored to a specific workflow — for example, a music production bar with DAW, audio editor, and sample library shortcuts.

## Tips

- Keep the button set focused. Quick Launch is most effective with 3–8 buttons on the bar. If you need more, group related buttons into folders, such as **Web**, **Tools** or **Projects**, so the bar stays short.
- Choose the button style that matches your bar's overall appearance. **Borderless** and **Flat** work well in minimalist bars, while **Bordered** and **Glass** add more visual definition.
- Use descriptive labels or easily recognisable icons so each button's purpose is clear at a glance. A button with no label and a generic icon is harder to identify when you have several.
- Quick Launch pairs naturally with [Web Search](Web-Search) in a utility bar — together they cover both direct launches and web lookups.
- Each bar can have its own Quick Launch instance with different buttons, so you can have a development toolbar on one monitor and a communication toolbar on another.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Web Search](Web-Search)
- [Create Your First Bar](Create-Your-First-Bar)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)