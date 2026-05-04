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
- Text-mode **Assist** card for sending Home Assistant Assist prompts over the existing websocket connection and reading plain-text replies inside the flyout.
- Active flyout interactions are protected from websocket rebuilds: if you are choosing a select option or dragging a brightness slider, the live cache still updates immediately but the flyout waits to rebuild until the interaction ends.
- Collapsible flyout cards whose expanded or collapsed state is remembered per panel.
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
| **Conversation language** | Text | *(empty)* | Optional language code passed to Home Assistant Assist, such as `en-GB`. Leave empty to use the Home Assistant default. |
| **Conversation retention count** | Number | `50` | Maximum number of Assist transcript entries kept in memory. Values are clamped between `10` and `500`. |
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
- **Quick Assist prompts** — Ask Home Assistant Assist a short typed question from the flyout without opening the full dashboard.
- **Quick dashboard handoff** — Open the main Home Assistant UI directly from the flyout when you need the full dashboard or automation editor.

## HA Assist (Text)

The **Assist** card is a text-only conversation surface in the flyout. It is discoverable after a Home Assistant server URL is configured, and the message box stays disabled until the live websocket connection is ready. Type a prompt and choose **Send** to dispatch a `conversation/process` command over the Home Assistant websocket connection. FluidBars shows your prompt on the right and Home Assistant's plain-text response on the left.

Assist keeps the Home Assistant `conversation_id` from the previous response and includes it with the next prompt so follow-up questions stay in the same conversation when your Home Assistant instance supports that flow. The optional **Conversation language** setting is sent as the websocket `language` value.

Responses are rendered with a small safe markdown subset: plain text, line breaks, bullet lines, bold text, and italic text. FluidBars strips control characters and caps each rendered response at 4096 characters. The card does not execute HTML, XAML, scripts, audio, speech-to-text, or text-to-speech.

The transcript is kept in memory only and is trimmed oldest-first using **Conversation retention count**. It is not written to panel settings or to the token store.

## Limits and Bounds

FluidBars keeps Home Assistant data bounded so a panel can remain active for long-running desktop sessions.

| Data | Limit |
|---|---|
| Persistent notifications | The in-memory notification mirror keeps the newest 200 entries. A REST refresh or websocket update trims older entries automatically. |
| Camera snapshots | Snapshot bytes are cached only for currently visible camera entities and share a 25 MiB budget per panel. Older snapshots are evicted first when the budget is exceeded. |
| History sparklines | Each entity keeps up to 120 numeric points after decimation. History lookback is clamped between 1 and 168 hours. |
| Event log | The event-log ring buffer defaults to 200 entries and is clamped between 20 and 2000 entries. Oldest entries are evicted first. |
| Assist transcript | The transcript is memory-only and is clamped between 10 and 500 entries, with a default of 50. Individual responses are capped at 4096 characters. |

## Tips

- Generate a long-lived access token from your Home Assistant profile page.
- If the panel shows **Auth** or asks for a token again, open **Bar Manager > Home Assistant > Settings**, clear the stored token, and save a new one.
- If the panel shows **Offline**, check the server URL, network reachability, and certificate settings.
- The Diagnostics card reports the websocket state under **Live updates**: `Connected (websocket)` once the realtime subscription is established, otherwise a short reconnect message. The websocket reuses the same long-lived access token as the REST refresh, so saving a new token automatically re-authenticates the live channel.
- Live updates fall back gracefully: if the websocket disconnects, the periodic REST refresh keeps the panel current and the websocket reconnects on its own with exponential back-off (1s → 60s).
- Newly discovered entities appear in the **Entities** list inside Settings after the active Home Assistant panel completes a refresh.
- The Assist card uses the same long-lived access token and websocket connection as live updates. If the websocket is reconnecting, the card waits until live updates are available again.

## Persisted Runtime State

The panel persists collapsed-state booleans for each flyout card under a `runtimeState` JSON object so the flyout restores the user's last-known layout. The actively used keys include `detailsCollapsed`, `highlightsCollapsed`, `pinnedCollapsed`, `notificationsCollapsed`, `shortcutsCollapsed`, `camerasCollapsed`, `historyCollapsed`, `eventLogCollapsed`, `assistCollapsed`, and dashboard section collapse states. Compatibility keys such as `entitiesCollapsed`, `tokenCollapsed`, and `diagnosticsCollapsed` continue to round-trip so older layouts remain forward-compatible.

## Aggregate Badges

Aggregate badges are compact counters rendered on the bar alongside entity chips. Each badge displays an icon, a short label, and a dynamically updated count or value. Badges interleave with chips based on the display order you set.

There are two kinds of aggregate badges:

### Built-in Badge Kinds

| Kind | Icon | What it counts |
|---|---|---|
| **Lights on** | 💡 | Number of `light.*` entities currently `on` |
| **Doors/windows open** | 🚪 | Number of `binary_sensor.*` entities with device class `door`, `window`, `opening`, or `garage_door` currently `on` |
| **People home** | 🏠 | Number of `person.*` and `device_tracker.*` entities with state `home` |
| **People away** | 🚶 | Number of `person.*` and `device_tracker.*` entities with state `not_home` |
| **Running scripts** | 📜 | Number of `script.*` entities that are `on` |
| **Running automations** | ⚙️ | Number of `automation.*` entities that are `on` |
| **Unavailable entities** | ⚠️ | Total count of entities in `unavailable` state |

### Custom Rule Badges

Custom rules let you define your own aggregation over a filtered set of entities. You specify:

| Field | Description |
|---|---|
| **Domain filter** | Restrict to a single domain (e.g. `"sensor"`) or leave empty to match all domains. |
| **Area filter** | Match entities assigned to a specific area (case-insensitive exact match on area name). Empty = all areas. |
| **Label filter** | Match entities that have a specific label (case-insensitive exact match). Empty = all labels. |
| **State filter** | Match entities whose state equals a specific value (e.g. `"on"`, `"open"`). Empty = all states. |
| **Operator** | Aggregation to apply over matched entities: |

| Operator | Behaviour |
|---|---|
| `count` | Number of entities that match the filter (default). |
| `sum` | Sum of all numeric state values. Non-numeric states are skipped. |
| `min` | Smallest numeric state value. Non-numeric states are skipped. |
| `max` | Largest numeric state value. Non-numeric states are skipped. |
| `avg` | Average of all numeric state values. Non-numeric states are skipped. |

**Example**: A badge with domain filter `sensor`, area filter `Living Room`, and operator `avg` would show the average numeric value of all living-room sensors.

### Threshold Colour Rules

Each badge supports an ordered list of threshold rules that change the value's foreground colour when a condition is met. The first matching rule wins; if none match, the bar's default foreground colour is used.

| Field | Description |
|---|---|
| **Operator** | `gt` (greater than), `gte` (≥), `lt` (<), `lte` (≤), or `eq` (≈ within 0.001). |
| **Value** | The numeric threshold to compare against. |
| **Colour** | Hex colour string (e.g. `"#FF0000"` for red) applied when the condition is met. |

**Example**: Add a threshold with operator `gt`, value `5`, colour `#FF0000` to a **Lights on** badge to turn the count red when more than 5 lights are on.

### Badge Lifecycle

- Badges update on every REST refresh and on every live WebSocket `state_changed` event, so counts stay current without polling.
- Badges dim when the connection is stale or offline, matching the chip stale-indicator pattern.
- Badge descriptors are stored in a `"badges"` JSON array in the panel settings document alongside the existing `"chips"` array, with forward-compatible unknown-field preservation.

## Configuring the Flyout Dashboard

The flyout dashboard displays all known entities grouped however you want. Each group renders as a collapsible card with a per-domain icon, friendly name, state value, and secondary details (such as brightness percentage for lights). A search bar at the top filters entities across all sections by name, entity ID, or state value.

### Dashboard Sections

Dashboard sections are defined in a `"dashboardSections"` JSON array in the panel settings document. Each section descriptor controls the grouping strategy and display:

| Field | Type | Default | Description |
|---|---|---|---|
| **groupId** | Text | *(required)* | Unique identifier used to persist the card's collapsed/expanded state. Must be unique across all dashboard sections. |
| **groupBy** | Text | `"domain"` | Grouping strategy: `"area"` (derived from domain), `"domain"` (by entity domain prefix such as `light` or `sensor`), `"label"` (all entities grouped together), or `"custom"` (explicit entity list). |
| **customName** | Text | *(empty)* | Display title for custom groups. Ignored for auto-grouped sections (area, domain, label) where the group key becomes the title. |
| **entityIds** | Array | *(empty)* | Explicit list of `entity_id` values for custom groups. Ignored for auto-grouped sections. |
| **displayOrder** | Number | `0` | Sorting order within the flyout; lower numbers appear first. |
| **isVisible** | Boolean | `true` | Whether this section is rendered in the flyout. |

#### Group-by Strategies

- **Domain** (`"groupBy": "domain"`): Each entity domain prefix (e.g. `light`, `sensor`, `switch`) becomes its own collapsible card. Entities are sorted by `entity_id` within each card.
- **Area** (`"groupBy": "area"`): Entities are grouped by a friendly area name derived from their domain (e.g. `light` → "Lighting", `climate` → "Climate"). Cards are sorted alphabetically.
- **Label** (`"groupBy": "label"`): All entities are grouped into a single "All" card. Future iterations will resolve per-entity labels from the Home Assistant entity registry.
- **Custom** (`"groupBy": "custom"`): A user-defined list of `entity_id` values with an explicit `customName` title. Only matching entities from the live state cache are shown.

### Search Bar

A text box at the top of the flyout filters entities across all dashboard sections. The filter matches case-insensitively against:

- **Entity ID** (e.g. `light.kitchen`)
- **Friendly name** (e.g. `Kitchen Light`)
- **State value** (e.g. `on`, `22.5`)

Empty sections collapse entirely when no entities match the filter.

### Dashboard Card Persistence

Each dashboard section's collapsed or expanded state is persisted per `groupId` in the panel's runtime state, alongside the existing flyout card states. Expanding or collapsing a card persists the user's last-known state immediately, and the next time the flyout opens the card restores the same collapsed/expanded position.

### Example Configuration

```json
{
  "dashboardSections": [
    {
      "groupId": "section_lights",
      "groupBy": "domain",
      "displayOrder": 0,
      "isVisible": true
    },
    {
      "groupId": "section_living_room",
      "groupBy": "custom",
      "customName": "Living Room",
      "entityIds": ["light.living_room", "switch.living_room_fan", "sensor.living_room_temp"],
      "displayOrder": 5,
      "isVisible": true
    }
  ]
}
```

This configuration creates a "light" domain section (grouping all `light.*` entities) followed by a custom "Living Room" section listing three specific entities.

## Controlling Home Assistant from the Flyout

Dashboard entity rows include inline control buttons so you can act on entities without leaving FluidBars. For unavailable or unknown entities, controls are hidden.

### Per-Domain Controls

| Domain | Controls |
|---|---|
| **Light** | On/Off toggle, ±10% brightness quick-adjust |
| **Switch / Input Boolean** | On/Off toggle |
| **Climate** | One-tap HVAC mode switch (to the first supported alternate mode), ±0.5° temperature adjust |
| **Cover** | Open / Stop / Close |
| **Lock** | Lock / Unlock |
| **Media Player** | Play/Pause, Previous, Next, Volume Down, Volume Up |
| **Fan** | On/Off toggle, ±25% speed adjust |
| **Vacuum** | Start / Stop / Return to base |
| **Automation** | Trigger |
| **Script** | Run |
| **Scene** | Activate |
| **Button / Input Button** | Press |
| **Select / Input Select** | Dropdown picker for available options |

### Confirmation Gating

Domains that can cause disruptive state changes show a confirmation dialog before dispatching the service call:

- **Lock**, **Cover**, **Script**, **Automation**, and **Vacuum** always require confirmation.
- All other domains dispatch immediately on button click.

### Optimistic UI Updates

When you press a toggle or state-flip button, the dashboard reflects the expected new state right away. If the Home Assistant server reports an error the local cache rolls back to the original state, and the error appears in the compact status row.

This applies to:
- `turn_on` (predicts `"on"`), `turn_off` (predicts `"off"`), `toggle` (flips the current state)
- `open_cover` (predicts `"open"`), `close_cover` (predicts `"closed"`)
- `lock` (predicts `"locked"`), `unlock` (predicts `"unlocked"`)
- Adjust buttons (brightness, temperature, fan speed) do not optimistically update — the next websocket event or REST refresh updates the value naturally.

### Service Availability

All dashboard control buttons are gated against the live `/api/services` catalog fetched every 15 minutes. If the connected Home Assistant instance does not expose a particular domain service (e.g. `climate.set_temperature` is unavailable on a read-only thermostat), the corresponding button is not rendered.

### Flyout Interaction Protection

While you are interacting with a select dropdown or any dashboard control that holds focus, incoming websocket `state_changed` events do not rebuild the flyout content. The live cache still updates, but the UI waits until the interaction completes before refreshing rows.

### Stale and Reconnecting State

When the WebSocket connection drops or the Home Assistant server is offline, the dashboard sections retain their last-known entity data but entities in `unavailable` or `unknown` states display at reduced opacity. The connection status summary at the top of the flyout shows the current state: connected, reconnecting, or stale with the last error message.

## History Sparklines

The History card renders compact sparklines for pinned entities that report numeric states. Each sparkline is a purpose-built Canvas polyline that auto-fits the min/max of the data window.

### How It Works

- The panel calls `GET /api/history/period?filter_entity_id=<entityId>` with a configurable lookback (default 24 hours, clamped 1–168 hours).
- Only entities whose `state` values parse as a number are rendered. Non-numeric entities show a "No numeric data" label.
- Each sparkline renders up to 120 points; larger datasets are linearly decimated so the widget stays performant.
- Tapping a sparkline expands it to a wider inline view within the card.

### Caching and Refresh

- History data is cached per entity. The cache is refreshed when the flyout opens and the cache is older than the lookback window, or when a coalescing throttle (~10 seconds) permits after a websocket `state_changed` event.
- Failed fetches retain the last-known cache so the sparklines do not disappear during transient network issues.

### Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **History lookback hours** | Number | `24` | How many hours of history to fetch for sparklines. Clamped between 1 and 168 (one week). |

### Runtime State

The History card's collapsed state and the per-entity expanded sparkline state are persisted under `historyCollapsed` and `expandedHistoryIds` in the `runtimeState` JSON object.

---

## Event Log Viewer

The Event Log card subscribes to user-selected event types over the WebSocket and shows a scrollable, newest-first list of recent events.

### How It Works

- The WebSocket `subscribe_events` mechanism is reused for each event type the user wants to track. Defaults: `automation_triggered`, `script_started`, and `homeassistant_start`. `state_changed` is disabled by default to avoid noise.
- Each incoming event is parsed into a lightweight entry containing the event type, origin, timestamp, optional `entity_id`, and a truncated data snippet (capped at 512 characters).
- A ring buffer (configurable size, default 200, clamped 20–2000) stores the entries with oldest-first eviction.
- Duplicate events (matching `event_type`, `origin`, and `entity_id` within 100ms) are skipped.
- Tapping a row copies the raw JSON event data to the clipboard (redacted and truncated).

### Automation Traces

When an `automation_triggered` event row is tapped, the panel fetches the automation trace via `GET /api/config/automation/trace/<id>` and launches the full trace view in your default browser using the automation's entity ID.

### Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Event log max entries** | Number | `200` | Maximum number of entries in the ring buffer. Clamped between 20 and 2000. |
| **Event log subscribed types** | String array | `automation_triggered`, `script_started`, `homeassistant_start` | WebSocket event types to subscribe to for the event log. |

### Runtime State

The Event Log card's collapsed state is persisted under `eventLogCollapsed` in the `runtimeState` JSON object.

---

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Network Status](Network-Status)
- [Weather](Weather)
- [Data Storage, Privacy, and Security](Data-Storage-Privacy-and-Security)
