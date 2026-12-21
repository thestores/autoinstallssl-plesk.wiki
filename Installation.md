# Installation

Installing takes a few minutes: one package, one command. Check the [Requirements](Requirements) first.

> **AutoInstall SSL 3.x on this server?** The steps are the same, and the install replaces 3.x. Read [Updating from 3.x](Updating-from-3.x) first.

## How to download the package

Open the [releases on GitHub](https://github.com/thestores/autoinstallssl-plesk/releases) and download `autoinstallssl_<version>.zip` of the latest release. Do not unpack it.

## How to install from the command line

Copy the ZIP to the server and run, as root on Linux or as Administrator on Windows:

    plesk bin extension --install autoinstallssl_<version>.zip

Plesk answers "The extension was successfully installed."

## How to install in the Plesk interface

1. Open **Extensions > My Extensions**.
2. Choose **Upload Extension**, pick the ZIP and choose **OK**.

Plesk shows the **Upload Extension** button only when uploads are switched on in its `panel.ini` (`/usr/local/psa/admin/conf/panel.ini` on Linux, `%plesk_dir%admin\conf\panel.ini` on Windows):

    [ext-catalog]
    extensionUpload = true

> **Tip** The first time you open **Extensions**, Plesk asks whether you are a business or a private customer and for your country. Answer it once; the list of extensions appears afterwards.

## What the install does

- Adds **AutoInstall SSL** to the left menu of the administrator, of resellers and of customers, and a button to every website.
- Adds the service plan permission **AutoInstall SSL (certificates by token)**, on by default. See [Access and Permissions](Access-and-Permissions).
- Adds two tasks to Plesk's scheduler: the background job (every five minutes) and the daily look for a new version.
- Creates its data folder. See [Files and Commands](Files-and-Commands).

It changes no website and no certificate.

## How to check the installation

    plesk bin extension --exec autoinstallssl check.php

It prints the extension and Plesk versions, the PHP version, and whether the data folder can be written.

## Next step

Open **AutoInstall SSL** as the administrator and go to [Settings](Settings), or follow the [Quick Start](Quick-Start).

## Related pages

- [Updates](Updates)
- [Removing the Extension](Removing-the-Extension)
