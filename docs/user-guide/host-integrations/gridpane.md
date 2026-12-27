---
title: "GridPane Integration"
sidebar_position: 13
---

# GridPane Integration

## Overview
GridPane is a specialized WordPress hosting control panel built for serious WordPress professionals. This integration enables automatic domain syncing and SSL certificate management between Ultimate Multisite and GridPane.

## Features
- Automatic domain syncing
- SSL certificate management
- Optional DNS management through a DNS integration connected in GridPane
- Automatic configuration of SUNRISE constant

## Requirements
The integration authenticates with a GridPane API token (bearer token). Define the token in your `wp-config.php` file, or enter it on the integration setup screen, where Ultimate Multisite stores it encrypted in the network database.

```php
define('WU_GRIDPANE', true);
define('WU_GRIDPANE_API_TOKEN', 'your_api_token');
```

The following constants are optional:

| Constant | Purpose |
|----------|---------|
| `WU_GRIDPANE_SITE_ID` | GridPane site ID. Leave empty to discover the site matching this network during the connection test. |
| `WU_GRIDPANE_SERVER_ID` | GridPane server ID. Leave empty to discover the server from the selected GridPane site. |
| `WU_GRIDPANE_DNS_MANAGEMENT` | DNS integration type and mode (see [DNS Management](#dns-management)). |
| `WU_GRIDPANE_DNS_INTEGRATION_ID` | ID of the DNS integration connected in GridPane. Required when DNS management is enabled. |

:::note
`WU_GRIDPANE_API_KEY` (the old name for the token) and `WU_GRIDPANE_APP_ID` (the old name for the site ID) are still accepted as aliases, so existing installs keep working. Use the new names for new setups.
:::

## Setup Instructions

### 1. Create a GridPane API Token

1. Log in to your GridPane dashboard
2. Go to **Settings** > **GridPane API**
3. Create an API token
4. Copy the token. Do not share it or commit it to version control.

### 2. Add the Token

Either add the constants to your `wp-config.php` file:

```php
define('WU_GRIDPANE', true);
define('WU_GRIDPANE_API_TOKEN', 'your_api_token');
```

or enter the token on the integration setup screen in the next step.

### 3. Enable the Integration

1. In your WordPress admin, go to Ultimate Multisite > Settings
2. Navigate to the "Domain Mapping" tab
3. Scroll down to "Host Integrations"
4. Enable the GridPane integration and follow the setup wizard
5. Run the connection test

The Site ID and Server ID can stay empty. The connection test finds the GridPane site that matches your network and the server it runs on. To be explicit, set `WU_GRIDPANE_SITE_ID` and `WU_GRIDPANE_SERVER_ID` (visible in the URL or on the detail page of the site and server in GridPane).

### DNS Management

By default, Ultimate Multisite does not manage DNS through GridPane. Choose a DNS integration only when your mapped domains use a DNS account that is connected to GridPane. The options are:

- Do not manage DNS (default)
- Cloudflare (full or challenge)
- DNS Made Easy (full or challenge)

When you select a DNS integration, you must also provide its **DNS Integration ID** (`WU_GRIDPANE_DNS_INTEGRATION_ID`).

## How It Works

When a domain is mapped in Ultimate Multisite:

1. The integration sends a request to GridPane's API to add the domain to your site
2. GridPane automatically handles SSL certificate provisioning
3. When a domain mapping is removed, the integration will remove the domain from GridPane

The integration also automatically handles the SUNRISE constant in your wp-config.php file, which is required for domain mapping to work correctly.

## SUNRISE Constant Management

One unique feature of the GridPane integration is that it automatically reverts the SUNRISE constant in wp-config.php to prevent conflicts with GridPane's own domain mapping system. This ensures that both systems can work together without issues.

## Troubleshooting

### API Connection Issues
- Verify that your API token is correct and has not been revoked
- Run the connection test again, or check that any server and site IDs you set are correct
- Ensure that your GridPane account has the necessary permissions

### SSL Certificate Issues
- GridPane may take some time to issue SSL certificates
- Verify that your domains are properly pointing to your server's IP address
- Check the GridPane SSL settings for your site

### Domain Not Added
- Check the Ultimate Multisite logs for any error messages
- Verify that the domain is not already added to GridPane
- Ensure that your domain's DNS records are properly configured
