# Profiles, Backup, Import, and Export

FluidBars uses a profile-based configuration system. A profile contains all your bars, their panels, appearance settings, and command bindings. FluidBars automatically saves and backs up your profile, and supports bar-level import and export for sharing and recovery.

## What a Profile Contains

A profile is a single JSON document that stores:

- **Profile ID and display name**
- **Bars** — Every bar configuration, including layout, appearance, and all panel instances with their settings.
- **Appearance defaults** — A profile-level default appearance that individual bars can inherit or override.
- **Commands** — Keyboard command bindings.
- **Diagnostics** — Per-profile diagnostics settings (retention days, crash dumps, fault thresholds).

## Storage Location

Profiles are stored locally at:

```
%LOCALAPPDATA%\FluidBars\Profiles\{profileId}.json
```

The default profile has the ID `default.profile`. Each profile is a single JSON file.

### Backup Location

Automatic backups are stored alongside the profiles:

```
%LOCALAPPDATA%\FluidBars\Profiles\Backups\{profileId}\{timestamp}.json
```

Each backup is a timestamped copy of the profile file as it existed just before a save operation.

## Automatic Backups

FluidBars automatically creates a backup every time the profile is saved (which happens on every auto-save in the Bar Manager). The process is:

1. Before writing the new configuration, the current file is copied to the Backups directory with a timestamp.
2. The new configuration is written atomically (via a temporary file and rename) to prevent corruption.
3. Backups older than the configured retention count are automatically deleted.

### Backup Count

The number of retained backups is configured in [Settings](Settings-Reference) → Advanced → **Configuration Backup Count**. The default is **3**, with a maximum of **50**. Setting it to **0** disables automatic backups.

### Automatic Recovery

If the main profile file fails to load (e.g. due to corruption), FluidBars automatically iterates through the backup files from newest to oldest and restores the first valid one. The restored backup is written back as the primary profile file, so the recovery is transparent.

## Import and Export

Import and export operate at the **bar level**, not the full profile level. This means you can share or transfer individual bars without replacing your entire configuration.

### Exporting a Bar

1. Open the [Bar Manager](Bar-Manager).
2. Select the bar you want to export in the tree.
3. Click the **Export** button (📤) in the toolbar.
4. Choose a save location and filename. The bar is saved as a standalone `.json` file.

The exported file contains a single bar's complete configuration: layout, appearance, all panel instances, and their settings.

### Importing a Bar

1. Open the Bar Manager.
2. Click the **Import** button (📥) in the toolbar.
3. Select a previously exported `.json` file.
4. The bar is added to your current profile with de-duplicated IDs (bar ID and all panel instance IDs are regenerated) so it does not conflict with existing bars.

### Duplicating

You can also duplicate a bar (or an individual panel) directly within the Bar Manager by right-clicking it in the tree and choosing **Duplicate**. The duplicate is created with new unique IDs.

## Good Practices

- **Keep one simple fallback profile** — Have a minimal bar configuration that always works, so you have something to fall back to if an experiment goes wrong.
- **Export milestone layouts** — When your bar setup reaches a state you like, export the bars individually. This gives you explicit recovery points beyond the automatic backup rotation.
- **Use descriptive names** — Give bars meaningful display names so exported files and imported bars are easy to identify.
- **Check backup count** — If you make frequent changes, consider increasing the backup count in Settings so you have more recovery points available.
- **Backups are local only** — Automatic backups and exported files are stored only on the local machine. If you want off-machine backup, copy the exported `.json` files to cloud storage, a USB drive, or another location.

## Related Pages

- [Bar Manager](Bar-Manager)
- [Settings Reference](Settings-Reference)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)
- [Troubleshooting](Troubleshooting)