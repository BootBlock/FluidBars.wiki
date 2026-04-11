# Web Search

Web Search is a compact, keyboard-friendly search bar embedded directly in a FluidBars panel. Type a query and press **Enter** to launch it in your default web browser. The plugin supports multiple search engines, bang commands for engine overrides, search history, compact mode, and a global focus hotkey.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Variable (compact icon or expanded search box) |
| Flyout | None — search is inline in the panel |
| Works well with | [Quick Launch](Quick-Launch), [Notes](Notes), [Clock](Clock) |

## What It Shows

The panel displays a search icon and an expandable text box. In **compact mode** (default), the search box is collapsed to a single icon and expands when clicked or when the global hotkey is pressed. In expanded mode, the search box is always visible.

### Search Workflow

1. Click the search icon (or use the focus hotkey) to expand the search box.
2. Type your query.
3. Press **Enter** to launch the search in your default browser.
4. Press **Escape** to clear the text or collapse the box.

A clear button appears when text is present. The box auto-collapses when it loses focus (in compact mode).

### Bang Commands

Bang commands let you override the default search engine for a single query by prefixing with `!` followed by an engine code:

| Prefix | Engine |
|---|---|
| `!g` | Google |
| `!b` | Bing |
| `!d` or `!ddg` | DuckDuckGo |
| `!y` | Yahoo |
| `!e` | Ecosia |
| `!br` | Brave |

For example, typing `!d climate change` searches DuckDuckGo regardless of your default engine setting. You can also define custom bang commands via settings.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| Search Engine | Choice | `Google` | Default search engine. Options: Google, Bing, DuckDuckGo, Yahoo, Ecosia, Brave, Custom. |
| Custom Search URL | Text | *(empty)* | URL template for the Custom engine. Must contain `{query}` as a placeholder and use `http` or `https`. |
| Placeholder Text | Text | `Search the web…` | Watermark text shown in the empty search box. |
| Compact Mode | Boolean | `true` | Collapse the search box to an icon when not in use. Expands on click or hotkey. |
| Enable History | Boolean | `false` | Remember recent searches and show them as suggestions. |
| Max History Entries | Number | `10` | Maximum number of search history items to retain. Range: 1–100. |
| Enable Bang Commands | Boolean | `true` | Allow `!` prefix engine overrides in queries. |
| Focus Hotkey | Text | *(empty)* | Global keyboard shortcut to focus the search box (e.g. `Ctrl+Shift+S`). |

## Common Uses

- **Quick web search** — Launch a search without opening a browser tab first. This saves the step of navigating to a search engine homepage or new tab, especially on setups where the browser is not always visible.
- **Multi-engine workflow** — Keep Google as your default but use bang commands to quickly search DuckDuckGo (`!d`) for privacy-sensitive queries or Ecosia (`!e`) for tree-planting searches, all from the same search box.
- **Custom search target** — Set the engine to Custom and provide a URL template for an internal wiki, documentation site, or package registry. For example, `https://docs.microsoft.com/en-us/search/?terms={query}` to search Microsoft Learn directly.
- **Keyboard-driven desktop** — Assign a global focus hotkey (e.g. `Ctrl+Shift+S`) so you can invoke the search box from anywhere without reaching for the mouse. Type, press Enter, and the result opens in your browser.
- **Compact utility bar** — In compact mode, the search box takes up minimal space until you need it, making it a good fit for a small utility bar alongside [Quick Launch](Quick-Launch) and other compact plugins.
- **Search history** — Enable history to see recent searches as suggestions. This is useful if you frequently re-run similar queries. History is stored locally and can be limited to a small number of entries.

## Tips

- The search query is URL-encoded before being sent to the browser. Only `http` and `https` URLs are allowed — the plugin validates this to prevent launching unexpected protocols.
- Compact mode uses a smooth expand/collapse animation (500 ms expand, 1500 ms collapse). The box auto-collapses when it loses focus, so you do not need to dismiss it manually.
- If you assign a focus hotkey, make sure it does not conflict with other global hotkeys registered by FluidBars or other applications.
- Custom bang commands are merged over the built-in set, so you can override `!g` to point to a different URL if needed.
- When **Enable History** is off (the default), no search queries are stored anywhere. If you enable it, history is persisted locally in the plugin's settings file.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Quick Launch](Quick-Launch)
- [Notes](Notes)