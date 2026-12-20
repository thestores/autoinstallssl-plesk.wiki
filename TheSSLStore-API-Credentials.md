# TheSSLStore API Credentials

TheSSLStore tokens (54 characters) do not work on their own. The server makes every call for such a token with your reseller **Partner Code** and **API key**. You enter them once.

GoGetSSL tokens (64 characters) need nothing here.

## Where to find them

In the API settings of your TheSSLStore reseller account: the **Partner Code** and the API key (auth token). The test environment (sandbox) has its own pair.

## How to save them

1. Open **AutoInstall SSL > Settings**, card **Reseller API credentials**.
2. Under **Live**, enter the Partner Code and API key for real certificates.
3. Optional: under **Test**, enter the sandbox pair. It is used only while [Test Mode](Test-Mode) is on.
4. Choose **Save and try the credentials**. The page says at once whether each pair is accepted.

Afterwards the card shows the Partner Code and the last four characters of the key. **Remove these credentials** deletes a pair.

## How they are protected

- The customer's token is still checked against its order first: a customer can only reach their own orders.
- The key is kept in a file only Plesk itself can read.
- The key is never shown again and never reaches a customer or a reseller.
- The key is never written to the logs.

## Until a pair is saved

A customer who adds a TheSSLStore token sees:

> Your hosting provider has not finished setting up this kind of certificate on the server yet.

Nothing is lost. The token stays on the customer's list and works as soon as the pair is there. The failed calls show on the [Logs](Logs-and-Runs) page.

## After an update from 3.x

A pair saved in AutoInstall SSL 3.7.0 or later is taken over. With an older 3.x, enter it right after the update: the orders of 3.x cannot be moved without it. See [Updating from 3.x](Updating-from-3.x).

## Related pages

- [Settings](Settings)
- [Security](Security)
