# RSS Feeds

RSS Feeds reads RSS, Atom and JSON Feed feeds with configurable auto-refresh, displaying headlines and making the newest ones stand out. Hover an item to see its summary, right-click it for a menu of actions, keep the items you want as favourites, set rules that hide the items you never want to see or highlight the ones you do, get a Windows notification when new items arrive, and mute a busy feed for a while.

## At A Glance

| Detail | Value |
|---|---|
| Category | Information |
| Feed formats | RSS 0.9x, 1.0 and 2.0, Atom and JSON Feed |
| Panel size | A headline list on a vertical bar, a scrolling ticker on a horizontal bar |
| Flyout | Summary of the hovered item, with its image, date, author and source |
| Label count | How many items you have not read, beside the panel's title (or how many new ones, or none) |
| Notifications | Optional: a Windows notification when a refresh brings new items, for every new item or only the ones a rule picks |
| Works well with | [Clock](Clock), [Calendar and Date](Calendar-and-Date), [Notes](Notes) |

## What It Shows

The panel reads RSS 0.9x, RSS 1.0 (RDF), RSS 2.0, Atom and JSON Feed 1.0 and 1.1. It works out which format a feed uses from the feed itself, so a feed loads even when its site labels it as the wrong type of file.

On a vertical bar the panel lists the latest headlines under a header with a search button, a favourites button and a refresh button. The buttons appear while you point at the panel or while the keyboard focus is in it. On a horizontal bar the headlines scroll past as a ticker, which pauses while you point at it, while a headline has the keyboard focus, or while a summary or an item's menu is open, so you can hover a headline to read its summary. The ticker runs in a continuous loop: after the last headline the first comes round again with no jump back. Set how fast it moves with **Ticker Speed**. When a refresh brings new items, they show in full white and the items from before them dim, so you can see at a glance what is new. The earlier items stay dimmed until you have read every new item, and a later refresh that brings newer items dims everything before those instead. Items you have read dim further still, so unread items always stand out.

When Windows has its animation effects turned off (**Settings** > **Accessibility** > **Visual effects** > **Animation effects**), or the bar has **Reduced Motion** turned on, the ticker does not scroll. It shows one headline at a time, with its feed's name when the feed has its own group, and moves to the next headline every 6 seconds without any animation. It holds the headline while you point at it or a summary or menu is open. The ticker follows a change to the bar's **Reduced Motion** option straight away, and to Windows' animation effects as soon as Windows announces the change to running apps, with no restart.

The header shows a feed icon and the word **Feeds**, or **Favourites** while the panel shows your favourites. Turn off the panel's **Show Icon** or **Show Text** setting to hide the icon or the word. The search, favourites and refresh buttons stay.

Hover an item to open its summary. The preview shows the summary the feed gives the item or, for a feed that sends no summary, the start of the article text. The summary follows the bar's theme, with dark text on a light bar and light text on a dark one. The item is lit while you point at it and while its summary is open, so you can always see which item the summary belongs to. You can move the pointer straight from the item onto the summary: the summary stays open while the pointer crosses the gap between the panel and the summary. With **Align Preview With Hovered Item** turned on, the summary opens level with the item under the pointer; otherwise it opens at the start of the panel.

When an item names a picture, the summary shows it, no larger than the summary has room for. A ring turns in its place while it downloads. FluidBars downloads only a picture of 2 MB or less, from an `https://` or `http://` address, and shows nothing in its place when a picture is larger, is not an image, or cannot be loaded. A picture shown once is kept for a while, so pointing at the item again shows it at once. Turn off **Load Remote Images** to download no pictures at all.

On a vertical bar each item can also show:

- **A thumbnail** of its picture, a small rounded square at the start of the item, when **Show Thumbnails** is on. An item with no picture keeps an empty square, so the titles line up, and an item keeps its height while its picture loads. Pictures load only for the items you can see, as you scroll to them. The list shows no thumbnails while **Load Remote Images** is off.
- **Its age** at the end of the item, dimmed: **now**, then minutes, hours and days such as **5m**, **3h** and **2d**, and from a week on the date it was published, written the way your Windows region writes a short date. The ages keep up as time passes. Screen readers read the age in words, such as "Published 5 minutes ago". Turn off **Show Item Age** to hide it. An item whose feed gives no date shows no age.

The ticker on a horizontal bar shows neither.

The panel loads all of its feeds at once, so one slow feed does not hold up the others. A feed that cannot be loaded keeps the headlines it last showed, and auto-refresh tries a feed that keeps failing less often until it loads again.

When a feed cannot be loaded, a warning sign with a count appears: in the header on a vertical bar, and beside the refresh button on a horizontal bar. The count is the number of problems. Point at the sign to read each feed's name and what went wrong, or click it to open the list with a **Manage feeds** button that takes you to the panel in the Bar Manager. Screen readers announce the same list. The sign goes away once every feed loads again.

While the panel loads its feeds, the refresh button shows a spinning ring in place of its icon. The button stays in view while the ring turns, even when the pointer and the keyboard focus are elsewhere, so you can see an automatic refresh happen, and fades away again when the refresh ends. Screen readers do not announce each refresh; on the button they hear "Refreshing" while one runs. Point at the refresh button to see when the feeds last loaded, such as "Updated 5 minutes ago".

When the panel has nothing to show, it says why:

- **No feeds yet. Add one in the Bar Manager.** The panel has no feeds. The refresh button becomes a **Manage feeds** button.
- **Nothing new. Removed items and items a rule hides are not shown.** The feeds loaded, but every item is one you removed or a rule hides, or the feeds have no items.
- **No favourites yet.** You are looking at your favourites and have not added any.
- **No items match "your search".** A search is open, and none of the items shown matches it. See [Searching](#searching).

FluidBars keeps a copy of each feed on your computer. When it starts, the panel shows the headlines it had last time straight away, then asks each feed's site whether anything changed, which is quicker than downloading every feed again. Items a feed published since then show as new. A feed you just added starts with nothing marked as new. A feed that no panel has used for 30 days is no longer kept.

## Adding a Feed

Open the panel's **Items** tab in the Bar Manager, select the add button under the feed list, select the new feed, and enter its address under **URL**. The address is saved when you press Enter or move to another box, so the panel never tries to load an address you are still typing. It must be a full web address that starts with `https://` or `http://`; anything else is not saved, and a note under the box says so. **Display Name** is saved the same way. An address or name you typed is always saved to the feed you typed it for, even when you select another feed straight away.

You do not need to know the feed's own address. Paste the address of the site or the page, such as a blog's home page, and the Bar Manager looks for the feeds the page offers as soon as the address is saved:

- When the page offers one feed, the Bar Manager uses that feed's address in place of the page's, and gives the feed its title when you have not named it.
- When the page offers several, such as one for posts and one for comments, they are listed under the box. Select the one you want.
- When the page offers none, the Bar Manager says "No feed found on this page." Look on the site for an RSS, Atom or JSON Feed link instead.

When the address is a feed already, the Bar Manager says so and keeps it. Select **Find Feeds** beside the address to look again at any time. A ring turns beside the button while it looks, which takes up to 30 seconds. It finds the feeds a page lists for browsers and feed readers. When a page lists none, it also tries the places sites most often keep a feed, such as `/feed` and `/rss.xml`, on the same site. Each feed it offers is one it has loaded and can read.

When a feed signs in (see [Feeds That Need Sign-In](#feeds-that-need-sign-in)), **Find Feeds** sends the sign-in only to a page on the same site as the feed's address before you changed it, and never to another site the page links to.

## Turning a Feed Off

Each feed in the feed list on the panel's **Items** tab has a check box. Clear it to turn the feed off, and the panel treats the feed as though it were not in the list: it does not check or refresh the feed, its items leave the list and the ticker, and they do not count towards the **Label Count** or raise notifications. Select the check box again to turn the feed back on, and its items come back, from the copy the panel kept where it still has one. With the feed list focused, press **Space** to turn the selected feed off or on. A new feed is on.

A feed that is off keeps all its settings, its sign-in, its folded group and the rules written for it, and its name is dimmed in the feed list. The **Rules** card adds "(turned off)" to a rule for a feed that is off. When every feed is off, the panel says "Every feed is turned off. Turn one on in the Bar Manager."

Turn a feed off rather than muting it when you want it to stop for a while and not just be hidden: a muted feed is still checked on its usual schedule. See [Muting a Feed](#muting-a-feed).

## Grouping a Feed

Turn on **Show in Its Own Group** for a feed on the panel's **Items** tab, and the panel shows that feed's items under a small header with the feed's name and its count of unread items. Click the header to fold the group's items away, and click it again to show them. The panel remembers which groups you folded. **Group Name Colour** sets the colour of the group names, in the list and in the ticker, apart from the colour of the items. To tell the groups apart, give a grouped feed a colour of its own with **Group Name Colour** under its **Show in Its Own Group** switch on the **Items** tab. **Use Panel Colour** clears it, and the group name takes the panel's **Group Name Colour** again.

Groups appear in the order of the feed list. The items of every feed that is not grouped stay together in one list, where the first of those feeds appears in the feed list. Among those items, ones that sort the same, such as items with no date, follow the order of their feeds too.

To change the order, open the panel's **Items** tab and drag a feed up or down the feed list, or select a feed and use the up and down arrow buttons under the list. The panel takes the new order at once, from the items it already has, without loading the feeds again. **Max Items** applies to each group, and to the list of items that are not grouped, so a busy feed never pushes a quiet group out of view. On a horizontal bar the ticker shows each group's name before its items.

## Searching

On a vertical bar, click the search button in the header (the magnifying glass), or press **Ctrl+F** anywhere in the panel, and a search box opens under the header. As you type, the list shows only the items that match. An item matches when every word you type appears in its title, summary, author, feed name or one of its categories, in any mix of capitals and small letters. A word can match part of a longer word, so **rel** finds "release".

- Each grouped feed's header shows how many of its items match, such as **2 of 12**. A group with no match is hidden.
- Folded groups open while you search, so no match is hidden. Clicking a group's header during a search folds it for that search only. When the search ends, your groups are folded as they were before.
- Press **Down** in the search box to move to the first match. Press **Esc** to clear the search and close the box. The focus goes back to the items, or to the search button when the panel has no items to show.
- Searching changes only what the panel shows. It does not remove, hide or mark anything, and the panel does not keep the search: it is gone when FluidBars restarts.
- A search also works on your favourites while the panel shows them.
- The ticker on a horizontal bar has no search. Moving the panel to a horizontal bar clears an open search.

Screen readers announce how many items match after you stop typing.

## How Often Each Feed Refreshes

The panel checks each feed for new items on its own schedule. A feed uses the panel's **Auto-Refresh Interval** unless you give it one of its own: select the feed on the panel's **Items** tab, clear **Use the panel setting**, and set **Refresh Every (minutes)**. Set it to 0 and the panel checks that feed only when you press refresh. A busy news feed can refresh every few minutes while a quiet blog in the same panel refreshes once an hour.

A feed can ask to be checked less often. When an RSS feed says how long its items stay current, the panel waits at least that long between checks, up to a day, even if its interval is shorter. When a feed names hours or days to leave it alone (in UTC), the panel waits until they have passed. The refresh button checks every feed at once whatever they ask, except a feed whose server asked the panel to wait.

## Feeds That Need Sign-In

Some feeds need you to sign in, such as a private project feed or a paid newsletter. Select the feed on the panel's **Items** tab and choose how it signs in under **Sign-In**:

- **User Name and Password** sends a user name and password the way a browser does when a site asks for them (HTTP Basic sign-in).
- **Custom Header** sends a key or token in a header the feed's server names, such as `X-Api-Key`. Enter the header's name under **Header Name** and the key under **Header Value**.

The password or header value is saved when you press Enter, move to another box or select another feed. It is always saved to the feed you typed it for. The box never shows it again: it says **Saved** instead. To change it, type a new one. To stop signing in, set **Sign-In** to **None**.

The password or header value stays on this computer, protected for your Windows account. It is never written into the profile, a profile export or a backup, and never into the copy of the feed the panel keeps. The panel sends it only to the feed's own site: if the site sends the request on to another site, the sign-in is not sent there, and it is never sent over an insecure (`http`) connection after a secure (`https`) one.

A profile export or a backup carries how each feed signs in and the user name or header name, but not the password or header value. On another computer, or under another Windows account, the panel says "sign-in details are missing on this computer" until you enter it again in the Bar Manager. When the site does not accept what you entered, the panel says "the server refused the credentials". A password or key you replace or remove is deleted from this computer the next time FluidBars starts, unless another panel, another profile or one of the configuration backups still uses it. A profile export made before then needs it entered again after it is imported.

A feed whose address already carries a key or token, such as `?token=…`, keeps working as before and needs no sign-in.

## Importing and Exporting Feeds

Most feed readers, such as Feedly, Inoreader and NetNewsWire, can save their feeds as an OPML file, and can read one back. Use these files to move your feeds between FluidBars and another reader, or from one panel to another.

To add the feeds in an OPML file, open the panel's **Items** tab and select **Import OPML…** under the feed list. Each feed in the file is added to the end of the list with the name the file gives it. The panel shows each feed's items on their own, so the folders a reader sorts its feeds into are not kept: every feed in every folder is added. A bar under the buttons then says how many feeds were added, how many were skipped because the panel already has them, and how many were skipped because their address is not a web (`http` or `https`) address. A feed already counts as present when its address differs only in capital letters in the site's name, or in the tracking parameters or the `#` part. The import is one change, which the Bar Manager can undo in one step.

A panel can hold hundreds of feeds. FluidBars keeps its copy of the items for 128 feeds between runs, so with more than that the others load fresh each time FluidBars starts, and the bar says so.

To save the panel's feeds as an OPML file, select **Export OPML…**. The file is a flat list of each feed's address and name, titled with the panel's name. It never holds a feed's sign-in: a feed that signs in is exported with its address only, and a user name or password written into an address is left out of it. Enter the sign-in again in the reader that imports the file. A feed with no valid address is left out, and the bar says how many were.

The file must be an OPML file no larger than 5 MB. When it cannot be read, the bar says why, such as a file that is not OPML or one that is damaged, and nothing is added.

## The Item Menu

Right-click an item, or press the Menu key or Shift+F10 on the item that has the keyboard focus, to open its menu. The summary stays closed while the menu is open.

| Command | What it does |
|---|---|
| **Open link…** | Opens the item in your browser, the same as clicking it, and marks it as read. |
| **Add to Favourites** | Saves the item, with all of its details, to your favourites. Reads **Remove from Favourites** when the item is already a favourite. |
| **Mark as read** | Marks the item as read without opening it. Reads **Mark as unread** when the item is already read. |
| **Mark all as read** | Marks every item in the list as read, the ones in folded groups and beyond **Max Items** included. |
| **Remove selected** | Removes the item from the list. |
| **Remove read** | Removes every item you have read. |
| **Remove all** | Removes every item in the same group as the item you right-clicked, read or not. The feeds that are not grouped count as one group, so with no grouped feeds it removes every item. New items still appear as the feeds publish them. |
| **Copy URL** | Copies the item's link to the clipboard. |
| **Mute *feed* ▸** | Hides every item from the item's feed for a while. See [Muting a Feed](#muting-a-feed). |
| **Block ▸ Author / Category / Title** | Never shows items by that author, in that category, or with that title again, by adding a hide rule (see [Rules](#rules)). **Author** and **Category** show the value they block at the right of the menu, so you can see what a click blocks before you make it. A long value is cut short there, and its tooltip shows it in full. An item in several categories lists each one under **Category**. A block ignores upper and lower case. |

### Undo

Every removal, **Mark all as read**, block, mute and unmute can be undone. For 8 seconds afterwards a strip says what changed, such as "Removed 23 items", with an **Undo** button: at the foot of the list on a vertical bar, or in place of the ticker on a horizontal bar. The strip stays while you point at it or while it has the keyboard focus, and screen readers announce it.

Press **Ctrl+Z** while the keyboard focus is anywhere in the panel to undo the latest change, even after the strip has gone. The panel remembers your last 10 such changes until you close FluidBars or change the panel's list of feeds. Changing only the order of the feeds keeps them. An undo brings back only what that change took away, so it keeps anything you did since.

## Muting a Feed

Mute a feed to hide its items for a while without removing the feed, such as a busy news feed during a meeting. Right-click one of its items, or the header of its group on a vertical bar, and choose **Mute *feed***, then how long for:

- **For 1 hour**
- **For 8 hours**
- **Until tomorrow, 08:00**, which is 08:00 on the next calendar day, your time
- **For a week**
- **Until I unmute it**

While a feed is muted, the panel still checks it on its usual schedule, but its items do not show in the list or the ticker, do not count towards the **Label Count**, and are left alone by **Mark all as read**, **Remove read** and **Remove all**. A mute sign with a count appears beside the warning sign: in the header on a vertical bar, and beside the refresh button on a horizontal bar. Point at it to see each muted feed and when its mute ends, such as "Muted: News until 14:30". Click it for the list, with an **Unmute** button for each feed. Its items show again at once.

When a mute ends, the feed's items show again by themselves, with no refresh.

You can also mute and unmute a feed in the Bar Manager. Select the feed on the panel's **Items** tab and choose how long under **Mute**. While the feed is muted, the tab says until when, with an **Unmute** button. A mute you make on the bar shows there straight away, even while the Bar Manager is open.

## Notifications

The panel can show a Windows notification when a refresh brings new items. Notifications are off at first: turn them on with the **Notify About New Items** setting on the panel's **Settings** tab.

- **all** — every new item notifies.
- **rules** — only the new items that a rule with the **Notify me when the item arrives** action matches notify (see [Rules](#rules)).
- **none** — no notifications. This is the default.

A refresh shows at most one notification, and each one replaces the panel's last, so a busy feed never piles them up:

- **One new item** shows its title, then "New in" and the feed's name, then the start of its summary. Click the notification to open the item in your browser.
- **Two or three new items** show "3 new items" with each title on a line of its own.
- **Four or more** show the count, then how many each feed brought, the busiest feed first, such as "5 in News, 3 in Tech, 1 in Science and 2 more". Clicking one of these opens nothing.

Some items never notify: the items of a feed the panel loads for the first time, such as one you have just added, the items of a muted feed, and items you have read, removed or hidden with a rule. When FluidBars starts, the items the panel kept from the last session do not notify either. The items the feeds published while FluidBars was closed do, in one notification, as each feed is first checked; turn off **Notify About Items From While Closed** to be notified only about items that arrive while FluidBars runs. Those items still show as new in the panel. Clicking a notification does not mark the item as read.

Windows holds notifications back while Do Not Disturb or Focus Assist is on, while you present or run a full-screen app, and while the session is locked. Each panel's notifications are its own, so two RSS panels never replace each other's.

## Keyboard

Press Tab to move into the panel. Only one item at a time is in the tab order, so Tab moves past the items in one step and comes back to the item you left. The header of each grouped feed is in the tab order too: press Enter or Space on it to fold the group away or show it again. The item with the focus has a focus rectangle, drawn in a dark and a light line so it shows on any bar colour, and its summary opens as it would on hover. Screen readers announce each item as a list item with its title, and say whether it is new or already read.

| Key | What it does |
|---|---|
| **Up** / **Down** | Moves to the previous or next item in the list on a vertical bar. |
| **Left** / **Right** | Moves to the previous or next headline in the ticker on a horizontal bar. |
| **Home** / **End** | Moves to the first or last item. |
| **Enter** | Opens the item in your browser and marks it as read. |
| **Space** | Marks the item as read, or as unread when it is already read. |
| **Delete** | Removes the item, the same as the item menu's **Remove selected**. It does nothing while the panel shows your favourites. |
| **Ctrl+Z** | Undoes the latest removal, **Mark all as read**, block, mute or unmute. It works wherever the focus is in the panel. In the search box it undoes your typing instead. See [Undo](#undo). |
| **Ctrl+F** | Opens the search box, or selects its text when it is already open. It works wherever the focus is in the panel, on a vertical bar only. See [Searching](#searching). |
| **F** | Adds the item to your favourites, or removes it when it is already one. |
| **Menu key** / **Shift+F10** | Opens the item menu. |
| **Esc** | Closes the summary. The item keeps the focus. |

When an item you act on leaves the list, such as one you remove, the focus moves to the item that takes its place. In the ticker, the headline with the focus stays still and in view. While the ticker shows one headline at a time, **Left** and **Right** step through the headlines.

## Favourites

Click the star button in the panel header to switch between the feed and your favourites; click it again to go back. Favourites stay after the feed stops listing an item, so you can open them at any time.

## Rules

Rules hide the items you do not want to see, highlight the ones you do, and can notify you when a matching item arrives. Each rule looks at one part of an item, matches it against the text you give, and does one thing to every item it matches:

| Part | What the rule looks at |
|---|---|
| **Title** | The item's headline. |
| **Summary** | The summary the feed gives the item. |
| **Author** | The item's author. |
| **Category** | Each of the item's categories; the rule matches when any one does. |
| **Link** | The address the item opens. |
| **Any of these** | All of the above; the rule matches when any one does. |

| Match | Matches when the part |
|---|---|
| **Contains** | has the text anywhere in it, so `sale` matches "Wholesale prices". |
| **Contains the whole word** | has the text as a whole word or phrase, so `sale` matches "Big sale today" but not "Wholesale prices". |
| **Is exactly** | is the text and nothing else, apart from spaces at either end. |
| **Matches the regular expression** | matches a .NET regular expression, such as `^\[Sponsored\]` for a title that starts with "[Sponsored]". |

Rules ignore upper and lower case unless you tick **Match case**. A rule can apply to every feed, or to one feed you pick under **Applies to**.

- **Hide the item** — the item is not shown in the list or the ticker. A hide rule wins over every other rule.
- **Highlight the item** — the item is marked in a colour of your choice, or in your Windows accent colour if you choose none: with a bar at the start of the item in the list, and with a line under the headline in the ticker. Screen readers announce the item as highlighted. When several highlight rules match one item, the first in the list gives the colour.
- **Notify me when the item arrives** — while the panel's **Notify About New Items** setting is **rules**, a new item the rule matches raises a notification (see [Notifications](#notifications)). With **all**, every new item notifies anyway; with **none**, nothing does. An item a hide rule matches never notifies.

Some examples:

- Hide every title that contains "sponsored": **Title**, **Contains**, `sponsored`, **Hide the item**.
- Highlight every item about Rust: **Any of these**, **Contains the whole word**, `Rust`, **Highlight the item**, in orange.
- Hide one feed's weekly round-up: **Title**, **Matches the regular expression**, `^Weekly (round-up|digest)`, **Hide the item**, applied to that feed only.
- Be told when a feed mentions your product: **Any of these**, **Contains the whole word**, `FluidBars`, **Notify me when the item arrives**, with **Notify About New Items** set to **rules**.
- Hide everything one author writes: right-click one of their items on the bar and choose **Block ▸ Author**.

A regular expression that would take too long on an item counts as no match for that item, so a rule can never hold up the panel.

Blocks made before rules existed keep hiding exactly what they hid. They show in the **Rules** card as **Is exactly** hide rules that ignore case.

## Managing Favourites, Rules and Removed Items

Open the panel in the Bar Manager and choose the **Items** tab. Besides the list of feeds, it has three cards:

- **Favourites** — remove any favourite.
- **Rules** — see every rule in the order it applies, and add, change, remove or reorder rules with the buttons under the list. Double-click a rule to change it. The form checks a regular expression as you type, and will not save one that is not valid. Removing a hide rule brings its items back.
- **Read and Removed Items** — mark every item as unread, or bring back every removed item. The panel keeps up to 2,000 of each and forgets the oldest first.

## Mouse Buttons

The **Mouse Buttons** card on the panel's **Settings** tab sets what the middle button and the two side buttons of the mouse do when you press them inside the panel:

| Action | What it does |
|---|---|
| **No action** | The button does nothing in the panel. This is the default. |
| **Remove read** | Removes every item you have read, the same as the item menu's **Remove read**. |
| **Remove all** | Removes every item in the group under the pointer, the same as the item menu's **Remove all**. A press away from the items removes every item. |
| **Remove under pointer** | Removes the item under the pointer. A press on a group header or on empty space does nothing. |

The buttons do nothing while the panel shows your favourites. A removal by a mouse button can be undone like any other: click **Undo** on the strip that appears, or press **Ctrl+Z** with the focus in the panel. See [Undo](#undo).

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Max Items** | Number | 50 | Maximum number of feed items to display in each group, and in the list of feeds that are not grouped. |
| **Sort Order** | Choice | newest | How items are sorted. **newest** shows the most recent items first. **oldest** reverses the order. **alphabetical** sorts by title. |
| **Auto-Refresh Interval (minutes)** | Number | 15 | How often the panel checks each feed for new items. A feed can set its own interval on the **Items** tab, and a feed can ask to be checked less often (see [How Often Each Feed Refreshes](#how-often-each-feed-refreshes)). Set to 0 to check only the feeds with an interval of their own; the refresh button still checks them all. Auto-refresh waits while the bar is hidden or there is no network connection, and checks the feeds that fell due as soon as the bar shows again. |
| **Wrap Feed Items** | Boolean | Off | Allow feed item titles to wrap to multiple lines. When off, a long title ends with an ellipsis (…) where it is cut. The ticker always shows titles in full. |
| **Show Thumbnails** | Boolean | Off | Show each item's picture as a small thumbnail at the start of the item on a vertical bar. An item with no picture keeps an empty space, so the titles line up. The ticker never shows thumbnails, and the list shows none while **Load Remote Images** is off. |
| **Show Item Age** | Boolean | On | Show how long ago each item was published at the end of the item on a vertical bar: **now**, **5m**, **3h** or **2d**, then the date for an item a week old or more. The ages stay up to date as time passes. The ticker never shows them. |
| **Group Name Colour** | Colour | White, partly transparent | The colour of the feed group names, such as Reddit, in the list and in the ticker. A grouped feed's own **Group Name Colour** on the **Items** tab takes its place for that feed. Feed items keep their own colour. |
| **Vertical Scroll Bar** | Choice | auto | Whether the list shows its vertical scroll bar. **auto** shows it while the items overflow, **visible** always shows it, and **hidden** never shows it. A list with a hidden scroll bar still scrolls with the mouse wheel. |
| **Label Count** | Choice | unread | The number beside the panel's title, or before the ticker on a horizontal bar. **unread** counts the items the panel lists that you have not read, **new** counts the ones among them that the latest refresh brought, and **none** shows no number. The count falls as soon as you read an item, removed items, items a rule hides and the items of a muted feed never count, and above 99 it shows 99+. It counts the feeds even while the panel shows your favourites, and it stays beside the icon when the panel's text is hidden. Screen readers hear it as part of the panel's name, such as "RSS Feeds, 5 unread". |
| **Notify About New Items** | Choice | none | Show a Windows notification when a refresh brings new items. **all** notifies about every new item, **rules** only about the items a rule with the **Notify me when the item arrives** action matches, and **none** shows no notifications. See [Notifications](#notifications). |
| **Notify About Items From While Closed** | Boolean | On | Include the items that feeds published while FluidBars was closed in the notification of new items, once the panel first checks each feed after FluidBars starts. Turn it off to be notified only about items that arrive while FluidBars runs; the items from while it was closed still show as new. It applies only when **Notify About New Items** is **all** or **rules**. |
| **Ticker Speed (pixels per second)** | Number | 10 | How fast the headlines scroll across a horizontal bar, from 5 to 60. Under reduced motion the ticker shows one headline at a time instead. |
| **Align Preview With Hovered Item** | Boolean | Off | Open an item's summary level with the item under the pointer, instead of at the start of the panel. |
| **Load Remote Images** | Boolean | On | Download the pictures feed items name, for the summary and the thumbnails. A picture must be an image of 2 MB or less. Turn this off to download no pictures at all. |

The **Middle Button**, **Back Button (XButton1)** and **Forward Button (XButton2)** actions are set on the **Mouse Buttons** card (see above). Feed URLs, whether each feed is on, their display names, **Show in Its Own Group**, each group's own **Group Name Colour**, each feed's own **Refresh Every (minutes)**, its **Sign-In** and its **Mute** are set on the panel's **Items** tab in the Bar Manager.

## Common Uses

- **News monitoring** — Subscribe to tech news, industry blogs, or general news feeds and keep headlines visible on the desktop.
- **Project and status feeds** — Follow RSS feeds from project trackers, CI/CD pipelines, or status pages (many services publish RSS feeds for status updates).
- **Blog and content tracking** — Subscribe to your favourite blog authors or content creators and catch new posts without visiting each site individually.
- **Research feeds** — Academics and researchers can follow journal or preprint feed alerts for new publications in their field, and keep the papers they want to read as favourites.

## Tips

- Start with a small number of high-value feeds rather than subscribing to dozens at once. Too many feeds can make the item list noisy and hard to scan.
- Group a feed that publishes a lot, such as a Reddit feed, so its items stay together and you can fold them away when you want to read the rest.
- Set the middle button to **Remove under pointer** to clear items you have no interest in with one click.
- Block a noisy category or a recurring title, such as a daily digest, or write a rule that hides it, rather than removing its items one by one.
- Mute a feed rather than removing it when you only want a break from it: its items come back when the mute ends, and nothing is lost.
- Turn a feed off rather than removing it when you want to stop it for longer, or stop the panel checking it at all: it keeps its settings for when you turn it on again.
- To find an item again later in the session, press **Ctrl+F** and type a word from its title or its feed's name. To stop seeing a kind of item for good, write a rule instead.
- Use a **Contains the whole word** rule rather than **Contains** for a short word, so it does not match inside longer words.
- Moving from another feed reader? Export its feeds as an OPML file and import that file on the panel's **Items** tab rather than adding each feed by hand.
- **newest** sort order is usually the best default — it surfaces the most recent content at the top so you see what is new immediately.
- Set the refresh interval based on how often the feeds you follow publish new content. News feeds might benefit from 15–30 minute intervals, while blogs that update weekly can use 60 minutes or more. Give a feed its own interval when it publishes much more or much less often than the rest.
- The panel supports RSS 2.0, RSS 1.0, the older RSS 0.90, 0.91 and 0.92, Atom, and JSON Feed. Most blogs and news sites provide one or more of them. A JSON Feed item with no title shows the start of its text instead.
- An item keeps its read, removed and favourite state when its feed changes the tracking parameters (such as `utm_source`) or the `#` part of the item's link, so it does not come back as a new item.
- If the panel says an address is a web page, not a feed, the address opens a site's page rather than its feed. Select the feed on the panel's **Items** tab and select **Find Feeds** to replace the address with the page's feed (see [Adding a Feed](#adding-a-feed)).
- A feed with a malformed date or link still loads. The item shows without the date, or without a link to open.
- A busy feed server can ask the panel to wait before it asks again. The panel waits, even when you press refresh, and shows when it may ask again, for example "News: the server asked FluidBars to wait until 14:05." The items it last loaded stay listed. A server that says it is busy without naming a time is asked less and less often until it answers again.
- When a feed's server moves the feed to a new address for good, the panel asks the new address from then on. You keep the address you entered, and every item keeps its read, removed and favourite state.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Clock](Clock)
- [Panels, Layout, and Alignment](Panels-Layout-and-Alignment)
