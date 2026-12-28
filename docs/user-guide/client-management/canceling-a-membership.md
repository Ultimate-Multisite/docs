---
title: "Canceling a Membership"
sidebar_position: 2
---

# Canceling a Membership (v2)

_**IMPORTANT NOTE: This article refers to Ultimate Multisite version 2.x.**_

## Cancel Membership and Resubscribe

Customers cancel a membership from the membership block on their **Account** page with **Cancel Membership**. Since 2.22.0 the button stays available for as long as the payment gateway subscription can still charge the customer, so they can always stop future payments. After cancelling, a **Resubscribe** action appears so they can start the membership again.

Cancelling a membership is separate from deleting the account, described next.

## Delete Account

If your user wants to remove their account and site, they should first access their ****Account**** page.

There, they should click head to the **Danger Zone** , and click to **Delete Account**.

![Account page Danger Zone with Delete Account button](/img/account-page/danger-zone.png)

A module will open asking for their confirmation. They should toggle the **Confirm Account Deletion** option on and click to **Delete Account**.

![Confirm Account Deletion dialog](/img/account-page/delete-account-confirm.png)

This will log them out of the site and cancel their membership on your network, as well as delete their site from your network.

![Logged out after account deletion](/img/account-page/logged-out-after-delete.png)

![Membership canceled confirmation](/img/account-page/membership-canceled.png)

**Important:** Notice that this action will not exclude the customer from your network, since a customer can have more than one membership or none membership linked to them.

![Customer still exists in the network after cancellation](/img/admin/customer-after-cancel.png)

![Customer with no active memberships](/img/admin/memberships-customer-empty.png)
