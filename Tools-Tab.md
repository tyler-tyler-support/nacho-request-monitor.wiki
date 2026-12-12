# Tools Tab

Two utilities, each in a collapsible card. Click the header to expand.

## DCAT-US Schema v1.1 Validator
Checks that a portal's `data.json` conforms to the DCAT-US v1.1 (Project Open Data) schema.
1. Expand the card.
2. Enter one or more `data.json` URLs, **separated by commas** (for example `https://example.gov/data.json`).
3. Click **Validate** (or press Enter).

For each URL you get a pass or fail with a list of errors. Checks include:
- **Catalog level:** `conformsTo` must be present and equal `https://project-open-data.cio.gov/v1.1/schema`; `dataset` must be a non-empty array.
- **Each dataset:** the required fields `title`, `description`, `keyword`, `modified`, `publisher`, `contactPoint`, `identifier` and `accessLevel` must exist; `publisher` must be an object with a `name`; `contactPoint` must be an object with `fn` and `hasEmail`.

Errors name the dataset by index, such as `Dataset[3]: Missing required field "keyword"`. A link to the DCAT-US reference is shown in the card.

## Dataset Lister
Lists every public dataset on a Socrata domain.
1. Expand the card.
2. Enter a domain, such as `data.example.gov` (a leading `https://` is stripped for you).
3. Click the fetch button.

It queries `https://{domain}/api/catalog/v1?domains={domain}&limit=10000&only=datasets` and shows "Found N datasets" with a scrollable list: name (linked to the dataset), description, the 4x4 ID and the asset type. If nothing comes back you'll see "No datasets found on this domain", or the HTTP error if the request failed.
