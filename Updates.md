# Updates

New versions are installed from inside Plesk, by you or automatically. Every version is checked against the publisher's signature first.

## The Updates page

Open **AutoInstall SSL** as the administrator and choose **Updates**. The page shows the installed version, and a newer one with its release notes when there is one. Once a day the extension looks for a new version by itself; **Look for a new version now** does it at once.

![The Updates page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-plesk/images/admin-updates.jpg)

When a newer version waits, the overview shows a note as well.

## How to install a new version

Choose **Install version X** on the Updates page. The extension then:

1. downloads the release description and checks its **signature** against the publisher's keys that are built into the extension;
2. downloads the package and compares it with the signed size and checksum;
3. compares every file in the package with the signed list;
4. hands the package to Plesk's own extension installer.

A package that fails any check is not installed. An older or equal version is never installed. Certificates, tokens and settings stay as they are.

The result of the last update is shown on the page. If an update did not work, the installed version stays.

## Automatic updates

**Settings > Updates > Install new versions of the extension automatically** lets the daily look install a new version by itself, with the same checks. It is **off by default**.

A version Plesk's installer refused once is not tried again automatically.

## From the command line

    plesk bin extension --exec autoinstallssl update.php status
    plesk bin extension --exec autoinstallssl update.php check
    plesk bin extension --exec autoinstallssl update.php install

## Updating by hand

Installing a newer package over the installed one is an update too:

    plesk bin extension --install autoinstallssl_<version>.zip

## Going back to an earlier version

There is no "go back" button. Install the earlier package by hand; you find every version in the [releases on GitHub](https://github.com/thestores/autoinstallssl-plesk/releases).

## What an update needs

Outgoing HTTPS from the server to `ggssl.com`. When the server cannot reach it, the Updates page says so; install the package by hand in that case.

## Related pages

- [Release Notes](Release-Notes)
- [Security](Security)
