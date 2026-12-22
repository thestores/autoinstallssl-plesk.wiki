# Security

What the extension protects, and how.

## Private keys

- A private key is created on the server and kept in **Plesk's certificate storage** of the website. It never leaves the server.
- The extension keeps no second copy of a key.
- A customer can download their own key from the [certificate page](The-Certificate-Page), with a warning. Nobody else can.

## The wall between customers

Extension code in Plesk runs as Plesk's own user for everybody, so the extension has its own guard:

- every page takes the list of websites from the guard, which knows only the websites of the signed-in user;
- a certificate, token or key of another customer cannot be opened by changing an address or a form field;
- a reseller sees their customers in a read-only overview, without tokens, keys or downloads;
- additional users are refused;
- a validation file that would also prove another customer's website on the server is not placed. See [Domain Validation](Domain-Validation#when-is-a-file-not-placed).

## Tokens

- A token is kept in the list of the customer who added it.
- In logs and on pages tokens are shortened.
- An order never changes hands with its domain. See [How It Works with Plesk](How-It-Works-with-Plesk).

## Reseller API credentials

- The API key is kept in a file only Plesk itself can read.
- It is never shown again after saving, never written to a log, and never reaches a customer or reseller.
- A customer's TheSSLStore token is checked against its order before the server's credentials are used for it, so a customer can only reach their own orders.

See [TheSSLStore API Credentials](TheSSLStore-API-Credentials).

## Forms

Every form that changes something carries a one-time code bound to the signed-in user and the action. A request from another website is refused.

## Updates

A new version is installed only when:

1. its release description carries a valid **signature** of the publisher (the public keys are built into the extension);
2. the package has the signed size and checksum;
3. every file in the package matches the signed list.

See [Updates](Updates).

## Logs

Logs hold what was called and what the answer was: no full token, no private key, no API key. Entries are kept for 30 days.

## What the server talks to

| Destination | Why |
|-------------|-----|
| The certificate service (HTTPS) | Orders, validation, certificates. |
| `ggssl.com` (HTTPS) | New versions and their signatures. |
| Public DNS | Looking at a domain before an order is sent. |

Nothing else is contacted, and no usage data is sent anywhere.

## Reporting a security problem

Write to the support of your reseller account's seller and mark the message as a security report. Please do not open a public issue for it.

## Related pages

- [Access and Permissions](Access-and-Permissions)
- [Files and Commands](Files-and-Commands)
