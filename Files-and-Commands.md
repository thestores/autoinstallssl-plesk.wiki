# Files and Commands

For the server administrator: where things are, and what can be done from the command line.

## Where things are

| What | Linux | Windows |
|------|-------|---------|
| Program files | `/usr/local/psa/admin/plib/modules/autoinstallssl/` | `%plesk_dir%admin\plib\modules\autoinstallssl\` |
| Data folder | `/usr/local/psa/var/modules/autoinstallssl/` | `%plesk_dir%var\modules\autoinstallssl\` |

In the data folder:

| File or folder | Holds |
|----------------|-------|
| `config.json` | The settings. |
| `credentials.json` | Reseller API credentials. Readable by Plesk only. |
| `owners/<client ID>/` | One folder per Plesk user: the certificate list and the activity of that user. |
| `logs/` | The calls to the certificate service (30 days). |
| `job.log` | The background runs. |
| `update.json` | The last look for a new version and the last update. |
| `migration.json` | What was moved from 3.x. |

Private keys and certificates are **not** here: they are in Plesk's certificate storage of the website.

> **Watch out** Do not edit these files by hand while the background job may be running. Use the pages or the commands below.

## Commands

All commands run as root (Linux) or Administrator (Windows).

| Command | What it does |
|---------|--------------|
| `plesk bin extension --install autoinstallssl_<version>.zip` | Install or update. |
| `plesk bin extension --uninstall autoinstallssl` | Remove. |
| `plesk bin extension --exec autoinstallssl check.php` | Self-check: versions, PHP, data folder. |
| `plesk bin extension --exec autoinstallssl job.php` | Run the background job now, for everybody. |
| `plesk bin extension --exec autoinstallssl job.php <login>` | Run it for one Plesk user. |
| `plesk bin extension --exec autoinstallssl update.php status` | Installed version and the last update. |
| `plesk bin extension --exec autoinstallssl update.php check` | Look for a new version. |
| `plesk bin extension --exec autoinstallssl update.php install` | Install the new version. |
| `plesk bin extension --exec autoinstallssl migrate.php list` | The orders of 3.x and where each stands. |
| `plesk bin extension --exec autoinstallssl migrate.php run [ROW]` | Move the orders that are ready, or one row. |

## The service plan permission

    plesk bin subscription_settings -u <domain> -ext_permission_autoinstallssl_manage_autoinstallssl false
    plesk bin subscription_settings -u <domain> -ext_permission_autoinstallssl_manage_autoinstallssl true

See [Access and Permissions](Access-and-Permissions).

## The scheduled tasks

The install adds two tasks to Plesk's scheduler (**Tools & Settings > Scheduled Tasks**): the background job every five minutes, and the daily look for a new version. Do not remove them. If one is missing, install the package again: the install puts them back.

## Plesk's own log

Errors of the pages are written to Plesk's panel log (`/var/log/plesk/panel.log` on Linux), with the word `autoinstallssl`.

## Related pages

- [Logs and Runs](Logs-and-Runs)
- [Troubleshooting](Troubleshooting)
