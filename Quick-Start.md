# Quick Start

From nothing to a first installed certificate in about fifteen minutes. You need root (or Administrator) access to the Plesk server and one certificate token.

> **Tip** Do the first run in [Test Mode](Test-Mode) with a test token. Test certificates are free and not trusted by browsers, so nothing can go wrong.

## 1. Check the server

Plesk Obsidian **18.0.53 or later**, outgoing HTTPS allowed, Plesk's scheduler running. The full list is on [Requirements](Requirements).

## 2. Install the extension

Download `autoinstallssl_<version>.zip` from the [releases on GitHub](https://github.com/thestores/autoinstallssl-plesk/releases), copy it to the server and run:

    plesk bin extension --install autoinstallssl_<version>.zip

**AutoInstall SSL** now appears in the left menu of Plesk. Other ways to install: [Installation](Installation).

> **Running AutoInstall SSL 3.x?** The same command updates it in place. Read [Updating from 3.x](Updating-from-3.x) first.

## 3. Set it up

Open **AutoInstall SSL** as the administrator and choose **Settings**:

1. **TheSSLStore tokens only:** enter your reseller **Partner Code** and **API key** and choose **Save and try the credentials**. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials). GoGetSSL tokens need nothing here.
2. Enter your **name**, **logo** and the **Support page** and **Renewal page** links. See [Branding](Branding).
3. For a trial, switch **Test mode** on. Remember to switch it off afterwards.
4. Choose **Save settings**.

## 4. Issue the first certificate

1. Sign in as a customer (or choose **Add or manage certificates** on the overview to use one of your own websites).
2. Choose **+ Add certificate** and paste the token, then **Check token**.
3. Choose the website and the extra names you want, fill in the contact and send the form.
4. Wait a few minutes. The status goes from **In progress** to **Active**.

![Add certificate, step 1](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/customer-add-token.jpg)

If the status stays **In progress**, open the certificate's page: it shows for each name what is missing. See [Domain Validation](Domain-Validation).

## 5. Before customers use it

- [ ] **Test mode** is off.
- [ ] The service plans that should offer the extension have the permission on (it is on by default). See [Access and Permissions](Access-and-Permissions).
- [ ] The **Support page** and **Renewal page** links open the right pages.
- [ ] The overview shows no warning about the scheduled task.
- [ ] You told your customers where to find the token and the **AutoInstall SSL** entry. [Adding a Certificate](Adding-a-Certificate) is written for them.

## Next

- [Administrator Overview](Administrator-Overview)
- [Settings](Settings)
- [Updates](Updates)
