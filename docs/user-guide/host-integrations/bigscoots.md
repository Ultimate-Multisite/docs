---
title: "BigScoots Integration"
sidebar_position: 14
---

# BigScoots Integration

## Overview
BigScoots provides managed WordPress hosting through its WPO platform. This integration keeps your network's domains synchronized with WPO and requests SSL certificates after DNS propagation is confirmed.

Available since Ultimate Multisite v2.18.0.

## Features
- Automatic domain mapping: when a domain is mapped to a subsite, the subsite's domain is updated in WPO
- SSL certificate requests once Ultimate Multisite confirms that DNS has propagated
- Restores the original network domain in WPO when a mapping is removed
- Background reconciliation of existing sites when you finish setup

## Requirements

- A BigScoots WPO account with a **multisite** or **hybrid** plan type for the site that hosts your network. If BigScoots reports another plan type, ask BigScoots support to enable multisite API access.
- API Access enabled on your WPO profile.

:::note
New BigScoots clients should contact the BigScoots team before signing up, so that the account is created in the WPO Portal with multisite enabled. Accounts created directly through the BigScoots website use the newer BigScoots Console, which does not support API access yet, so this integration does not work there.
:::

The integration uses these constants. You can define them in `wp-config.php`, or enter the credentials on the integration setup screen.

| Constant | Purpose |
|----------|---------|
| `WU_BIGSCOOTS_API_EMAIL` | The email address you use to sign in to your WPO account. |
| `WU_BIGSCOOTS_API_KEY` | The API key generated in the WPO Portal. |
| `WU_BIGSCOOTS_PRIMARY_UUID` | The UUID of the primary WPO site that hosts the network. The setup wizard lists the eligible sites, so you normally do not need to copy it manually. |

```php
define('WU_BIGSCOOTS_API_EMAIL', 'you@example.com');
define('WU_BIGSCOOTS_API_KEY', 'your_api_key');
define('WU_BIGSCOOTS_PRIMARY_UUID', 'your_primary_site_uuid');
```

## Setup Instructions

### 1. Generate an API key

1. Sign in to the BigScoots WPO Portal
2. Open **Edit Profile & Security**
3. Enable **API Access** to generate an API key
4. Copy the key. Do not share it or commit it to version control.

### 2. Enable the integration

1. In your WordPress network admin, go to Ultimate Multisite > Settings
2. Navigate to the "Domain Mapping" tab
3. Scroll down to "Host Integrations"
4. Enable the BigScoots integration and follow the setup wizard
5. Enter your account email and API key, then test the credentials
6. On the next step, select the primary site that hosts this network

When you save the primary site, Ultimate Multisite schedules a background job that reconciles your existing subsites with WPO, updating their domains and requesting SSL. The job runs in small batches, so it does not slow down the wizard.

## How It Works

When a domain is mapped in Ultimate Multisite:

1. The integration changes the subsite's domain in WPO to the mapped domain
2. After Ultimate Multisite confirms that DNS propagated, it asks WPO to issue an SSL certificate for the site
3. When a domain mapping is removed, the subsite goes back to its original network domain in WPO

The integration never deletes a WPO site.

## Troubleshooting

### Credentials are rejected
- Check that the email is the one used to sign in to the WPO Portal, and that API Access is enabled
- Accounts created in the BigScoots Console do not support API access yet

### No primary sites are listed
- Go back and verify the credentials
- Confirm that the WPO account contains a multisite or hybrid site

### SSL is not issued
- Verify that the domain points to your network, as described in [How to Configure Domain Mapping](../domain-mapping/how-to-configure-domain-mapping.md)
- Check the Ultimate Multisite logs for BigScoots messages
