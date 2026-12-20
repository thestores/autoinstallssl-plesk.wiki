# HTTPS Redirect and HSTS

The certificate makes HTTPS possible. Two switches make visitors use it. You find them on the [certificate page](The-Certificate-Page), under **HTTPS for visitors**, one pair per website.

They are Plesk's own settings of the website. You can also change them in the website's hosting and SSL/TLS settings; both places show the same state.

## Redirect from HTTP to HTTPS

A visitor who opens the `http://` address is sent to `https://`. Safe to switch on once the certificate is installed.

## HSTS

Browsers remember for six months that this website must be opened over HTTPS, and refuse to open it any other way, also when the certificate has run out.

> **Watch out** Switch HSTS on only when every page of the website works over HTTPS. Switching it off later reaches a browser only on its next visit.

HSTS needs Plesk's **SSL It!** extension, which is bundled with Plesk. Without it the switch is not offered.

## Mail and webmail

The same card shows which certificate mail and webmail of the domain use. They follow the website's certificate unless you chose another one in Plesk. See [How It Works with Plesk](How-It-Works-with-Plesk).

## Related pages

- [The Certificate Page](The-Certificate-Page)
