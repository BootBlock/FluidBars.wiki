# Popouts

Popouts let you detach a panel's flyout content into a separate, free-standing window. This keeps that content visible and interactive while you continue using the bar and other panels normally. You manage popouts directly from the Bar Manager toolbar.

## At A Glance

| Detail | Value |
|---|---|
| Feature | Popout windows |
| Managed from | Bar Manager toolbar → Popouts button |
| Keyboard shortcut | `Ctrl+Alt+L` toggles lock on the first open popout |
| State persistence | Window position, size, and lock state restored on app restart |
| Available to | Any panel plugin that implements `IPopoutService` |

## How Popouts Work

When a panel provides popout support, it registers one or more popout descriptors with the popout infrastructure. Each descriptor specifies a title, default window bounds, and the content to display in the popout window.

The **Popouts** toolbar button in the Bar Manager shows a flyout listing every registered popout across all panels and bars. Each entry displays:

- The popout title
- Current status (Closed, or Open with bounds and lock state)
- Controls to **Activate** (bring to front), **Open/Close**, and **Lock/Unlock**

Opening a popout creates a new WinUI window with the panel's flyout content. The popout window behaves like any other desktop window — you can move, resize, minimise, and close it. Closing the popout window (via its title bar or the toolbar) returns the content to the panel's normal flyout.

## Managing Popouts via the Bar Manager

The Popouts toolbar button appears in the Bar Manager toolbar alongside Add, Remove, Import, and Export. Click it to open the flyout:

1. **Open a popout** — Click **Open** next to a popout entry. The popout window appears at its configured position and size.
2. **Close a popout** — Click **Close** in the flyout (or use the popout window's title bar). The flyout updates to show "Closed" status.
3. **Activate a popout** — Click **Activate** to bring an already-open popout window to the front, even if it is behind other windows.
4. **Lock a popout** — Click **Lock** to fix the popout window's position and size. When locked, the window cannot be moved or resized. Click **Unlock** to restore normal window behaviour.

The flyout refreshes automatically every 300 ms, so status changes (Open/Closed, lock state, bounds) appear within one polling cycle.

## Keyboard Shortcut

| Shortcut | Action |
|---|---|
| `Ctrl+Alt+L` | Toggles the lock state of the first open popout in the list |

If no popouts are open, the shortcut does nothing. If multiple popouts are open, the shortcut acts on the first one (alphabetically by title).

## Lock Behaviour and Window Restoration

When you lock a popout window:

- The window position and size are frozen — the user cannot move or resize the locked window.
- The lock state, window position, and window size are persisted to disk.
- On the next app launch, `PopoutRestoreCoordinator` reads the persisted state and reopens the popout at the same position and size, with the lock state honoured.
- The popout remains locked until you unlock it via the toolbar flyout or the `Ctrl+Alt+L` shortcut.

Lock state is stored per-popout in a JSON document managed by `PopoutStateStore`. Each popout is uniquely identified by its host profile, source bar, plugin ID, panel type, panel instance, and popout key. This means:

- The same panel on two different bars can have independent popout states.
- Removing a panel from its bar and re-adding it later restores its popout state (assuming the same key and instance match).
- Popout state survives updates and restarts without manual configuration.

## Creating a Popout in a Custom Panel Plugin

To add popout support to your custom panel plugin, implement `IPopoutService` (defined in `FluidBars.PluginModel.WinUI`) and register your popout descriptors with the `PanelPopoutManager`.

### Step 1: Define a popout descriptor

Create a `PopoutDescriptor` that describes your popout window:

```csharp
var descriptor = new PopoutDescriptor
{
    Key = "my-popout",
    Title = "My Panel Details",
    DefaultWidth = 400,
    DefaultHeight = 300,
    ContentFactory = () =>
    {
        // Return the UIElement to display in the popout window
        return new TextBlock { Text = "Hello from popout!" };
    }
};
```

- **Key** — A unique string identifying this popout within your panel.
- **Title** — Display name shown in the Popouts toolbar flyout.
- **DefaultWidth / DefaultHeight** — Initial window size when the popout first opens.
- **ContentFactory** — A factory that returns the `UIElement` to host in the popout window.

### Step 2: Register the descriptor

Register your descriptor with the `PanelPopoutManager`, which you access through your panel's service provider:

```csharp
var popoutManager = serviceProvider.GetRequiredService<PanelPopoutManager>();
popoutManager.RegisterPopout(panelKey, descriptor);
```

Call `RegisterPopout` during your panel's initialisation. Each panel can register multiple popouts with different keys.

### Step 3: Unregister on panel unload

When your panel is removed or the bar is closed, the popout infrastructure automatically cleans up your registrations and closes any open popout windows your panel owns. You do not need to manually unregister unless you are dynamically adding and removing popouts during the panel's lifetime.

### Important Notes

- `PanelPopoutManager` is scoped per bar, so popouts registered by a panel on one bar are independent of popouts registered by the same panel on another bar.
- The popout's content factory is invoked each time the popout window is created. If your content is expensive to build, cache it appropriately.
- Popout window lifetime is tied to the owning panel. Removing the panel from the bar configuration closes any open popout windows and removes their entries from the toolbar flyout.

## Multiple Plugins and Cross-Plugin Dispatch

The popout toolbar flyout shows popouts from all plugins across all bars, ordered alphabetically by title. Opening a popout dispatches to the correct plugin's `IPopoutService` implementation via the broker's target service resolution. This means:

- Popouts from different plugins (e.g., System Monitor's histogram and Process Monitor's ranked list) coexist in the same flyout.
- Opening, closing, locking, and activating each popout is handled independently by its owning plugin.
- Removing a panel from one bar does not affect popouts from other bars or other plugins.

## Removal and Cleanup

When you remove a panel from the bar configuration:

1. All popout windows owned by that panel are closed.
2. All popout descriptor registrations are removed.
3. The Popouts toolbar flyout no longer lists those entries.
4. No leaked `ScopedWinUiPopoutService` or broker registrations remain in memory.

## Related Pages

- [Bar Manager](Bar-Manager)
- [Plugins Overview](Plugins-Overview)
- [System Monitor](System-Monitor)
- [Process Monitor](Process-Monitor)
- [Troubleshooting](Troubleshooting)