---
title: "The Registration Flow"
sidebar_position: 3
---

# The Registration Flow (v2)

_**IMPORTANT NOTE: This article refers to Ultimate Multisite version 2.x.**_

Users can register in different ways to your network. They can use your registration form or a shareable link to a pre-selected plan. Here we will show you how your customers can register on your network using the available paths and what happens after they register on your network.

## Using the Registration Form:

This is the standard registration process. You create a registration page with a **checkout form** and this will be where your customers will go to register on your network and subscribe to a plan. You can have multiple registration pages, each one with a different registration form if you want.

The default page for registration is [_**yourdomain.com/register**_](http://yourdomain.com/register), but you can change this at any time on **Ultimate Multisite > Settings > Login & Registration > Default Registration Page**.

After a user get to your registration page (usually clicking on a **Sign in** or **Buy now** button), they will se your registration form there.

![Registration form displayed on the registration page](/img/frontend/registration-form.png)

Here's an example of the checkout form as it appears on the frontend:

![Frontend checkout registration form](/img/config/checkout-frontend-registration.png)

All they have to do is filling all the mandatory fields - email, username, password, etc... - and pay for the plan or confirm their email address if they are registering for a free plan or a paid plan with trial period without payment information.

### Checkout with an existing account

If the email address already belongs to a WordPress account, the customer must log in before checkout can use that account. Submitting an existing account's email while logged out is rejected. With passwordless login enabled, checkout shows an inline login prompt (see below); otherwise the customer should sign in first and then return to checkout.

### Passwordless Login and Checkout (v2.14.0+)

<a id="passwordless-checkout-v2190"></a>

Ultimate Multisite 2.14.0 introduced passwordless login with passkeys and one-time email codes. When **Use Passwordless Login** is enabled under **Ultimate Multisite > Settings > Login & Registration**, checkout can onboard a new customer without asking for a password. This setting is off by default; with it off, checkout keeps the regular username and password fields.

There is no separate passwordless field to add in the checkout form editor. The setting controls the built-in account fields across checkout steps; product, site, payment, and custom required fields still behave as configured in the form.

With it on:

- **No password at checkout.** The customer enters their email address and completes the order. They can always sign in later with a one-time code emailed to that address.
- **Existing accounts.** If the email address already belongs to an account, checkout shows an inline login prompt instead of failing, so the customer can sign in and continue without leaving the form.
- **Passkey prompt.** On the "Thank you" page, a customer who has no passkey yet sees a **Secure your account with a passkey** prompt with **Create passkey** and **Not now** buttons. Skipping it is fine; they can keep signing in with email codes.
- **Account emails stay on the signup site.** Links in account emails point to the site where the customer signed up, not to another network domain.

To understand the two passwordless sign-in choices, see the [Client Account Page](../client-management/account-page.md#signing-in-without-a-password).

On the "Thank you" page, they will see a message telling them if they need to confirm their email address or if their website is already activated and they can start using it.

![Thank You page after registration](/img/frontend/registration-thank-you.png)

If an email address confirmation is required, they will need to go to their email inbox and click on the verification link. Their website will not be activated if their email address doesn't get verified.

If they have registered on a paid plan or the email verification is not mandatory on your network, they will have their website activated right after the checkout and will be shown a link to sign in to their dashboard.

![Site activated with link to sign in to dashboard](/img/frontend/site-activated.png)

## Using a Shareable Link:

The process of registering using a shareable link is basically the same as the registration form, the only difference is that using a shareable link, your customers can have a product or website template pre-selected on the checkout form (refer to the section Pre-selecting products and templates via URL parameters) or maybe a coupon code added (refer to the section Using URL Parameters).

The registration process will be the same: they will need to fill their name, username, email address, website name and title, etc... but the plan or site template will be already pre-selected for them.

### Registering Using Manual Payments:

If you do not want to use PayPal, Stripe or any other payment gateway offered by Ultimate Multisite or its add-on integrations, you can use manual payments for your customers. This way, you can generate an invoice for them to pay on your preferred payment processor after they register on your network.

The registration process will be exactly the same as above, but on the registration page your customers will see a message stating that they will receive an email with further instructions to complete the payment.

![Manual payment message during registration](/img/frontend/registration-manual-notice.png)

And after the registration is completed, they will see the payment instructions that you set (and also receive it on their email).

![Payment instructions shown after registration](/img/frontend/registration-payment-instructions.png)

The payment instructions can be changed on **Ultimate Multisite > Settings > Payments** after toggling on the **Manual** payment option:

![Manual payment toggle with payment instructions field](/img/config/manual-gateway-settings.png)

After your customers complete the manual payment and send you the confirmation, you need to **manually confirm the payment** to activate the customer membership and website.

To do this, go to **Ultimate Multisite > Payments** and find the customer payment. It should still show a **Pending** status.

![Payments list with pending manual payment](/img/admin/payments-list.png)

Click on the payment number and you will be able to change its status to **Completed**.

![Payment details page](/img/admin/payment-edit.png)

![Changing payment status to Completed](/img/admin/payment-status-completed.png)

After changing its status to **Completed** , you should see an **Activate membership** message. Toggle this option **on** to activate the membership and website associated with this customer. Then, click to **Save Payment**.

![Activate membership toggle and Save Payment button](/img/admin/payment-activate-membership.png)

Your customer should now be able to access the dashboard and all features that they subscribed to.
