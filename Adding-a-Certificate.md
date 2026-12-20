# Adding a Certificate

For the owner of a website in Plesk. You need a **certificate token** from your hosting provider: the code you received after buying the certificate.

## How to add a certificate

1. In Plesk open **AutoInstall SSL** (in the left menu, or the button of your website).
2. Choose **+ Add certificate**.
3. Paste your token and choose **Check token**.
4. Choose the **website** the certificate should protect.
5. If your certificate can cover more names, tick the ones you want: `www.`, an alias, `mail.` and `webmail.` of the domain.
6. Fill in the contact and send the form.

![Add certificate: paste your token](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/customer-add-token.jpg)

That is all. The private key is created on the server, the order is placed, the domain is proven and the certificate is installed, usually within a few minutes. You can close the page; the work goes on without you.

> **Only the main login** of the account can do this. Additional users of the account cannot open the page.

## More options on the form

- **Key type**: RSA 2048 works everywhere and is the default. RSA 4096, ECDSA P-256 and ECDSA P-384 are offered too. ECDSA keys are smaller and faster; choose one only when every system that uses the certificate supports it.
- **Wildcard**: when your certificate is a wildcard, it protects every subdomain one level below, for example `shop.example.com` and `mail.example.com`.
- **Extra names**: the form says how many extra names your order includes.

## If the form warns you first

Before anything is ordered, the form looks at your domain the way the certificate authority will. It may say:

| Warning | What it means | What to do |
|---------|---------------|-----------|
| **The CAA record allows only ...** | Your domain's DNS names the authorities that may issue for it, and the one of your certificate is missing. | Add the authority to the CAA record, or remove the record. |
| **... does not point to any server yet** | The address has no A, AAAA or CNAME record. | Point it to this server, or untick the name. |
| **A test file could not be seen from outside** | The domain points somewhere else, or something in front of the website hides the file. | Point the domain to this server, or choose a DNS record as the proof. |

Fix it and send the form again, or tick **Place the order anyway**. A DNS change you made a moment ago can take a while to be seen.

## What happens next

The certificate appears in your list with the status **In progress**, then **Active**. See [Certificate Statuses](Certificate-Statuses).

If it stays **In progress**, open its page: it shows for each name what is missing. See [Domain Validation](Domain-Validation).

## Good to know

- The certificate is replaced by itself before it expires, as long as the order behind it runs.
- If you install another certificate on the website yourself (Let's Encrypt, an upload), it is left alone.

## Related pages

- [The Certificate Page](The-Certificate-Page)
- [Renewals](Renewals)
