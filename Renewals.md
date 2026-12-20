# Renewals

Two different things keep a website protected. Only one of them needs you.

| | What it is | Who does it |
|---|-----------|-------------|
| **Replacement** | A new certificate of the same order, before the current one expires. | The extension, by itself. |
| **Renewal** | A new order after the old one ended. | You: buy it and add the new token. |

## Replacement: automatic

Certificates are short-lived, also in an order that runs for several years. The extension replaces the certificate by itself, about 30 days before it expires: new key, new validation, install. The certificate page shows the date under **Replaced automatically**.

## Renewal: with a new token

When the order behind a certificate ends soon:

- the status becomes **Renew soon**,
- your list shows a note at the top,
- you get an e-mail.

How to renew:

1. Buy the renewal from your hosting provider. The note and the e-mail link to the right page when your provider has set one.
2. You receive a **new token**.
3. Open the page of the certificate and choose **Renew** ("I have a new token").
4. Paste the token. The form is filled from the old certificate: same website, same names.
5. Send it. The new certificate is issued and installed; the old one stays on the website until then.

> **Tip** Renew before the order ends. A website whose order ended keeps its last certificate until that one expires, and then visitors get a browser warning.

## For the hosting provider

- **Orders to renew** on the [overview](Administrator-Overview) counts the orders that end soon: these are your renewal sales.
- Set the **Renewal page** in [Settings](Settings) so the note and the e-mail lead to your shop.
- Put your address in **Send a copy to** to see every "order ends soon" e-mail.

## Related pages

- [Certificate Statuses](Certificate-Statuses)
- [E-mail Alerts](E-mail-Alerts)
