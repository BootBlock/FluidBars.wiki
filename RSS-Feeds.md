# RSS Feeds

RSS Feeds reads RSS and Atom feeds with configurable auto-refresh, displaying headlines with new-item highlighting. The flyout provides a scrollable list of feed items with inline content preview, sorting options, and new-entry indicators.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | Compact — shows feed status or latest headline |
| Flyout | Scrollable feed item list with previews |
| Works well with | [Clock](Clock), [Calendar and Date](Calendar-and-Date), [Notes](Notes) |

## What It Shows

The panel shows a compact indicator of feed status (such as the latest headline or an unread-item indicator). The flyout opens a full scrollable list of feed items, each showing the title, source, and an inline content preview.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Max items** | Number | 50 | Maximum number of feed items to display in the flyout. |
| **Sort order** | Choice | Newest | How items are sorted. **Newest** shows the most recent items first. **Oldest** reverses the order. **Alphabetical** sorts by title. |
| **Refresh interval (minutes)** | Number | 15 | How often feeds are re-fetched. Set to 0 to disable auto-refresh (manual refresh only). |
| **Wrap items** | Boolean | Off | Allow feed item titles to wrap to multiple lines in the flyout. When off, long titles are truncated. |

Feed URLs are configured through the plugin's configuration interface, where you add the RSS or Atom feed URLs you want to follow.

## Common Uses

- **News monitoring** — Subscribe to tech news, industry blogs, or general news feeds and keep headlines visible on the desktop.
- **Project and status feeds** — Follow RSS feeds from project trackers, CI/CD pipelines, or status pages (many services publish RSS feeds for status updates).
- **Blog and content tracking** — Subscribe to your favourite blog authors or content creators and catch new posts without visiting each site individually.
- **Research feeds** — Academics and researchers can follow journal or preprint feed alerts for new publications in their field.

## Tips

- Start with a small number of high-value feeds rather than subscribing to dozens at once. Too many feeds can make the item list noisy and hard to scan.
- **Newest** sort order is usually the best default — it surfaces the most recent content at the top so you see what is new immediately.
- Set the refresh interval based on how often the feeds you follow publish new content. News feeds might benefit from 15–30 minute intervals, while blogs that update weekly can use 60 minutes or more.
- Enable **Wrap items** if your feeds have long titles that are hard to read when truncated, or disable it for a denser, more compact list.
- The plugin supports both RSS 2.0 and Atom feed formats. Most blogs and news sites provide one or both.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Clock](Clock)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)