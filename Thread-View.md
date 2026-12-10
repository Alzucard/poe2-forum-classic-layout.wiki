# Thread View

On a thread page (`/community/post/<id>`) a small floating bar in the bottom-right corner holds the font menu and the **Compact view** button. Each click moves to the next level:

**on → extra → off → on**

The choice is remembered for all threads.

## Compact (on)

The default. Tighter spacing, a smaller avatar and capped image heights, while keeping the forum's layout.

## Extra compact

As dense as old Reddit:

- no avatars
- smaller text
- votes, *Reply* and *Report* on the same line as the name and time
- each level of replies indented about 14px, so long chains keep their width
- a thin line down the left of each reply, with a ▾ at the top

## Folding replies

In extra compact, click the thin line (or its ▾) to fold a reply and all its answers into one row showing the name and time. **Click to expand** opens it again.

Folding is the forum's own feature, made visible: it loads nothing from the server, and **the forum remembers folded replies** across reloads (in `localStorage.collapsedComments`).

The forum's collapse button exists in its normal layout too, as an invisible strip down the left of each reply, but the strips overlap there: clicking a parent's strip can fold one of its replies instead. Extra compact removes that overlap. See [[Forum Quirks]].

## Off

The forum's own thread layout, with only the shared theme.

## "Show more comments…" does nothing

That's a forum bug, not the extension. See [[Forum Quirks#show-more-comments-leads-nowhere]].
