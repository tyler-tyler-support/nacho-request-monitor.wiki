# Installation

There are three ways to run Nacho Request Monitor. Use the release zip unless you are developing.

## Option 1: Release zip (recommended)
1. Download `nacho-request-monitor.zip` from the [latest release](https://github.com/tyler-tyler-support/nacho-request-monitor/releases/latest).
2. Unzip it into a folder you will keep (Chrome loads the extension from that folder, so don't delete it).
3. Open `chrome://extensions` in Chrome.
4. Turn on **Developer mode** (top right).
5. Click **Load unpacked** and select the unzipped folder (the one containing `manifest.json`).
6. Pin the extension from the puzzle-piece menu so the icon is always visible.

To update, download the new zip, unzip over the same folder (or a new one), and click the reload icon on the extension's card.

### Permissions the extension asks for
| Permission | Why |
|---|---|
| `webRequest` | Observe request start/completion and response headers to capture `X-Socrata-RequestId` |
| `storage` | Save logs, settings and scraped cases |
| `tabs` | Know which site the active tab is on, so only that site's requests are captured |
| `alarms` | Daily log purge and the optional Socrata case refresh |
| `cookies` | Read and clear session cookies for the footer |
| Host access `<all_urls>` | Requests can come from any Socrata-hosted portal domain |

## Option 2: Build from source
```bash
git clone https://github.com/tyler-tyler-support/nacho-request-monitor.git
cd nacho-request-monitor
npm install
npm run build        # production build into dist/
```
Then load `dist/` with **Load unpacked** as above. Use `npm run dev` for a watching development build, and `npm run package` to produce `nacho-request-monitor.zip`.

Requirements: Node.js 20 or newer and npm.

## Option 3: Just look at it in a browser
The standalone web version needs no install and uses fake data: https://tyler-tyler-support.github.io/nacho-request-monitor/ (see [[Web Demo Build]]). It can't capture real requests.

## Opening the popup
Click the toolbar icon for the 800px popup (compact sidebar). Use **Open in new tab** for the full-width view with the labelled sidebar.

Next: [[Configuration and Setup]].
