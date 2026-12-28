# Screener privacy policy

Updated December 28, 2026

Screener does **not** collect, sell or share any personal data. Nothing is sent to the developer. A screenshot leaves your device only when you submit it to the service you configure.

## What it stores

A temporary browser database holds captures for the editor, including the source page title and URL for page captures. Desktop screenshots omit those page details. Opening a capture consumes the stored copy. Unclaimed copies expire after five minutes. Browser alarms and worker startup request cleanup. Sleep or a stopped browser can delay physical deletion.

Theme and new tokens stay on this device. Backup files exclude tokens and captures but can include the endpoint URL.

## Ticket submission

Submit sends the annotated screenshot, entered title and optional description to the HTTPS service you configure. Check the destination, image and text before sending. You can separately include the displayed page URL without its query or fragment, the original page title and device details including browser identification, screen dimensions and pixel ratio. Even the path alone may identify a person. Submissions include a retry identifier and the matching bearer token if configured. The recipient controls retention. Check for an existing ticket after connection failures.

## Sync across devices (optional)

Only the endpoint URL can roam through optional browser sync. Keep secrets out of the URL. Older versions may have stored a token in browser sync. With sync on, this version deletes that old account copy and asks you to enter the token again on each device that needs it. Turning off sync leaves existing account data intact.

## Permissions

- **Storage**: keeps your settings in the browser.
- **Active tab** and **scripting**: selection, measurement and page capture on the tab you are viewing, when you ask.
- **Clipboard** and **downloads**: handle explicit exports.
- **Offscreen** (Chromium): supports screen capture.
- **Alarms**: help expire abandoned captures.
- **Host access** (`https`, optional): the browser may request access to the selected HTTPS host when you submit. Review granted hosts in browser extension settings.

## Network access

Screener has no analytics or developer-operated upload service. Submit sends to the HTTPS service you configure, as described under Ticket submission.

## Clearing your data

Close the editor to discard its working image. Clear a token by emptying its field and saving. Downloaded files and clipboard copies remain under your control. Removing Screener from the browser removes what it stored on this device. Anything in your browser account sync, if you turned sync on, is managed in your browser account.

## Contact

Questions: support@dnetw.com
