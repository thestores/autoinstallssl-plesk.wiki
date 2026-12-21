# Requirements

Check these points before you install: it takes two minutes.

> **Do I need to change anything?** On an up-to-date Plesk server: no. The two things that catch providers out are an **old Plesk release** and a **firewall that blocks outgoing HTTPS**.

## Server

| Requirement | Minimum | Why it matters |
|-------------|---------|----------------|
| Plesk | Obsidian **18.0.53** | The extension runs on the PHP that is built into Plesk. 18.0.53 is the first release whose own PHP is 8.2; older releases run PHP 8.0, which cannot run the extension. On an older Plesk the package is refused. |
| Operating system | Linux or Windows | Any system Plesk Obsidian supports. See [Compatibility](Compatibility) for what was tested. |
| PHP of the websites | any | It does not matter. The extension never runs on a website's PHP. |
| Outgoing HTTPS (port 443) | required | The server talks to the certificate service. |
| Plesk's scheduler | required | It runs the background job every five minutes and the daily look for a new version. |
| Outgoing HTTPS to `ggssl.com` | for updates | New versions and their signatures are downloaded from there. See [Updates](Updates). |
| SSL It! extension | for HSTS | Needed only for the HSTS switch on the customer's page. It is bundled with Plesk. |
| Server mail | for alerts | Alert e-mails are sent through the server's own mail system. |

Which Plesk release do you have? **Tools & Settings > Server Information**, or on the command line:

    plesk version

## Reseller account

- Certificates are sold through a **TheSSLStore** or **GoGetSSL** reseller account. Your customers receive their tokens from you, for example from your billing system.
- **TheSSLStore tokens** need the **Partner Code** and **API key** of your reseller account, saved once in the extension. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials).
- **GoGetSSL tokens** need nothing on the server.

## Optional, for specific features

| Feature | What it needs |
|---------|---------------|
| DNS record placed automatically | The domain's DNS zone is in Plesk **and** this server is the public name server for it. Otherwise the record is shown to the customer. See [Domain Validation](Domain-Validation). |
| Installing the package in the Plesk interface | `extensionUpload = true` in Plesk's `panel.ini`. See [Installation](Installation). |
| [ACME subscriptions](ACME-Subscriptions) | Plesk 18.0.67 or later, SSL It! 1.21 or later and Plesk's ACME SSL extension. |

## Related pages

- [Installation](Installation)
- [Compatibility](Compatibility)
