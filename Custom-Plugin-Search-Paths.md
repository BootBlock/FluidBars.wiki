# Custom Plugin Search Paths

FluidBars can load additional plugins from custom directories beyond its built-in plugin set. This is configured in [Settings](Settings-Reference) → Advanced → **Plugin Search Paths**.

## How It Works

The Plugin Search Paths setting is a multi-line text field where you enter one directory path per line. On startup, FluidBars scans these directories for valid plugin manifests in addition to its built-in plugin directory.

Each plugin must contain a `plugin-manifest.json` file that describes the plugin's identity, capabilities, and settings schema. FluidBars validates the manifest structure, checks version compatibility with the host, and registers the plugin if everything passes.

## When to Use This

- **Testing your own plugins** — During plugin development, point FluidBars to your build output directory so new builds are picked up on restart.
- **Optional plugins outside the installation** — Keep optional or experimental plugins in a separate folder so they do not mix with the core installation.
- **Separating stable from experimental** — Use one path for stable third-party plugins and another for plugins you are evaluating.

## How Folders Are Searched

FluidBars searches each path you list, and every folder inside it, for plugin manifests. The search has limits, because a search path is any folder you choose and can be far larger than a plugin collection:

| Limit | Behaviour |
|---|---|
| **Depth** | Folders more than 64 levels below a search path are not searched. |
| **Total folders** | The search stops after visiting 20,000 folders in one search path. Each path has its own allowance, so an oversized path does not stop the others. |
| **Folder links** | A junction or symbolic link is followed only when it leads outside the search path that found it, and only the first time that target is reached. A link back into the same search path is left alone, because the folders it points at are already being searched under their real path. |

A folder the search cannot use does not stop the rest of it. Every other plugin still loads, and the folder appears in [Settings](Settings-Reference) → Plugins as a blocked entry that names the folder and the reason, so you can see why a plugin is missing. These entries cover a search path that does not exist or is not a full path (it must start with a drive letter or a network share), a folder this Windows account cannot read, a folder link that leads onto a folder holding its own search path, and the two limits above. The summary line counts them as skipped search folders, apart from plugin packages. **Copy blocked report** puts the full detail and a suggested fix for every blocked entry on the clipboard, with the skipped folders listed apart from the packages.

## Validation and Safety

FluidBars applies several validation checks to discovered plugins:

| Check | Description |
|---|---|
| **Path traversal** | Manifest paths containing `..` segments are rejected to prevent directory traversal. |
| **File size limit** | Manifest files larger than 256 KB are rejected. |
| **JSON structure** | The manifest must be valid JSON and pass the `PluginManifestValidator` schema checks. |
| **Version compatibility** | The plugin's declared host version range is checked against the running FluidBars version. Incompatible plugins are skipped. |
| **Duplicate detection** | If two plugins share the same plugin ID, the first one discovered wins. Built-in plugins are discovered before custom paths. |

## Tips

- **Use trusted folders only** — Plugins run with the same permissions as FluidBars. Only load plugins from directories you control and trust.
- **Keep paths organised** — One folder per plugin or per collection makes it easier to add, remove, and update individual plugins.
- **Restart required** — Plugin discovery runs at startup. After changing the search paths, restart FluidBars for the changes to take effect.
- **Troubleshooting discovery** — If a plugin does not appear after adding its path, look for a blocked entry in Settings → Plugins first, then check that the manifest file exists, is valid JSON, and passes version compatibility. Enable diagnostic logging in Settings → Debugging for detailed discovery output.
- **Point a path at the plugins, not the drive** — A search path at the root of a drive, or at a folder that holds one, makes FluidBars walk folders that hold no plugin, and can reach the 20,000-folder limit before it finds yours.
- **Reduce paths when troubleshooting** — If you are experiencing plugin issues, temporarily remove all custom paths to confirm the problem is not caused by a third-party plugin.

## Related Pages

- [Settings Reference](Settings-Reference)
- [Plugins Overview](Plugins-Overview)
- [Troubleshooting](Troubleshooting)