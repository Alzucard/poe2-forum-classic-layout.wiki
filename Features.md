# Features

Everything below works on `pathofexile2.com/community` and its language versions (`/de/community`, `/fr/community`, …); links in the list keep your language. Thread pages are covered in [[Thread View]].

## Topic list

- **Tabs:** *New*, *Latest activity* (newest reply first), *Hot* (the forum's own "Top" order, a mix of age and votes), *Top* (most votes) and *Most replies*. Pinned topics stay on top.
- **Columns:** the topic (title and the start of its text), who posted it and when, votes and replies. *All topics* also has the category, and *Latest activity* the time of the last reply. On a phone all of that stands under the title instead.
- **Unread topics** have a bright title, topics you've opened a darker one. When a topic you've opened gets new replies, its title is bright again and the reply count says how many, e.g. *31 +3*.
- **Labels** before a title: *Pinned*, and *Bug* on topics you labelled as a bug report. Names of GGG staff are orange, as on the forum.
- **Show more** loads the next 40 topics from the forum and says how many are left.

## Saved topics

Every topic the extension loads is saved in your browser ([[Settings and Data]]). These lists show the saved topics next to the loaded ones, without asking the forum again:

- the *Top* and *Most replies* tabs,
- the *Bookmarked*, *My posts* and *Bug Reports* views,
- any list while there is text in the filter box.

*New*, *Hot* and *Latest activity* show only what the forum has now, unless one of those views or the text filter is on. At most 200 saved topics are shown at a time; the count above the list then says e.g. *240 of 400 topics*.

This is also what makes *Top* useful: the forum can't list its most-voted topics, because its own "Top" favours recent ones ([[Forum Quirks]]).

**Read older topics once** is a button below the list. In a category, it appears wherever saved topics are shown, as long as there are older topics left to read. It reads and saves them, at most 25 requests (1000 topics) per click, and says beforehand how many it will be. The next click continues where the last one stopped, so each topic is read only once. It never runs by itself.

## Side panel

- **New thread** opens the forum's own new-post page.
- **Categories** with the forum's real topic count for each.
- **Views:** *Unread*, *Bookmarked* and *My posts*. They combine: e.g. Unread + Bookmarked shows bookmarked threads that have news.

*My posts* needs your forum name (`Name#1234`). The extension reads it from the profile link in the site header, or asks once and remembers it. A name without `#1234` matches any discriminator.

## Search

Press **Enter** in the filter box to search the forum for the words in it: the open category, or everything on *All topics*.

- It finds **whole words** in titles and texts, and a topic must contain all of them: `vort` doesn't find *vortex*. Put quotes around an exact phrase.
- Results come 40 at a time, with **Show more** for the rest. They follow the open tab, so *Top* puts the most-voted of the loaded results first.
- Clear the box to get the list back.

## Filters

Above the list: a **text filter** that works as you type (title, the start of the post, and author, in the loaded and saved topics) and a **time range** (*All time*, *Past 24h*, *Past week*, *Past month*). On *Latest activity* the time range counts a topic's last reply. **Clear filters**, offered when no topic matches, resets both and turns the views off.

## Bookmarks and read state

Hover a topic to show the bookmark button. *Mark all read* marks every loaded topic of the current list as read. Both are stored in your browser only.

## Bug Reports

The forum has no bug tag, so *Bug Reports* is a virtual category built from:

- titles that start with `[Bug]` or `[Bug Report]` (also `(Bug)`, case-insensitive), and
- topics you labelled yourself with the bug button that appears on hover.

**Bug report**, next to *New thread*, opens the forum's new-post page with `[Bug] ` already in the title. The post itself is filed under the forum's real *Feedback* tag; *Bug Reports* only exists in browsers running this extension.

## Drafts

The forum forgets what you typed as soon as you leave the page or close the comment box, for example with the browser's Back button. The extension keeps a draft of:

- **a new post** (title and text), one per post type,
- **a comment on a thread**, one per thread,
- **a reply to a comment**, one per comment.

When you come back to the empty form, the draft is put back with its formatting, and a *Draft restored* note offers **Discard**. A draft is deleted once it is posted, stays if posting fails, and is dropped after 30 days if you never come back to it. Editing an existing comment is not saved as a draft.

## Display

The *Display* menu holds:

- **Font:** forum default or a system font (e.g. Verdana, Monospace). It applies to the list and to thread pages.
- **Hide excerpts / Show excerpts:** without excerpts each topic takes one line.

## Look

The list is a plain forum table in the forum's own fonts and exact colours, each used for the same thing as on the site. Threads and the new/edit post forms keep the forum's own look; only the compact thread view changes threads ([[Thread View]]).
