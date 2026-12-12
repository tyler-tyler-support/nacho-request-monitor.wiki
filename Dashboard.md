# Dashboard

Case statistics and charts. It reads the Socrata case feed (`socrataCaseList`), so **it needs the Socrata Cases Dashboard integration turned on**: see [Configuration and Setup](Configuration-and-Setup#2-socrata-cases-dashboard). With the feed off, the Dashboard is empty.

## Date range
The **Date Range** card controls every metric and chart below it. Pick a number and a unit (Days, Weeks or Months). The default is 3 months. The subtitle confirms the window, such as "Showing data for the last 3 months".

## Cards and charts
| Section | What it shows |
|---|---|
| **Open Cases** | Number of open cases in range |
| **Most Recent Case** | Date and time of the newest case |
| **Case Management** | One tile per assignee with their open-case count; each assignee gets their own tint. A green "live" badge means the number came from the CRM's Open Cases dashboard scrape ([[Content Scripts]]) rather than the feed |
| **Cases - Interactive** | Open and Closed counts, with a bar chart you can hover for values |
| **Status Distribution** | Cases by status |
| **Open vs Closed Cases** | Open/closed split |
| **Case Trend Over Time** | Cases over time across the selected range (area chart) |

Charts are built with shadcn's chart wrapper over Recharts, and follow the active [theme](Sidebar-and-Footer#themes).
