# Troubleshooting

Find what you see, read the likely cause, apply the fix. Most problems come down to four things, so check them first:

1. **Is the background job running?** The bottom line of the [overview](Administrator-Overview) says when it last finished. It should be minutes ago.
2. **Does the domain point to this server?** Most stuck validations are a domain that points elsewhere.
3. **Is Test mode in the state you expect?** A real token fails in Test mode, a test token fails outside it.
4. **What does the certificate's own page say?** It names the problem in plain words; the [Logs](Logs-and-Runs) page has the call and its trace ID.

## Installing and updating

| Symptom | Cause | Fix |
|---------|-------|-----|
| The package is refused at install | Plesk is older than Obsidian 18.0.53. | Update Plesk. See [Requirements](Requirements). |
| No **Upload Extension** button in Plesk | Uploads are switched off. | Set `extensionUpload = true` in `panel.ini`, or install from the command line. See [Installation](Installation). |
| **Extensions** shows a question about business or private customer | Plesk's own first-run question. | Answer it once. |
| The Updates page cannot look for a version | The server cannot reach `ggssl.com` over HTTPS. | Allow it in the firewall, or install the package by hand. |
| An update was refused | The signature or a file did not match, or Plesk's installer refused the package. | Read the result on the [Updates](Updates) page. The installed version stays. Download the package again from the releases and install it by hand. |
| **AutoInstall SSL** is missing from a customer's menu | The service plan permission is off, or the user is an additional user. | See [Access and Permissions](Access-and-Permissions). |

## The background job

| Symptom | Cause | Fix |
|---------|-------|-----|
| "The scheduled task is missing" | The task was removed from Plesk's scheduler. | Install the package again; the install puts it back. |
| "The background job has not finished a run for over an hour" | Plesk's scheduler is not running, or a run hangs. | Check **Tools & Settings > Scheduled Tasks**, then run `plesk bin extension --exec autoinstallssl job.php` and read the output. |
| A run reports failed customers | A call to the certificate service failed for them. | [Logs](Logs-and-Runs) with **Only problems**. |

## Tokens

| Symptom | Cause | Fix |
|---------|-------|-----|
| The token is not accepted | Mistyped or cut off; a test token outside Test mode or the other way round. | Paste the whole token; check [Test Mode](Test-Mode). |
| "Your hosting provider has not finished setting up this kind of certificate on the server yet" | A TheSSLStore token and no reseller API credentials saved. | Save them. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials). The token then works without adding it again. |
| "Save and try the credentials" says a pair is not accepted | Wrong Partner Code or key, or the live pair entered under Test. | Copy both again from your reseller account. |
| The website is not offered on the form | The website belongs to another subscription owner, or the certificate cannot cover it. | The owner of the website adds the token, or you add it on their list ([Ordering for a Customer](Ordering-for-a-Customer)). |

## Validation

| Symptom | Cause | Fix |
|---------|-------|-----|
| Stays **In progress** with a file proof | The domain points to another server, or a proxy or firewall hides the file. | Point the domain here, or change the name to a DNS record on the certificate's page. |
| "This file would also prove ... on this server" | The order names a website of another customer, and the server shows validation files on every website. | Use a DNS record for this certificate. See [Domain Validation](Domain-Validation#when-is-a-file-not-placed). |
| The DNS record is shown instead of added | The DNS of the domain is not answered by this server. | Add the record at the DNS provider and choose **Check again**. |
| An approval e-mail arrived nobody asked for | A DNS record was not confirmed in time and was changed to an e-mail. | Approve it, or raise the times in [Settings](Settings). |
| "The CAA record allows only ..." | The domain's CAA record does not name the certificate authority. | Add the authority or remove the record. |
| The certificate came without `www.` | The `www.` address does not point to any server. | Point it here and choose **Replace now**. |
| Checking again changes nothing | The certificate authority is asked at most once an hour. | Wait for the next check. |

See [Domain Validation](Domain-Validation).

## Installing the certificate

| Symptom | Cause | Fix |
|---------|-------|-----|
| **Ready to install** for more than five minutes | The background job is not running. | See above. |
| **Not in use** | The website uses another valid certificate. | Leave it, or put ours back on its page. |
| The certificate is replaced again by Plesk | SSL It!'s "Keep websites secured" is on. | Switch it off for the subscription if our certificate should stay. |
| **Needs your decision** | The certificate was replaced somewhere else, or the list was restored on another server. | Open the page and choose. See [Backups and Server Moves](Backups-and-Server-Moves). |
| Mail still shows an old certificate | Another certificate was chosen for mail in Plesk. | Choose the certificate in the domain's mail settings. |

## E-mails

| Symptom | Cause | Fix |
|---------|-------|-----|
| A customer gets no alerts | No contact address in Plesk, alerts switched off by the customer or in Settings, or the server's mail does not deliver. | Check the customer's **E-mail alerts** page, [Settings](Settings) and the server's mail log. |
| E-mails are plain text | Plesk for Windows. | By design. See [E-mail Alerts](E-mail-Alerts). |

## After an update from 3.x

| Symptom | Cause | Fix |
|---------|-------|-----|
| Orders stay "Ready to move" and are refused | No reseller API credentials, or the reason shown under the row. | See [Moving Orders from 3.x](Moving-Orders-from-3.x). |
| "Website uses another certificate" | The website has a newer or another certificate. | Nothing, or the customer adds the token. |
| An order is missing from the list | 3.x never had a row for it (started and not finished). | The customer adds the token. |

## Still stuck?

Collect the **trace ID** or the downloaded log from the [Logs](Logs-and-Runs) page, the domain, the time and the installed version, and contact the support of your reseller account's seller.
