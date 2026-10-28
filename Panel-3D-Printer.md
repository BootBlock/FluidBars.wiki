# 3D Printer Panel

The 3D Printer panel is a built-in panel for monitoring printer profiles from the bar. It includes rich Bar Manager configuration, backend-neutral compact templates and chips, configurable flyout sections, bounded trend history, flyout-visible camera media, live Klipper/Moonraker, OctoPrint, RepRapFirmware/Duet, local-first PrusaLink, and Bambu Lab LAN status, chamber-camera, and safe chamber-light command support, protected API-key/password/bearer-token/access-code references, and explicit opt-in discovery/cloud configuration.

Live backend connections are created lazily only for the selected profile used by an active panel or for an explicit profile test. Discovery runs only when it is enabled in settings and the Discover action is pressed. Adding profiles, opening the plugin catalogue, or listing backend metadata does not probe all configured printers.

## In-App Setup Guide

The 3D Printer settings workspace includes a Printer Setup Guide card between the panel header and Connection Profiles. The guide changes with the currently selected connection profile and summarizes the selected backend's recommended endpoint format, authentication mode, self-signed TLS setting, and setup steps.

When the selected backend changes and the profile still has a known placeholder endpoint, FluidBars updates the endpoint to the backend's expected scheme and example shape. For example, selecting Bambu Lab LAN changes an untouched placeholder endpoint to `mqtts://192.168.1.50:8883/01P00ABC1234567`, selects `accessCode` authentication, and enables self-signed TLS for the local printer certificate. Custom endpoints are preserved so existing real printer addresses are not overwritten.

## Supported Backend Families

The settings surface currently exposes backend metadata for:

- Klipper / Moonraker: live status, progress, temperature, event, camera descriptor, and gated command descriptors
- OctoPrint: live polling status, job/progress/state, connection status, tool/bed/chamber temperatures, last error, webcam descriptors, protected API-key references, and gated pause/cancel/temperature/fan command descriptors
- Bambu Lab LAN: LAN MQTT status, job/progress/state, nozzle/bed/chamber temperatures, speed/fan/layer fields, AMS/material fields where reported, protected LAN access-code references, local chamber-camera JPEG frames when the printer advertises `ipcam`, and safe chamber-light on/off commands
- RepRapFirmware / Duet: live `rr_model` object-model polling, job/progress/state, tool/bed temperatures, fan/speed/layer/height fields where reported, message fields, protected machine-password session support, and confirmation-gated mapped G-code commands
- PrusaLink / Prusa Connect: live local PrusaLink v1 status polling, job/progress/state, nozzle/bed temperatures, speed/fan/camera metadata where reported, protected local credential support, confirmation-gated job commands, and explicit Prusa Connect cloud metadata without background account discovery

Klipper / Moonraker, OctoPrint, Bambu Lab LAN, RepRapFirmware / Duet, and local PrusaLink have live adapters. Prusa Connect cloud account support is intentionally explicit metadata only; use a local PrusaLink endpoint for live status.

## Klipper / Moonraker Setup

1. Make sure Moonraker is reachable on your LAN, commonly at `http://printer-host:7125/`.
2. Open Bar Manager.
3. Add or select a 3D Printer panel.
4. Open the panel settings.
5. In Connection Profiles, add a profile and choose Klipper / Moonraker.
6. Enter the Moonraker base endpoint.
7. Select the new profile for the panel.

The compact panel and flyout will show live job state, progress, remaining time estimates where enough data exists, hotend/bed temperatures, fan/speed/flow data when reported by Klipper objects, recent status messages, and diagnostics.

Moonraker authentication is intentionally limited: live connections support trusted LAN endpoints without panel-stored secret values.

## OctoPrint Setup

1. Make sure OctoPrint is reachable on your LAN, commonly at `http://octopi.local/`.
2. In OctoPrint, create or copy an API key from the user or application key settings.
3. Open Bar Manager and select a 3D Printer panel.
4. In Connection Profiles, add a profile and choose OctoPrint.
5. Enter the OctoPrint base endpoint.
6. Set Authentication to `apiKey`, paste the API key into the Credential box, and choose Save Credential.
7. Select the new profile for the panel and use Test to verify the endpoint and API-key permissions.

The API key is stored outside the panel JSON as a current-user protected FluidBars secret reference. The panel settings document stores only the reference purpose and identifier. OctoPrint requests use the `X-Api-Key` header.

OctoPrint status uses adaptive polling. It reads connection, job, printer, last-error, and settings/webcam API endpoints to populate normalized panel fields. Push updates are not enabled yet because a robust app-key/session flow remains future work.

## Bambu Lab LAN Setup

1. Enable LAN mode or LAN Only mode on the printer and keep the printer awake while testing. On current Bambu firmware this exposes a LAN access code on the printer screen, and some models also expose a LAN liveview or camera toggle.
2. Confirm the FluidBars PC can reach the printer IP address on the local network and that TCP port 8883 is not blocked by a router, VLAN, guest-Wi-Fi isolation, or a local firewall rule.
3. Copy the printer LAN access code from the printer screen. Do not use the Bambu account password, printer PIN, or cloud token.
4. Find the printer IP address and serial/device ID. The serial/device ID is used in the MQTT topic path and must be copied exactly; it is not the printer display name.
5. Open Bar Manager and select a 3D Printer panel.
6. In Connection Profiles, add a profile and choose Bambu Lab LAN.
7. Enter the local MQTT endpoint with the serial/device ID in the path, for example `mqtts://192.168.1.50:8883/01P00ABC1234567`. The adapter also accepts `mqtts://printer.local:8883/?deviceId=01P00ABC1234567` for networks where a host name is more convenient.
8. FluidBars uses the serial/device ID as the TLS server name/SNI while connecting to the endpoint host or IP address. The ID in the endpoint path or `deviceId` query must match the printer certificate name exactly.
9. Set Authentication to `accessCode`, paste the LAN access code into the Credential box, and choose Save Credential.
10. Leave Allow Self-Signed TLS enabled for the printer's local certificate unless you have deliberately installed a trusted certificate path.
11. Use Test to verify the endpoint, TLS setting, serial/device ID, and access code before selecting the profile for the active panel.

Bambu LAN status uses local MQTT topics `device/{serial}/report` and `device/{serial}/request` with username `bblp` and the saved LAN access code. FluidBars requests a status snapshot when the profile starts, then prefers report events. If the report connection drops, it reconnects to report events by itself, and it keeps any fallback polling conservative so it does not spam `pushall` requests.

The Bambu adapter exposes only chamber-light on/off commands through the local MQTT `system.ledctrl` command. Enable `Chamber light on` and `Chamber light off` in the Commands card to show the flyout buttons. Pause, resume, stop, temperature, fan, print-start, and other modifying commands remain unavailable until command behavior is fixture-backed and validated across firmware variants.
The Bambu camera is exposed as a still-image source when the printer reports an onboard `ipcam` device. Bambu's LAN camera is not a normal HTTP image URL; FluidBars reads authenticated JPEG frames from the printer's local TLS camera service on TCP port 6000 using the saved LAN access code, then exposes those frames to the WinUI image surface through a private loopback URL. The loopback URL contains no access code and is bound to `127.0.0.1` for the current app session.

### Bambu LAN MQTT Troubleshooting

If Test reports that the Bambu LAN MQTT broker could not be reached or rejected TLS, verify the printer IP or host name, TCP port 8883, LAN mode, network reachability from the FluidBars PC, the serial/device ID used as TLS SNI, and the Allow Self-Signed TLS setting. The printer's local certificate is usually not publicly trusted, so disabling self-signed TLS commonly causes TLS handshake failures.

If Test reports that the broker closed during MQTT CONNECT, subscription, or while waiting for a report, recheck the saved LAN access code and the serial/device ID in the endpoint path or `deviceId` query. Some Bambu firmware closes the MQTT connection instead of returning a detailed reason when the access code, topic device ID, or LAN mode state is wrong.

If live status works but the camera section reports no descriptors, confirm the printer's camera/liveview option is enabled and that the full MQTT report includes `ipcam.ipcam_dev` set to `1`. If descriptors appear but frames do not render, confirm the FluidBars PC can reach the printer on TCP port 6000 as well as MQTT port 8883.

## RepRapFirmware / Duet Setup

1. Make sure the Duet/RepRapFirmware HTTP interface is reachable on your LAN, commonly at `http://duet.local/`.
2. Open Bar Manager and select a 3D Printer panel.
3. In Connection Profiles, add a profile and choose RepRapFirmware / Duet.
4. Enter the Duet base endpoint.
5. If the controller uses a machine password, set Authentication to `basic` or `digest`, paste the machine password into the Credential box, and choose Save Credential. FluidBars stores the password as a protected `password` reference and uses a `rr_connect` session before reading `rr_model`.
6. Use Test to verify the endpoint and password, then select the profile for the panel.

The adapter polls the RepRapFirmware object model through `rr_model` and normalizes status, job progress, remaining time, tool and bed temperatures, speed/fan fields, layer/height data where available, messages, and camera descriptors when the object model reports them.

Write actions are mapped to bounded RepRapFirmware G-code commands only. Pause/resume uses `M25`/`M24`, cancel uses `M0`, temperature set uses bounded `M104`/`M140`, fan set uses bounded `M106`/`M107`, and emergency stop uses `M112`. New panels keep commands disabled by default, and destructive or heater/fan actions remain confirmation-gated.

## PrusaLink / Prusa Connect Setup

1. Make sure the local PrusaLink service is reachable on your LAN, commonly at `http://prusa.local/` or the printer IP address.
2. Open Bar Manager and select a 3D Printer panel.
3. In Connection Profiles, add a profile and choose PrusaLink / Prusa Connect.
4. Enter the local PrusaLink base endpoint.
5. If your PrusaLink instance requires authentication, set Authentication to `digest`, paste the local password into the Credential box, and choose Save Credential. API-key and basic modes are also represented for firmware/API variants that expose them.
6. Use Test to verify the local endpoint, then select the profile for the panel.

The local adapter polls PrusaLink `/api/v1/status`, supplements it with `/api/v1/job` and `/api/version` when available, and normalizes job progress, remaining time, nozzle/bed temperatures, speed/fan fields, camera identifiers, and Prusa Connect status metadata reported by the local API.

Prusa Connect cloud account behavior is explicit and user-configured only. Selecting a Prusa Connect endpoint or bearer-token/cloud-account profile records metadata and shows a clear guidance snapshot, but FluidBars does not discover cloud accounts in the background and does not poll cloud printer status.

PrusaLink write actions are limited to fixture-backed local job commands. Pause/resume maps to the local job pause/resume endpoints and cancel maps to the local job delete endpoint. Commands stay disabled by default and cancel remains confirmation-gated.

## Configure A Profile

1. Open Bar Manager.
2. Add a 3D Printer panel.
3. Open the panel settings.
4. Use Connection Profiles to add a printer profile.
5. Choose the backend family and enter the endpoint URL.
6. Review the Printer Setup Guide above Connection Profiles for the selected backend's endpoint, authentication, and credential steps.
7. For Klipper / Moonraker, OctoPrint, Bambu Lab LAN, RepRapFirmware / Duet, or local PrusaLink, select the profile to let the active panel connect lazily and show live status.

The profile editor stores endpoint, authentication kind, secret reference metadata, self-signed TLS preference, discovery metadata, and the selected profile ID in the panel settings document. Secret values themselves are stored separately when supported by the selected backend. For authenticated modes such as `accessCode`, paste the secret into Credential Value and choose Save Credential; the Saved credential line only reports whether a protected reference exists.

Backend selection applies defaults only when the endpoint is empty or still matches a built-in placeholder such as `http://printer.local/`, `http://octopi.local/`, `http://duet.local/`, `http://prusa.local/`, or the documented Bambu MQTT example. If you have already entered a real host/IP, FluidBars leaves it alone and shows validation feedback if the scheme does not match the selected backend.

## Layout Settings

The rich settings workspace includes cards for:

- Printer setup guide
- Connection profiles
- Template preview
- Panel layout templates and chips
- Flyout sections
- Telemetry field browser
- Commands and confirmation rules
- Camera, history, and refresh settings
- Diagnostics

These settings are saved with the panel. Compact templates and chips render against normalized telemetry so future backends can feed the same UI without backend-specific panel templates.

The Panel Layout card supports token-validated state templates, a visual field browser for inserting telemetry tokens, custom status icons, status colors, and compact chip settings. Each chip can set its field, label, priority, visibility, optional unit override, optional color override, and hide-when-stale behavior.

The Flyout Layout card supports section add, remove, reorder, title, visibility, default collapsed state, field add/remove/reorder, and per-field trend toggles. Collapsed state is persisted so the flyout restores the user's last-known section state.

## Camera And Trends

Camera settings include enablement, preferred stream ID, preferred still-image ID, maximum frame rate guidance while the flyout is open, still-image fallback, and pause-when-hidden behavior.

The panel does not initialize camera image surfaces while the flyout is hidden. When the flyout opens, the camera section selects the preferred stream descriptor or a still-image fallback reported by the backend. When the flyout closes, the surface is cleared again if pause-when-hidden is enabled. Authenticated camera descriptors are shown as unavailable for image rendering rather than opening a stream without the required headers.

Trend history uses bounded in-memory buffers for opted-in telemetry fields. Enable history globally, set the maximum points per field, and toggle trends per flyout field from the Flyout Layout card. Trend buffers are not persisted across app restarts.

## When A Printer Cannot Be Reached

A printer that does not answer needs no action from you. Every backend keeps trying on its own, whether the printer was switched off before FluidBars started, was rebooted, or dropped off the network later. The flyout status reports why the last attempt failed and how long the panel will wait before the next one, and that wait grows while the printer stays away. The panel returns to live status by itself once the printer answers.

Klipper / Moonraker and Bambu Lab LAN printers push live updates over an event stream: the Moonraker WebSocket, or Bambu LAN MQTT report events. When that stream drops, for example during a router reboot, a short Wi-Fi outage or a printer that loses power, the panel says so at once and keeps the printer current by polling it. It then reopens the stream, and returns to live push updates as soon as the printer accepts it, so one short outage no longer leaves a Bambu panel on its five-minute polling interval for the rest of the session. A stream that keeps dropping, or a printer that keeps refusing it, is retried less and less often, up to a fixed limit. Since 0.40.0.

The Diagnostics card states which of these the panel is actually doing: holding a live backend connection, waiting to reconnect, or sitting on a backend with no registered provider. Refresh in the flyout still forces an immediate attempt if you would rather not wait.

## Discovery

mDNS/Bonjour discovery is optional and never runs automatically. To use it:

1. Open the 3D Printer panel settings.
2. Select or add a connection profile.
3. Enable the discovery action.
4. Set the discovery source to mDNS/Bonjour and choose a timeout.
5. Press Discover.

Discovery results depend on printers advertising supported local services and the local network allowing multicast DNS traffic. Manual endpoint entry remains the most predictable setup path.

## Current Limitations

- No printer discovery is performed automatically; mDNS discovery is explicit and opt-in.
- Prusa Connect cloud account support is explicit metadata only; live Prusa monitoring is local-first through PrusaLink.
- Bambu Lab LAN commands are limited to safe chamber-light on/off control. Bambu camera support is a local still-frame bridge over the printer's LAN camera socket, not a generic RTSP or cloud liveview client.
- Authenticated camera streams are listed but not opened as image surfaces because the current WinUI image surface cannot attach per-printer authentication headers.
- New panels keep write commands disabled by default. Pause/resume appears only when the backend reports support, the command is enabled in settings, and a job is printing or paused. Cancel, temperature, fan, and emergency-stop style actions remain confirmation-gated by descriptor and are not surfaced as one-click actions.

## Privacy And Safety

Printer endpoints and profile metadata are stored in the panel settings document. An endpoint never keeps a user name and password: if you type one into the address, such as `https://name:secret@printer.local/`, FluidBars removes it when the profile is saved and tells you so. To use the password, choose an authentication mode, enter it in **Credential Value** and choose **Save Credential**. An address that an earlier version saved with a user name and password is cleaned in the profile and in its backups when 0.40.0 starts, and an export never carries one. OctoPrint API keys, RepRapFirmware/PrusaLink passwords, Prusa Connect bearer tokens, and Bambu LAN access codes are stored outside panel JSON as DPAPI/current-user protected secret files. Secret values are not logged or included in validation errors. Self-signed TLS allowance is scoped to the configured profile. Destructive or printer-altering command descriptors require confirmation tokens before a backend will execute them.
