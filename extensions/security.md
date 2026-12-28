# DNETw browser extensions security policy

Updated December 28, 2026

The DNETw browser extensions use extension storage and optional browser-account sync. QRmaker and
Screener also use IndexedDB. Screener can submit images, metadata and credentials
to configured ticket endpoints. QRmaker can fetch authorized remote images.
Timer keeps running state local. Named collections and alert settings may sync.
Treat exports and local history as sensitive.

## Reporting a vulnerability

Please report security problems **privately**. Posting one in public discloses
it before it can be fixed.

- **Email:** support@dnetw.com
- **GitHub:** private vulnerability reporting ([Security Advisories][advisories]).

Helpful to include:

- Which extension and version (shown on its About tab and its store listing).
- Browser and OS.
- Steps to reproduce, expected vs. actual behavior, and impact.
- Any proof-of-concept.

DNETw is a small company. There is no paid bug bounty and no guaranteed
response time, but reports are taken seriously and acknowledged as soon as
possible. Coordinated disclosure is appreciated: please give a
reasonable window to ship a fix before publishing details.

## Supported versions

Only the latest published version of each extension is supported. Fixes ship in
a new version; there are no backported patch releases for older versions.

## Scope

In scope — anything that lets an extension:

- Read, exfiltrate, or transmit user data contrary to its privacy policy;
- Execute remote or injected code (all code is bundled; nothing is remote-loaded);
- Escalate beyond its declared permissions, or abuse an optional host permission
  granted for one purpose (e.g. Refresher's scroll-preservation access).

Out of scope / by design:

- **Blocker is not exam-proof as a standalone extension.** A user with control of
  their own browser or OS can bypass any in-browser blocker. Blocker's robust
  enforcement is the **enterprise policy layer** (managed `URLAllowlist` /
  `URLBlocklist`, force-install, locked settings). The residual risks of the
  standalone mode are documented and intentional — see
  Blocker's enterprise kiosk guide. Bypasses that
  the guide already lists as known limitations are not treated as
  vulnerabilities.
- Issues requiring a compromised device, a malicious OS-level actor, or
  physical access.
- Findings in third-party browser APIs themselves (report those to the browser
  vendor).

## Contact

Questions: support@dnetw.com

[advisories]: https://github.com/Dnetw/policies/security/advisories/new
