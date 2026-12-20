# Backups and Server Moves

Plesk backups carry the extension's data.

| Backup of | Carries |
|-----------|---------|
| A **customer** | The customer's certificate list. |
| A **subscription** | The orders of its websites. |
| The **server** | Also your settings and API credentials. |

Certificates and private keys are part of Plesk's own backup, as always.

## Restoring

- A restore **never replaces what is already there**: a list on the server wins over the one in the backup.
- A list that is restored on **another server** waits. The customer sees **Needs your decision** and confirms that this server looks after the certificates now. Until then nothing is requested or replaced there, so two servers never fight over one order.

## Moving a website to another server

1. Move the website with a Plesk backup or Plesk Migrator.
2. Install the extension on the new server.
3. The customer opens **AutoInstall SSL** on the new server and confirms the move on the certificate's page.

If the list did not come along, the customer simply adds the token again on the new server. The order is found, and when the private key is not on that server, a new certificate is requested with **Replace now**.

## What was tested

Backup and restore of a customer and of a subscription. Restoring a removed customer, a whole-server restore and Plesk Migrator were not tested; see [Compatibility](Compatibility).

## Related pages

- [How It Works with Plesk](How-It-Works-with-Plesk)
- [Files and Commands](Files-and-Commands)
