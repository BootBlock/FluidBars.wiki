# Weather

Weather displays current temperature and conditions on the panel, with a detailed flyout for forecast, air quality, pollen, and official alerts. It uses [Open-Meteo](https://open-meteo.com/) for weather and environmental data, and it can surface best-effort U.S. National Weather Service alerts through [Weather.gov](https://www.weather.gov/).

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | Compact |
| Flyout | Temperature, feels-like, condition, humidity, wind, AQI, pollen, official alerts, multi-day forecast |
| Works well with | [Calendar and Date](Calendar-and-Date), [Clock](Clock), [Display Info](Display-Info) |

## What It Shows

The panel shows a weather condition glyph and the current temperature (e.g. "22°C" or "72°F"). Before a location is configured, the panel displays "No location". During the first data fetch, it shows "Loading…".

### Flyout Details

The flyout provides a full overview of current conditions and environmental signals:

- **Location** — The resolved location name appears as the flyout title.
- **Current condition** — A human-readable weather condition label (e.g. Clear, Partly cloudy, Rain).
- **Temperature** — The current temperature in your chosen unit.
- **Feels Like** — The apparent temperature accounting for wind chill or heat index (shown when enabled in settings).
- **Humidity** — Current relative humidity as a percentage.
- **Wind** — Current wind speed in km/h or mph depending on the selected unit system.
- **Air Quality** — AQI summary from Open-Meteo's air-quality feed, including PM values in the tooltip.
- **Pollen** — Highest available pollen forecast for supported regions, with detail text covering the strongest allergens.
- **Official alerts** — Active official alerts when Weather.gov supports the resolved U.S. location. Unsupported regions clearly show that alerts are unavailable there.
- **Forecast** — A multi-day forecast showing each day's name, expected condition, and minimum/maximum temperature range.
- **Last updated** — A timestamp showing when the data was last refreshed.
- **Error display** — If a refresh fails, an error message is shown in the flyout so you know the data may be stale.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| Location | Location (text search) | *(empty)* | City name or postal code. Uses type-to-search to resolve to geographic coordinates. |
| Units | Choice: `Celsius` / `Fahrenheit` | `Celsius` | Temperature display unit. Also affects wind speed units. |
| Refresh Interval (minutes) | Number | `30` | How often to fetch new weather data. Range: 10–1440 minutes (up to 24 hours). |
| Show Feels Like | Boolean | `true` | Show the apparent "feels like" temperature in the flyout. |
| Show Forecast Flyout | Boolean | `true` | Include the multi-day forecast section in the flyout. |
| Show Air Quality | Boolean | `true` | Show AQI and particulate air-quality details in the flyout. |
| Show Pollen | Boolean | `true` | Show the strongest available pollen forecast when the provider supports the resolved region. |
| Show Official Alerts | Boolean | `true` | Show active official alerts when Weather.gov supports the resolved U.S. location. |

## Common Uses

- **Persistent weather glance** — Keep a small temperature reading on the desktop edge alongside your clock and calendar, so you always know the current conditions without switching to a weather app or website.
- **Commute planning** — Check the forecast section in the flyout before leaving for work. The multi-day view shows whether conditions are changing and whether you need a jacket or umbrella.
- **Information bar cluster** — Pair with [Calendar and Date](Calendar-and-Date) and [Clock](Clock) for a compact information strip that covers time, date, and weather in one region.
- **Home-office awareness** — When working from home, a visible temperature reading helps you decide when to open windows or adjust heating without getting up to check a thermometer.
- **Travel readiness** — Change the location setting to your destination city before travelling to see current conditions and the forecast at your destination.

## Tips

- You must configure a **Location** before the plugin can fetch weather data. Use the type-to-search field in settings to find your city or postal code. The plugin geocodes this to latitude/longitude coordinates, which are cached until you change the location.
- The refresh interval defaults to 30 minutes, which is a good balance between freshness and network usage. Weather changes slowly enough that more frequent polling rarely adds value. The minimum is 10 minutes.
- The flyout enforces a 60-second cooldown between manual refresh triggers to avoid excessive API calls.
- Open-Meteo is a free, open-source weather API. No account registration or API key is required. However, if you are behind a restrictive firewall or proxy, the plugin needs outbound HTTPS access to Open-Meteo endpoints.
- Air quality and pollen are sourced from Open-Meteo's air-quality endpoint. Pollen coverage depends on what Open-Meteo publishes for the resolved region, so unsupported regions show an explicit unavailable state instead of stale or guessed values.
- Official alerts are a best-effort enhancement for U.S. locations via Weather.gov. If the resolved location is outside the supported alert region or Weather.gov is temporarily unavailable, the flyout keeps the current weather data and clearly marks alerts as unavailable.
- If the data fetch fails (e.g. due to a network issue), the flyout shows an error message but retains the last successfully fetched data so you are not left with a blank display.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Calendar and Date](Calendar-and-Date)
- [Clock](Clock)