# Settings and Data

Everything the extension remembers lives in the forum's own `localStorage` (and one `sessionStorage` flag), under keys that start with `poe2x:`. Nothing is sent anywhere except the normal requests to pathofexile2.com, and nothing is synced between browsers.

## Keys

| Key | What it holds |
| --- | --- |
| `poe2x:prefs` | Settings: `density`, `range`, `font`, `threadCompact` (`true` = compact, `"extra"`, `false` = off) and `me` (your forum name, if you typed it) |
| `poe2x:seen` | For each topic you opened, its reply count at the time (drives the unread dot and **+N**) |
| `poe2x:stars` | Bookmarked topic ids |
| `poe2x:bugs` | Topics you labelled as bug reports |
| `poe2x:cats` | The forum's category list, so a category page can show the side panel without visiting the landing page first |
| `poe2x:totals` | Each category's real topic count and when it was read. A count is reused for 10 minutes, then asked for again |
| `poe2x:replies:<id>` | The reply scan of one topic: reply count, time of the newest reply, who replied, when it was scanned. The 1000 most recently scanned topics are kept |
| `poe2x:bugIntent` (sessionStorage) | Set for a moment by **+ Bug report** so the new-post page can prefill `[Bug] ` |

Changes made in one tab are re-read before writing in another, so two open tabs don't overwrite each other's read state or bookmarks.

## Resetting

- **Everything:** in DevTools on pathofexile2.com, *Application → Local storage* and delete the `poe2x:` keys, or clear site data for pathofexile2.com (that also signs you out of the forum).
- **Only your forum name:** delete `poe2x:prefs`, or just its `me` field.
