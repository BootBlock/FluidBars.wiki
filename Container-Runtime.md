# Container Runtime

The **Container Runtime / Dev Services** panel gives you a low-noise view of local Docker health on the bar and a flyout for the parts that matter during development: whether the engine is up, how many containers are running, which services are published to localhost, and whether anything looks unhealthy.

## At a glance

- **Provider model** &mdash; Docker is the active provider in this build. Podman and Local Services are reserved by the provider model and currently report as unsupported.
- **Compact display** &mdash; Choose a running-count summary, a generic status, an unhealthy-count view, or the name of the most relevant visible service on the bar.
- **Safe actions** &mdash; The flyout can open published localhost services in your browser, restart a visible container, or open a PowerShell window with recent `docker logs` output.
- **Explicit runtime states** &mdash; Missing CLI, permission problems, disconnected engine state, unhealthy containers, and cached fallback data are surfaced separately instead of collapsing into a generic error.

## What the panel shows

- The bar shows one of the configured compact values, such as `2 up`, `Running`, `1 unhealthy`, `web`, `Setup`, `Engine off`, or `Cached`.
- The flyout exposes:
  - **Engine section** &mdash; Provider, current Docker context, engine state, version, host OS, host name, CPU count, memory, and running/paused/stopped counts when available.
  - **Containers section** &mdash; Visible container cards with image, status, health text, published ports, running duration, and action buttons.
  - **Status section** &mdash; Display state, severity, last-refresh timestamp, cached-data or engine-error copy, and any runtime warnings reported by Docker.

## Settings

| Setting | Default | Notes |
| --- | --- | --- |
| Provider | Docker | Podman and Local Services are reserved and currently report as unsupported. |
| Refresh interval (minutes) | 2 | Clamped to 1&ndash;30. Controls how often the Docker CLI is queried for engine and container state. |
| Maximum visible containers | 6 | Clamped to 3&ndash;12. The flyout still keeps total running counts even if the visible list is capped. |
| Compact display | Running | One of `running`, `status`, `unhealthy`, or `service`. |
| Show provider name | Off | Prefixes compact text with the active provider name when practical. |
| Show only published services | Off | Filters the flyout list to containers that expose a localhost-accessible published port. |
| Show restart actions | On | Hides or shows per-container restart buttons in the flyout. |

## Actions and safety

- **Open service** is only shown when Docker reports a localhost-accessible published TCP port. The panel opens that URL with the default browser.
- **Restart** runs `docker restart <container>` only when you click it explicitly.
- **Logs** opens a PowerShell window with recent `docker logs --tail 100 <container>` output so the main UI stays responsive.

## States and severities

- **Checking** &mdash; Initial startup state before the first Docker poll completes.
- **Setup required** &mdash; Docker is not installed or `docker.exe` is not on `PATH`. The bar reads `Setup` with a warning highlight.
- **Permission denied** &mdash; The CLI is present but the current user cannot query the engine. The bar reads `Denied` with a critical highlight.
- **Disconnected** &mdash; Docker is installed but the engine is not reachable. The bar reads `Engine off` with a warning highlight.
- **Unhealthy** &mdash; One or more running containers are marked unhealthy, or Docker reported warnings. The bar highlights the unhealthy count.
- **Cached data** &mdash; A live query failed after a previous successful refresh. The bar reads `Cached` and the flyout preserves the last known snapshot with explicit stale-data wording.
- **Healthy** &mdash; The engine responded successfully and no warnings or unhealthy containers were detected.

## Privacy and security

- This panel does not store provider tokens or remote credentials.
- Runtime snapshots persist with the panel settings JSON so cached-data fallback can stay explicit after transient failures.
- Open and restart actions are local machine actions driven by the Docker CLI; nothing is sent to a third-party API by the panel itself.

## Related

- [Custom Command Runner](Custom-Command-Runner)
- [GitHub Notifications](GitHub-Notifications)
- [Host Info](Host-Info)