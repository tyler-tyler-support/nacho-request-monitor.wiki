# Cases Tab

One list of support work from three sources, merged:

| Source | Chip | Fed by | Setup |
|---|---|---|---|
| Dynamics CRM cases | **CRM** | Scraping the CRM while you browse, merged with the Socrata feed (they are the same underlying cases) | [Configuration and Setup](Configuration-and-Setup#3-dynamics-crm-cases) |
| Socrata SODA feed | (part of CRM) | `informatics.data.socrata.com` | [Configuration and Setup](Configuration-and-Setup#2-socrata-cases-dashboard) |
| Zendesk tickets | **Zendesk** | Scraping Zendesk views | [Configuration and Setup](Configuration-and-Setup#4-zendesk-tickets) |

The title line reports the counts, for example "5 CRM cases • 3 Zendesk tickets".

## Controls
- **Show:** CRM and Zendesk chips (with counts) toggle each source.
- **Filter by assignee:** limit to one person.
- **Created within:** All Time, or Last N Days, Weeks or Months (enter N).
- **Group by:** None, Status, Priority or Assignee. Your choice is remembered (`casesSortBy`). Priority applies to cases only.
- **N total / N filtered:** how many items match.
- **Stale after (hrs):** the stale threshold, see below.

## Groups
With grouping on, each group is a collapsible row (chevron, group name, count). Status groups follow a sensible order (Active, In Progress, Pending, Resolved, Closed for cases; open, pending, hold, solved, closed for tickets). When you group by **Status** or **Priority** and the assignee filter is **All**, each group is further split into collapsible assignee sub-groups.

## Items
Each card shows the title, ID or ticket number, status, assignee and customer or requester. Click it to open the case or ticket in a new tab. The copy button ("Copy case information" / "Copy ticket information") copies the item's details.

## Stale items
If any cases haven't been opened in the CRM for longer than the **Stale after** value (default 48 hours), a panel at the top reads "N stale items — not visited in 48+ hours". Expand it to see each with how long since your last visit ("Never visited" if never). Only CRM-scraped cases have visit tracking, so Socrata-feed-only cases and Zendesk tickets are never stale.

## Empty states
"No items match your filters" means the filters exclude everything: widen the date range or clear the assignee filter. If the list is empty because nothing was scraped, follow the setup steps for each source.
