# FAQ

**Is this safe? Does it collect anything?**
It only talks to pathofexile2.com, with the same requests the forum's own pages make, and stores its data in your browser ([[Settings and Data]]). It asks for no extension permissions. The code is short and readable: `content.js`, `page-guard.js` and `styles.css`.

**Is it allowed?**
It's unofficial and uses undocumented endpoints; GGG's Terms of Use restrict automated access. Read the [disclaimer](https://github.com/Alzucard/poe2-forum-classic-layout#disclaimer) and decide for yourself.

**The list looks like the normal forum again.**
The forum may have changed. Check the **Forum compatibility** badge in the README: if it's red, the daily test has noticed and a fix is needed. Otherwise reload the extension in `chrome://extensions` and the tab.

**An older topic with a new reply isn't on *Latest activity*.**
Only loaded topics are sorted. Click *Show more* to load older ones. See [[Limits]].

**An old, popular topic isn't on *Top*.**
The forum has no most-voted list, so *Top* only knows topics your browser has loaded, now or on earlier visits. In a category, click *Read older topics once* below the list. See [[Features]].

**Search doesn't find part of a word.**
The forum's search only matches whole words. For the topics already loaded, typing without Enter matches parts of words too.

**The *Last reply* column shows "…" for a while.**
*Latest activity* reads the replies of topics it doesn't know yet, a few at a time. Later visits only ask about topics with new replies.

**The *Last reply* column shows "?".**
The forum didn't answer for that topic's replies. It's asked again the next time you open *Latest activity*.

**A topic in the list doesn't exist any more.**
It's a saved one, shown as your browser last saw it. See [[Limits]].

**How much space do the saved topics take?**
About 0.5 KB each, so even the whole forum is only some 10 MB. [[Settings and Data]] says how to delete them.

**"Show more comments…" does nothing.**
A forum bug, also without the extension. See [[Forum Quirks]].

**A reply I folded stays folded.**
The forum remembers folds. Click *Click to expand*.

**Where is the compact toggle?**
On thread pages, bottom-right. See [[Thread View]].

**Firefox?**
Yes, Firefox 128 or later: install the `.xpi` from the latest release. See [[Installation]].

**Found a bug?**
[Open an issue](https://github.com/Alzucard/poe2-forum-classic-layout/issues) with the page URL, what you expected and what happened. Screenshots help.
