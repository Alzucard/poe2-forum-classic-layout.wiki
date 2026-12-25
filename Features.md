# Features

Everything below works on `pathofexile2.com/community` and its language versions (`/de/community`, `/fr/community`, …); links in the list keep your language. Thread pages are covered in [[Thread View]].

## Topic list

- **Tabs:** *New*, *Latest activity* (newest reply first), *Hot* (the forum's own "Top" order, a mix of age and votes), *Top* (most votes) and *Most replies*. Pinned topics stay on top.
- **Rows** show the title, the author with the topic's votes and posting time next to them, and the reply count on the right. On *Latest activity* the time of the last reply is shown there too.
- **NEW** badge on topics created in the last 6 hours.
- **Unread dot** on topics you haven't opened, and a **+N** after the reply count when a topic you've read has new replies.
- **Show more** loads the next 40 topics from the forum and says how many are left.

## Remembered topics

The forum can't list its most-voted topics: its own "Top" favours recent ones ([[Forum Quirks]]). So *Top* and *Most replies* also show the best topics your browser has loaded on earlier visits, up to 100 by votes and 100 by replies per category.

**Read older topics once** appears below the list on *Top* and *Most replies* in a category. It looks through that category's older topics and remembers the best. The button says how many topics and requests it takes, at most 25 requests per click. The next click continues where the last one stopped, so each topic is read only once. It never runs by itself.

## Side panel

- **+ New thread** opens the forum's own new-post page.
- **Categories** with the forum's real topic count for each.
- **Views:** *Unread*, *Bookmarked* and *My posts*. They combine: e.g. Unread + Bookmarked shows bookmarked threads that have news.

*My posts* needs your forum name (`Name#1234`). The extension reads it from the profile link in the site header, or asks once and remembers it. A name without `#1234` matches any discriminator.

## Search

Press **Enter** in the filter box to search the forum for the words in it: the open category, or everything on *All topics*.

- It finds **whole words** in titles and texts, and a topic must contain all of them: `vort` doesn't find *vortex*. Put quotes around an exact phrase.
- Results come 40 at a time, with **Show more** for the rest. They follow the open tab, so *Top* puts the most-voted of the loaded results first.
- Clear the box to get the list back.

## Filters

Above the list: a **text filter** that works as you type (title, the start of the post, and author) and a **time range** (*All time*, *Past 24h*, *Past week*, *Past month*). On *Latest activity* the time range counts a topic's last reply. **Clear filters** resets both.

## Bookmarks and read state

Hover a topic to show the bookmark button. *Mark all read* marks every loaded topic of the current list as read. Both are stored in your browser only.

## Bug Reports

The forum has no bug tag, so *Bug Reports* is a virtual category built from:

- titles that start with `[Bug]` or `[Bug Report]` (also `(Bug)`, case-insensitive), and
- topics you labelled yourself with the bug button that appears on hover.

**+ Bug report** opens the forum's new-post page with `[Bug] ` already in the title. The post itself is filed under the forum's real *Feedback* tag; *Bug Reports* only exists in browsers running this extension.

## Drafts

The forum forgets what you typed as soon as you leave the page or close the comment box, for example with the browser's Back button. The extension keeps a draft of:

- **a new post** (title and text), one per post type,
- **a comment on a thread**, one per thread,
- **a reply to a comment**, one per comment.

When you come back to the empty form, the draft is put back with its formatting, and a *Draft restored* note offers **Discard**. A draft is deleted once it is posted, stays if posting fails, and is dropped after 30 days if you never come back to it. Editing an existing comment is not saved as a draft.

## Display

The *Display* menu holds:

- **Density:** comfortable or compact rows.
- **Font:** forum default or a system font (e.g. Verdana, Monospace). It applies to the list and to thread pages.

## Shared theme

Thread pages and the new/edit post forms get the same colours and spacing as the list, so every forum page looks like one site.
