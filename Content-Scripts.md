# Content Scripts

Three scripts run on specific sites. They are listed in `manifest.json` and copied unchanged into the build.

| Script | Runs on | Purpose |
|---|---|---|
| `dynamics-helper.js` | `https://tylertech.crm.dynamics.com/*` | Scrapes cases and improves the CRM UI |
| `zendesk-scraper.js` | `https://socrata.zendesk.com/agent/filters/*` | Scrapes ticket views |
| `kb-auto-signin.js` | `https://support.socrata.com/hc/*` and `https://socrata.zendesk.com/auth/v2/login/signin*` | Auto sign-in |

Setup steps for each are in [Configuration and Setup](Configuration-and-Setup).

## Dynamics CRM helper
**Data collection**
- Scans the **case list** table and saves it to `dynamicsCaseList` when you open a list view, with an on-page notification.
- Reads the **Open Cases dashboard** page for live per-assignee counts shown on the [Dashboard](Dashboard).
- Records your visits to individual cases, which drives stale detection ([Cases Tab](Cases-Tab)).
- Remembers your CRM display name (`currentUserName`), read from the page.

**Page enhancements on a case form**
| Feature | What it does |
|---|---|
| Copy case information | Adds a button that copies `Case Title`, `Case ID` and `Case Link` as three lines |
| Hide automated timeline entries | Hides entries posted by "CRM Admin"; a header button toggles it (default hidden). Setting `hideAutomatedTimelineEntries` |
| Reply to all timeline messages | Adds a button that loads older timeline messages (clicking "Load more" up to 10 times) and collects them for a combined reply |
| Section drag-and-drop | Reorder form sections by dragging; the layout is saved (`crmSectionLayout`), with toggle and reset buttons. Setting `enableSectionReordering` |
| Program fuzzy search | A search button on the Program field with a category list |
| Internal note styling | Highlights "Internal Support Note" timeline entries |

## Zendesk scraper
When you open a Zendesk **view** page it waits for the ticket table to render (via a `MutationObserver`), reads each row (ticket ID, subject, status, requester, organization, assignee, requested date, URL) and saves the list to `zendeskTicketList`.

## KB auto sign-in
Clicks the sign-in button for you when you land on the knowledge base or Zendesk sign-in page signed out. A manual sign-out pauses it for 5 minutes. Disable with `kbAutoLoginEnabled = false` (see [setup](Configuration-and-Setup#5-knowledge-base-auto-sign-in)).

## Privacy
Scraped data is saved only in your browser's `chrome.storage.local`. The extension has no server of its own. The only outbound requests are the ones you trigger (API tab and Tools), the Socrata case feed when enabled, and the status page check.
