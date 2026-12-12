# Requests Tab

The core feature. It lists the requests the extension captured for the site in your active tab, newest first. A request is only captured if its response has an `X-Socrata-RequestId` header (see [[Background Service Worker]]).

## Header summary
The strip at the top shows the **monitored hostname** and four numbers for it: **Total** requests, **4xx** count, **5xx** count and **Average duration**.

## Sub-tabs
| Tab | Shows |
|---|---|
| **Errors** (with count) | Responses with status **400 and above** (client and server errors) |
| **Success** (with count) | Responses with status **200 to 399** (including redirects) |
| **Graph** | Duration comparison, see below |

## The table
| Column | Notes |
|---|---|
| Status | Colored badge: green 2xx, gray 3xx, amber 4xx, red 5xx |
| Method | GET, POST, PUT, DELETE or PATCH |
| Endpoint | The URL path |
| RequestId | The `X-Socrata-RequestId`; **click to copy** (the icon confirms briefly). Paste it into Sumo Logic or a support case |
| Duration | Time from request start to completion, like `194ms` or `2s` |
| Time | When the request completed |

Click **Status**, **Method**, **Duration** or **Time** in the header to sort. Click again to reverse. The default is Time, newest first.

## Filters
The Filters panel narrows what the table shows:
- **Status** chips (2xx, 3xx, 4xx, 5xx): toggle each class on or off.
- **Method** chips (GET, POST, PUT, DELETE, PATCH): toggle each on or off.
- **URL**: type text to keep only requests whose URL contains it.
- **Clear All**: resets every filter.

## Grouping
The **Group by** menu groups the table by **API Version**, **Resource Type**, **Operation** or **Error Category** (or **No Grouping**). These labels are assigned automatically, see [Background Service Worker](Background-Service-Worker#classification).

## Toolbar buttons
- **Export logs** (download icon): opens the export dialog, see [Exporting](#exporting).
- **Restore Logs (24h)** (circular arrow): shows the last 24 hours of stored requests again after a Clear Display.
- **Clear Display** (red trash): hides everything captured so far. Requests that arrive afterwards still show. **It does not delete stored logs or change your filters**; use Restore Logs (24h) to bring the last day back. To actually remove logs, let [retention](Configuration-and-Setup#7-log-retention) purge them.

## Exporting
**Export logs** opens a dialog with three choices:
- **Format**: JSON (can be imported again) or CSV (for spreadsheets).
- **Scope**: the current hostname, or all hostnames.
- **Include session and CSRF cookie values**: off by default. These are sensitive, because anyone with the file could act as your signed-in session.

The file is named like `nacho-logs-demo.data.socrata.com-20261211-200509.json` (UTC time). JSON uses the `logs:<hostname>` shape that [Import JSON](Sidebar-and-Footer#import-json) reads. CSV has the columns time, method, status, url, requestId, domain, durationMs, apiVersion, resourceType, operation, format and errorCategory (plus sessionCookie and csrfToken when cookies are included). Cells that start with `=`, `+`, `-` or `@` are prefixed with `'` so a spreadsheet doesn't run them as formulas.

## Toolbar badge
The extension icon shows a red number: the errors (status 400 and above) on the active tab's hostname that arrived since you last had the popup open on that hostname. It is empty when there is nothing unseen, for ignored hostnames, and on pages with no hostname. Counts above 999 show as `999+`. Opening the popup on a hostname marks its errors as seen.

## Graph tab: duration comparison
Titled *Average Request Duration by Endpoint*, it compares the current hostname's average duration for each endpoint with the average across **all** hostnames you have logs for.
- An endpoint appears only if it was seen on **at least two** hostnames.
- Red bar = current domain; blue bar = all-domains average.
- A **+N%** badge marks endpoints at least **20% slower** than average, listed first.

If you see "No duration data available for comparison", you haven't captured the same endpoint on two hostnames yet.
