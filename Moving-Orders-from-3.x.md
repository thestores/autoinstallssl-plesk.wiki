# Moving Orders from 3.x

After the [update from 3.x](Updating-from-3.x) the orders of 3.x are moved to version 4 one by one. The background job does it by itself; the **Move from 3.x** page shows where each order stands and lets you move orders yourself.

Open it with **Move from 3.x** on the administrator's overview. The button is there as long as the server has orders of 3.x.

## What moving an order means

1. The saved token is checked with the certificate service: it must be that very order, and the order must have a certificate.
2. The website must use that certificate now.
3. The token is put on the list of the customer who owns the domain **now**.
4. The installed certificate is kept; its private key is found in Plesk's storage. Nothing is reissued.
5. The row of 3.x is marked as moved, and the copy of the private key that 3.x kept in its own table is removed. The key stays in Plesk's storage with its certificate.

Customers are not asked for anything. When a step does not work out, **nothing is changed** and the row says why.

## How fast it goes

- The background job moves a few orders every five minutes.
- **Move all that are ready** moves up to 15 orders at once; **Move this order** moves one.
- An order that was refused is tried again once a day.
- An order whose replacement 3.x was still waiting for is looked at every hour.

## What a row says

| Row says | Meaning | What to do |
|----------|---------|------------|
| **Ready to move** | Will be moved as described above. | Nothing, or move it yourself. |
| **Moved** | Done. Version 4 looks after the order now. | Nothing. |
| **Ready to move**, "read from the order" | 3.x has no usable token for the order. The token is read from the order itself, by its order number, with your reseller API credentials, and then passes the same checks. Only orders of your own reseller account can be read. | Make sure the API credentials are saved. |
| **No token / Token unreadable** | 3.x has neither a usable token nor an order number. | The customer adds the token on the AutoInstall SSL page. |
| **Domain gone** | The domain is not on this server any more. | Nothing; skipped. |
| **Waiting for its certificate** | The order has no certificate yet. | Nothing; tried again once a day. |
| **The earlier version asked for a new certificate** | 3.x had asked for a replacement of this order and was waiting to install it. When the certificate is issued it is installed on the website and the order is moved. | Nothing; looked at every hour. |
| **Website uses another certificate** | The website does not use this order's current certificate: a newer order of the same domain is on it, the customer put another certificate there, or it has none. Nothing is changed, so an older order can never put itself back over a newer one. | If the order should protect the website, the customer adds its token. |
| **Replaced earlier / Ended** | Nothing to move. | Nothing. |

The line under a row shows the last try and the reason, for example that a newer certificate was issued somewhere else with a private key this server does not have.

## From the command line

    plesk bin extension --exec autoinstallssl migrate.php list
    plesk bin extension --exec autoinstallssl migrate.php run
    plesk bin extension --exec autoinstallssl migrate.php run <ROW>

## What stays from 3.x

- Its tables in Plesk's database are left in place, with every row marked.
- The storage entry 3.x made for an order (`<domain>-<order>`) is removed from Plesk once a later certificate of the order has replaced it. Entries with other names are never removed.

## Related pages

- [Updating from 3.x](Updating-from-3.x)
- [TheSSLStore API Credentials](TheSSLStore-API-Credentials)
- [Logs and Runs](Logs-and-Runs)
