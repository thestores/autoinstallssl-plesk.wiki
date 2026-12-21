# Logs and Runs

Two pages tell you what happened: **Logs** for the calls to the certificate service, **Runs** for the background job. Both open from the [overview](Administrator-Overview).

## Logs

Every call to the certificate service and every problem a customer's pages or background run ran into, newest first.

![The Logs page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/admin-logs.jpg)

| Column | Meaning |
|--------|---------|
| **Time (UTC)** | When the call was made. |
| **Customer** | Whose certificate it was about. |
| **Result** | The answer code of the certificate service. 200 is fine. |
| **What** | The call. Tokens are shortened. |
| **Took** | How long the answer took. |
| **Trace ID** | The code support can look the call up by. |

- Filter by **Customer** and tick **Only problems** to see what failed.
- **Download** saves the list as a text file, for a support request.
- Entries are kept for 30 days.
- Nothing secret is kept: no full token, no private key, no API key.

### What to send to support

1. The **trace ID** of the failed call (or the downloaded log).
2. The domain and the time.
3. The installed version, from the bottom line of the overview.

## Runs

The latest background runs, newest first, in UTC.

| Line | Meaning |
|------|---------|
| "5 customers with certificates, 5 checked, 0 failed, 3 s" | An ordinary run, every five minutes. |
| "... checked on the administrator's request" | You chose **Check this customer now**. |
| "Moved from 3.x: ..." | An order of the earlier version was moved. See [Moving Orders from 3.x](Moving-Orders-from-3.x). |
| A number of failed customers above 0 | Open **Logs** with **Only problems** for that customer. |

Tokens and private keys are never written here.

## The customer's own view

Customers have their own page, **Activity**, with what was done for their certificates and a code for support. See [Activity](Activity).

## Related pages

- [Troubleshooting](Troubleshooting)
- [Files and Commands](Files-and-Commands)
