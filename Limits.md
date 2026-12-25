# Limits

The forum's API has no "latest activity" and no "most votes" order, so the extension works on a loaded window of topics rather than the whole forum.

A list holds only the topics loaded so far: its **40 newest** when you open it, 40 more with each *Show more*, and on *Hot* and *Top* the forum's own Top list, 40 at a time. Category and *All topics* counts are the forum's real totals (a category's count can be up to 10 minutes old); everything else only sees the loaded topics, so click *Show more* to look further back:

- **Latest activity** only re-orders loaded topics: a new reply in an older topic that isn't loaded yet won't bring it to the top until *Show more* loads it.
- **Top and Most replies** rank the loaded topics plus the remembered ones ([[Features]]). An older topic your browser never loaded is missing until *Read older topics once* reaches it.
- **Remembered topics** show their votes and replies as last seen, and one that was deleted since stays in the list.
- **Read older topics once** takes many clicks in a big category: 25 requests read 1000 topics, and *Feedback* has more than 15,000.
- **Text filter, Bug Reports and My posts** only look through the loaded topics. Press Enter in the filter box to search the whole forum.
- **Search** only finds whole words, and doesn't look at author names.
- **Last reply** comes from a topic's newest page of 30 top-level comments. The first time a topic is read, a new answer nested under an older comment on a later page can be missed; after that, when the reply count goes up but the newest page shows nothing new, up to 10 pages are read to find it.
- **Read state and bookmarks** are per browser; they don't follow you to another computer.
