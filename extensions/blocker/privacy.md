# Blocker privacy policy

Updated December 28, 2026

Blocker does **not** collect, sell or share any personal data. Nothing is sent to the developer.

## What it stores

Blocker makes local navigation decisions. While enabled it inspects destinations and keeps the following on this device.

- Up to 200 blocked hostnames with times and 500 session events. Session events can include duration and the method used to stop blocking. The blocked-host log excludes paths and query strings. Older records are discarded at the limit.
- Settings: allowed sites and path rules, blocking state and deadline, a temporary exception, theme, block message and PIN verification data. Session PIN verification ends when the session stops. A master verifier can persist.
- Backups you export. Ordinary JSON backups exclude logs and PIN material. Opting into the extra export includes activity and the master verifier in readable JSON. CSV exports also expose activity.

## Sync across devices (optional)

Settings includes an optional **Sync across devices** toggle. It is **off by
default**, which keeps everything on your local device only. When you turn it on,
only your **allowlist** is stored using the browser's built-in account sync
(`chrome.storage.sync`) instead of local storage, so the browser roams it to your
own browser account across the devices where you're signed in. Whether blocking
is currently on always stays local to each device and is never synced.

This syncing is performed by the browser and tied to your own account — the data
still never goes to the developer, and there is still no analytics, no tracking,
and no network requests made by the extension itself.

## Permissions

- **Storage**: keeps your list, settings and log in the browser.
- **Tabs** and **web navigation**: see where a tab is going, so it can be allowed or sent to the block page.
- **Declarative net request**: lets the browser itself stop requests to sites that are not on your list.
- **Alarms**: end blocking at the time you set.
- **Host access** (`http`/`https`, optional): the browser only reports navigations for sites you've granted access to. Blocker requests this the first time you start blocking. It reads the address only. Blocked hostnames are kept in the log on this device, as described above. Nothing is transmitted.

## Network access

Blocker sends no activity to a developer service. It has no analytics, no tracking and makes no network requests of its own.

## Clearing your data

Use Options → Log → Clear log to remove history. Protect exported files and remove them separately. Removing Blocker from the browser removes what it stored on this device. Anything in your browser account sync, if you turned sync on, is managed in your browser account.

## Contact

Questions: support@dnetw.com
