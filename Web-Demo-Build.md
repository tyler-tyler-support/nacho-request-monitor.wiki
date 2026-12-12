# Web Demo Build

The same popup UI, built as a normal web page. It is useful for visual checks, screenshots and demos, and it needs no extension install.

**Live:** https://tyler-tyler-support.github.io/nacho-request-monitor/

## What it is
`npm run build` (and `npm run dev`) also emit `dist-web/index.html`. `npm run build:web` builds only this target. You can open `dist-web/index.html` directly from disk (`file://`), because assets use relative paths.

## How it works without Chrome
An extension popup depends on `chrome.*` APIs, which don't exist on a web page. `src/web/chromeShim.ts` installs stand-ins before the popup loads:
- `chrome.storage.local` and `.sync`, backed by the browser's `localStorage` (keys prefixed `nacho-web:`), including `onChanged` events
- `chrome.tabs`, `windows`, `cookies`, `alarms` and `runtime` as harmless stubs. The active tab is always `https://demo.data.socrata.com/`
- It never overrides a real `chrome.storage`, so the same code is safe inside the extension.

It is seeded from `src/web/seedData.ts` on first load: eight demo requests on `demo.data.socrata.com`, the same endpoints on a second domain (so the duration graph has a baseline), five demo Socrata cases and three Zendesk tickets. **All fake.**

## Limits
- It can't show popup-size (800px), CSP or service-worker behavior. Layout, CSP, capture and accessibility checks of the real extension are done by `npm run test:e2e` instead ([Development](Development#real-extension-smoke-tests-npm-run-teste2e)).
- No live capture: there is no service worker and no content scripts.
- Cookie footer shows "—" and Clear Cookies does nothing.
- **Refresh Now** does nothing; Dynamics data is empty.
- API tab calls go to real servers from your browser, so most will fail on CORS or auth.
- Changes persist in your browser's `localStorage` only. To reset the demo, clear the site's storage and reload.

## Adding a stub
If the popup starts using another `chrome.*` API, add a stub to the shim, test first in `src/web/chromeShim.test.ts`.

## Deployment
`.github/workflows/pages.yml` runs on every push to `main` (and manually): install, `npm test`, `npm run build:web`, then deploy `dist-web/` to GitHub Pages. Pages is configured with **GitHub Actions** as its source (Settings → Pages). If a deploy fails at the tests step, the site keeps the last good version.
