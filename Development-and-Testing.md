# Development and Testing

## Project layout

```
manifest.json      extension manifest (the version lives here)
content.js         the extension
page-guard.js      page-world fetch guard (see Forum Quirks)
styles.css         all styles
tests/e2e.spec.js  end-to-end tests (Playwright)
playwright.config.js
.github/workflows/e2e.yml
docs/              README screenshots (mock data only)
```

Plain JavaScript and CSS, no build step. Edit, then click reload on the extension's card in `chrome://extensions`.

## Running the tests

```
npm install
npx playwright test                    # all tests, headless Chromium with the unpacked extension
npx playwright test -g "<test name>"   # one test
PW_HEADED=1 npx playwright test        # watch it run
```

The tests load the unpacked extension into Chromium and run against the **real forum**, one worker, in order. There are two groups:

- **Live forum:** the API still has the shape the extension expects, pages still have the markup it hooks into, and every feature works on real data.
- **Mocked forum API:** behaviour that needs controlled data (counts, unread markers, bookmarks, failures and retries), with the API answered by fixtures. The forum's own page still gets real data, because it can't draw the simplified test topics; the mock tells its requests from the extension's.

Please keep traffic low: run the suite or a single test, never in a loop.

## CI and the compatibility badge

`.github/workflows/e2e.yml` runs the suite on every push to `main` and `dev`, on pull requests, on demand, and **daily**, under a virtual display (Chromium only loads extensions headed). Only one run at a time, to keep load on the forum low.

After each run on `main` it writes a tiny `status.json` to the orphan `status` branch. The README's **Forum compatibility** badge reads that file, so it shows whether the extension still works with the live forum and when that was last checked. A failed run uploads the Playwright report as an artifact.

## Releases

Bump `version` in `manifest.json` and run `npm run package`, which builds the Chrome and Firefox zips in `dist/`. Upload the Firefox zip to addons.mozilla.org as an unlisted version to get a signed `.xpi`. Tag `v<version>` on `main` and attach the Chrome zip and the signed `.xpi` to the GitHub release.

## Screenshots

Screenshots in `docs/` use mock data, never real forum posts.
