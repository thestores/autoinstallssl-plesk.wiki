# Administrator Overview

The administrator's **AutoInstall SSL** entry opens the overview: every customer's certificates on this server, with what needs attention first.

![The administrator's overview](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/admin-overview.jpg)

## The buttons at the top

| Button | Opens |
|--------|-------|
| **Add or manage certificates** | The customer pages, for your own websites or for any customer's list. See [Ordering for a Customer](Ordering-for-a-Customer). |
| **Logs** | Every call to the certificate service. See [Logs and Runs](Logs-and-Runs). |
| **Runs** | What the background job did lately. |
| **Settings** | [Settings](Settings). |
| **Updates** | [Updates](Updates). |
| **Move from 3.x** | Only on a server that ran 3.x. See [Moving Orders from 3.x](Moving-Orders-from-3.x). |
| **Check all customers now** | Starts the background run at once instead of waiting for the next five minutes. |

## The counters

| Counter | Counts |
|---------|--------|
| **Certificates** | All certificates, and how many customers have them. |
| **Active** | Installed and protecting a website. |
| **In progress** | Waiting for validation or for the certificate authority. |
| **Need attention** | Something went wrong, or the customer has to decide something. |
| **End within 30 days** | The certificate expires within 30 days. |
| **Orders to renew** | The order behind the certificate ends soon: the customer needs a new token. This is your renewal sale. |

## The list

One row per certificate: customer, domain, status, expiry and when it was last checked. **Needs attention** shows only the rows with a problem or an end within 30 days; **Find** searches by customer or domain.

On each row:

- **Check this customer now** runs that customer's check at once and brings the rows up to date.
- **Logs** opens that customer's entries on the Logs page.
- **Open this customer's list** opens the customer's own pages, as the customer sees them.

The statuses are explained on [Certificate Statuses](Certificate-Statuses).

## Warnings at the top

| Warning | What to do |
|---------|-----------|
| **Test mode is on** | Switch it off in [Settings](Settings) before customers use the extension. See [Test Mode](Test-Mode). |
| The scheduled task is missing | Install the package again; the install puts the task back. See [Troubleshooting](Troubleshooting). |
| No run has finished for over an hour | Plesk's scheduler is not running the job. See [Troubleshooting](Troubleshooting). |
| Orders of the earlier version 3.x could not be moved | Open **Move from 3.x** to see what holds them back. |
| A newer version is available | Open [Updates](Updates). |

The line at the bottom shows the installed version and when the background job last finished.

## Notifications in Plesk

Each alert e-mail that goes to a customer also puts a message into **your** Plesk notification list (the bell), with a button to the **Needs attention** list. See [E-mail Alerts](E-mail-Alerts).

## Related pages

- [Logs and Runs](Logs-and-Runs)
- [Reseller Page](Reseller-Page)
