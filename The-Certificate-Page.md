# The Certificate Page

Open a certificate from your list to see everything about it and what you can do with it.

![The page of an installed certificate](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/customer-certificate.jpg)

## What it shows

- The **status** with one sentence on what it means. See [Certificate Statuses](Certificate-Statuses).
- **Covered names**: every address the certificate protects.
- **Details**: issued, expires, replaced automatically from, installed on, order period, order end and the order reference.

## Download

For using the certificate somewhere else as well, for example on another server or a load balancer. Your website here needs none of these files.

| File | Contains |
|------|----------|
| **Certificate (.crt)** | The certificate alone. |
| **Intermediate certificates** | The chain of the certificate authority. |
| **Certificate with intermediates** | Both in one file. |
| **Private key (.key)** | The secret key. |
| **PFX file (.pfx)** | Certificate, intermediates and key in one file, for Windows, protected with a password you choose. |

> **Watch out** Whoever has the private key can pretend to be your website. Download it only when another system needs it, and keep the file safe.

## Replace now

The certificate is replaced automatically before it expires. **Replace certificate...** asks for a new one right away. Use it when:

- you want to **add or remove a name**,
- the private key may have been seen by someone else,
- a name is missing from the certificate (see below).

What happens:

1. A new private key is created and a new certificate is requested.
2. The certificate authority checks the domain again. The proof is placed for you where possible.
3. Your website keeps using the current certificate until the new one is ready, then it is swapped in.

The certificate authority may cancel the old certificate some time after the new one is issued. If you also use it somewhere else, install the new one there too.

## Renew

When the order ends soon, the page offers **Renew** ("I have a new token"). See [Renewals](Renewals).

## HTTPS for visitors

Two switches per website: the redirect from HTTP to HTTPS, and HSTS. See [HTTPS Redirect and HSTS](HTTPS-Redirect-and-HSTS).

## A name is missing from the certificate

When the page says **Not in this certificate**, the certificate authority issued the certificate without that address. Visitors who open that address get a browser warning.

The usual reason is a `www.` address that does not point to any server: it has no A, AAAA or CNAME record, so the certificate authority could not check it.

If you use the address, point it to this server and choose **Replace now** on the same page.

## The website uses another certificate

When you put another certificate on the website (Let's Encrypt, an upload), this one is shown as **Not in use**. Nothing is overwritten. The page lets you put this certificate back.

## Related pages

- [Activity](Activity)
- [Domain Validation](Domain-Validation)
