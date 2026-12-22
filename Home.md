# AutoInstall SSL for Plesk

Your customers install and keep their SSL certificates on their websites by themselves, inside Plesk.

A customer buys a certificate, gets a **token**, and pastes it into **AutoInstall SSL** in Plesk. The extension does the rest: it creates the private key, proves that the domain belongs to the customer, installs the certificate, replaces it when it is reissued or renewed, and sends an e-mail when something needs attention.

The extension works with certificate tokens of **TheSSLStore** and **GoGetSSL**, on Plesk for Linux and Plesk for Windows.

**Latest version:** 4.1.3 (22 December 2026). Download `autoinstallssl_4.1.3.zip` from the [releases on GitHub](https://github.com/thestores/autoinstallssl-plesk/releases).
**Requires:** Plesk Obsidian 18.0.53 or later ([Requirements](Requirements)).

![The customer's certificate list](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/customer-certificates.jpg)
*The customer's page: every certificate with its state, and what needs attention at the top.*

## Where do you want to start?

| You are... | Start here |
|----------|-----------|
| **New to the extension** | 1. [How It Works](How-It-Works) (5-minute read)<br>2. [Quick Start](Quick-Start) (install and issue a first certificate)<br>3. [Settings](Settings) |
| **Running AutoInstall SSL 3.x** on your server | 1. [Updating from 3.x](Updating-from-3.x)<br>2. [Moving Orders from 3.x](Moving-Orders-from-3.x) |
| **A customer** with a token in hand | [Adding a Certificate](Adding-a-Certificate) |
| **Looking for an answer** | [Troubleshooting](Troubleshooting), [FAQ](FAQ), or the topic in the sidebar |
| **Not sure what a word means** (token, order, validation, reissue) | [Glossary](Glossary) |

## What the extension takes care of

- **The whole certificate journey.** The token is saved once. The extension creates the key, sends the request, proves the domain (file, DNS record or approval e-mail), installs the certificate and replaces it before it expires. See [Adding a Certificate](Adding-a-Certificate).
- **No open browser needed.** A background job runs every five minutes and carries every order on. See [How It Works](How-It-Works).
- **Website, mail and webmail.** The certificate goes on the website, and mail and webmail of the domain follow it. A wildcard also covers the subdomains one level below. See [How It Works with Plesk](How-It-Works-with-Plesk).
- **Less support work.** Customers follow the order, download the certificate, replace it and renew it on their own. They get an e-mail before an order ends and when something is stuck. See [E-mail Alerts](E-mail-Alerts).
- **Your brand.** Your name, logo, colour, support link and renewal link on the customer pages. See [Branding](Branding).
- **You decide who uses it.** A service plan permission switches the extension on or off per plan or subscription. See [Access and Permissions](Access-and-Permissions).
- **Signed updates.** New versions install from the administrator's Updates page, by hand or automatically, only with a valid publisher signature. See [Updates](Updates).
- **Safe testing.** [Test Mode](Test-Mode) checks tokens against the test environment.

## Version 4 and version 3.x

Version 4 is the next version of AutoInstall SSL 3.x for Plesk: the same name and the same extension ID, with new code. It takes the place of 3.x on the server and moves its orders over by itself; 3.x is not continued. See [Updating from 3.x](Updating-from-3.x).

## Need help?

- Check [Troubleshooting](Troubleshooting) first.
- Customers use the support link on their pages (you set it in [Settings](Settings)).
- Hosting providers contact the seller of their reseller account: TheSSLStore or GoGetSSL support. Add the **trace ID** from the [Logs](Logs-and-Runs) page.
