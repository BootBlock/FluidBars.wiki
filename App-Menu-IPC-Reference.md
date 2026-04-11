# App Menu IPC Reference

This page documents the public App Menu IPC contract used by external applications that publish menus into the FluidBars App Menu plugin.

## Protocol Version

The current protocol version is `1`.

## Transports

- Named Pipe: `\\.\pipe\FluidBars.AppMenu`
- HTTP: `http://127.0.0.1:{port}/api/v1/...`

The preferred HTTP port is `48620`. If that port is unavailable, FluidBars writes the actual endpoint to `%LOCALAPPDATA%\FluidBars\appmenu-endpoint.json`.

Example discovery file:

```json
{
	"httpPort": 48620,
	"pipeName": "FluidBars.AppMenu",
	"version": 1
}
```

## Named Pipe Message Framing

Named Pipe messages use a length-prefixed UTF-8 JSON payload:

```text
[4 bytes little-endian uint32 length][UTF-8 JSON payload]
```

The pipe is duplex. Responses and callback events use the same connection.

## Caller Validation

- Named Pipe callers are identified by process ID using the pipe client process check.
- HTTP callers must provide an `X-FluidBars-PID` header. FluidBars validates the supplied PID against the owning TCP connection.
- When window ownership validation is enabled, HWND-targeted operations are also checked against the caller process.

## Request Envelope

Requests use a JSON object with `version`, `action`, and `params`.

Minimal example:

```json
{
	"version": 1,
	"action": "register",
	"params": {
		"appName": "My App",
		"callbackModes": ["ipcChannel"]
	}
}
```

## Required First Action

The first request on a new connection must be `register`.

Common `register` fields:

- `appName`
- `instanceMode`
- `callbackModes`
- `callbackUrl` when using callback URLs
- `callbackPayloadFields`
- `gracePeriodSeconds`
- `windowHwnd`

## Menu Publishing

After registration, the common next step is `setCategories`, which replaces the full menu definition for the registered application.

Menu items support the public item types described for the plugin, including text, toggle, separator, and submenu entries.

## Integration Guidance

- Use Named Pipe when you want a local, always-available integration path.
- Use HTTP when your integration environment is a better fit for local HTTP calls.
- If your app uses the HTTP transport, read the discovery file when the preferred port is not available.
- Register early and refresh the published categories whenever your app's active menu model changes.

## Related Pages

- [App Menu Integration Guide](App-Menu-Integration-Guide)
- [App Menu](App-Menu)