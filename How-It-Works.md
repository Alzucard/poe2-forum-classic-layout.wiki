# How It Works

## The pieces

| File | Role |
| --- | --- |
| `manifest.json` | Manifest V3. Two content scripts on `pathofexile2.com/community*` and `pathofexile2.com/*/community*` (the language versions, such as `/de/community`) |
| `page-guard.js` | Runs in the page's own JS world at `document_start`. Stops the forum's native "load more" from crashing while the extension's list is on screen ([[Forum Quirks]]) |
| `content.js` | The extension: loads topics (and, on *Latest activity*, replies), renders the list under `#poe2x-root`, the side panel, the thread toggle |
| `styles.css` | The list in the forum's own colours, and the thread-view levels (`html.poe2x-tc`, `html.poe2x-tc2`) |

No build step, no dependencies, no background worker, no extension permissions. The forum is a single-page app, so `content.js` polls the URL every 400 ms and switches view when you navigate.

## Where the data comes from

The extension reads the same internal endpoints the site itself uses:

- `GET /internal-api/community/posts?limit=40&offset=…&sort=new|top` — topic lists, 40 per request (the forum refuses more). A list asks for its **40 newest** topics when you open it, the next 40 with each **Show more**, and the forum's Top list (`sort=top`) only once you open *Hot* or *Top*.
- `GET /internal-api/community/posts?limit=40&offset=…&q=<words>` — the forum's search, only when you press Enter in the filter box.
- `GET /internal-api/community/posts?limit=1&tags[]=<category>` — only to read a category's real total from the pagination data. A failed total is asked for once more a second later. Each total is reused for 10 minutes, so moving between pages doesn't ask for them again.
- `GET /internal-api/community/posts/<id>/comments?sort=new&offset=…` — a topic's replies, newest first, 30 top-level comments per page (answers nest inside them). Only *Latest activity* asks for these.

## Hot, Top and saved topics

`sort=top` is the forum's own ranking, a mix of age and votes. *Hot* keeps that order; *Top* sorts the same topics by votes.

On most category pages (all but *News* and *Patch Notes*) the forum's own page loads the first 40 of that list itself, with exactly the same address. If that happened in the last 10 minutes, the extension reads the answer from the browser's cache (`cache: 'force-cache'`) instead of asking again.

Every topic the extension loads, search results included, is saved in an IndexedDB database ([[Settings and Data]]). The database is read once per page load, when the first list opens. *Top*, *Most replies*, the views and the text filter then add the saved topics of the open category to the loaded ones ([[Features]]). *Latest activity* never reads the replies of saved topics.

**Read older topics once** pages through `sort=new` one request after the other, starting below the topics already loaded. After each page is saved, the extension notes which parts of the category are still unread, counted from its oldest topic so that new posts don't shift them. Stopping halfway loses nothing, and topics posted between two clicks are offered as one more part.

## Latest activity

The feed doesn't say when a topic last got a reply, and the forum has no sort by activity. So while the *Latest activity* tab is open, the extension reads the newest page of comments of each loaded topic that has replies, four topics at a time, to find its **newest reply**. Leaving the tab stops the reading; coming back carries on where it stopped.

Page 1 holds the newest top-level comments, but a new answer to an older comment sits on that comment's page. When a topic's reply count went up and page 1 shows nothing newer than last time, the next pages are read until the new reply turns up, at most 10 pages.

Each answer is stored with the topic's reply count ([[Settings and Data]]) and reused until the count changes, so coming back usually costs no comment requests at all. Answers are shared across tabs and sessions. A topic whose comments can't be read shows *?* in the *Last reply* column, is sorted by its posting time, and is asked again the next time the tab opens or *Show more* loads topics.

## Request budget

Opening a list costs one topic-list request, plus the category totals when they're more than 10 minutes old. Each *Show more* and each search costs one more, and so does opening *Hot* or *Top* the first time when the forum's page hasn't just loaded that list itself. **Read older topics once** makes at most 25 per click. Showing saved topics costs none, and opening a list reads no replies. *Latest activity* adds about one request per loaded topic whose replies it doesn't know yet, and none for topics whose reply count hasn't changed. That can still be more than the forum's own page makes, which is why the [README's disclaimer](https://github.com/Alzucard/poe2-forum-classic-layout#disclaimer) asks you to use it at your own discretion.
