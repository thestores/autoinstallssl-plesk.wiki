# Updating from 3.x

Version 4 has the same name and the same extension ID (`autoinstallssl`) as AutoInstall SSL 3.x. Installing the version 4 package on a server that runs 3.x **replaces 3.x**: for Plesk it is an ordinary update. The code is new, the version numbers continue, and 3.x is not developed further.

## Before you update

| Check | Why |
|-------|-----|
| Plesk is **Obsidian 18.0.53 or later** | 3.x ran on Plesk 17.0 and later, version 4 does not. On an older Plesk the package is refused and 3.x stays as it is: update Plesk first. |
| You have your reseller **Partner Code** and **API key** at hand | TheSSLStore tokens work only with them. 3.7.0 and later have them saved and they are taken over. With an older 3.x you enter them right after the update. |
| A Plesk backup exists | There is no way back to 3.x except installing its package again. |

## How to update

Install the version 4 package the usual way ([Installation](Installation)):

    plesk bin extension --install autoinstallssl_<version>.zip

## What the update does

- The pages, menu entries and scripts of 3.x are replaced, and its two scheduled tasks are removed. From that moment 3.x does nothing any more.
- The certificates 3.x installed **stay on the websites**. Nothing is reissued.
- What 3.x keeps in Plesk's database (its orders with their tokens, its settings) is left as it is.
- Version 4 starts in the mode 3.x worked in (live or test).
- A Partner Code and API key saved in 3.x (3.7.0 or later) are taken over.
- The background job then **moves the orders of 3.x over by itself**, a few every five minutes.

> **Watch out** Until an order is moved, nothing renews it. On a server with an older 3.x, save your API credentials in **Settings** right after the update: without them TheSSLStore orders cannot be moved.

## Right after the update

1. Open **AutoInstall SSL** as the administrator.
2. Open [Settings](Settings) and look at the card **Reseller API credentials**. If it says "none saved" and you sell TheSSLStore certificates, enter the pair now ([TheSSLStore API Credentials](TheSSLStore-API-Credentials)).
3. Choose **Move from 3.x** on the overview and read what happens to each order. See [Moving Orders from 3.x](Moving-Orders-from-3.x).
4. Set your name, logo and links in [Settings](Settings): the customer pages are new.

![Move from 3.x](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/admin-move.jpg)

## What your customers notice

- The **AutoInstall SSL** entry stays where it was; the pages look different.
- Their certificates keep working. They are not asked for anything.
- An order they had started in 3.x and never finished is not carried over: they add its token again. See [Adding a Certificate](Adding-a-Certificate).

## Related pages

- [Moving Orders from 3.x](Moving-Orders-from-3.x)
- [Troubleshooting](Troubleshooting)
