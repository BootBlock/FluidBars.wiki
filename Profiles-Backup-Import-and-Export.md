# Profiles, Backup, Import, and Export

FluidBars uses a host-managed configuration document that can contain multiple saved profiles. Each saved profile contains bars, panel settings, appearance defaults, commands, and diagnostics settings. The Settings window lets you create, duplicate, rename, delete, and activate these saved profiles without editing JSON by hand.

## What a Profile Contains

A profile is a single JSON document that stores:

- **Profile ID and display name**
- **Bars** — Every bar configuration, including layout, appearance, and all panel instances with their settings.
- **Desktop surfaces** — Every desktop surface and the panels on it.
- **Appearance defaults** — A profile-level default appearance that individual bars can inherit or override.
- **Commands** — Keyboard command bindings.
- **Diagnostics** — Per-profile diagnostics settings (retention days, crash dumps, fault thresholds).

Desktop surfaces belong to a profile in the same way bars do. Activating another profile
replaces the desktop surfaces on screen with that profile's own, and each profile remembers
where you put its surfaces independently of the others.

## Storage Location

The active host configuration document is stored locally at:

```
%LOCALAPPDATA%\FluidBars\Profiles\{profileId}.json
```

The default host configuration file uses the ID `default.profile`.

Inside that JSON document, FluidBars stores:

- The manually selected active-profile ID.
- The list of saved profiles available in the session.
- Each saved profile's bars, commands, appearance defaults, and diagnostics settings.

This means the Profiles section in Settings manages saved layouts inside the current configuration document, not a folder of one-file-per-layout entries.

### Backup Location

Automatic backups are stored alongside the host configuration document:

```
%LOCALAPPDATA%\FluidBars\Profiles\Backups\{profileId}\{timestamp}.json
```

Each backup is a timestamped copy of the host configuration document as it existed just before a save operation. A credential in a panel's settings is stored encrypted for your Windows account, in the backups as in the profile, so a backup restores it on the same Windows account but cannot reveal it anywhere else. When you first start 0.40.0, it encrypts any credential that an earlier version saved in the profile and in its backups.

## Automatic Backups

FluidBars automatically creates a backup every time the configuration document is saved, including Bar Manager saves and Settings-driven profile changes. The process is:

1. Before writing the new configuration, the current file is copied to the Backups directory with a timestamp.
2. The new configuration is written atomically (via a temporary file and rename) to prevent corruption.
3. Backups older than the configured retention count are automatically deleted.

### Backup Count

The number of retained backups is configured in [Settings](Settings-Reference) → Advanced → **Configuration Backup Count**. The default is **3**, with a maximum of **50**. Setting it to **0** disables automatic backups.

### Automatic Recovery

If the main configuration file fails to load, FluidBars automatically iterates through the backup files from newest to oldest and restores the first valid one. The restored backup is written back as the primary configuration file, so the recovery is transparent.

### Files From a Different Version

Every configuration file records the format version that wrote it. FluidBars reads its own format version only, so a file written by a different version is never partly applied.

- **A file from a newer version** — If you run an older version after a newer one, the newer configuration is kept under a new name in the same folder, `{profileId}.newer-version.json`, and FluidBars starts from the newest backup it can read, or from a default layout. A notification tells you which file was kept. Reinstall the newer version and rename that file back to `{profileId}.json` to return to it.
- **A file from a version before the workspace redesign** — Such a file is not migrated. It is kept as `{profileId}.pre-redesign.json` and a default layout is created, with the same notification.
- **Desktop surface and popout window positions** — These are saved beside the configuration and follow the same rule. A file from a newer version is kept as `state.newer-version.json` in its own folder.
- **Importing a settings or profile file** — A file written in a format version this build cannot read is reported in the Settings window with a message that names the version. Nothing is imported.
- **Importing a theme file** — A theme file written in a format version this build cannot read is refused in the same way, with a message that names the version.

### Settings a Newer Version Added

A newer version of FluidBars can add settings that an older version does not know about. When FluidBars opens a file that holds such settings, it keeps them and writes them back unchanged the next time it saves, even after you edit the same bar, panel or profile. It does not apply them, because it does not know what they do.

This applies to your configuration, settings and profile files you import or export, exported bars, theme files, LLM Chat storage, and the Home Assistant panel's chip and badge settings. A theme or a profile that someone shares with you therefore keeps everything they put in it, even if your version cannot use all of it, and passes it on intact when you export it again. Settings are kept from 0.40.0 onwards.

FluidBars never deletes a file it has kept in this way, so the files stay until you remove them.

## Managing Saved Profiles

Use [Settings Reference](Settings-Reference) → **Profiles** to:

1. Create a new blank saved profile.
2. Duplicate an existing saved profile.
3. Rename a saved profile.
4. Delete a saved profile.
5. Activate a saved profile as the manual default layout.

Automatic layout rules in Settings → **Automation** can temporarily switch the effective runtime profile without overwriting that manual default selection.

## Import and Export

Import and export operate at the **bar level**, not the full profile level. This means you can share or transfer individual bars without replacing your entire configuration.

### Exporting a Bar

1. Open the [Bar Manager](Bar-Manager).
2. Select the bar you want to export in the tree.
3. Click the **Export** button (📤) in the toolbar.
4. Choose a save location and filename. The bar is saved as a standalone `.json` file.

The exported file contains a single bar's complete configuration: layout, appearance, all panel instances, and their settings. It never contains a credential, such as an API key or an access token, or a pinned Clipboard History entry, so you can share the file safely. After you import it, enter each credential again in the panel's settings. (From 0.40.0.)

### Importing a Bar

1. Open the Bar Manager.
2. Click the **Import** button (📥) in the toolbar.
3. Select a previously exported `.json` file.
4. The bar is added to your current profile with de-duplicated IDs (bar ID and all panel instance IDs are regenerated) so it does not conflict with existing bars.

### Duplicating

You can also duplicate a bar (or an individual panel) directly within the Bar Manager by right-clicking it in the tree and choosing **Duplicate**. The duplicate is created with new unique IDs.

## Good Practices

- **Keep one simple fallback saved profile** — Have a minimal layout that always works, so you have something to fall back to if an experiment goes wrong.
- **Export milestone layouts** — When your bar setup reaches a state you like, export the bars individually. This gives you explicit recovery points beyond the automatic backup rotation.
- **Use descriptive names** — Give bars meaningful display names so exported files and imported bars are easy to identify.
- **Check backup count** — If you make frequent changes, consider increasing the backup count in Settings so you have more recovery points available.
- **Backups are local only** — Automatic backups and exported files are stored only on the local machine. If you want off-machine backup, copy the exported `.json` files to cloud storage, a USB drive, or another location.

## Related Pages

- [Bar Manager](Bar-Manager)
- [Settings Reference](Settings-Reference)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)
- [Troubleshooting](Troubleshooting)