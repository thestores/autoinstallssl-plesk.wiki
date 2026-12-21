# How It Works

A five-minute picture of what the extension does, who does what, and where things are kept.

## The people involved

| Who | What they do |
|-----|--------------|
| **You, the hosting provider** | Sell the certificate (in your billing system or shop) and give the customer a **token**. Install the extension once and look at the [overview](Administrator-Overview) now and then. |
| **Your customer** | Pastes the token into **AutoInstall SSL** in Plesk and chooses the website. |
| **The extension** | Everything between the token and the padlock in the browser. |
| **The certificate authority** | Checks that the domain belongs to the customer and issues the certificate. |

## The journey of one certificate

1. **Token.** The customer opens **AutoInstall SSL**, chooses **Add certificate** and pastes the token. The extension asks the certificate service which certificate the token stands for and what it can cover.
2. **Website.** The customer chooses the website and, if the certificate allows more names, ticks them (`www.`, an alias, `mail.`, `webmail.`).
3. **Key and request.** The extension creates the private key on the server and keeps it in Plesk's own certificate storage of the website. The key never leaves the server.
4. **Validation.** The extension proves the domain: a file on the website or a DNS record, placed automatically. An approval e-mail is only the fallback. See [Domain Validation](Domain-Validation).
5. **Install.** When the certificate is issued it is installed on the website. Mail and webmail of the domain follow.
6. **Keeping it alive.** The certificate is replaced by itself before it expires, as long as the order behind it runs. When the order ends, the customer gets a new token and [renews](Renewals).

Usually steps 3 to 5 take a few minutes. The customer can close the page: the work goes on without them.

## The background job

Plesk's scheduler runs the extension's job **every five minutes**. It goes through every Plesk user who has certificates and carries each order one step on: looks at the validation, fetches an issued certificate, installs it, replaces one that is close to its end, sends an alert when something is stuck.

The first check with the certificate authority after a proof was placed comes after five minutes, then at most once an hour: authorities block a domain that is asked about too often.

You see the job's work under [Logs and Runs](Logs-and-Runs). The overview warns you when the scheduled task is missing or no run has finished for over an hour.

## Who sees what

- A **customer** sees the websites of their own subscriptions only.
- A **reseller** manages their own websites, and has a read-only [overview](Reseller-Page) of their customers' certificates.
- The **administrator** sees everything and can open any customer's list.
- An order **never changes hands**: it stays with the customer who added the token, also when the domain later goes to somebody else.

See [Access and Permissions](Access-and-Permissions).

## Where things are kept

| What | Where |
|------|-------|
| Private keys and certificates | Plesk's certificate storage of the website |
| Each customer's list of orders and tokens | The extension's data folder, one folder per Plesk user |
| Settings, logo, logs | The extension's data folder |
| Your reseller API key (when you use one) | A file only Plesk itself can read |

Details: [Files and Commands](Files-and-Commands) and [Security](Security).

## Next

- [Quick Start](Quick-Start)
- [How It Works with Plesk](How-It-Works-with-Plesk): other SSL tools, mail, wildcards, moved domains
