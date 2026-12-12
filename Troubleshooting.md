# Troubleshooting

## No requests appear in the Requests tab
- The response must contain an **`X-Socrata-RequestId`** header. Non-Socrata sites don't send it.
- Capture only matches the **hostname of the active tab**. Open the portal in the tab you're looking at, then reload the page so requests happen after the extension is active.
- Check the hostname isn't on the [denylist](Configuration-and-Setup#8-ignored-hostnames-denylist).
- The header summary shows the hostname being monitored. If it's wrong, click the page's tab and reopen the popup.
- Requests older than the [retention period](Configuration-and-Setup#7-log-retention) (7 days by default) are purged.

## "Clear Display" emptied the table
It only hides what was captured so far; nothing was deleted. Click **Restore Logs (24h)** to show the last day again ([Requests Tab](Requests-Tab#toolbar-buttons)).

## The toolbar badge shows a red number
It counts errors (status 400 and above) on the active tab's hostname that arrived since you last had the popup open on it. Open the popup on that hostname to clear it ([Requests Tab](Requests-Tab#toolbar-badge)). Hostnames on the ignored list never show a badge.

## Graph says "No duration data available for comparison"
The graph compares endpoints present on at least two hostnames. Capture the same endpoints on another portal first.

## Socrata cases don't load
- Turn on **Socrata Cases Dashboard** in Settings → Integrations.
- Sign in to https://informatics.data.socrata.com in the **same Chrome profile**. A red "Refresh failed" alert in Settings usually means the session expired. Sign in again and click **Refresh Now**.
- Confirm the interval is 1 to 60 minutes. "Never updated" means no fetch has completed.
- See [setup](Configuration-and-Setup#2-socrata-cases-dashboard).

## Cases tab is empty or missing a source
- **CRM:** open a case list view in Dynamics so the script can scan it.
- **Zendesk:** open a view under `/agent/filters/`.
- **Dashboard live counts:** open the CRM Open Cases dashboard.
- Filters may be hiding everything: check the source chips, assignee and date range.

## Stale items look wrong
Only cases opened in the CRM web UI have visit tracking. Raise or lower **Stale after** in the Cases tab ([setup](Configuration-and-Setup#6-stale-case-threshold)).

## Cookie footer shows "—"
It reads cookies from captured requests. Browse a logged-in Socrata page first. If it still shows nothing, the request may be missing the `_frontend_session` or `socrata-csrf-token` cookie.

## API Troubleshooting calls fail with 401/403 or a CSRF error
Sign in to that portal in this browser. Non-GET calls fetch a CSRF token from `/api/users/current` first. Check the **Current domain** dropdown matches the portal you're logged into.

## Auto sign-in keeps signing me in
Turn it off: `chrome.storage.sync.set({ kbAutoLoginEnabled: false })` in the service worker console ([setup](Configuration-and-Setup#5-knowledge-base-auto-sign-in)).

## The popup is blank or broken after an update
Reload the extension from `chrome://extensions` (circular arrow), then reopen the popup. Check the service worker console and the popup's own DevTools (right-click → Inspect) for errors.

## `npm run test:e2e` fails
- **"Chrome not found":** install Google Chrome or set `CHROME_PATH` to the binary.
- **"dist/manifest.json missing":** run the script through npm (`npm run test:e2e` builds first) or `npm run build:ext`.
- **Fails only in CI, passes locally:** CI is slower; look for a timing race (for example reading the alarm before `onInstalled` has created it) before suspecting the app.
- **An accessibility test fails:** the message lists the axe rule, its impact and the element selector. Fix the markup (a missing name, landmark or contrast), don't silence the rule.
- **An overflow assertion fails:** the message names the element and its `scrollWidth>clientWidth`; probe that element at 800px.
See [Development](Development#real-extension-smoke-tests-npm-run-teste2e).

## Importing JSON shows an error
The file must be this extension's export (a JSON object with `logs:<hostname>` keys) or the original extension's export (a JSON array of request rows); anything with no usable request logs is refused ([formats](Sidebar-and-Footer#import-json)).

## Pages demo shows odd data
It's a seeded demo with fake data stored in your browser. Clear the site's local storage and reload to reset it ([Web Demo Build](Web-Demo-Build)).
