---
title: "DirectAdmin Integration"
sidebar_position: 6
---

# DirectAdmin Integration

## Overview
DirectAdmin is a web hosting control panel. This integration syncs Ultimate Multisite domain mappings with DirectAdmin: each mapped domain is added as an alias pointer of your base domain, and removed again when the mapping is deleted.

## Requirements
Define the following constants in your `wp-config.php` file:

```php
define('WU_DIRECTADMIN_HOST', 'directadmin.example.com'); // No protocol or port
define('WU_DIRECTADMIN_PORT', 2222); // Optional, default is 2222
define('WU_DIRECTADMIN_USERNAME', 'your_directadmin_username');
define('WU_DIRECTADMIN_API_TOKEN', 'your_login_key'); // Recommended
define('WU_DIRECTADMIN_DOMAIN', 'example.com'); // Base domain that mapped domains point to
```

| Constant | Description |
|----------|-------------|
| `WU_DIRECTADMIN_HOST` | DirectAdmin server hostname. Do not include `https://` or a port. |
| `WU_DIRECTADMIN_PORT` | Optional. Defaults to `2222`. |
| `WU_DIRECTADMIN_USERNAME` | DirectAdmin username. Resellers can use the `admin\|customer` format to act on a customer account. |
| `WU_DIRECTADMIN_API_TOKEN` | A DirectAdmin Login Key (recommended). |
| `WU_DIRECTADMIN_PASSWORD` | Account password. Use it instead of a Login Key only if you cannot create one. |
| `WU_DIRECTADMIN_DOMAIN` | The base domain in DirectAdmin that mapped domains become alias pointers of. |

## Setup Instructions

1. In DirectAdmin, create a Login Key for the user (recommended over using a password).
2. Add the constants above to `wp-config.php`.
3. In the network admin, go to **Ultimate Multisite > Settings > Domain Mapping**.
4. Under **Host Integrations**, enable the DirectAdmin integration and follow the guided setup.
5. Click **Save Changes**.

## How It Works

When a domain is mapped in Ultimate Multisite, the integration asks DirectAdmin to add it as an alias pointer of `WU_DIRECTADMIN_DOMAIN`. When the mapping is removed, the pointer is removed too.

## Important Notes

- The integration does not configure DNS. Point your domains to your server's IP address.
- It does not issue SSL certificates. Use DirectAdmin's SSL tools (such as Let's Encrypt) for mapped domains.

## Troubleshooting

### API Connection Issues
- Check that the host has no protocol or port, and that the port is reachable from your WordPress server.
- Check the username and Login Key (or password).
- For reseller access, confirm the `admin|customer` format is correct.

### Domain Not Added
- Check the Ultimate Multisite logs for error messages.
- Confirm `WU_DIRECTADMIN_DOMAIN` exists in the DirectAdmin account.
- Confirm the domain is not already present as a pointer or domain.
