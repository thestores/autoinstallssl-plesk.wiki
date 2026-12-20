# Access and Permissions

Who sees the extension, and whose websites they can manage.

## Who sees what

| Plesk user | Sees |
|------------|------|
| **Customer** | Only the websites of their own subscriptions. |
| **Reseller** | Their own websites, and a read-only [overview](Reseller-Page) of their customers' certificates. |
| **Reseller's customer** | Only their own websites. |
| **Administrator** | Everything, and any customer's list ([Ordering for a Customer](Ordering-for-a-Customer)). |
| **Additional user** of a customer | Nothing. Plesk refuses them; only the account's main login manages certificates. |

One customer can never see or change another customer's certificates, tokens or private keys.

## The service plan permission

The extension adds a permission to Plesk's service plans and subscriptions:

**AutoInstall SSL (certificates by token)**, on by default.

Switch it off and the menu entry and the website buttons go away for that customer.

### In a service plan

**Service Plans > (plan) > Permissions**, then sync the subscriptions of the plan.

### For one subscription

**Subscriptions > (subscription) > Customize > Permissions**, or on the command line:

    plesk bin subscription_settings -u <domain> -ext_permission_autoinstallssl_manage_autoinstallssl false

### What switching it off does not do

Certificates that already exist **keep being replaced and installed**, so a website never runs into an expired certificate because of the switch. Only the pages go away.

You can still order for that customer yourself.

## An order never changes hands

When a domain goes to another customer, the order stays in the list of the customer who added the token. The website keeps its certificate. The new owner adds a token of their own to manage it. See [How It Works with Plesk](How-It-Works-with-Plesk).

## Related pages

- [Security](Security)
- [Reseller Page](Reseller-Page)
