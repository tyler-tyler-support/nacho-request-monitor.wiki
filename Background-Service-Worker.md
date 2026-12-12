# Background Service Worker

The service worker (`src/background/background.ts`) does all request capture. It runs whether or not the popup is open.

## What gets captured
A request is stored only if **all** of these are true:
1. It comes from a real tab (background and system requests are ignored).
2. Its hostname **exactly matches** the hostname of that tab's page. Third-party requests are skipped.
3. The hostname is **not** on the [denylist](Configuration-and-Setup#8-ignored-hostnames-denylist).
4. The response has a non-empty **`X-Socrata-RequestId`** header.

Then one log entry is written under `logs:{hostname}` (newest first).

## How a request is observed
| Browser event | Used for |
|---|---|
| `webRequest.onBeforeRequest` | Records the start time (for duration). Old start times are pruned if more than 1,000 build up |
| `webRequest.onBeforeSendHeaders` | Reads the `Cookie` header to remember `_frontend_session` and `socrata-csrf-token` per hostname |
| `webRequest.onCompleted` | Applies the rules above and saves the entry. Duration is completion time minus start time |
| `tabs.onActivated` / `onUpdated` / `onRemoved` | Keeps a map of tab → current page hostname |

## Classification
Each entry is labelled from its URL, method and status. These labels power grouping and filters in the [Requests Tab](Requests-Tab).

| Field | Values |
|---|---|
| `apiVersion` | `v3` (path contains `/api/v3/`), `v2.1`, `v2.0`, or `unknown` |
| `resourceType` | `query`, `export`, `data`, `view`, `catalog`, `publish`, `other` |
| `operation` | POST → `query` if the path contains `/query`, otherwise `create`; PUT and PATCH → `update`; DELETE → `delete`; everything else → `read` |
| `format` | `json`, `csv`, `geojson`, `rdf`, or none |
| `errorCategory` | Status 401 or 403 → `auth`; 429 → `rate-limit`; other 4xx → `client`; 5xx → `server`; otherwise none |

## Scheduled jobs (`chrome.alarms`)
| Alarm | Schedule | Does |
|---|---|---|
| `purgeOldLogs` | Every 24 hours | Deletes entries older than `retentionDays` (default 7) |
| `refreshSocrataCases` | Every N minutes, only if enabled | Fetches the Socrata case feed ([setup](Configuration-and-Setup#2-socrata-cases-dashboard)) |

Alarms are recreated on install and on browser startup.

## Toolbar badge
The worker sets each tab's badge text to the number of unseen errors for that tab's hostname (see [Requests Tab → Toolbar badge](Requests-Tab#toolbar-badge)). It refreshes when a tab updates and whenever stored `logs:` or `lastSeen:` keys or the denylist change.

## Messages
The popup sends `{ type: 'refreshSocrataCases' }` when you click **Refresh Now**; that is the only message the worker handles. The content scripts send none: they write `dynamicsCaseList` and `zendeskTicketList` straight to storage, which is what the Cases tab reads.

## Defaults
On first install the worker sets `retentionDays = 7` and an empty `denylist` in `chrome.storage.sync`.

## Developer note
Request classification lives in one function, `parseSocrataRequest()` in `src/shared/utils/socrataRequest.ts`, used by both `background.ts` and `RequestMonitor.ts` under `src/background/services/`, so the tested code is the shipped code.
