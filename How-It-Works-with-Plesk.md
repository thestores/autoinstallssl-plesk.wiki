# How It Works with Plesk

How the extension fits into Plesk: its storage, its other SSL tools, mail, wildcards, and what happens when domains and customers change.

## Certificates live in Plesk's own storage

Every certificate the extension requests is an ordinary entry under **SSL/TLS Certificates** of the website: private key, request, certificate and intermediates. The extension assigns it to the website the same way you would by hand.

- A customer sees the entry in Plesk like any other certificate.
- Removing the extension leaves the entries where they are.
- Entries the extension created are tidied up when a later certificate of the same order has replaced them and nothing uses them any more. Entries it did not create are never removed.

## Working beside Plesk's own SSL tools

| Situation | What the extension does |
|-----------|-------------------------|
| The website got **another valid certificate** after ours (SSL It!, Let's Encrypt, an upload) | It keeps the other certificate. Ours is shown as **Not in use**, and the customer can put it back. |
| SSL It!'s **Keep websites secured** is on for the subscription | The customer is told that Plesk may replace the certificate by itself. |
| The website has **no certificate** or an expired one | Ours is installed. |

The extension never overwrites a valid certificate somebody else put on a website.

## Mail and webmail

After the certificate is installed on the website, **mail** (IMAP, POP3, SMTP) and **webmail** of the domain follow it:

- when they had no certificate, or the website's previous one, they get the new one;
- when the customer chose another certificate for them, that choice is kept;
- mail stays on the previous certificate while that one names `mail.<domain>`, the new one does not, and it is still valid;
- mail and webmail are moved off a certificate that has run out.

To cover them properly, tick `mail.` and `webmail.` on the order form when the certificate allows extra names.

## Wildcards and subdomains

- A wildcard certificate (`*.example.com`) is also installed on the subdomains one level below that have **no certificate of their own**.
- A certificate is never installed on a website it does not name.
- A wildcard is always proven by a DNS record.

## Aliases

A domain alias with web hosting switched on is offered as an extra name on the order form. The certificate then covers the alias too.

## When domains and customers change

| Change in Plesk | What happens |
|-----------------|--------------|
| A domain, subdomain or alias is **removed or renamed** | Noticed within five minutes. A certificate whose website is gone is no longer shown as installed. |
| A domain **moves to another subscription** of the same customer | The certificate stays and keeps being replaced. |
| A domain **goes to another customer** | The order stays in the list of the customer who added the token; the website keeps its certificate. The new owner adds a token of their own to manage it. |
| A customer is **removed** | Their list and tokens are deleted once Plesk confirms the user is gone. |

An order **never changes hands** together with its domain. That way nobody gets access to an order they did not buy.

## DNS

The extension adds a validation record through Plesk's own DNS zone, and only when the public DNS names this server's name servers for the domain. When Plesk is a hidden primary and other name servers answer for the domain, the record is shown to the customer instead. See [Domain Validation](Domain-Validation).

## nginx, Apache and IIS

The extension does not touch web server configuration. It hands the certificate to Plesk, and Plesk configures nginx, Apache or IIS as it does for any certificate.

## Related pages

- [Access and Permissions](Access-and-Permissions)
- [Backups and Server Moves](Backups-and-Server-Moves)
