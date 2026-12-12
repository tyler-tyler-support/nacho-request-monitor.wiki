# Nacho Request Monitor

A Chrome extension (Manifest V3) for debugging Socrata data portals. It captures HTTP requests that carry an `X-Socrata-RequestId` response header, stores them per hostname, and shows them in a React popup. It also gathers support-case data (Dynamics CRM, Zendesk and the Socrata SODA API) into one Cases view and bundles a set of API and dataset tools.

**Live demo (fake data):** https://tyler-tyler-support.github.io/nacho-request-monitor/ — see [[Web Demo Build]].
**Download:** the latest zip is on the [Releases page](https://github.com/tyler-tyler-support/nacho-request-monitor/releases).

## Start here
1. [[Installation]] — install the extension (or run from source).
2. [[Configuration and Setup]] — step-by-step setup for every integration and setting.

## Using the extension
| Page | Covers |
|---|---|
| [[Requests Tab]] | Captured requests, filters, grouping, duration graph, export, toolbar badge |
| [[Dashboard]] | Case statistics and charts |
| [[Cases Tab]] | Unified Dynamics, Zendesk and Socrata case list |
| [[API Tab]] | API Explorer and the Troubleshooting call catalog |
| [[Tools Tab]] | DCAT-US validator and dataset lister |
| [[Sidebar and Footer]] | Navigation, system status, cookie footer, Import JSON, themes |

## How it works
| Page | Covers |
|---|---|
| [[Background Service Worker]] | Request capture rules, classification, retention, alarms |
| [[Content Scripts]] | Dynamics CRM helper, Zendesk scraper, KB auto sign-in |
| [[Storage Reference]] | Every `chrome.storage` key |

## Contributing and support
| Page | Covers |
|---|---|
| [[Development]] | Build, test, architecture, UI conventions, releases |
| [[Web Demo Build]] | The standalone web page build and GitHub Pages deploy |
| [[Troubleshooting]] | Common problems and fixes |

> **Status:** this is an in-progress TypeScript/React rewrite of an earlier vanilla-JS extension. The Calendar and Automate tabs are placeholders, and Sumo Logic integration is not ported yet. There is no separate options page: retention and the ignored-hostname list are in Settings → Capture ([[Configuration and Setup]]).
