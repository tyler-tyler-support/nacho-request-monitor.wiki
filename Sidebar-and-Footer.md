# Sidebar and Footer

## Navigation
The sidebar switches between **Dashboard**, **Requests**, **API**, **Tools**, **Cases**, **Calendar** and **Automate**. In the 800px popup it is compact (icons only, hover for the name). Click **Open in new tab** in the header for the full layout with labels. **Calendar** and **Automate** are placeholders that read "Coming soon...".

Below the tabs: **Settings**, **Roadmap** (what is built and what is left), **Import JSON**, the system status line and the cookie footer.

## Themes
Settings → Theme. Pick a Neutral, Warm or Cool preset or create your own with **Add Theme**. A theme is generated from three colors (primary, background, foreground) into one set of variables that drives the whole UI, including charts and Tyler Forge components. Setup steps: [Configuration and Setup → Theme](Configuration-and-Setup#1-theme).

## System status
A colored dot and text under the sidebar show the state of Socrata's status page: **All Systems Operational**, **Degraded Performance**, **Partial System Outage** / **Major System Outage**, or **Unknown Status** (also shown if the page can't be reached). It re-checks every 5 minutes. Click it to open https://status.socrata.com.

## Cookie footer
Shows the two cookies that matter when debugging a logged-in Socrata session, taken from the most recent captured requests across all your logs:
- **Session** — the `_frontend_session` cookie
- **CSRF** — the `socrata-csrf-token` cookie

Click either button to **copy** the value. It shows "—" (and is disabled) until a request carrying that cookie has been captured. The footer notes when a value has changed since the last one you copied.

**Clear Cookies** deletes all cookies for the current tab's domain and briefly confirms ("Cookies Cleared") or reports "No Cookies Found". This signs you out of that site.

The footer only reads cookies from captured requests, so browse the portal with the extension installed before expecting values.

## Import JSON
Loads logs exported from the earlier extension (or from a backup).
1. Click **Import JSON** and choose a `.json` file.
2. The file must be a single JSON object whose keys are `logs:<hostname>` and whose values are arrays of log entries, for example:
```json
{
  "logs:demo.data.socrata.com": [
    {
      "url": "https://demo.data.socrata.com/api/views/abcd-1234/rows.json",
      "method": "GET", "status": 500, "ts": 1760000000000,
      "requestId": "abc123", "domain": "demo.data.socrata.com", "duration": 240
    }
  ]
}
```
Only keys starting with `logs:` are imported, and each one **replaces** the stored logs for that hostname. A message reports how many log collections were imported. See the full entry shape under `logs:{hostname}` in [Storage Reference](Storage-Reference).
