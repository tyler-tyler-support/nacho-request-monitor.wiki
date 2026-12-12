# Storage Reference

Everything the extension stores lives in `chrome.storage`. Inspect it from DevTools (service worker or popup) with `chrome.storage.local.get(null)` and `chrome.storage.sync.get(null)`.

## `chrome.storage.local` (this machine only)
| Key | Contents | Written by |
|---|---|---|
| `logs:{hostname}` | Array of captured requests for that hostname, newest first | Service worker |
| `lastSeen:{hostname}` | Epoch ms when the popup last showed that hostname's logs; the toolbar badge counts errors newer than this | Popup |
| `dynamicsCaseList` | Cases scraped from Dynamics CRM | Dynamics content script |
| `zendeskTicketList` | Tickets scraped from Zendesk | Zendesk scraper |
| `socrataCaseList` | Cases fetched from the Socrata SODA feed | Service worker (case refresh) |
| `dynamicsCases` | Legacy per-visit case storage; **not read** by the Cases tab | Dynamics content script |
| `casesSortBy` | Cases tab group-by choice (`none`, `status`, `priority`, `modifiedBy`) | Popup |
| `currentUserName` | Your CRM display name | Dynamics content script |
| `crmSectionLayout` | Saved order of CRM case-form sections | Dynamics content script |
| `customThemes` | Your custom themes | Popup |
| `theme` | Active theme name | Popup |
| `lastSeenSession`, `lastSeenCsrf` | Last cookie values you copied from the footer | Popup |
| `nacho_auto_login_disabled_expiry` | Timestamp until which KB auto sign-in is paused | KB script |

## `chrome.storage.sync` (follows your Chrome profile)
| Key | Default | Meaning |
|---|---|---|
| `retentionDays` | `7` | Days to keep logs ([Settings → Capture](Configuration-and-Setup#7-log-retention)) |
| `denylist` | `[]` | Hostnames never captured ([Settings → Capture](Configuration-and-Setup#8-ignored-hostnames-denylist)) |
| `socrataCaseSettings` | `{ enabled: false, refreshInterval: 15, apiEndpoint, lastFetch }` | Socrata case integration. Also `lastError` and `lastErrorTime` after a failed refresh |
| `staleCasesHours` | `48` | Cases tab stale threshold |
| `hideAutomatedTimelineEntries` | `true` (hidden) | Hide "CRM Admin" timeline entries |
| `enableSectionReordering` | `true` | Allow dragging CRM form sections |
| `kbAutoLoginEnabled` | `true` | Auto sign-in on the KB / Zendesk sign-in page |

## Log entry shape (`logs:{hostname}`)
```ts
{
  url: string;              // full request URL
  method: 'GET' | 'POST' | 'PUT' | 'DELETE' | 'PATCH';
  status: number;           // HTTP status
  ts: number;               // completion time (ms since epoch)
  requestId: string;        // X-Socrata-RequestId
  domain: string;           // hostname
  duration: number | null;  // ms, null if the start time was unknown
  sessionCookie: string | null;   // _frontend_session
  csrfToken: string | null;       // socrata-csrf-token
  apiVersion: 'v3' | 'v2.1' | 'v2.0' | 'unknown';
  resourceType: 'query' | 'export' | 'data' | 'view' | 'catalog' | 'publish' | 'other';
  operation: 'read' | 'query' | 'create' | 'update' | 'delete';
  format: 'json' | 'csv' | 'geojson' | 'rdf' | null;
  errorCategory: 'auth' | 'rate-limit' | 'client' | 'server' | null;
}
```

> **Sensitive data:** log entries include session and CSRF cookie values so the footer can copy them. They stay in your browser's local storage. Exports leave the cookie values out unless you switch on **Include session and CSRF cookie values**; don't share an export that includes them.

## Resetting
- Remove one hostname's logs: `chrome.storage.local.remove('logs:demo.data.socrata.com')`
- Remove everything: `chrome.storage.local.clear()` and `chrome.storage.sync.clear()`, or remove and reinstall the extension.
