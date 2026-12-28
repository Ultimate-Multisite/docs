---
title: "Cloudflare Integration"
sidebar_position: 16
---

# Cloudflare Integration

## Overview
Cloudflare is a leading content delivery network (CDN) and security provider that helps protect and accelerate websites. This integration enables automatic domain management between Ultimate Multisite and Cloudflare, particularly for subdomain multisite installations.

## Features
- Automatic subdomain creation in Cloudflare
- Proxied subdomain support
- DNS record management
- Enhanced DNS record display in the Ultimate Multisite admin

## Requirements
The following constants must be defined in your `wp-config.php` file:

```php
define('WU_CLOUDFLARE_API_KEY', 'your_api_key');
define('WU_CLOUDFLARE_ZONE_ID', 'your_zone_id');
```

## Setup Instructions

### 1. Get Your Cloudflare API Key

1. Log in to your Cloudflare dashboard
2. Go to "My Profile" (click on your email in the top-right corner)
3. Select "API Tokens" from the menu
4. Create a new API token with the following permissions:
   - Zone.Zone: Read
   - Zone.DNS: Edit
5. Copy your API token

### 2. Get Your Zone ID

1. In your Cloudflare dashboard, select the domain you want to use
2. The Zone ID is visible in the "Overview" tab, in the right sidebar under "API"
3. Copy the Zone ID

### 3. Add Constants to wp-config.php

Add the following constants to your `wp-config.php` file:

```php
define('WU_CLOUDFLARE_API_KEY', 'your_api_token');
define('WU_CLOUDFLARE_ZONE_ID', 'your_zone_id');
```

### 4. Enable the Integration

1. In your WordPress admin, go to Ultimate Multisite > Settings
2. Navigate to the "Domain Mapping" tab
3. Scroll down to "Host Integrations"
4. Enable the Cloudflare integration
5. Click "Save Changes"

## How It Works

### Subdomain Management

When a new site is created in a subdomain multisite installation:

1. The integration sends a request to Cloudflare's API to add a CNAME record for the subdomain
2. The subdomain is configured to be proxied through Cloudflare by default (this can be changed with filters)
3. When a site is deleted, the integration will remove the subdomain from Cloudflare

### DNS Record Display

The integration enhances the DNS record display in the Ultimate Multisite admin by:

1. Fetching DNS records directly from Cloudflare
2. Displaying whether records are proxied or not
3. Showing additional information about the DNS records

### Transactional Email DNS Records

When a configured transactional email provider verifies a domain, Ultimate Multisite can publish the provider's DNS records to Cloudflare. In **Ultimate Multisite > Settings > Emails**, **Publish transactional email DNS records in Cloudflare** is on by default.

Automatic publication requires the Cloudflare integration to be enabled, an API token with **Zone:Read** and **DNS:Edit** access, and a matching active Cloudflare zone. Ultimate Multisite then creates or updates the provider's SPF and DKIM records. It merges new SPF includes into an existing SPF TXT record so that the domain does not end up with multiple SPF records.

**Preserve existing Cloudflare DMARC records** is also on by default. Leave it enabled to keep an existing `_dmarc` TXT or CNAME record; a provider-supplied DMARC record is created only when one does not already exist. Turn off automatic publication if DNS changes must go through a separate review process, then publish the provider's records manually.

## Cloudflare Custom Hostnames

**Cloudflare Custom Hostnames** (previously called "Cloudflare for SaaS") is a Cloudflare feature that allows your customers to use their own domains with SSL on your multisite network. It is the recommended approach for domain-mapped multisite installations that use Cloudflare, because Cloudflare manages the SSL certificate issuance and renewal for each custom domain automatically.

### How it differs from the standard Cloudflare integration

| | Standard integration | Cloudflare Custom Hostnames |
|---|---|---|
| **Purpose** | Auto-creates DNS records for subdomains | Enables custom (mapped) domains with Cloudflare-managed SSL |
| **Best for** | Subdomain multisite | Domain-mapped multisite |
| **SSL** | Handled separately | Managed by Cloudflare automatically |

### Setting up Cloudflare Custom Hostnames

1. In your Cloudflare dashboard, open the zone for your main domain.
2. Go to **SSL/TLS > Custom Hostnames**.
3. Add a fallback origin pointing to your server's IP or hostname.
4. Enter the zone's ID in the **Custom Hostnames Zone ID** field of the Cloudflare integration settings, or define it in `wp-config.php`:

   ```php
   define('WU_CLOUDFLARE_SAAS_ZONE_ID', 'your_custom_hostnames_zone_id');
   ```

5. Ultimate Multisite now registers each mapped domain as a Custom Hostname in that zone, and removes it when the mapping is deleted. You do not need to add entries by hand.
6. Cloudflare issues and renews TLS certificates for each custom hostname automatically once the customer's DNS is pointed at your network.

The field is optional. If it is empty, mapped domains are not registered and you must add Custom Hostname entries in Cloudflare yourself (manually or through the Cloudflare API). The API token must be allowed to manage Custom Hostnames in that zone.

#### The www hostname

When a domain is registered, the `www.` version is registered as a second Custom Hostname only if the **Create www Subdomain Automatically?** setting (**Ultimate Multisite > Settings > Domain Mapping**) applies to that domain. The options are **Always** (the default), **Only for main domains**, and **Never**. Deleting the mapping removes both hostnames. You can override the decision per domain with the `wu_cloudflare_should_add_www` filter.

The integration's explainer text lists what it will and will not do for your configuration. With a Custom Hostnames Zone ID set, it reads that custom domains are registered as Custom Hostnames. Without one, it says that this step requires the Zone ID to be configured.

For full API reference, see [Cloudflare Custom Hostnames documentation](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/domain-support/).

:::note Terminology update
As of Ultimate Multisite v2.6.1, this feature is referred to as **Cloudflare Custom Hostnames** in all plugin settings and labels. Earlier versions used the name "Cloudflare for SaaS", which is the underlying Cloudflare product name.
:::

## Important Notes

As of Cloudflare's recent updates, wildcard proxying is now available for all customers. This means that the standard Cloudflare DNS integration is less critical for subdomain multisite installations than it used to be, as you can simply set up a wildcard DNS record in Cloudflare.

## Troubleshooting

### API Connection Issues
- Verify that your API token is correct and has the necessary permissions
- Check that your Zone ID is correct
- Ensure that your Cloudflare account has the necessary permissions

### Subdomain Not Added
- Check the Ultimate Multisite logs for any error messages
- Verify that the subdomain is not already added to Cloudflare
- Ensure that your Cloudflare plan supports the number of DNS records you're creating

### Proxying Issues
- If you don't want subdomains to be proxied, you can use the `wu_cloudflare_should_proxy` filter
- Some features may not work correctly when proxied (e.g., certain WordPress admin functions)
- Consider using Cloudflare's Page Rules to bypass the cache for admin pages
