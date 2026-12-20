# ACME Subscriptions

An ACME subscription is a different product from a certificate with a token. It has **no token**: the server itself requests and renews the certificates through the ACME protocol.

In Plesk this is done by Plesk's own **ACME SSL** extension. AutoInstall SSL is not involved, and these certificates do not appear in its lists or alerts.

## What the server needs

| | Minimum |
|---|---------|
| Plesk | Obsidian 18.0.67 |
| SSL It! | 1.21 |
| ACME SSL extension | Installed from the Extensions catalog, or `plesk bin extension --install acme` |

## What the customer does, once per website

1. Take three values from the page of the subscription where it was bought:
   - **ACME server URL**
   - **EAB Key ID**
   - **EAB HMAC Key**
2. In Plesk open the website, then **SSL/TLS Certificates**.
3. Under **ACME CA Certificate** choose **Request**.
4. Paste the server URL into **ACME Directory URL** and the two keys into their fields.
5. Tick only names that are in the subscription, keep **HTTP - a file on the website**, and choose **Request**.

The certificate is installed on the website, and Plesk renews it by itself ("Managed by ACME renewal").

> **Tip** If you do not see **ACME CA Certificate** on the SSL/TLS Certificates page, ask your hosting provider: the server needs Plesk's ACME SSL extension.

## Token or ACME?

| | Certificate with a token | ACME subscription |
|---|--------------------------|-------------------|
| Added in | AutoInstall SSL | Plesk's SSL/TLS Certificates page |
| Shown in AutoInstall SSL | Yes | No |
| Replaced by | AutoInstall SSL | Plesk (ACME renewal) |
| Alerts | AutoInstall SSL e-mails | Plesk's own notifications |

## Related pages

- [Adding a Certificate](Adding-a-Certificate)
- [Compatibility](Compatibility)
