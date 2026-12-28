# Refresher privacy policy

Updated December 28, 2026

Refresher does **not** collect, sell or share any personal data. Nothing is sent to the developer.

## What it stores

Refresher keeps the following information on this device.

- Live tab identifiers and titles in session storage where supported. Inactive interval suggestions are local. They require explicit reconnection and may be forgotten individually. Older profiles can retain inactive target records. Scroll restoration and its site grant stay on this device.
- Your refresh statistics (count and last-refresh time) per tab, whether a tab is paused, and why its last refresh was skipped (playing audio, or typing).
- Your interval and theme (light/dark) preferences.

## Sync across devices (optional)

Settings includes an optional **Sync across devices** toggle. It is **off by
default**, which keeps everything on your local device only. When you turn it on,
only your **refresh defaults** — the interval in minutes and seconds — are stored using the browser's built-in account
sync (`chrome.storage.sync`) instead of local storage, so the browser roams them
to your own browser account across the devices where you're signed in. Your
per-tab selections (which tabs are being refreshed) and other transient state
always stay local and are never synced.

This syncing is performed by the browser and tied to your own account — the data
still never goes to the developer, and there is still no analytics, no tracking,
and no network requests made by the extension itself.

## Permissions

- **Storage**: keeps your settings and each tab's refresh state in the browser.
- **Alarms**: schedules each refresh.
- **Tabs**: reads the title of the tabs you choose and reloads them.
- **Scroll preservation** (optional): when you enable it, Refresher runs a small
  script on the refreshed page solely to read and restore the scroll position.
  Refresher keeps a pending scroll position temporarily for the matching reload.
  Enabling the feature requests site access. Turning it off requests removal.
  Review access in browser extension settings if removal fails.
- **Wait while I'm typing** (optional): when you enable it, Refresher runs a small
  script on the page just before a refresh, solely to check whether the field you
  are in has text in it. It does not read, store or send what you typed; the answer
  is used once to hold back that refresh. It uses the same site access as scroll
  preservation, which is removed once both options are off.

## Network access

Reloading a tab contacts the site as a normal page refresh would. Refresher has no developer-operated server, analytics or tracking.

## Clearing your data

Stop a tab to end its refreshing. Inactive interval suggestions can be forgotten individually. Removing Refresher from the browser removes what it stored on this device. Anything in your browser account sync, if you turned sync on, is managed in your browser account.

## Contact

Questions: support@dnetw.com
