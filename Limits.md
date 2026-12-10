# Limits

The forum's API has no "latest activity" order and no title search, so the extension works on a loaded window of topics rather than the whole forum.

Each list loads its **300 newest** topics plus its **100 most-voted**. Category and *All topics* counts are the forum's real totals (a category's count can be up to 10 minutes old); everything else only sees the loaded topics:

- **Latest activity** only moves up loaded topics: a new reply in an older topic that isn't loaded won't bring it to the top.
- **Most replies** can miss an older topic with many replies but few votes.
- **Top with a time range** ranks only the loaded topics from that period.
- **Text filter, Bug Reports, My posts and Replied to** only search the loaded topics.
- **Last reply and Replied to** read up to 600 top-level replies per topic (20 pages of 30), so in very long threads older replies can be missed.
- **Read state and bookmarks** are per browser; they don't follow you to another computer.
