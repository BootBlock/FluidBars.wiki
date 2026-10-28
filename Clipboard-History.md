# Clipboard History

Clipboard History tracks recent clipboard text entries and presents them in a flyout list with preview, pinning, one-click re-copy, timestamps, and a clear-all action. It supports duplicate suppression and an optional regex capture filter for advanced workflows.

## At A Glance

| Detail | Value |
|---|---|
| Category | Productivity |
| Panel size | Compact — shows entry count or latest preview |
| Flyout | Scrollable entry list with pin, re-copy, and clear actions |
| Works well with | [Quick Launch](Quick-Launch), [Notes](Notes), [Web Search](Web-Search) |

## What It Shows

The panel displays the current clipboard entry count (and optionally a short preview of the most recent entry). The flyout opens a scrollable list of recent clipboard text entries, each showing a truncated preview and the time it was captured.

### Flyout Actions

- **Re-copy** — Click any entry to place it back on the clipboard.
- **Pin** — Pin important entries so they remain in the list even as new entries push older ones out.
- **Clear all** — Remove all non-pinned entries (with optional confirmation).

## Passwords And Other Protected Content

An application can mark what it copies so that clipboard history tools leave it alone. Password managers do this for a copied password, recovery code, or API token. Windows' own clipboard history (Windows key + V) honours those marks, and so does Clipboard History.

Marked content is skipped in full. It is never added to the history, never shown in the flyout, never printed on the bar by **Show preview**, and never written into your profile by pinning.

Three marks are honoured:

- `ExcludeClipboardContentFromMonitorProcessing` — asks every clipboard monitor to ignore the content. Skipped silently, as Windows does.
- `CanIncludeInClipboardHistory` set to zero — keeps the content out of clipboard history. Skipped silently, as Windows does.
- `Clipboard Viewer Ignore` — the long-standing convention that asks clipboard managers to skip the content. Windows' own clipboard history does not honour this one, and browsers set it on every copy made in a private window, so the flyout says a copy was skipped rather than leaving you to wonder. The note says only that the application asked, never anything about the content.

If the clipboard is replaced while a copy is still being read, that copy is discarded rather than recorded against the wrong content, so a very fast run of copies can occasionally leave one out.

Very occasionally the panel cannot check a copy for these marks at all, usually because another application is holding the clipboard. It leaves that copy out rather than risk recording a password, and the flyout says so. That note never shows any of the content.

This is a decision the copying application makes, not one you configure. An application that sets none of these marks is recorded as normal, so treat the history as readable by anyone who can see your screen. Use **Capture filter** if you want to narrow what is recorded to a specific pattern.

The same rule applies wherever else FluidBars reads the clipboard on its own initiative. A panel tool that asks to read the clipboard is refused for marked content. Pasting by hand into a FluidBars field is unaffected: the marks ask monitors to stay out, not paste targets.

## Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| **Max entries** | Number | 25 | Maximum number of clipboard entries to keep in history. Older entries are discarded as new ones arrive, unless pinned. |
| **Show preview** | Boolean | Off | Display a short text preview of the most recent clipboard entry directly on the panel. |
| **Preview max length** | Number | 40 | Maximum character count for the panel preview when **Show preview** is enabled. |
| **Flyout preview max length** | Number | 80 | Maximum character count for each entry's preview text in the flyout list. |
| **Show timestamp** | Boolean | On | Show the date and time each entry was captured alongside its preview in the flyout. |
| **Ignore duplicates** | Boolean | On | When enabled, consecutive duplicate copies of the same text are not recorded as separate entries. |
| **Show entry count** | Boolean | On | Display the total number of entries in the history on the panel. |
| **Clear confirmation** | Boolean | On | Require confirmation before clearing all non-pinned clipboard entries. |
| **Capture filter enabled** | Boolean | Off | When enabled, only clipboard text that matches the configured regex pattern is captured. |
| **Capture filter regex** | Text | *(empty)* | A regular expression pattern. When the capture filter is enabled, only clipboard text matching this pattern is added to the history. |

## Common Uses

- **Research and documentation** — Copy snippets from multiple sources and re-paste them without constantly switching windows. The history acts as a short-term working set of copied content.
- **Support and IT workflows** — Keep a running list of error codes, ticket numbers, or URLs that you copy throughout the day and need to reference again later.
- **Code and command reuse** — Pin frequently used code fragments, terminal commands, or SQL queries so they remain accessible even as other clipboard activity continues.
- **Selective capture** — Enable the regex capture filter to record only specific patterns (such as URLs, email addresses, or ticket IDs) while ignoring everything else.

## Tips

- Pinned entries survive the clear-all action, so use pinning for anything you want to keep available for the entire session.
- Pinned entries are stored encrypted for your Windows account, and they are never written into an exported bar or profile.
- If the flyout feels cluttered, reduce the max entries count or enable duplicate suppression.
- The capture filter regex uses standard .NET regular expression syntax. For example, `https?://\S+` captures only URLs, and `^[A-Z]+-\d+$` captures Jira-style ticket IDs.
- Clipboard History only captures text content. Images, files, and other non-text clipboard data are not recorded.
- Content that a password manager marks as excluded is never captured. See [Passwords and other protected content](#passwords-and-other-protected-content).
- Pair with [Notes](Notes) in a utility bar for a complete scratchpad-and-clipboard workflow.

## Related Pages

- [Plugins Overview](Plugins-Overview)
- [Quick Launch](Quick-Launch)
- [Notes](Notes)