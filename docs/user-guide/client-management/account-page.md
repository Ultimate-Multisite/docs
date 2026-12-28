---
title: "Client Account Page"
sidebar_position: 14
---

# Your Client's Account Page (v2)

_**IMPORTANT NOTE: This article refers to Ultimate Multisite version 2.x.**_

When customers subscribe to a plan on your network, they get access to a website and its dashboard with important information regarding their payments, memberships, domains, plan limitations, etc...

In this tutorial, we will guide you through the customer's account page and you will see what your customers can see and do inside it.

:::tip Prefer a frontend account page?
This article describes the customer dashboard's Account screen. To build a
main-site frontend workspace with native shortcodes, see
[Build a Frontend Customer Account](frontend-account-page.md). It includes the
required membership-update configuration, a complete styled example, every
source file and desktop/mobile screenshots. You do not need to duplicate account
records or install an account page on each customer subsite.
:::

## The Account Page

The account page is accessible by clicking on **Account** inside your customer's dashboard.

![Account menu in the customer dashboard](/img/account-page/account-menu.png)

On sovereign tenant networks, Ultimate Multisite v2.13.0 keeps this customer management experience on the main site. If a customer opens account, checkout, billing, invoice, site-management, template-switching, or domain-mapping actions from a sovereign tenant, the action points back to the main-site customer panel so the network billing and membership records stay authoritative.

When the customer arrives from a sovereign tenant, the main-site customer panel can include a return link back to the tenant site. The return link is only shown when Ultimate Multisite can validate the return target as one of the customer's sites, which prevents arbitrary redirects while preserving the tenant workflow.

![Customer account page overview](/img/account-page/overview.png)

After a customer click on it, they will se an overview of their membership, billing address, invoices, domains, site limitations, and will also be able to change the ****Site Template** (if it's allowed in your network)**.

They can also change the membership to another plan, or purchase another package or service that you offer. Let's take a look at each section separately.

### Your Membership Overview:

The first block right below your customers' website name shows an overview of they current plan and services/packages that were purchased with it. The block also shows the membership number, the initial amount paid for it, how much the plan and any service/package costs and how many times they were billed for this membership. They can also see if the membership is **Active** , **Expired** or **Canceled**.

![Membership overview showing plan, amount, and billing details](/img/account-page/membership-card.png)

Right below this block, your customers can see the **About This Site** and the **Site Limits** blocks. These blocks show them all the limitations that comes to their plan: disk space, posts, pages, visits, etc... These limits can be configured on each plan page on **Ultimate Multisite > Products**.

![About This Site and Site Limits blocks showing plan limitations](/img/account-page/site-limits.png)

On the right side of **Your Membership** , customers can click on **Change**. This will show them all available plans and packages/services. If they choose another plan, the limitations for the plan will take place instead of the current limitations of the membership - doesn't matter if they are downgrading or upgrading it.

Now, if your customers choose to purchase packages or services for this current membership - like more disk space or visits - the current membership will not be changed but only the new packages will be added to it.

Note that coupon codes cannot be added on this membership change page. If the customer used a coupon code on the first membership purchase, the code will also apply to this new membership.

**Renew and Resubscribe (2.22.0+):** For an **Expired** membership the overview shows a **Renew** action, and for a **Cancelled** membership a **Resubscribe** action. Renew preselects the customer's previous plan at checkout.

### Updating the Billing Address:

On the account page, your customers can also update their billing address. They just need to click on **Update** next to _Billing Address_.

![Billing Address section with Update button](/img/account-page/billing-address.png)

A new window will appear to your customer. All he need to do is to fill in the new address and click on _Save Changes_.

![Update billing address form](/img/account-page/billing-address-form.png)

### Changing the Site Template:

To allow your customers to change their site templates, you need to go to **Ultimate Multisite > Settings > Sites** and toggle on the option **Allow Template Switching**.

Also, on **Ultimate Multisite > Products**, select your plans and go to the **Site Templates** tab. Make sure the option **Allow Site Templates** is toggled on and on **Site Template Selection Mode** , the option **Choose Available Site Templates** is selected.

![Product site templates tab with template selection mode](/img/config/product-site-templates.png)

You will be able to see all the available site templates on your website. Choose which ones you want to make available and which ones you want to not be available to your customers subscribed under this plan. Note that this options also affects the checkout form, so any template that is chosen as **Not Available** will not appear on the registration page for this plan.

Now your customers can click on **Change Site Template** inside their account page.

![Change Site Template button on account page](/img/account-page/change-template-button.png)

Ultimate Multisite 2.10.0 shows a redesigned template switch panel. The panel starts with a **current-template card** so customers can see which template is active before they choose a replacement.

A persistent grid of available site templates remains visible while customers review their options. This helps them compare the templates allowed for their plan without losing sight of the current selection.

![Available site templates list for the plan](/img/config/site-templates-list.png)

After selecting the one they want to change to, they will be asked to confirm the change.

![Site template switch confirmation dialog](/img/account-page/template-switch-confirm.png)

After toggling on the confirmation and clicking to **Process Switch** , the new site template will be used on your customer's website.

Customers can also use **Reset current template** from this panel when they need to reset the site back to the currently assigned template. Like switching to another template, resetting a template can overwrite site content, so customers should only confirm it when they understand the reset action.

### Adding Custom Domains:

Your customers will also have the option to add a custom domain for this plan on their account page. To allow your customers to use custom domains, go to **Ultimate Multisite > Settings >** **Domain Mapping**.

Toggle on the option **Enable Domain Mapping**. This will allow your customers to use custom domains on a network level.

Don't forget to also check if the domain mapping is enabled on a product basis - because you can limit a product to not allow your customers to use custom domains.

Go to **Ultimate Multisite > Products**. Select the plan of your choice and go to the **Custom Domains** tab. Toggle on the option **Allow Custom Domains**.

![Custom Domains tab with Allow Custom Domains toggle](/img/config/product-custom-domains.png)

This will allow all customers subscribed to this specific plan to use custom domains. Now, on the Account page, your customers can add a custom domain by clicking on **Add Domain**.

![Add Domain button on the account page](/img/account-page/add-domain-button.png)

The first window that opens will show your customers a message instructing them on how to update their DNS records in order to make this custom domain work on your network.

![DNS instructions shown when adding a custom domain](/img/account-page/add-domain-dns.png)

This message can be edited (by you) on **Ultimate Multisite > Settings > Domain Mapping > Add New Domain Instructions**.

![Add New Domain Instructions setting in Domain Mapping](/img/config/settings-domain-mapping.png)

Here's a full view of the domain mapping settings page:

![Domain mapping settings full page](/img/config/settings-domain-mapping-full.png)

After clicking **Next Step** , your customers can add their custom domain name and choose if this custom domain will be the primary one. Note that your customers can use more than one custom domain for their websites, so they can choose which one will be the primary one.

![Custom domain name entry with primary domain option](/img/account-page/add-domain-primary.png)

After clicking on **Add Domain** , the domain will be added to your customer's account. All they need to do now is changing the DNS records of this custom domain on their domain registrar.

### Signing In Without a Password:

<a id="signing-in-with-a-passkey"></a>

Passwordless login is available in Ultimate Multisite 2.14.0 and newer. It is off by default. Turn on **Use Passwordless Login** under **Ultimate Multisite > Settings > Login & Registration** to let customers sign in with either a passkey or a one-time code sent to their email address.

The login form initially asks for the customer's email address. Customers with a saved passkey can choose **Sign in with a passkey** and use their browser's fingerprint, face, or device-PIN prompt. Since v2.19.0, they can also choose a saved passkey without entering a username or email address first.

If a customer has no passkey, or their browser does not support them, they can use **Email me a login code** and enter the 6-digit code sent to their inbox. Customers can create their first passkey from the prompt on the checkout "Thank you" page. See [The Registration Flow](../configuration/the-registration-flow.md#passwordless-login-and-checkout-v2140).

### Changing Password:

Inside the account dashboard, your customers can also change their password by clicking on **Change Password**.

![Change Password button on account page](/img/account-page/change-password-button.png)

This will show a new window where your customers will need to fill their current password and then fill the new password they want to use.

![Change password form with current and new password fields](/img/account-page/change-password-form.png)

### Danger Zone:

We also have two options that are shown on the **Danger Zone** part: **Delete Site** and **Delete Account**. They are both on the Danger Zone part because these two actions are irreversible. If your customers delete their website or their account, they cannot recover them back.

![Danger Zone with Delete Site and Delete Account options](/img/account-page/danger-zone.png)

If your customers click on any of these two options, they will be shown a window where they will need to toggle on the option to remove the website or account and they will be warned that this action cannot be undone.

![Delete Site confirmation dialog](/img/account-page/delete-site-confirm.png)

![Delete Account confirmation dialog](/img/account-page/delete-account-confirm.png)

If they delete their website, their account and membership will still be untouched. They will just lose all the content on their website. If they delete their account, all websites, memberships and information regarding this account will be lost.
