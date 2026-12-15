# Forum Quirks

Things the forum itself does that matter to the extension, found while building and testing it. Some are bugs GGG could fix.

## "Show more comments…" leads nowhere

Under some replies the forum shows **Show more comments…**, but clicking it shows the same reply again with the same link, and nothing else. It happens **without the extension too**.

The link goes to a page for that one reply, e.g. `/community/post/93/comment/433`, which asks for:

```
/internal-api/community/posts/93/comments?sort=top&include=433
```

The forum reports that reply as having an answer (`commentCount: 1`) but returns no answers (`comments: []`), whatever depth or sort is asked for. The answer is most likely hidden server-side (removed or awaiting moderation) while still being counted, so the button is shown for content the API will never return.

The extension can't show a reply the forum doesn't send. It could hide such dead links only by checking each one with an extra request, which isn't worth the traffic.

## Native "load more" crashes on page 2

On a category page, the forum's own infinite scroll crashes when it loads page 2 (`TypeError: Cannot read properties of undefined (reading 'id')`) and replaces the whole view with an error. Its scroll handler keeps running behind the extension's list, so reaching the bottom of the list would trigger it.

`page-guard.js` wraps `fetch` in the page's own world and, only while the extension's list is on screen (`html.poe2x-on`), leaves the forum's page-2 request pending instead of letting it crash. The extension loads all posts itself, so nothing is lost.

## Folded replies are remembered

The forum's reply folding stores folded comment ids in `localStorage.collapsedComments`, so they stay folded after a reload. The extension's [[Thread View]] relies on this rather than keeping its own list.

## The collapse strips overlap

Each reply has an invisible full-height collapse strip on its left. The forum also shifts nested replies 24px to the left (`margin-left: -24px`), so a reply's strip sits on top of its parent's: clicking the parent's strip can fold the child instead. Extra compact cancels that shift so each strip is clickable.

## No "last reply" in the feed, no title search

The topic feed has no last-activity time and the API can't search titles. That's why *Latest activity* reads replies itself, and why filters only see loaded topics ([[Limits]]).

## Occasional refused requests

When all category totals are requested at once, the forum sometimes refuses one. The extension retries it once a second later.
