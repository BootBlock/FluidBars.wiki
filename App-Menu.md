# App Menu

App Menu surfaces per-application menu items in a macOS-style menu bar and follows the currently focused application.

## At A Glance

Use this plugin when you want external applications to publish structured menu categories and actions into FluidBars.

## Common Uses

- Reproducing a shared menu-bar experience across desktop applications
- Surfacing app-specific actions without embedding custom controls into every bar
- Connecting external applications to FluidBars through the published IPC contract

## Notes

- External applications can register menu categories and items through the named pipe or local HTTP transport.
- The panel switches menus as the foreground app changes.
- Supported item types include text, toggle, separator, and submenu items.

## Menus For Any App (Profiles)

An application that does not publish its own menu can still have one. App Menu matches a *profile* to the focused application and shows the profile's categories and items. A profile item runs a keyboard shortcut, a UI Automation action, or a command (never from an imported community profile).

- **Create a profile.** When the focused app has no menu, select the **Create profile for this app** button (the pencil) in the App Menu panel. App Menu creates a profile with a **Start Here** category and opens the profile editor at its starter item.
- **Add commands.** On the editor's **Menu** tab, select an item and select **Add action** to choose what it does, then select **Save**. The bar shows the saved menu straight away.
- **Unfinished menus.** While a profile you can edit has no actions at all, as a new one does, selecting one of its items opens the editor at that item. Once the profile has actions, an item without one is a plain label.
- **Trust.** A profile you create is not trusted at first, so its actions do not run. Review its actions, then turn on **Trusted** on the **Trust & Security** tab. The first time you select an action of an untrusted profile, App Menu opens that tab.
- **Edit later.** Right-click the App Menu panel and select **Edit _App_ Menu…** to open the editor at the profile on show (**View _App_ Menu…** for a built-in or imported profile, which cannot be changed), or **Manage Profiles…** to see every profile.
- **Item IDs.** Every item needs an ID that no other item in the same profile uses. The editor creates one for each new item. A profile from an earlier release that repeats an ID still loads, and App Menu gives the repeat a new ID.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [App Menu Integration Guide](App-Menu-Integration-Guide)
- [App Menu IPC Reference](App-Menu-IPC-Reference)