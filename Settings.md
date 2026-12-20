# Settings

Open **AutoInstall SSL** as the administrator and choose **Settings**. The settings apply to every customer on the server. Save with **Save settings**.

![The Settings page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/admin-settings.jpg)

## Reseller API credentials

Needed for TheSSLStore tokens only. One pair for live certificates and a test pair used while Test mode is on. **Save and try the credentials** tells you at once whether each pair is accepted. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials).

## How your customers see it

| Setting | What it does |
|---------|--------------|
| **Name shown above the pages** | Your brand name on the customer pages and in alert e-mails. Also used in the names of the certificate entries the extension creates in Plesk. |
| **Logo** | PNG, JPG or WebP, up to 1 MB; no SVG. Shown in place of the name, about 48 pixels high. It is made smaller for you. |
| **Accent colour** | Colour of buttons and links. Empty = the default blue. |

The customer pages carry no seller name. See [Branding](Branding).

## Links

| Setting | What it does |
|---------|--------------|
| **Support page** | Where a customer goes when something needs your help. |
| **Renewal page** | Where a customer buys the next period of a certificate, for example your client area. Shown when an order ends soon. |

## E-mail alerts

| Setting | What it does |
|---------|--------------|
| **Tell the customer by e-mail when a certificate needs them** | Alerts on or off for the whole server. On by default. |
| **Send a copy to** | Your own address, to see what your customers are told, for example to offer the renewal. |

See [E-mail Alerts](E-mail-Alerts).

## Validation

| Setting | Default | What it does |
|---------|---------|--------------|
| **Change a DNS record to an approval e-mail after (hours)** | 8 | A DNS record the certificate authority has not confirmed in this time is changed to an approval e-mail to `admin@` the domain. 0 = never. |
| **The same for a wildcard name, after (minutes)** | 65 | A wildcard name cannot be proven with a file, so it gets less time. 0 = never. |

A file is never changed by itself. See [Domain Validation](Domain-Validation).

## Updates

**Install new versions of the extension automatically**: off by default. See [Updates](Updates).

## Test mode

**Use the test environment for tokens that have one**: for trying the extension out. Keep it off on a server with real customers. See [Test Mode](Test-Mode).

## Recommended setup

| Setting | Recommended | Why |
|---------|-------------|-----|
| Name and logo | Set | Customers trust a page that looks like yours. |
| Support page | Set | Otherwise a stuck customer has nowhere to go. |
| Renewal page | Set | The "order ends soon" e-mail then leads straight to your shop. |
| E-mail alerts | On | Without them customers learn about a problem from their browser. |
| Send a copy to | Your sales or support address | You see every renewal chance. |
| DNS to e-mail times | Defaults | Shorter times send approval e-mails nobody expects. |
| Automatic updates | Your policy | Every version is signature-checked either way. |
| Test mode | Off | |

## Related pages

- [Access and Permissions](Access-and-Permissions): the service plan permission is set in Plesk, not here.
- [Files and Commands](Files-and-Commands): where the settings are kept.
