# Home Assistant

Home Assistant connects FluidBars to a Home Assistant server and shows whether the connection is configured, authenticated, online, stale, or offline. The initial REST bootstrap loads the connection details, entity counts, and the available service catalog, and a websocket subscription then keeps highlights, pinned entities, brightness-enabled light rows, and diagnostics in sync without waiting for the polling refresh.

## At A Glance

| Detail | Value |
|---|---|
| Category | Smart Home |
| Panel size | Compact |
| Flyout | Connection details, pinned entity rows, and quick actions |
| Works well with | [Weather](Weather), [Clock](Clock), [Network Status](Network-Status), [Tasks](Tasks) |

## What It Shows

- Compact setup, token-required, connected, stale, auth-failed, or offline state.
- Optional total entity count on the compact panel after a successful refresh.
- Home Assistant instance name and version in the flyout.
- Total entity count and unavailable-entity count in the flyout.
- Highlights section with at-a-glance counts for lights on, switches on, openings open, people home, automations active, and scripts running when those domains exist on your instance.
- Optional pinned-entities section that shows the live state of the entity_id values you add in **Bar Manager > Home Assistant > Settings**.
- All Home Assistant entities stay hidden by default. Only the entities you add one by one in the **Entities** list inside the Settings pivot appear in the flyout.
- Inline action buttons on pinned rows: toggle for `light`, `switch`, `input_boolean`, `fan`, `automation`, `siren`, `humidifier`, and `remote`; run for `script`; press for `button` and `input_button`; activate for `scene`.
- Dimmable light rows also show a brightness slider that sends `light.turn_on` with `brightness_pct` when you finish adjusting it.
- Inline service-call surfaces on entity rows: `turn_on` / `turn_off` chips for supported binary domains, `press` for button domains, `scene.turn_on` activation for scenes, and `select_option` pickers for `select` and `input_select` entities when the connected instance exposes those services. The available controls are filtered against the live `/api/services` catalog so the flyout only offers actions the current Home Assistant instance actually supports.
- Live websocket updates: highlights, pinned entities, and the brightness slider position react to Home Assistant `state_changed` events the moment they happen, so you do not have to wait for the next polling refresh.
- Active flyout interactions are protected from websocket rebuilds: if you are choosing a select option or dragging a brightness slider, the live cache still updates immediately but the flyout waits to rebuild until the interaction ends.
- Collapsible flyout cards (Details, Highlights, Pinned entities) whose expanded or collapsed state is remembered per panel.
- Quick actions to refresh, open the server in your browser, or jump to panel settings.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Connection name** | Text | *(empty)* | Optional label used in the flyout and as the compact fallback label when entity counts are hidden. |
| **Server URL** | Text | *(empty)* | Base Home Assistant URL such as `http://homeassistant.local:8123/` or `https://example.ui.nabu.casa/`. |
| **Refresh interval (minutes)** | Number | `5` | How often FluidBars refreshes Home Assistant connection details. Set `0` to disable automatic refresh and rely on manual refresh. |
| **Allow self-signed certificate** | Boolean | Off | Allow a self-signed HTTPS certificate only for the configured host and port. |
| **Show entity count** | Boolean | On | Show the total entity count in the compact panel after a successful refresh. |
| **Show unavailable count** | Boolean | On | Show the unavailable entity count in the flyout summary. |
| **Show highlights** | Boolean | On | Show aggregate highlights such as lights on, openings open, and people home in the flyout. |
| **Pinned entities** | Text | *(empty)* | Internal list of `entity_id` values shown as live rows in the flyout. Use the **Entries** list in **Bar Manager > Home Assistant > Settings** to filter and add or remove them one at a time. |

## Setup

1. Add the **Home Assistant** panel from Bar Manager.
2. Open **Bar Manager > Home Assistant > Settings** and set **Server URL**.
3. If your Home Assistant instance uses a self-signed HTTPS certificate, enable **Allow self-signed certificate**.
4. In the **Access Token** card, paste a Home Assistant long-lived access token and choose **Save token**.
5. Wait for the active panel to refresh, or open the flyout and choose **Refresh** if you want an immediate connection test.
6. In the **Entries** card, use the filter box to find entities, then add the ones you want shown in the flyout one by one.

The token is stored with DPAPI under your local FluidBars profile instead of being kept in panel settings JSON.

## Common Uses

- **Connection-health check** — Keep a Home Assistant status indicator visible so you can notice auth failures or outages without opening the web UI.
- **Server reachability sanity check** — Use the compact count and flyout refresh action to confirm whether your instance is responding before debugging devices or automations.
- **Unavailable-entity watch** — Keep an eye on how many entities Home Assistant currently reports as unavailable.
- **Curated live controls** — Keep a small, deliberate flyout by only adding the entities you want to act on from the Settings pivot.
- **Quick dashboard handoff** — Open the main Home Assistant UI directly from the flyout when you need the full dashboard or automation editor.

## Tips

- Generate a long-lived access token from your Home Assistant profile page.
- If the panel shows **Auth** or asks for a token again, open **Bar Manager > Home Assistant > Settings**, clear the stored token, and save a new one.
- If the panel shows **Offline**, check the server URL, network reachability, and certificate settings.
- The Diagnostics card reports the websocket state under **Live updates**: `Connected (websocket)` once the realtime subscription is established, otherwise a short reconnect message. The websocket reuses the same long-lived access token as the REST refresh, so saving a new token automatically re-authenticates the live channel.
- Live updates fall back gracefully: if the websocket disconnects, the periodic REST refresh keeps the panel current and the websocket reconnects on its own with exponential back-off (1s → 60s).
- Newly discovered entities appear in the **Entities** list inside Settings after the active Home Assistant panel completes a refresh.

## Persisted Runtime State

The panel persists collapsed-state booleans for each flyout card under a `runtimeState` JSON object so the flyout restores the user's last-known layout. The actively used keys are `detailsCollapsed`, `highlightsCollapsed`, and `pinnedCollapsed`. Compatibility keys such as `entitiesCollapsed`, `tokenCollapsed`, and `diagnosticsCollapsed` continue to round-trip so older layouts remain forward-compatible.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Network Status](Network-Status)
- [Weather](Weather)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)