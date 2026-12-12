# Configuration and Setup

Request capture works immediately after [[Installation]] with no configuration. Everything below is only needed for the integration or setting it names. A section tells you where to find the setting.

| Setting | Where | Needs setup? |
|---|---|---|
| [Theme](#1-theme) | Settings tab | No |
| [Socrata Cases Dashboard](#2-socrata-cases-dashboard) | Settings tab | Yes (login) |
| [Dynamics CRM cases](#3-dynamics-crm-cases) | Visit CRM pages | Yes (login + visit) |
| [Zendesk tickets](#4-zendesk-tickets) | Visit Zendesk views | Yes (login + visit) |
| [Knowledge base auto sign-in](#5-knowledge-base-auto-sign-in) | Automatic | Optional (disable) |
| [Stale case threshold](#6-stale-case-threshold) | Cases tab | No |
| [Log retention](#7-log-retention) | Settings tab, Capture | No |
| [Ignored hostnames](#8-ignored-hostnames-denylist) | Settings tab, Capture | No |
| [Importing logs](#9-importing-logs) | Sidebar | No |

## Running console commands (for the few settings with no UI)
1. Open `chrome://extensions`.
2. On the Nacho Request Monitor card click the **service worker** link. DevTools opens on the background page.
3. In the **Console** tab, paste the command and press Enter.

Settings saved to `chrome.storage.sync` follow your Chrome profile across machines when Chrome sync is on.

## 1. Theme
1. Open the **Settings** tab (sidebar, bottom).
2. Under **Theme**, click a swatch tile. Themes are grouped as Neutral, Warm and Cool, and apply instantly.
3. To make your own, click **Add Theme**, enter a name, pick the **Primary**, **Background** and **Foreground** colors, and save. All other colors (charts, borders, Forge components) are derived from those three.
4. Custom themes can be deleted from their tile.

Stored in `chrome.storage.local` (`theme`, `customThemes`).

## 2. Socrata Cases Dashboard
Pulls case data from the `informatics.data.socrata.com` SODA dataset (`83s7-gkvh`) so the Cases tab and Dashboard work without opening the CRM. It is **off by default**.

**Prerequisite:** the request uses your browser session, so you must be logged in.
1. In the same Chrome profile, open https://informatics.data.socrata.com and sign in.
2. Open the extension's **Settings** tab.
3. Under **Integrations**, switch **Socrata Cases Dashboard** on.
4. Set **Refresh Interval (minutes)** — default 15, allowed 1 to 60. A background alarm refetches on this schedule (first fetch about 6 seconds after enabling).
5. Click **Refresh Now** to fetch immediately. The row shows `Last updated: …` and, after a fetch, `N cases loaded`.

If a refresh fails, a red alert appears with the time and message. The alert itself suggests the usual cause: your session on informatics.data.socrata.com has expired. Sign in there again, then click **Refresh Now**.

Details: up to 1,000 cases per fetch, newest modified first. The endpoint is fixed in code. Setting stored in `chrome.storage.sync` (`socrataCaseSettings`), cases in `chrome.storage.local` (`socrataCaseList`). See [[Cases Tab]] and [[Dashboard]].

## 3. Dynamics CRM cases
Cases are scraped as you browse. Nothing to switch on, but the data only appears after you visit the pages.
1. Sign in to https://tylertech.crm.dynamics.com.
2. Open a **case list view**. The content script scans the table automatically and shows a notification when done. This fills the Cases tab (`dynamicsCaseList`).
3. Optional: open the **Open Cases dashboard** page. The script reads the live per-assignee counts, which the [[Dashboard]] flags with a green "live" badge.
4. Open an individual case to record a visit. Visits drive the stale-case indicator ([section 6](#6-stale-case-threshold)).

The same script adds page enhancements, listed in [[Content Scripts]]. Two have persistent toggles:

| Enhancement | Default | How to switch |
|---|---|---|
| Hide automated ("CRM Admin") timeline entries | On | Click the show/hide button the script adds to the timeline header (it toggles and remembers the choice), or run `chrome.storage.sync.set({ hideAutomatedTimelineEntries: false })` in the service worker console |
| Drag-to-reorder case form sections | On | Click the **Toggle section reordering** button on a case form, or run `chrome.storage.sync.set({ enableSectionReordering: false })` in the service worker console |

## 4. Zendesk tickets
1. Sign in to https://socrata.zendesk.com.
2. Open any saved **view/filter** (URL contains `/agent/filters/…`).
3. The scraper reads the ticket table, waits for it to load if needed, and saves `zendeskTicketList`.
4. Reopen the Cases tab. Zendesk is its own source chip. Refresh the Zendesk view to refresh the data.

The scraper reads the ticket table as rendered on the page, so what you see in the view is what gets saved. If you expect more tickets than appear, scroll or page through the view and reload.

## 5. Knowledge base auto sign-in
On `support.socrata.com` help-center pages and the Zendesk sign-in page, the extension clicks the sign-in button for you. It is **on by default**.
- If you sign out manually, auto sign-in pauses for 5 minutes so you aren't signed straight back in.
- To turn it off permanently, run in the service worker console: `chrome.storage.sync.set({ kbAutoLoginEnabled: false })`. Set it to `true` to re-enable.

## 6. Stale case threshold
In the **Cases** tab, set **Stale after** (hours, default 48). Cases you have not opened in the CRM for longer than this show a stale indicator, and a collapsible "N stale items" panel lists them. Only cases scraped from the CRM web UI have visit tracking, so Socrata-feed-only cases are never marked stale. Stored in `chrome.storage.sync` (`staleCasesHours`).

## 7. Log retention
Captured requests are kept for **7 days**, then removed by a daily purge.
1. Open **Settings** and find **Capture**.
2. Set **Log retention (days)** to a whole number from 1 to 365. It saves when you leave the field or press Enter; anything else shows an inline error and is not saved.

The purge runs once a day, so older entries may linger for up to a day. Stored in `chrome.storage.sync` (`retentionDays`).

## 8. Ignored hostnames (denylist)
Hostnames on this list are never captured.
1. Open **Settings** → **Capture** → **Ignored hostnames**.
2. Type a hostname or paste a URL (it is reduced to the hostname) and click **Add** or press Enter. Duplicates and invalid names are rejected with a message.
3. Remove an entry with the **x** next to it.

Entries are matched exactly (case-insensitive) against the hostname, so list each one. Logs already captured for a hostname are kept until retention removes them. Stored in `chrome.storage.sync` (`denylist`). The toolbar badge also ignores these hostnames.

## 9. Importing logs
Use **Import JSON** in the sidebar to load logs exported earlier, from this extension or the original one. See [Sidebar and Footer](Sidebar-and-Footer#import-json) for the file formats. To get logs out, see [Exporting](Requests-Tab#exporting).
