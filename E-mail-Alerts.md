# E-mail Alerts

The extension writes when a certificate needs somebody. Each occasion is sent once.

## When an e-mail is sent

| Occasion | Who has to act |
|----------|----------------|
| The order behind a certificate ends soon | The customer: [renew](Renewals) with a new token. |
| Validation waits for more than a day | The customer: see [Domain Validation](Domain-Validation). |
| A file proof is not accepted after an hour | The customer: the e-mail gives advice. |
| A DNS proof was changed to an approval e-mail | The customer: approve the e-mail to `admin@` the domain. |
| An install or replacement keeps failing | The customer or the hosting provider: the page says what failed. |
| A certificate is about to expire and could not be replaced | The customer or the hosting provider. |
| An order was cancelled before its certificate was installed | The customer: ask the hosting provider. |

## Who gets them

The e-mail goes to the contact address of the customer's Plesk account, through the server's own mail system, from the server administrator's address as set in Plesk.

A customer can change this on their own page **E-mail alerts**:

- switch the alerts off,
- have them sent to another address.

![The customer's E-mail alerts page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/customer-email-alerts.jpg)

## For the hosting provider

Under **Settings > E-mail alerts**:

- **Tell the customer by e-mail when a certificate needs them**: alerts on or off for the whole server.
- **Send a copy to**: an address of yours that gets a copy of every alert, for example to offer the renewal.

The e-mails carry your name or logo from [Branding](Branding) and no seller name.

### The notification list in Plesk

Each alert that went out also puts a message into **your** Plesk notification list (the bell), with a button to the **Needs attention** list. Plesk accepts only the administrator as a reader of that list, so customers and resellers get the e-mail and the notes on their pages.

A customer without a contact address in Plesk gets no e-mail. You get a message in the list instead, saying that nobody was told by e-mail.

## How the e-mail looks

| Plesk | E-mail |
|-------|--------|
| Linux | A designed (HTML) card with your name or logo, with the plain text beside it for mail programs that show no HTML. |
| Windows | Plain text. Plesk's own mail tool on Windows cannot send both forms as one message. |

The language is the one the customer chose in Plesk. See [Languages](Languages).

## Related pages

- [Settings](Settings)
- [Troubleshooting](Troubleshooting)
