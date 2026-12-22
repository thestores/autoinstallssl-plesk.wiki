# Domain Validation

Before a certificate is issued, the certificate authority checks that the domain is yours. The extension places the proof for you wherever it can.

**File and DNS record come first. An approval e-mail is only the fallback.**

## The three ways

| Way | How it works | What you do |
|-----|--------------|-------------|
| **File** | A small file is placed on your website under `/.well-known/pki-validation/` and removed after the certificate is issued. | Nothing. |
| **DNS record** | A record is added to the domain's DNS zone. | Nothing when your DNS is on this server. When your DNS is somewhere else, the page shows the record: add it at your DNS provider and choose **Check again**. |
| **Approval e-mail** | An e-mail goes to `admin@` your domain. | Open the e-mail and approve. |

Left to itself, the extension picks the way that works. A **wildcard** name is always proven by a DNS record.

## When is a file not placed?

On some servers Plesk shows the validation folder of **every** website from one server folder (this comes with Plesk's Sectigo extension on Linux). A file placed there for one certificate would also prove other websites on the same server. When the order names a website on this server that is not yours, the extension does not place the file and the page says which names are affected. Use a **DNS record** for that certificate.

## When is the DNS record added for me?

When the domain's DNS zone is in Plesk **and** this server really answers for the domain: the public name servers of the domain are the ones of the Plesk zone. Otherwise the record is shown to you, because a record added here would never be seen by the certificate authority.

## When does a DNS record become an approval e-mail?

A DNS record that the certificate authority has not confirmed in time is changed to an approval e-mail, once per name:

- after **8 hours** for an ordinary name,
- after **65 minutes** for a wildcard name.

You are told by e-mail and on the page. Your hosting provider can change both times in [Settings](Settings), or switch the change off.

A **file** is never changed by itself. When a file is not accepted after an hour, you get an e-mail with advice.

## Changing the way yourself

On the page of a waiting certificate, each name shows how it is being proven. You can:

- change the way for a name (file, DNS record, approval e-mail and its address),
- have the approval e-mail sent again,
- choose **Check again** after you added a DNS record.

![A certificate in progress: each name with its proof and state](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/customer-in-progress.jpg)

## Organisation and extended validation (OV, EV)

For these certificates the certificate authority also checks your organisation in official registers, and may call its phone number or write to the contact. The form asks for the organisation's details, and the page says **The organisation is being checked** while it lasts: usually one to three days, a few more for EV. Please answer the authority; nothing else is needed in Plesk.

## How often is it checked?

The first check with the certificate authority comes five minutes after the proof was placed, then at most once an hour. Asking more often does not speed it up: authorities block a domain that is asked about too often.

## Why it gets stuck

| Reason | Fix |
|--------|-----|
| The domain points to another server | Point it to this server, or prove it with a DNS record. |
| A proxy or firewall in front of the website hides the file | Prove it with a DNS record. |
| The DNS is managed elsewhere and the record was not added | Add the record shown on the page. |
| A CAA record forbids the certificate authority | Add the authority to the CAA record or remove the record. |
| The `www.` address does not point to any server | Point it to this server. Otherwise the certificate is issued without it; see [The Certificate Page](The-Certificate-Page#a-name-is-missing-from-the-certificate). |
| Nobody reads `admin@` the domain | Choose another approval address on the page, or use a file or DNS record. |

## Related pages

- [Certificate Statuses](Certificate-Statuses)
- [Troubleshooting](Troubleshooting)
