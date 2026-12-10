# Installation

The extension isn't in the Chrome Web Store. You load it yourself in Developer mode; that takes about a minute.

## From a release (recommended)

1. Download `poe2-forum-classic-layout-<version>.zip` from the [latest release](https://github.com/Alzucard/poe2-forum-classic-layout/releases/latest) and unzip it somewhere permanent (Chrome loads it from that folder every time).
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on **Developer mode**.
3. Click **Load unpacked** and pick the unzipped folder (the one containing `manifest.json`).
4. Open <https://pathofexile2.com/community>.

## From source

```
git clone https://github.com/Alzucard/poe2-forum-classic-layout.git
```

Load the cloned folder with **Load unpacked**. The extension itself only needs `manifest.json`, `content.js`, `page-guard.js` and `styles.css`; everything else is tests and docs.

## Updating

Download the new zip, replace the folder's contents, then click the reload icon on the extension's card in `chrome://extensions` and reload any open forum tabs. Your settings, bookmarks and read state stay: they live in the forum's `localStorage`, not in the extension folder.

## Removing

Click **Remove** on the extension's card. The data it stored stays in the forum's `localStorage` until you clear site data for pathofexile2.com (see [[Settings and Data]]).

## Browsers

Any Chromium browser with Manifest V3 and Developer mode should work: Chrome and Edge are tested. Firefox is not supported.
