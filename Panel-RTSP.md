# RTSP Camera Feeds Panel

The RTSP Camera Feeds panel is a built-in panel for local network camera feeds. It includes the Bar Manager add-feed workflow, brand presets, explicit discovery with optional IPv6 probing, current-user encrypted credential storage, LibVLC playback, bar liveness status, flyout previews, snapshot capture, ONVIF PTZ controls where available, diagnostics, per-feed popouts with fullscreen and aspect-ratio controls, and an explicit shared camera grid popout.

## Current Status

- Plugin ID: `fluidbars.firstparty.rtsp`
- Panel type ID: `rtsp.panel`
- Category: Smart Home
- Playback: LibVLCSharp `VideoView` with `VideoLAN.LibVLC.Windows` x64 native payload
- Settings editor: rich Bar Manager workspace with collapsible Feeds, Bar Display, Flyout, and Diagnostics cards
- Runtime: lightweight RTSP `OPTIONS` liveness checks for bar status, with video decode only while a flyout preview, per-feed popout, or shared grid popout is attached
- Discovery: explicit only, launched from the Add Feed wizard; IPv6 discovery is off by default and must be enabled for that discovery run
- Credentials: saved as DPAPI/current-user protected blobs in panel settings; RTSP and companion HTTP(S) URLs are saved without embedded user-info

## Add A Feed

1. Open Bar Manager.
2. Add or select an RTSP Camera Feeds panel.
3. Open the panel settings.
4. In the Feeds card, choose Add feed.
5. Use the camera address fields for manual entry, or choose Run discovery to look for local cameras. Enable Include IPv6 discovery only when you want IPv6 multicast/probing included in that run.
6. Select a brand preset and enter the camera host and port, or select a discovered camera from the results shown on the Source step and choose Use selected camera. Discovery rows can also be double-clicked.
7. Choose an ONVIF profile when available, or select a brand URI template or custom `rtsp://` URL.
8. Enter optional camera credentials. When you edit a saved feed, this step shows the credentials that feed already has.
9. Run the short bounded VLC connection test if you want to verify the stream before saving.
10. Name the feed and choose flyout, snapshot, audio, and PTZ metadata options.

The wizard saves only sanitized RTSP URLs. If a template or custom URL contains `user:password@`, FluidBars strips that user-info before persistence. Enter credentials in the Credentials step instead.

If an ONVIF camera rejects unauthenticated profile resolution, the wizard keeps the discovered ONVIF endpoint, moves to the Credentials step, and retries profile enumeration after you enter the camera username and password. When the feed already has credentials, the wizard resolves profiles with them and reports a rejection on the Profile step. A rejected retry does not hold you on the Credentials step: the wizard reports it and lets you continue with a template or a custom URL. Authentication failures, empty profile responses, and service/transport failures are reported separately without echoing credential values.

## Runtime Panel

The compact bar shows a camera icon and feed status text. Status can show `Checking`, `All online`, `n/m online`, or `All offline` after liveness checks complete.

Bar status uses lightweight RTSP `OPTIONS` probes. It does not start LibVLC or decode video. Video playback starts only when you open the flyout for feeds marked Show in flyout, open a feed popout, or explicitly open the shared camera grid popout.

## Flyout

The flyout shows one row per feed in either a vertical list or adaptive grid, depending on the Flyout setting. Each row includes the feed name, status text and dot, codec/resolution chip, preview area, popout button, snapshot button, audio toggle, and optional PTZ controls. The flyout action bar also includes a camera-grid button when popouts are available.

Feeds marked Show in flyout use a live `VideoView` while playback is active. When playback is not active, the preview area falls back to the latest snapshot if available, then to a placeholder. Feeds not marked Show in flyout use the snapshot or placeholder surface only.

Snapshot policies run only while the flyout is open. Periodic snapshots use the configured interval, and on-open snapshots refresh when the flyout opens.

When Allow PTZ in flyout is enabled and the saved ONVIF profile exposes PTZ metadata, the row shows compact pan, tilt, and zoom controls. Hold a direction or zoom button to start movement; release, move away from the control, close the flyout, or let the control lose focus to send ONVIF `Stop`.

If a selected ONVIF profile did not return a `PTZConfiguration`, the flyout explains that PTZ is unavailable instead of showing movement buttons.

## Popouts

Each configured feed can open in its own popout window. Popouts use live LibVLC playback, remember size/bounds/locked state, and include snapshot and audio controls.

The shared camera grid popout is opened explicitly from the flyout action bar. It shows up to the first four configured feeds in a live grid. Each tile includes the feed name, live status, preview surface, snapshot button, and audio toggle. When more than four feeds are configured, the grid shows the first four in configured order and displays an overflow message instead of starting additional playback sessions.

The grid popout remembers bounds and lock state, but it does not restore open automatically after restart. This prevents FluidBars from starting multiple camera decoders in the background without an explicit user action.

The popout header includes a fullscreen button when the host supports it. The popout context menu also exposes Layout controls for fullscreen, window lock, and aspect-ratio locking. Aspect-ratio locking is enabled automatically only when the saved stream metadata includes real width and height values. The Order menu lets you switch always-on-top or always-on-bottom behavior, and those order choices persist with the popout state.

Feeds with ONVIF PTZ metadata also show a PTZ overlay in the popout. The overlay uses the same hold-to-move behavior as the flyout, and keyboard arrow keys pan or tilt while a PTZ button has focus. Page Up and Page Down control zoom. Closing the popout or moving focus away from the overlay sends `Stop`. If a stop fails, the overlay shows the same warning as the flyout row.

Closing a flyout stops preview-only playback. Popout and grid playback remain attached until their windows close.

## PTZ

PTZ is available only for feeds saved from an ONVIF profile that returned PTZ metadata and has an ONVIF endpoint. FluidBars sends ONVIF PTZ SOAP requests over HTTP(S) using the same saved credentials as playback tests and profile resolution.

Movement uses ONVIF `ContinuousMove` with bounded pan, tilt, and zoom velocities, throttled to about 10 commands per second for each camera. Every movement surface is designed around stop safety: pointer release, pointer leave, pointer cancel, focus loss, flyout close, popout unload, and panel disposal all send an ONVIF `Stop` command. PTZ errors are shown as redacted status messages and do not echo camera credentials.

FluidBars treats a camera as possibly moving from the moment it sends a movement command until the camera confirms a stop:

- If a movement command times out or its reply is lost, the camera may still have acted on it, so FluidBars sends `Stop` straight away. A movement command the camera refuses, for example because the credentials are wrong, needs no stop.
- A stop that fails or times out is retried up to three times. If none of the attempts reaches the camera, the feed shows **PTZ stop failed. The camera may still be moving.** The warning stays until the camera confirms a stop or a movement, and every later release or focus change sends the stop again.
- Removing the panel or exiting FluidBars sends the stop before anything else closes, and waits up to four seconds for the camera to confirm it. A stop still in progress after that keeps trying in the background while FluidBars runs.
- A stop always goes to the camera the last movement went to. If you change a feed's ONVIF endpoint, profile, or credentials, the next stop still reaches a camera that may still be moving, and it uses the feed's current credentials. A previous camera the feed no longer points at gets one full round of stop attempts. If those fail, the warning is shown, and FluidBars then stops tracking that camera.

## Diagnostics

The Diagnostics card in Bar Manager is collapsed by default. It includes:

- Run discovery now, which performs the same explicit local discovery pass as the Add Feed wizard and reports result counts by source.
- Test feed buttons for each saved feed, which run the same short LibVLC playback test used by the Add Feed wizard's Test step.
- A recent diagnostics list for discovery and feed-test outcomes, with credentials and URI user-info redacted.

Diagnostics never run in the background. They start only from the Diagnostics card.

## Discovery

Discovery never runs automatically. It starts only when you press Run discovery in the Add Feed wizard. Results stay on the Source step next to the discovery controls so you can select a camera and continue without scrolling to the end of the dialog.

The discovery engine combines:

- ONVIF WS-Discovery
- mDNS `_rtsp._tcp`
- SSDP / UPnP responses
- bounded TCP port checks for common RTSP and camera service ports
- RTSP `OPTIONS` probing

Default scanning is limited to active local IPv4 adapter `/24` ranges. Link-local/APIPA `169.254/16` scanning is disabled unless a future UI explicitly opts into it.

IPv6 discovery is an explicit per-run opt-in. When enabled, FluidBars adds IPv6-capable ONVIF WS-Discovery, mDNS, SSDP endpoint handling, IPv6 RTSP `OPTIONS` probing, and bounded IPv6 scan support for explicitly supplied IPv6 CIDR ranges. The default local-network scan does not expand to IPv6 unless you request it.

## Brand Presets

The v1 preset list includes ZModo, Hikvision, Dahua / Amcrest, Reolink, Axis, Foscam, TP-Link Tapo / Kasa, Ubiquiti UniFi Protect, Wyze RTSP firmware, and Generic ONVIF.

Presets provide default ports, transport defaults, hints, and URI templates. Templates may refer to `{host}`, `{port}`, `{channel}`, and `{streamId}`. Credential placeholders are intentionally not persisted into saved RTSP URLs.

## Credentials

RTSP credentials are encrypted with the current Windows user account through DPAPI. The feed settings store the protected blob, not plaintext user names or passwords. Playback, snapshots, and PTZ treat credentials they cannot decrypt as missing credentials, and validation messages avoid echoing secret values.

Credentials are resolved only when an explicit wizard test, flyout preview, or popout playback session starts. Saved RTSP URLs and companion HTTP(S) snapshot or ONVIF URLs must not contain embedded user-info.

### Editing or removing a camera's credentials

Open the feed in the wizard and go to the Credentials step. The username and password fields show what that camera already has, so you can correct one of them without retyping the other, and the step tells you what saving will do with them.

To remove a camera's credentials, clear both fields and finish the wizard. The feed is then saved without credentials, which is what you want for a camera that no longer asks for them.

If the saved credentials were encrypted by a different Windows account, FluidBars cannot read them and the camera cannot authenticate with them. The step says so and leaves both fields empty. Enter a username and password to replace them, tick **Remove the saved credentials** to discard them, or leave the step alone to keep them as they are.

## Third-Party Playback Notices

RTSP playback uses `LibVLCSharp` and the bundled `VideoLAN.LibVLC.Windows` x64 native payload, both declared by their NuGet packages as `LGPL-2.1-or-later`. FluidBars release packages include `legal/THIRD-PARTY-NOTICES.md` and `legal/licenses/LGPL-2_1-or-later.txt` with the VideoLAN source URLs and source-access posture.

The native LibVLC files are shipped as replaceable DLLs and plug-ins under `libvlc/win-x64/`.

## Feed Settings

The Feeds card supports add, edit, delete, and reorder. Editing a feed reopens the wizard at the save step with the feed's existing values.

The Bar Display card exposes the v1 display mode: online/offline counts.

The Flyout card lets you choose list or adaptive grid layout and whether ONVIF PTZ metadata can surface flyout controls.

The Diagnostics card lets you run opt-in discovery, test saved feeds, and review recent redacted diagnostic outcomes.

## Troubleshooting

If discovery finds no devices, check that the camera and Windows machine are on the same local network, that firewalls allow UDP multicast/broadcast traffic for ONVIF WS-Discovery, mDNS, and SSDP, and that the camera exposes RTSP or ONVIF locally. You can still add a feed manually with a brand preset or custom `rtsp://` URL.

If playback does not start, try TCP transport first. Auto transport uses TCP-first behavior; UDP can be useful on some cameras but is more likely to be blocked by firewalls or network equipment. Some cameras require choosing the sub-stream or a lower-resolution profile if the main stream codec is unsupported by the bundled LibVLC build.

If snapshots do not appear, confirm the camera's ONVIF snapshot URI is reachable and that the saved credentials are valid. Snapshot refresh runs only while the flyout is open.

If the feed shows **PTZ stop failed. The camera may still be moving.**, FluidBars could not confirm that the camera stopped. Check that the camera is reachable and that the saved credentials are valid, then press and release any PTZ button to send the stop again. If the camera's password changed, update it in the feed's settings first. The next stop uses the new password.

If PTZ controls are missing, re-run ONVIF profile resolution or edit the feed and choose a profile that returns `PTZConfiguration`. Some cameras expose video through RTSP but do not expose PTZ through ONVIF, or require a different user permission for movement commands.

If ONVIF profile resolution says credentials are required, enter the camera credentials in the wizard's Credentials step and continue. The wizard will retry profile enumeration using the saved ONVIF endpoint.

If diagnostics show repeated failures, verify the camera host, port, transport, credentials, and local firewall rules. Diagnostic messages intentionally avoid displaying credential values.

If the shared camera grid does not include every feed, check whether more than four feeds are configured. The initial grid slice is capped at four live tiles to avoid surprise GPU/CPU load; open individual feed popouts for additional cameras.

## Current Limitations

- Recording/DVR, motion detection, cloud/remote access, HLS/WebRTC alternatives, and two-way audio are outside v1 scope.
- The shared camera grid popout is capped at four feeds and does not yet support PTZ targeting, drag-reorder, saved custom layouts, user-selected feed subsets, or smart multi-monitor placement.
- PTZ requires an ONVIF endpoint and profile metadata that includes `PTZConfiguration`.