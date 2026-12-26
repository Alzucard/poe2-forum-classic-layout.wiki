# Installation

The extension isn't in the Chrome Web Store or on addons.mozilla.org. You install it from a GitHub release; that takes about a minute.

## Chrome and Edge, from a release (recommended)

1. Download `poe2-forum-classic-layout-<version>-chrome.zip` from the [latest release](https://github.com/Alzucard/poe2-forum-classic-layout/releases/latest) and unzip it somewhere permanent (Chrome loads it from that folder every time).
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on **Developer mode**.
3. Click **Load unpacked** and pick the unzipped folder (the one containing `manifest.json`).
4. Open <https://pathofexile2.com/community>.

## Firefox

Firefox 128 or later. Open `poe2-forum-classic-layout-<version>-firefox.xpi` from the [latest release](https://github.com/Alzucard/poe2-forum-classic-layout/releases/latest) in Firefox (or drag it into a Firefox window) and click **Add**. The file is signed by Mozilla, so it stays installed after a restart. A new release gets its `.xpi` only once Mozilla has signed it; until then, take the one from the newest [release](https://github.com/Alzucard/poe2-forum-classic-layout/releases) that has one.

If the list doesn't appear, check that the extension may run on pathofexile2.com: `about:addons` → the extension → **Permissions**.

## From source

```
git clone https://github.com/Alzucard/poe2-forum-classic-layout.git
```

Load the cloned folder with **Load unpacked**. The extension itself only needs `manifest.json`, `content.js`, `page-guard.js` and `styles.css`; everything else is tests and docs.

## Updating

**Firefox:** open the new `.xpi`; Firefox replaces the old version.

**Chrome and Edge:** download the new zip, replace the folder's contents, then click the reload icon on the extension's card in `chrome://extensions` and reload any open forum tabs. Your settings, bookmarks, read state, drafts and saved topics stay: they live in your browser's storage for the forum, not in the extension folder.

## Removing

Click **Remove** on the extension's card (Firefox: `about:addons` → **⋯** → **Remove**). The data it stored stays in your browser until you delete it or clear site data for pathofexile2.com (see [[Settings and Data]]).

## Browsers

Chrome, Edge and Firefox (128 or later) are tested. Other Chromium browsers with Manifest V3 and Developer mode should work with the Chrome zip. The automated tests run in Chromium only.
