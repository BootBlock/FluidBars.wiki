# Setup Wizard

The Setup Wizard is a guided first-launch experience that walks you through theming FluidBars, creating your initial bar(s), and picking a recommended set of panels. It is packaged as a lazy-loaded feature plugin (`fluidbars.firstparty.setupwizard`) and only loads when needed.

## When it appears

- **First launch.** When `ApplicationSettings.SetupWizardCompleted` is `false`, the wizard auto-launches once after app startup.
- **On demand.** Use the **Re-run setup wizard** button in the bottom-left of the Settings window footer to start it again at any time.

## Window shell

- Resizable, minimum 900x650, centered on each launch.
- Desktop Acrylic backdrop that matches the current `InterfaceTheme` (System/Light/Dark).
- Custom title bar with FluidBars icon and "Setup Wizard" caption. Only the Close button is shown (no minimize/maximize).
- Footer: step pip indicator (bottom-left), **Back**/**Next**/**Finish** (right), with **Skip** offered only on the intro step.
- Stays with your bars. If another application's window covers the wizard, click any bar (or show the bars from the tray icon or a shortcut) and the wizard comes back to the front, just behind the bar. It does not take keyboard focus away, and it never sits on top of other windows on its own.

Closing mid-flow (steps 2+) prompts: **Keep changes**, **Discard changes**, or **Continue setup**.

## Steps

| # | Step | What it does |
|---|---|---|
| 1 | Intro | Explains FluidBars and the wizard. **Skip** is allowed only here and marks the wizard complete. |
| 2 | Theme & accent | Pick `InterfaceTheme` (System/Light/Dark) and an optional accent override. Changes apply live to the wizard window. |
| 3 | Create / edit bar(s) | Multi-bar list with add/remove. Per bar: name, dock, and appearance preset. Updates the live bar window in place. |
| 4 | Plugins | Browse curated categories and toggle recommended panels. Toggling an existing panel is a no-op. |
| 5 | Run at startup | Toggle `StartWithWindows` so FluidBars launches automatically on sign-in. |
| 6 | Keyboard shortcuts | Read-only cheatsheet of current global shortcuts with a deep link to **Settings → Shortcuts**. Shown only when at least one shortcut is set. |
| 7 | Summary / Finish | Read-only recap of bars, theme, startup, and tips. **Finish** sets `SetupWizardCompleted = true`. |

## Walkthrough

### 1. Intro

![Setup wizard – Intro step](assets/setup-wizard/step-1-intro.png)

The intro page is the only place where **Skip** is offered. Skipping marks the wizard complete without touching your bars, theme, or settings — you can always re-run it later from Settings.

### 2. Theme & accent

![Setup wizard – Theme & accent step](assets/setup-wizard/step-2-theme.png)

Pick a theme card (System / Light / Dark). The wizard window updates immediately so you can see the effect. Use **Choose colour…** to override the accent or leave **Using system accent** in place to follow Windows.

### 3. Create / edit bar(s)

![Setup wizard – Create your bars step](assets/setup-wizard/step-3-bars.png)

Add one or more bars, then edit each one's display name, dock position, and appearance preset. The live bar window updates in place — see the [Step 3 detail](#step-3--create--edit-bars) section below for the full behaviour.

### 4. Plugins

![Setup wizard – Plugins step](assets/setup-wizard/step-4-plugins.png)

The first time you reach this step, the wizard adds the recommended plug-ins to your bar. The page opens straight away and shows **Scanning your plug-ins…** with a spinner while it does this, which can take a few seconds. **Back**, **Next** and **Skip setup** are unavailable until it finishes.

Browse curated categories (System & hardware, Productivity, Media, etc.) and toggle the panels you want. Toggling a panel that already exists on the target bar is a no-op — re-running the wizard never duplicates panels. **Discard** removes the plug-ins the wizard added, including from a bar you had before you started.

The **Bar** dropdown at the top of this step is kept in sync with the bar you last edited in step 3, so toggling plug-ins always targets the bar you were just working on.

### 5. Run at startup

![Setup wizard – Run at startup step](assets/setup-wizard/step-5-startup.png)

Enable **Start FluidBars with Windows** to register a per-user startup entry. This writes the FluidBars executable path under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` (per-user, no elevation, no system-wide changes) and FluidBars also re-syncs the entry on every launch so the OS state always matches your preference. The toggle reflects the current `StartWithWindows` setting and can be changed any time from **Settings → General**.

### 6. Keyboard shortcuts

![Setup wizard – Keyboard shortcuts step](assets/setup-wizard/step-6-shortcuts.png)

A read-only cheatsheet of the global shortcuts FluidBars currently uses. The **Customize shortcuts…** link jumps straight to **Settings → Shortcuts** so you can change anything before finishing.

FluidBars sets no shortcuts by default, so the wizard skips this step, and leaves it out of the step dots, while none is set. If you set a shortcut in Settings while the wizard is open, the step appears again the next time you move between steps.

### 7. Summary / Finish

![Setup wizard – Summary step](assets/setup-wizard/step-7-summary.png)

The final page recaps the bars created or edited, theme and startup choices, a couple of usage tips, and a pointer to the Plugin Hub. **Finish** writes `SetupWizardCompleted = true` so the wizard does not auto-launch again on next start.

The tips remind you that you can right-click a panel on any bar to configure, resize, or remove it, and that you can right-click a flyout's **drag bar** for a context menu with **Customise…**, reset position/size, and lock. Per-flyout customisation is covered in full on the [Panel Flyouts](Panel-Flyouts#customising-a-flyout) page.

## Closing the wizard

Closing the wizard with the **X** button on steps 2+ shows the **Leave the setup wizard?** prompt (**Keep changes**, **Discard changes**, **Continue setup**). Choosing **Keep** or **Discard** fully closes the wizard window and releases all of its resources. Re-opening it later from **Settings → Re-run setup wizard** starts a brand-new run from step 1 rather than restoring the previous in-progress state.

## Re-opening the wizard

The wizard auto-launches only on first launch. To open it again at any time:

1. Open **Settings** (tray menu → **Settings**, or your configured shortcut).
2. Scroll to the bottom-left of the Settings window footer.
3. Click **Re-run setup wizard**.

Re-running is safe: any options that are already in the desired state are left alone, and **Discard** rolls back everything you changed during the run.

## Step 3 — Create / edit bar(s)

The third step is the most visually interactive part of the wizard. It manages your bars as you watch them update live.

### Layout

- **Left pane** — list of bars in the wizard, with an **+ Add bar** button. On re-runs, any pre-existing bars are listed under an _Existing bars_ section so they can be edited in place rather than duplicated.
- **Right pane** — detail editor for the selected bar:
  - **Name** — editable text field.
  - **Dock** — segmented choice of **Float**, **Top**, **Bottom**, **Left**, or **Right**. Position changes apply live and can be changed any number of times; floating bars are resized in place using the drag grips on the bar itself (no separate width input).
  - **Appearance preset** — card grid of five frozen presets (see below).
  - **Remove** — deletes the bar (rolled back on Discard if it was an existing bar).

### Appearance presets

Each preset writes a complete `AppearanceProfile` so the live bar updates immediately. Non-identity fields (font family, font size, spacing, etc.) are preserved when switching presets.

| Preset | Description |
|---|---|
| **Acrylic Dark** | Dark theme with a translucent acrylic tint (`#FF0F1014`). |
| **Acrylic Light** | Light theme with a translucent acrylic tint (`#FFF3F3F3`). |
| **Mica** | System theme with the Mica backdrop tint (`#FF202020`). |
| **Glass** | Transparent glass effect (`#FF000000`). |
| **Accent** | Dark theme tinted with the system accent (`#FF0067C0`). |

### Live preview

Every change in step 3 flows through `ISetupWizardHostServices` to the live bar window:

- Renames go through `RenameBarAsync`.
- Dock and width changes go through `UpdateBarDockingAsync`.
- Preset selection goes through `UpdateBarAppearanceAsync`.

The bar window itself is **not** rebuilt — updates ride the existing `BarConfigurationChangedEventArgs` path so you see the change in place, without flicker.

### Discard rollback

The wizard tracks every change so **Discard** returns `bars.json` to exactly what it was when the wizard opened:

- Bars created during the wizard run are deleted.
- Bars that existed before the wizard ran are restored from their original snapshot (taken on the first edit in this run).
- Theme and accent changes from step 2 are reverted.

Running the wizard repeatedly never duplicates bars or panels — toggling an option that is already in the desired state is a no-op.

## Related pages

- [Create Your First Bar](Create-Your-First-Bar)
- [Bar Manager](Bar-Manager)
- [Appearance, Themes, and Backgrounds](Appearance-Themes-and-Backgrounds)
- [Settings Reference](Settings-Reference)
