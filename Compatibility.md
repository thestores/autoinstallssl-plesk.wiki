# Compatibility

What the extension supports, and what it was tested on.

## Platform

| | Status |
|---|--------|
| Plesk Obsidian 18.0.53 and later | Supported. 18.0.53 is the first release whose own PHP (8.2) can run the extension. |
| Plesk Obsidian 18.0.82, AlmaLinux 9 | Tested |
| Plesk Obsidian 18.0.83, Windows Server 2022, IIS | Tested |
| Plesk Obsidian 18.0.53 to 18.0.81 | Supported, not walked through by hand. The code is checked on the PHP versions these releases ship (8.2, 8.3). |
| Other Linux distributions Plesk supports | Supported, not tested |
| Plesk Onyx 17.x, Obsidian before 18.0.53 | Not supported. The package is refused. |
| nginx in front of Apache (Plesk's default) | Tested |

## Certificates

| | Status |
|---|--------|
| Single name, with `www.` | Tested |
| Wildcard | Tested (DNS proof, installed on the subdomains one level below) |
| Several names (alias, `mail.`, `webmail.`, subdomains) | Tested |
| Domain validation (DV) | Tested |
| Organisation and extended validation (OV, EV) | Supported: the form asks for the organisation, the page shows the organisation check |
| RSA 2048 key | Tested |
| RSA 4096, ECDSA P-256 and P-384 keys | Offered on the form |
| Tokens of TheSSLStore and GoGetSSL | Supported |

## Proving the domain

| | Status |
|---|--------|
| File | Tested |
| DNS record, DNS on this server | Tested |
| DNS record, DNS elsewhere (record shown to the customer) | Tested |
| Approval e-mail as the fallback | Tested |
| Plesk as a hidden primary, zones synced to other name servers | The record is shown to the customer instead of placed |

## Life of a certificate

| | Status |
|---|--------|
| Order, issue, install | Tested |
| Replace with changed names | Tested |
| Renewal with a new token | Tested |
| Mail and webmail follow the website | Tested |
| Another certificate put on the website (SSL It!, Let's Encrypt) | Tested: left alone |
| Domain removed, renamed, moved to another subscription or owner | Tested |
| Customer removed | Tested |

## Coming from 3.x

| | Status |
|---|--------|
| Install over AutoInstall SSL 3.7.2, Linux and Windows | Tested |
| Orders moved by the background job | Tested |
| A replacement 3.x had asked for, installed after the update | Tested |

## Known limits

- **Additional users** of a customer cannot use the extension.
- A reseller's overview of their customers is **read-only**.
- **Windows:** alert e-mails are plain text.
- **Hidden primary DNS:** validation records are shown, not placed.
- **ACME subscriptions** are handled by Plesk's own ACME SSL extension, not shown here. See [ACME Subscriptions](ACME-Subscriptions).
- **Whole-server restore and Plesk Migrator** were not tested with the extension's data. See [Backups and Server Moves](Backups-and-Server-Moves).
- There is no "go back" button for an update.

## Related pages

- [Requirements](Requirements)
