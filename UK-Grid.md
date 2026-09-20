# UK Grid

UK Grid displays the current electricity generation mix for Great Britain, showing the share of fossil fuels, renewables, and other sources as colour-coded percentages. The flyout expands into a full dashboard with per-fuel breakdowns and carbon intensity data, all sourced from the [Carbon Intensity API](https://carbonintensity.org.uk/) — a project by the National Energy System Operator and the University of Oxford.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | Compact — up to three coloured percentages |
| Flyout | Category totals, per-source breakdown, carbon intensity |
| Works well with | [Weather](Weather), [Clock](Clock), [Stock Ticker](Stock-Ticker) |

## What It Shows

The panel displays up to three colour-coded percentages representing the current share of UK electricity generation:

- **Fossil fuels** (red) — coal and gas.
- **Renewables** (green) — wind, solar, and hydroelectric.
- **Other sources** (blue) — nuclear, biomass, imports, and other.

Each percentage can be independently shown or hidden via settings, so you can tailor the panel to show only the categories you care about.

### Flyout Details

Hovering over the panel opens a flyout with a full overview:

- **Time period** — The half-hour settlement period the data covers (displayed in UTC).
- **Carbon intensity** — The actual and forecast carbon intensity in gCO₂/kWh, with a colour-coded index label (very low, low, moderate, high, very high).
- **Fossil fuels breakdown** — A collapsible section listing each fossil fuel source (gas, coal) with its individual percentage.
- **Renewables breakdown** — A collapsible section listing wind, solar, and hydroelectric contributions.
- **Other sources breakdown** — A collapsible section listing nuclear, biomass, imports, and any other sources.
- **Last updated** — A timestamp showing when the data was last fetched.
- **Error display** — If a refresh fails, an error message is shown so you know the data may be stale.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Show Fossil Fuels** | Boolean | On | Display the fossil fuel percentage on the panel. |
| **Show Renewables** | Boolean | On | Display the renewables percentage on the panel. |
| **Show Other Sources** | Boolean | On | Display the other sources percentage on the panel. |
| **Refresh Interval (minutes)** | Number | 30 | How often to refresh the generation data. The API updates every 30 minutes. Range: 5–60 minutes. |
| **Show Carbon Intensity in Flyout** | Boolean | On | Display the carbon intensity section (gCO₂/kWh) in the flyout. |

## Common Uses

- **Environmental awareness** — Keep a visible indicator of how green the UK grid currently is. A high renewables percentage (especially on windy or sunny days) means lower carbon electricity.
- **Energy-conscious scheduling** — Time high-power tasks (washing machines, EV charging, baking) to coincide with periods of high renewable generation and low carbon intensity.
- **Information bar** — Pair with [Weather](Weather) and [Clock](Clock) to create a compact dashboard showing time, conditions, and grid status.
- **Carbon tracking** — Monitor the carbon intensity index to see at a glance whether the grid is running clean (very low/low) or dirty (high/very high).

## Tips

- The Carbon Intensity API updates every 30 minutes (each half-hour settlement period). Setting the refresh interval below 30 minutes will not produce fresher data, but it ensures you pick up new data soon after it is published.
- The API is free and requires no authentication or API key. However, outbound HTTPS access to `api.carbonintensity.org.uk` is required.
- If you only care about renewable share, disable the fossil fuels and other sources panels in settings to keep the bar compact.
- The flyout sections are collapsible — collapse categories you rarely inspect to keep the flyout tidy. FluidBars remembers which sections you collapsed, including after a restart.

## Data Source

Data is provided by the [Carbon Intensity API](https://carbonintensity.org.uk/) (CC BY 4.0), a project by the National Energy System Operator and the University of Oxford Department of Computer Science.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Weather](Weather)
- [Stock Ticker](Stock-Ticker)
- [Currency Exchange](Currency-Exchange)
