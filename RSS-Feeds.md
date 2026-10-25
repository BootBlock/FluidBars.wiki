# RSS Feeds

RSS Feeds reads RSS and Atom feeds with configurable auto-refresh, displaying headlines with new-item highlighting. Hover an item to see its summary, right-click it for a menu of actions, keep the items you want as favourites, and block authors, categories or titles you never want to see.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Panel size | A headline list on a vertical bar, a scrolling ticker on a horizontal bar |
| Flyout | Summary of the hovered item, with its image, date, author and source |
| Works well with | [Clock](Clock), [Calendar and Date](Calendar-and-Date), [Notes](Notes) |

## What It Shows

On a vertical bar the panel lists the latest headlines under a header with a favourites button and a refresh button. On a horizontal bar the headlines scroll past as a ticker. New items are highlighted until a later refresh brings newer ones, and items you have opened are dimmed so unread items stand out.

Hover an item to open its summary. With **Align Preview With Hovered Item** turned on, the summary opens level with the item under the pointer; otherwise it opens at the start of the panel.

## The Item Menu

Right-click an item (or press the context-menu key) to open its menu. The summary stays closed while the menu is open.

| Command | What it does |
|---|---|
| **Open link…** | Opens the item in your browser, the same as clicking it, and marks it as read. |
| **Add to Favourites** | Saves the item, with all of its details, to your favourites. Reads **Remove from Favourites** when the item is already a favourite. |
| **Remove selected** | Removes the item from the list. |
| **Remove read** | Removes every item you have already opened. |
| **Remove all** | Removes every item in the list, read or not. New items still appear as the feeds publish them. |
| **Copy URL** | Copies the item's link to the clipboard. |
| **Block ▸ Author / Category / Title** | Never shows items by that author, in that category, or with that title again. **Author** and **Category** show the value they block at the right of the menu, so you can see what a click blocks before you make it. A long value is cut short there, and its tooltip shows it in full. An item in several categories lists each one under **Category**. Blocks ignore upper and lower case and extra spaces. |

## Favourites

Click the star button in the panel header to switch between the feed and your favourites; click it again to go back. Favourites stay after the feed stops listing an item, so you can open them at any time.

## Managing Favourites, Blocks and Removed Items

Open the panel in the Bar Manager and choose the **Items** tab. Besides the list of feeds, it has three cards:

- **Favourites** — remove any favourite.
- **Blocked** — see, add or lift the blocked authors, categories and titles. Lifting a block brings its items back.
- **Read and Removed Items** — mark every item as unread, or bring back every removed item. The panel keeps up to 2,000 of each and forgets the oldest first.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Max items** | Number | 50 | Maximum number of feed items to display. |
| **Sort order** | Choice | Newest | How items are sorted. **Newest** shows the most recent items first. **Oldest** reverses the order. **Alphabetical** sorts by title. |
| **Refresh interval (minutes)** | Number | 15 | How often feeds are re-fetched. Set to 0 to disable auto-refresh (manual refresh only). |
| **Wrap items** | Boolean | Off | Allow feed item titles to wrap to multiple lines. When off, long titles are truncated. |
| **Align Preview With Hovered Item** | Boolean | Off | Open an item's summary level with the item under the pointer, instead of at the start of the panel. |

Feed URLs and their display names are set on the panel's **Items** tab in the Bar Manager.

## Common Uses

- **News monitoring** — Subscribe to tech news, industry blogs, or general news feeds and keep headlines visible on the desktop.
- **Project and status feeds** — Follow RSS feeds from project trackers, CI/CD pipelines, or status pages (many services publish RSS feeds for status updates).
- **Blog and content tracking** — Subscribe to your favourite blog authors or content creators and catch new posts without visiting each site individually.
- **Research feeds** — Academics and researchers can follow journal or preprint feed alerts for new publications in their field, and keep the papers they want to read as favourites.

## Tips

- Start with a small number of high-value feeds rather than subscribing to dozens at once. Too many feeds can make the item list noisy and hard to scan.
- Block a noisy category or a recurring title, such as a daily digest, rather than removing its items one by one.
- **Newest** sort order is usually the best default — it surfaces the most recent content at the top so you see what is new immediately.
- Set the refresh interval based on how often the feeds you follow publish new content. News feeds might benefit from 15–30 minute intervals, while blogs that update weekly can use 60 minutes or more.
- The plugin supports both RSS 2.0 and Atom feed formats. Most blogs and news sites provide one or both.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Clock](Clock)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)
