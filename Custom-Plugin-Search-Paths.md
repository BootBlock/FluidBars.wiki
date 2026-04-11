# Custom Plugin Search Paths

FluidBars can load additional plugins from custom directories beyond its built-in plugin set. This is configured in [Settings](Settings-Reference) → Advanced → **Plugin Search Paths**.

## How It Works

The Plugin Search Paths setting is a multi-line text field where you enter one directory path per line. On startup, FluidBars scans these directories for valid plugin manifests in addition to its built-in plugin directory.

Each plugin must contain a `plugin-manifest.json` file that describes the plugin's identity, capabilities, and settings schema. FluidBars validates the manifest structure, checks version compatibility with the host, and registers the plugin if everything passes.

## When to Use This

- **Testing your own plugins** — During plugin development, point FluidBars to your build output directory so new builds are picked up on restart.
- **Optional plugins outside the installation** — Keep optional or experimental plugins in a separate folder so they do not mix with the core installation.
- **Separating stable from experimental** — Use one path for stable third-party plugins and another for plugins you are evaluating.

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
- **Troubleshooting discovery** — If a plugin does not appear after adding its path, check that the manifest file exists, is valid JSON, and passes version compatibility. Enable diagnostic logging in Settings → Debugging for detailed discovery output.
- **Reduce paths when troubleshooting** — If you are experiencing plugin issues, temporarily remove all custom paths to confirm the problem is not caused by a third-party plugin.

## Related Pages

- [Settings Reference](Settings-Reference)
- [Plugins Overview](Plugins-Overview)
- [Troubleshooting](Troubleshooting)