# Removing the Extension

    plesk bin extension --uninstall autoinstallssl

or **Extensions > My Extensions > AutoInstall SSL > Remove** in Plesk.

## What is removed

- The pages, menu entries and website buttons.
- The scheduled tasks.
- The service plan permission.

## What stays

- **Certificates, private keys and what the websites serve.** They live in Plesk's own certificate storage and stay installed.
- The orders themselves: they belong to your reseller account, not to the server.

> **Watch out** After the removal nothing replaces these certificates before they expire. Tell your customers, or switch to another way of renewing them, before you remove the extension.

## Switching it off without removing it

To take the extension away from some customers only, switch the service plan permission off for their plan or subscription. Certificates that already exist are still replaced and installed. See [Access and Permissions](Access-and-Permissions).

## Related pages

- [Installation](Installation)
- [Backups and Server Moves](Backups-and-Server-Moves)
