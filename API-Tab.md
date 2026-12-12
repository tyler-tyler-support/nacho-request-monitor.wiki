# API Tab

Two tools for talking to Socrata APIs from the popup.

## API Request (explorer)
A general-purpose request builder.
1. Choose a **method** (GET, POST, PUT, PATCH, DELETE).
2. Enter the full **URL**.
3. For non-GET methods, enter a JSON **request body**.
4. Click **Send**.

The result shows the status, duration, response headers and the body in a collapsible JSON viewer. If the response includes `X-Socrata-RequestId`, it is called out and can be copied. The explorer sends `Accept: application/json` and uses plain `fetch`, so it does not attach special cookie handling.

## API Troubleshooting (call catalog)
A library of common internal API calls for debugging and administration, grouped into tabs: **Datasets**, **Publishing**, **Users & Roles**, **Admin** and **Other**.

### Using a call
1. Pick the **Current domain** from the dropdown. It lists hostnames you have captured logs for.
2. Find the card you want. The colored badge shows the method (GET blue, POST green, PUT amber, DELETE red).
3. The URL is pre-filled using the domain. **Edit placeholders** such as `{4x4}` directly in the field.
4. Click **Send** (non-GET calls ask you to confirm first, see below). The result appears under the card with status, the `X-Socrata-RequestId`, and the response body.

The calls run with your logged-in session for that domain (all its cookies are attached). For non-GET calls the tool first fetches a CSRF token from `/api/users/current`, so you must be signed in to that portal in this browser.

### Catalog
| Tab | Calls |
|---|---|
| **Datasets** | Catalog API, Find OBE 4x4, Activity Log API, Revision History, Find Columns on Dataset, Find Transforms on Dataset, Get Broken SOQL Query, Check View Replication Status, Parent Dataset of Spatial Lens, Dataset Archive Status, Dataset Archive Version Status, Delete Computed Column |
| **Publishing** | Get Upload Request Info, Schema Only Working Copy, Check Publication Status, Download Draft Source File, Create Dataset Draft, Publish Working Copy, Create SOQL Derived View, Remove PDF Attachment, Create Single Rollup |
| **Users & Roles** | Find Users, User Details & Rights, Transfer Ownership, View Roles on Domain, Remove User Role, Soft Delete Users |
| **Admin** | All Domain Configurations, Site Analytics Datasets, Delete Asset, Migrate Assets to Another Domain, DataSync Job Logs, All Schedules on Domain, Check Schedule Details, Transfer Schedule Ownership, Increase Schedule Quota, Enable Dataset Archiving |
| **Other** | Search API, Health Check |

> **Be careful:** many calls change or remove data (for example **Delete Asset**, **Soft Delete Users**, **Remove User Role**, **Transfer Ownership**, **Publish Working Copy**). They run against the real portal with your credentials.

### Confirmation for calls that change data
**GET** calls send immediately. Any other method (POST, PUT, PATCH, DELETE) first opens a **Confirm <METHOD> request** dialog that shows the call name, method, domain and full URL, and warns that it cannot be undone from here. Click **Cancel** to back out or **Send <METHOD>** to go ahead (the button is red for DELETE). Check the domain in the dialog before confirming.
