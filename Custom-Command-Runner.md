# Custom Command Runner

Custom Command Runner executes an arbitrary shell command on a configurable timer and displays its output on the bar. This is the most flexible panel in FluidBars — it turns any CLI tool, PowerShell cmdlet, or script into a bar widget.

## At A Glance

| Detail | Value |
|---|---|
| Category | Utility |
| Panel size | Compact |
| Flyout | Full command output, exit code, and last run timestamp |
| Works well with | [Host Info](Host-Info), [Process Monitor](Process-Monitor), [System Monitor](System-Monitor) |

## What It Shows

The compact panel displays a single line from the command's standard output. By default the first line is shown, but you can choose the last line or a specific line number. When no command is configured, the panel shows a "Not configured" placeholder.

If the command exits with a non-zero exit code, the compact label turns salmon/red to signal an error. If the command times out, the panel shows "Timed out".

The flyout provides:

- **Full output** — the last N lines of stdout (configurable), displayed in a monospaced font inside a scrollable area.
- **Exit code** — optionally shown when the last run has completed.
- **Last run time** — timestamp of the most recent execution.
- **Command subtitle** — the configured command and arguments are shown beneath the title so you always know what's running.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Command** | String | *(empty)* | The command to execute. Leave empty for a "not configured" placeholder. |
| **Arguments** | String | *(empty)* | Command-line arguments passed to the command. |
| **Shell** | Choice | powershell | Shell used to execute the command: `powershell`, `pwsh`, or `cmd`. |
| **Refresh Interval (seconds)** | Number | 30 | How often to re-execute the command. Range: 5–3600. |
| **Max Output Lines** | Number | 20 | Maximum lines of output to retain for the flyout. Range: 1–100. |
| **Compact Display Line** | String | first | Which output line to show on the compact panel: `first`, `last`, or a 0-based line number. |
| **Compact Max Length** | Number | 50 | Truncate the compact label at this many characters. Range: 10–200. |
| **Highlight on Error** | Boolean | On | Highlight the compact panel when the command exits with a non-zero code. |
| **Timeout (seconds)** | Number | 10 | Maximum execution time before killing the command. Range: 1–60. |
| **Working Directory** | String | *(empty)* | Working directory for the command. Leave empty to use the FluidBars directory. |
| **Click Command** | String | *(empty)* | Optional command to run when the compact panel is clicked. Leave empty to open the flyout instead. |
| **Click Arguments** | String | *(empty)* | Arguments for the click command. |
| **Show Exit Code** | Boolean | Off | Show the command exit code in the flyout. |
| **Show Last Run Time** | Boolean | On | Show the timestamp of the last execution in the flyout. |
| **JSON Path** | String | *(empty)* | If non-empty, parse stdout as JSON and extract the value at this dot-notation path (e.g. `$.status`) for the compact display. |

## Common Uses

- **Build status** — Run `git log -1 --format=%s` to display the latest commit message, or query a CI API for the current build status.
- **Container count** — `docker ps -q | Measure-Object -Line | Select-Object -ExpandProperty Lines` to show how many containers are running.
- **Service health** — Poll a local or remote health endpoint with `curl -s http://localhost:8080/health` and use the JSON path setting to extract a status field.
- **Custom sensor readings** — Execute a sensor tool and display its output directly on the bar.
- **Disk usage summary** — `Get-PSDrive C | ForEach-Object { '{0:N1} GB free' -f ($_.Free/1GB) }` for a quick free-space check.
- **Weather from a script** — Run a custom script that fetches weather data and formats it for one-line display.

## Security Note

This panel executes arbitrary commands under the FluidBars process privilege level. It will never elevate beyond the app's own permissions. **You are responsible for the commands you configure.** The panel does not execute anything without explicit user configuration — an empty command setting results in a safe "not configured" state.

## Tips

- Use the **JSON Path** setting to extract a single field from JSON API responses. The path uses simple dot notation: `$.data.status` traverses into nested objects.
- Set a generous **Timeout** for network-dependent commands. A 10-second default may not be enough for slow APIs.
- The **Click Command** setting lets you create a two-command workflow: the refresh command shows status, and clicking the panel triggers an action (e.g. toggling a setting, restarting a service).
- For commands that produce many lines of output, increase **Max Output Lines** and use the flyout to review the full output.
- The `pwsh` shell option uses PowerShell 7+ (cross-platform). If you have both PowerShell 5.1 and 7 installed, choose the appropriate one.
- All commands run with `-NoProfile -NonInteractive` flags (PowerShell/pwsh) or `/C` (cmd) to ensure clean, non-interactive execution.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Host Info](Host-Info)
- [Process Monitor](Process-Monitor)
- [System Monitor](System-Monitor)
