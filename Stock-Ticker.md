# Stock Ticker

Stock Ticker displays live stock prices with change indicators, colour-coded movement (green for up, red for down), and a multi-symbol watchlist flyout. It supports configurable decimal precision, trading volume, market status, and last-updated timestamps.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | Compact — shows one symbol |
| Flyout | Multi-symbol watchlist with extended details |
| Works well with | [Currency Exchange](Currency-Exchange), [Clock](Clock), [RSS Feeds](RSS-Feeds) |

## What It Shows

The panel focuses on a single ticker symbol (the first in your list, or one you specify), showing the current price, change amount, and percentage change with colour-coded direction. The flyout expands to show all configured symbols in a scrollable watchlist format.

> **Important:** No data is fetched until you configure at least one symbol. The panel remains empty until symbols are set up.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Symbols** | Text | *(empty)* | Ticker symbols to track, separated by commas (e.g. `AAPL, MSFT, GOOG, AMZN`). |
| **Refresh interval (minutes)** | Number | 5 | How often prices are refreshed. Range: 1–60 minutes. |
| **Show change** | Boolean | On | Display the absolute price change (e.g. +2.35 or -1.20). |
| **Show change percent** | Boolean | On | Display the percentage change (e.g. +1.52%). |
| **Compact symbol** | Text | *(empty)* | Which symbol to show on the panel. Leave blank to use the first symbol in the list. |
| **Decimal places** | Number | 2 | Number of decimal places for price display. Range: 0–6. |
| **Show volume** | Boolean | Off | Display trading volume in the flyout. |
| **Show market status** | Boolean | On | Show whether the market is currently open, closed, or in pre/post-market. |
| **Show last updated** | Boolean | On | Display the timestamp of the most recent price fetch. |

## Common Uses

- **Personal watchlist** — Track a small set of stocks you own or follow closely. The flyout provides a quick overview without opening a trading platform.
- **Market sentiment** — Keep a few major index symbols (e.g. SPY, QQQ) visible to gauge overall market direction throughout the day.
- **Finance bar** — Combine Stock Ticker with [Currency Exchange](Currency-Exchange) in a dedicated finance bar for a compact market-monitoring surface.
- **Work-hour awareness** — The market status indicator tells you at a glance whether trading is active, in pre-market, or closed.

## Tips

- Keep the symbol list short (3–8 symbols) for the best flyout readability. A long list works but becomes harder to scan quickly.
- During active trading hours, a refresh interval of 5 minutes gives reasonably current prices without excessive API calls. Outside market hours, prices are static so refresh frequency does not matter.
- Use **Compact symbol** to pin the panel to the single symbol you care about most. Leave it blank to default to the first symbol in the list.
- Enable **Show volume** if you track stocks where volume is a meaningful indicator of activity or liquidity.
- The prices shown are delayed — this is not a real-time trading feed. Use it for awareness and monitoring, not for time-sensitive trading decisions.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Currency Exchange](Currency-Exchange)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)