# Limits

The forum's API has no "latest activity" order and no title search, so the extension works on a loaded window of topics rather than the whole forum.

A list holds only the topics loaded so far: its **40 newest** when you open it, 40 more with each *Show more*, and on *Top* the most-voted, 40 at a time. Category and *All topics* counts are the forum's real totals (a category's count can be up to 10 minutes old); everything else only sees the loaded topics, so click *Show more* to look further back:

- **Latest activity** only re-orders loaded topics: a new reply in an older topic that isn't loaded yet won't bring it to the top until *Show more* loads it.
- **Most replies** can miss an older topic with many replies but few votes.
- **Top with a time range** ranks only the loaded topics from that period.
- **Text filter, Bug Reports and My posts** only search the loaded topics.
- **Last reply** comes from a topic's newest page of 30 top-level comments. The first time a topic is read, a new answer nested under an older comment on a later page can be missed; after that, when the reply count goes up but the newest page shows nothing new, up to 10 pages are read to find it.
- **Read state and bookmarks** are per browser; they don't follow you to another computer.
