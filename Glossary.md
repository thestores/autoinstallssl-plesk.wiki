# Glossary

| Word | Meaning |
|------|---------|
| **Token** | The code a customer receives after buying a certificate. It tells the extension which order it is. A 54-character token belongs to TheSSLStore, a 64-character token to GoGetSSL. |
| **Order** | The purchase behind a certificate: a product for a period (for example one year). An order can produce several certificates, one after another. |
| **Certificate** | The file that makes HTTPS work for a website. It names the addresses it covers and has an end date. |
| **Certificate authority (CA)** | The organisation that checks the domain and issues the certificate (DigiCert, Sectigo and their brands). |
| **Private key** | The secret half of a certificate. It is created on your server and stays there. |
| **CSR (request)** | The request sent to the certificate authority. The extension creates it; nobody has to handle it. |
| **Validation (DCV)** | Proving to the certificate authority that the domain belongs to the customer: by a file, a DNS record or an approval e-mail. |
| **CAA record** | A DNS record that names the certificate authorities allowed to issue for a domain. A CAA record without the right authority blocks the certificate. |
| **Wildcard** | A certificate for `*.example.com`: every subdomain one level below. Always proven by a DNS record. |
| **Reissue (replace)** | A new certificate of the same order: same period, new key, possibly other names. Costs nothing. |
| **Renewal** | A new order after the old one ended. Needs a new token. |
| **Install** | Putting the certificate on the website in Plesk so that visitors get it. |
| **Subscription** | In Plesk: a hosting package of a customer with its websites. Not to be confused with an ACME subscription. |
| **ACME subscription** | A product that lets the server request and renew certificates by itself through the ACME protocol. It has no token. See [ACME Subscriptions](ACME-Subscriptions). |
| **EAB** | External Account Binding: the key ID and key that connect an ACME client to an ACME subscription. |
| **HSTS** | A setting that makes browsers open the website over HTTPS only. See [HTTPS Redirect and HSTS](HTTPS-Redirect-and-HSTS). |
| **Service plan permission** | A switch in a Plesk service plan or subscription. The extension adds one: "AutoInstall SSL (certificates by token)". |
| **Additional user** | An extra login a customer created in Plesk. Additional users cannot open the extension. |
| **Background job** | The extension's task in Plesk's scheduler, every five minutes. |
| **Trace ID** | A code attached to every call to the certificate service. Support can look a call up by it. |
| **Test mode** | Tokens are checked against the sellers' test environment; certificates are not trusted by browsers. |
