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

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [App Menu Integration Guide](App-Menu-Integration-Guide)
- [App Menu IPC Reference](App-Menu-IPC-Reference)