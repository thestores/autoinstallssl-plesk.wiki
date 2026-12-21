# Release Notes

Every package, with its full notes, is in the [releases on GitHub](https://github.com/thestores/autoinstallssl-plesk/releases). This page sums up what matters to a hosting provider.

## 4.1.2 (21 December 2026)

- The background job runs **every 5 minutes** instead of every 10, so a certificate is installed sooner after it is issued. A certificate that is issued and installed is still looked at once a day. The update changes the schedule by itself.
- Moving orders from 3.x: only one move runs at a time on the server.
- A backup made on another server and restored into an empty list is saved together with its "from another server" mark in one step.

## 4.1.0 (21 December 2026)

- **GoGetSSL tokens:** the extension now knows the rules of the product behind an order: domain, organisation or extended validation, whether the main name may or must be a wildcard, and which proofs the certificate authority accepts. Until now only TheSSLStore orders had them. Existing certificates get them at their next check.
- The same warning or error is written to a customer's [Activity](Activity) once in six hours instead of at every run.

## 4.0.2 (20 December 2026)

- The lowest supported Plesk is now Obsidian **18.0.53** (was 18.0.60).

## 4.0.1 (20 December 2026)

- The customer is told once, by a note and by e-mail, when an order is cancelled before its certificate was installed.
- Guide: uploading the package in the Plesk interface needs `extensionUpload = true` in `panel.ini`.

## 4.0.0 (20 December 2026)

The first version of the new line. It continues AutoInstall SSL 3.x: the same name and extension ID, with new code.

**New compared with 3.x**

- New customer pages: list, certificate page with downloads, activity, e-mail alerts.
- Validation by file or DNS record first; an approval e-mail only as the fallback.
- Certificates on mail and webmail, wildcards on subdomains, aliases as extra names.
- Other certificates on a website (SSL It!, Let's Encrypt) are respected.
- A check of the domain before the order is sent (CAA, DNS, reachability).
- Administrator overview, logs with trace IDs, run history.
- Read-only overview for resellers.
- A service plan permission.
- Your own name, logo, colour and links on the customer pages.
- Designed alert e-mails, and messages in Plesk's notification list.
- Signed updates from inside Plesk.
- Plesk for Windows.
- Extension data in Plesk backups.
- French for the customer pages and e-mails.

**Coming from 3.x**

- Installed in place of 3.x; its orders are moved by the background job, certificates stay installed.
- A replacement 3.x had asked for and not yet installed is installed when it is issued.
- See [Updating from 3.x](Updating-from-3.x).

**Changed**

- Plesk Obsidian 18.0.53 or later is needed (3.x ran from Plesk 17.0).
- TheSSLStore tokens need your reseller API credentials on the server. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials).
