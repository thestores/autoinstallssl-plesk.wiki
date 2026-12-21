# Certificate Statuses

What the status of a certificate means, on the customer's list and on the overviews.

| Status | Meaning | What to do |
|--------|---------|-----------|
| **Not set up** | The token is accepted. No website is chosen yet. | Open it and choose the website. |
| **In progress** | The certificate authority is checking the request. | Usually nothing. If it lasts, open the page: it shows what is missing. An OV or EV certificate takes one to three days. See [Domain Validation](Domain-Validation). |
| **Ready to install** | Issued, not installed yet. | Nothing. It is installed with the next run, within five minutes. |
| **Active** | Installed and protecting the website. | Nothing. |
| **Renew soon** | The order behind the certificate ends soon. | Get a new token and choose **Renew**. See [Renewals](Renewals). |
| **Renewing / Replacing** | A new certificate is on its way. The website keeps the current one until then. | Nothing. |
| **Not in use** | The website uses another certificate now. | Nothing, or put this one back on its page. |
| **Replaced** | A newer order took over the website. | Nothing. Kept for your records. |
| **Needs your decision** | The certificate was replaced somewhere else, or the list came from another server. | Open the page: it asks what to do. |
| **Needs attention** | Something went wrong. | Open the page: it says what. |
| **Order ended / Ended** | The order has ended. | Ask your hosting provider for a new token. |

## "Needs your attention" at the top of the list

The list shows the things that need you above everything else, each with a sentence on what to do:

- a certificate that is still waiting for validation,
- an order that ends soon,
- an install or replacement that keeps failing,
- an order that was cancelled before its certificate was installed.

## Two dates

A certificate page shows two dates that are easy to mix up:

| Date | Meaning |
|------|---------|
| **Expires** | The end of this certificate. It is replaced by itself before that date, from the day shown under **Replaced automatically**. |
| **Order ends** | The end of what was paid for. After it nothing can be replaced: a new token is needed. |

A multi-year order produces several certificates, one after another. Each is replaced by itself; only the end of the order needs you.

## Related pages

- [The Certificate Page](The-Certificate-Page)
- [E-mail Alerts](E-mail-Alerts)
