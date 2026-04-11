# Currency Exchange

Currency Exchange displays live exchange rates for configured currency pairs using a free rate provider. The panel can show one pair at a glance while the flyout carries a full multi-pair watchlist with inverse rates, last-updated timestamps, and a manual refresh button.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | Compact to medium |
| Flyout | Multi-pair watchlist with rate details |
| Works well with | [Stock Ticker](Stock-Ticker), [Clock](Clock) |

## What It Shows

The panel shows the exchange rate for a single configured pair (the "compact pair"), along with the pair label if enabled. The flyout expands to show all configured pairs with their current rates, optional inverse rates, and the last-updated time.

> **Important:** No data is fetched until you configure at least one currency pair. The panel remains empty until pairs are set up.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Pairs** | Text | *(empty)* | Currency pairs to track, written in `FROM/TO` format separated by commas. For example: `GBP/USD, EUR/GBP, USD/JPY`. Uses standard ISO 4217 currency codes. |
| **Compact pair** | Text | *(empty)* | Which pair to display on the panel itself. Leave blank to show the first pair in your list. |
| **Refresh interval (minutes)** | Number | 60 | How often rates are refreshed from the provider. Range: 5–1440 minutes. Lower values give fresher rates but consume more API calls. |
| **Decimal places** | Number | 4 | Number of decimal places shown for exchange rates. Range: 2–8. Use 2 for major pairs and 4–6 for pairs with small rate differences. |
| **Show last updated** | Boolean | On | Display the timestamp of the most recent rate fetch in the flyout. |
| **Show inverse** | Boolean | Off | Show the inverse rate alongside the primary rate for each pair (e.g. if you track GBP/USD, also show USD/GBP). |
| **Show manual refresh button** | Boolean | On | Display a refresh button in the flyout that triggers an immediate rate update outside the normal refresh schedule. |
| **Show rate on compact** | Boolean | On | Display the exchange rate value on the panel. Turn off to show only the pair label. |
| **Show pair label on compact** | Boolean | On | Display the currency pair name (e.g. "GBP/USD") on the panel. |

## Common Uses

- **Freelancer or remote worker** — Track a single pair (e.g. `USD/GBP`) to stay aware of the exchange rate when invoicing or quoting in a different currency.
- **Travel planning** — Configure your home and destination currency pair and keep the rate visible during trip preparation.
- **Finance watchlist** — Set up several pairs in the flyout watchlist for a compact multi-currency overview without opening a dedicated finance site.
- **International e-commerce** — Monitor the pairs relevant to your marketplace currencies so you can react when rates move significantly.

## Tips

- Currency codes follow the ISO 4217 standard. Common examples: `USD`, `EUR`, `GBP`, `JPY`, `AUD`, `CAD`, `CHF`, `CNY`.
- If you only need one pair, configure it in the **Pairs** field and leave **Compact pair** blank — the panel will automatically show it.
- Setting the refresh interval to a reasonable value (30–60 minutes) is sufficient for most users. Exchange rates do not change so fast that minute-by-minute polling adds significant value.
- Enable **Show inverse** when you need to think in both directions of a currency conversion.
- The manual refresh button is useful just before making a financial decision when you want to be sure you are looking at the latest rate.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Stock Ticker](Stock-Ticker)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)