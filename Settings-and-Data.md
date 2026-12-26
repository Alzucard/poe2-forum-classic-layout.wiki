# Settings and Data

Everything the extension remembers lives in your browser's own storage for the forum: small things in `localStorage` (and one `sessionStorage` flag), under keys that start with `poe2x:`, and the saved topics in an IndexedDB database called `poe2x`. Nothing is sent anywhere except the normal requests to pathofexile2.com, and nothing is synced between browsers.

## Keys

| Key | What it holds |
| --- | --- |
| `poe2x:prefs` | Settings: `density` (`"compact"` = excerpts hidden), `range`, `font`, `threadCompact` (`true` = compact, `"extra"`, `false` = off) and `me` (your forum name, if you typed it) |
| `poe2x:seen` | For each topic you opened, its reply count at the time (drives the bright titles and the **+3** after the replies) |
| `poe2x:stars` | Bookmarked topic ids |
| `poe2x:bugs` | Topics you labelled as bug reports |
| `poe2x:cats` | The forum's category list, so a category page can show the side panel without visiting the landing page first |
| `poe2x:totals` | Each category's real topic count and when it was read. A count is reused for 10 minutes, then asked for again |
| `poe2x:activity` | Last-reply times for *Latest activity*: for each topic, its reply count, the time of its newest reply, and when that was read. An entry is reused until the topic's reply count changes; the 1000 most recently read topics are kept |
| `poe2x:older` | For each category where you used **Read older topics once**, its topic count at the last click and which parts are still unread, counted from the oldest topic |
| `poe2x:drafts` | Unsent posts, comments and replies: for each one (`post:<type>`, `comment:<topic>` or `comment:<topic>:<comment>`), its title, its text as HTML and when it was last changed. Deleted once posted; drafts older than 30 days are dropped when a forum page opens |
| `poe2x:bugIntent` (sessionStorage) | Set for a moment by **Bug report** so the new-post page can prefill `[Bug] ` |

Changes made in one tab are re-read before writing in another, so two open tabs don't overwrite each other's read state, bookmarks or last-reply times.

## Saved topics

The database `poe2x` has one store, `topics`, with one entry per topic the extension has loaded: title, the first 140 characters of the text, author, category, posting time, and votes and replies as last seen. Loading a topic again updates its entry. The extension never deletes entries. One takes about 0.5 KB, so even the whole forum is only some 10 MB. [[Features]] says which lists use them.

## From older versions

- 1.1.0.0 kept only the best topics of each category, under `poe2x:topics`. They move into the database when a list first opens, and the key is deleted. Categories you had read with **Read older topics once** are offered again, because most of what was read then wasn't kept.
- Versions before 1.0.8.1 stored a reply scan per topic under `poe2x:replies:<id>`. The extension deletes those keys when it starts.

## Resetting

- **Everything:** in DevTools on pathofexile2.com, *Application → Local storage* and delete the `poe2x:` keys, then *Application → IndexedDB → poe2x* and *Delete database*. Or clear site data for pathofexile2.com (that also signs you out of the forum).
- **Only the saved topics:** delete the `poe2x` database and the `poe2x:older` key together. With `poe2x:older` left in place, the older topics count as read and aren't offered again.
- **Only your forum name:** delete `poe2x:prefs`, or just its `me` field.
