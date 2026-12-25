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
| `poe2x:activity` | Last-reply times for *Latest activity*: for each topic, its reply count, the time of its newest reply, and when that was read. An entry is reused until the topic's reply count changes; the 1000 most recently read topics are kept |
| `poe2x:topics` | Topics remembered for *Top* and *Most replies*: title, start of the text, author, category, votes and replies as last seen. Up to 100 by votes and 100 by replies per category |
| `poe2x:older` | For each category where you used **Read older topics once**, how many of its oldest topics are still unread |
| `poe2x:drafts` | Unsent posts, comments and replies: for each one (`post:<type>`, `comment:<topic>` or `comment:<topic>:<comment>`), its title, its text as HTML and when it was last changed. Deleted once posted; drafts older than 30 days are dropped when a forum page opens |
| `poe2x:bugIntent` (sessionStorage) | Set for a moment by **+ Bug report** so the new-post page can prefill `[Bug] ` |

Changes made in one tab are re-read before writing in another, so two open tabs don't overwrite each other's read state, bookmarks, last-reply times or remembered topics.

Versions before 1.0.8.1 stored a reply scan per topic under `poe2x:replies:<id>`. The extension deletes those keys when it starts.

## Resetting

- **Everything:** in DevTools on pathofexile2.com, *Application → Local storage* and delete the `poe2x:` keys, or clear site data for pathofexile2.com (that also signs you out of the forum).
- **Only the remembered topics:** delete `poe2x:topics` and `poe2x:older` together. With `poe2x:older` left in place, the older topics count as read and aren't offered again.
- **Only your forum name:** delete `poe2x:prefs`, or just its `me` field.
