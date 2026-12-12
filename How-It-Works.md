# How It Works

## The pieces

| File | Role |
| --- | --- |
| `manifest.json` | Manifest V3. Two content scripts on `pathofexile2.com/community*` and `pathofexile2.com/*/community*` (the language versions, such as `/de/community`) |
| `page-guard.js` | Runs in the page's own JS world at `document_start`. Stops the forum's native "load more" from crashing while the extension's list is on screen ([[Forum Quirks]]) |
| `content.js` | The extension: loads posts and replies, renders the list under `#poe2x-root`, the side panel, the thread toggle |
| `styles.css` | The list, the shared theme, and the thread-view levels (`html.poe2x-tc`, `html.poe2x-tc2`) |

No build step, no dependencies, no background worker, no extension permissions. The forum is a single-page app, so `content.js` polls the URL every 400 ms and switches view when you navigate.

## Where the data comes from

The forum's feed doesn't say when a topic last got a reply. The extension reads the same internal endpoints the site itself uses:

- `GET /internal-api/community/posts?limit=40&offset=…&sort=new|top` — topic lists, 40 per request (the forum refuses more). Each list loads the **320 newest** topics plus the **40 most-voted**.
- `GET /internal-api/community/posts?limit=1&tags[]=<category>` — only to read a category's real total from the pagination data. A failed total is asked for once more a second later. Each total is reused for 10 minutes, so moving between pages doesn't ask for them again.
- `GET /internal-api/community/posts/<id>/comments?sort=new&offset=…` — a topic's replies, 30 top-level comments per page (replies nest inside them), up to 20 pages.

## The reply scan

For every loaded topic that has replies, the extension reads its comments to find the **newest reply time** (for *Latest activity* and "last reply") and **who replied** (for *Replied to*). Four topics are read in parallel.

A scan is stored per topic with the reply count at the time. It's only repeated when the forum reports a different reply count, so after the first visit a page load usually costs just the topic-list requests. Scans are shared across tabs and sessions.

## Request budget

A first visit to a busy list can cost a few hundred requests (topic lists, category totals, reply scans); later visits cost a handful. This is more than the forum's own page makes, which is why the [README's disclaimer](https://github.com/Alzucard/poe2-forum-classic-layout#disclaimer) asks you to use it at your own discretion.
