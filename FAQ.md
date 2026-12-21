# FAQ

## General

**What is a token?**
The code a customer receives after buying a certificate. It tells the extension which order it is. See [Glossary](Glossary).

**Whose certificates does it work with?**
Certificates bought through a TheSSLStore or GoGetSSL reseller account.

**Does it cost anything?**
The extension is free. The certificates are what you sell.

**Does it work on Plesk for Windows?**
Yes. The only difference a customer may notice: alert e-mails are plain text. See [Compatibility](Compatibility).

**Which Plesk do I need?**
Obsidian 18.0.53 or later. See [Requirements](Requirements).

## Coming from 3.x

**Do I have to remove AutoInstall SSL 3.x first?**
No. Install version 4 over it; it takes the place of 3.x. See [Updating from 3.x](Updating-from-3.x).

**Do my customers have to do anything?**
No. Their certificates stay installed and their orders are moved by themselves. Only an order they had started and never finished needs its token again.

**Will certificates be reissued during the update?**
No. The installed certificates and their private keys are kept.

**My Plesk is older than 18.0.53.**
The package is refused and 3.x keeps working as before. Update Plesk first.

**Can I go back to 3.x?**
Only by installing the 3.x package again. Orders that were already moved are marked as moved in the tables of 3.x, so plan the update as a one-way step.

## Certificates

**How long until the certificate is installed?**
Usually a few minutes. The background job runs every five minutes; validation by a DNS record at an outside provider can take longer.

**Can the customer close the page while it works?**
Yes. Everything goes on in the background.

**Where is the private key?**
In Plesk's certificate storage of the website. It never leaves the server. See [Security](Security).

**Can a customer use the certificate on another server too?**
Yes: the [certificate page](The-Certificate-Page) offers downloads, also as a PFX file.

**Is `www.` included?**
When the certificate covers it and the customer ticks it. A `www.` address that does not point to any server is left out by the certificate authority; the page then says **Not in this certificate**.

**What about mail and webmail?**
They follow the website's certificate. Tick `mail.` and `webmail.` on the form so the certificate names them. See [How It Works with Plesk](How-It-Works-with-Plesk).

**What happens when the certificate expires?**
It does not: it is replaced by itself about 30 days before. Only the end of the **order** needs a new token. See [Renewals](Renewals).

**The customer installed a Let's Encrypt certificate on the same website. What now?**
It is left alone. Ours is shown as **Not in use** and can be put back.

## Access

**Can I hide the extension from some customers?**
Yes, with the service plan permission. See [Access and Permissions](Access-and-Permissions).

**Can a reseller manage their customers' certificates?**
No. A reseller sees them in a read-only overview; each customer manages their own. See [Reseller Page](Reseller-Page).

**Can an additional user of a customer use it?**
No. Only the main login of the account.

**A domain was moved to another customer. Who has the order now?**
The customer who added the token. The new owner adds a token of their own.

## Operation

**Where do I see what went wrong?**
The certificate's page says it in plain words. For the details: the customer's [Activity](Activity), and your [Logs](Logs-and-Runs).

**Are updates safe?**
Every version is checked against the publisher's signature and a signed file list before it is installed. See [Updates](Updates).

**What happens if I remove the extension?**
Certificates stay installed but are no longer replaced. See [Removing the Extension](Removing-the-Extension).

**Does it support ACME subscriptions?**
Through Plesk's own ACME SSL extension. See [ACME Subscriptions](ACME-Subscriptions).
