# Test Mode

Test mode lets you try the whole journey without real certificates.

**AutoInstall SSL > Settings > Test mode > Use the test environment for tokens that have one.**

## What it changes

- Tokens are checked against the sellers' **test environment** (sandbox).
- Certificates are issued by test authorities: **browsers do not trust them**.
- For TheSSLStore tokens the **Test** pair of API credentials is used. See [TheSSLStore API Credentials](TheSSLStore-API-Credentials).
- The overview shows the warning **Test mode is on**.

Everything else works as in real life: validation, install, replacement, alerts.

## How to use it

1. Switch Test mode on and save.
2. Get a test token from the test environment of your reseller account.
3. Add it like a real one ([Adding a Certificate](Adding-a-Certificate)).
4. When you are done, **switch Test mode off**.

> **Watch out** A real token does not work while Test mode is on, and a test token does not work while it is off. Keep it off on a server with real customers.

## After an update from 3.x

Version 4 starts in the mode 3.x worked in. A server whose 3.x was in test mode starts with Test mode on.

## Related pages

- [Quick Start](Quick-Start)
- [Settings](Settings)
