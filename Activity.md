# Activity

The customer's own record: what was done for their certificates, newest first.

Open it with **Activity** on the certificate list, or on a certificate's page for that certificate alone.

![The Activity page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/customer-activity.jpg)

| Column | Meaning |
|--------|---------|
| **When** | Date and time (UTC). |
| **Result** | **Done**, or what went wrong. |
| **What** | What was done: checked the order, placed a proof, fetched the certificate, installed it, sent an alert. |
| **Certificate** | Which certificate it was about. |
| **Code** | A code that helps support find the call. |

- **Only problems** hides everything that went well.
- Repeated checks are folded into one line ("Checked the order 7 times since ...").

## When to look here

- A certificate stays **In progress** and you want to know when it was last checked.
- An e-mail said something failed and you want the details.
- Support asks for the code of a failed step.

## For the hosting provider

The administrator has the fuller picture on the [Logs](Logs-and-Runs) page: every call to the certificate service, for every customer, with its trace ID.

## Related pages

- [The Certificate Page](The-Certificate-Page)
- [Troubleshooting](Troubleshooting)
