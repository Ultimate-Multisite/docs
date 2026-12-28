---
title: "Settings Reference"
sidebar_position: 11
---

# Settings Reference

This page tracks settings that affect day-to-day administration and recent behaviour changes in Ultimate Multisite.

## Other Options

The **Other Options** area appears under **Ultimate Multisite > Settings > Login & Registration**.

| Setting | Description |
|---|---|
| **Enable Jumper** | Shows the Jumper quick navigation tool in the admin area. Use it to jump directly to Ultimate Multisite screens, network objects, and supported admin destinations. Disable it if you do not want this shortcut visible. |

## Memberships: blocking

These settings are under **Ultimate Multisite > Settings > Memberships**. See [Membership Expiration and Site Blocking](membership-expiration-and-site-blocking.md) for details.

| Setting | Description |
|---|---|
| **Block Backend Access** | Off by default. Restricts wp-admin, admin-ajax and REST for sites with an inactive membership. |
| **Backend Block Grace Period** | Days to wait before blocking the backend. |
| **Destination** | Where site owners are sent: the Account page or a page on the main site. |
| **Page** | The main-site page used when Destination is a page. |
| **Message** | Message shown to site owners. Placeholders: `{site_title}`, `{site_url}`, `{plan_name}`, `{expiration_date}`, `{renew_url}`, `{account_url}`. |
| **Block Sites on Downgrade** | Keep sites as is (default), block frontend, block backend, or block both for sites above the plan quota. Works since 2.22.0 and applies right after a plan change since 2.22.1. |

:::warning
Networks that already saved a blocking mode for **Block Sites on Downgrade** start enforcing it after updating to 2.22.0. Choose **Keep sites as is** to prevent blocking.
:::

## Single sign-on default

Single sign-on (SSO) is **off by default** until an administrator enables it under **Ultimate Multisite > Settings > Login & Registration**. If the setting has never been saved, it falls back to off on both new and upgraded networks. A developer can override this behaviour with the SSO filter, so save the setting explicitly and check site-specific customizations if the observed state differs.

SSO magic links also work for sites that use a direct custom domain.

## MCP Adapter

The **Enable MCP Adapter** setting is off by default. To use it you need:

- WordPress 6.9 or newer.
- The canonical MCP Adapter plugin, version 0.6.1 or newer, **network activated**.

If any of these is missing, the settings page shows **MCP Adapter Unavailable** instead of the toggle. Update WordPress to version 6.9 or newer, and install, update, or network-activate the plugin as needed; plugin changes alone cannot make MCP available on an older WordPress version. Then reload the page.

## Error reporting and telemetry

The previous error-reporting opt-in setting has been removed from the settings page. Anonymous telemetry is disabled and there is no UI toggle to enable it.

If you maintain internal runbooks or screenshots for the settings page, remove references to the old error-reporting opt-in field so administrators do not look for a setting that is no longer present.

## Import/Export settings

The **Import/Export** settings tab describes which settings it controls and links directly to **Ultimate Multisite > Site Export** for site and network archives. Use the settings tab for import/export configuration, use **Tools > Export & Import** for the single-site export/import workflow, and use the Site Export tool when you need a full Network Export archive.

## Domain Seller HostAfrica balance warning

When the Domain Seller addon is connected to HostAfrica, network administrators now see a dismissible balance-low warning when the reseller account balance is too low for reliable domain registration or renewal processing.

Treat this notice as an operational warning: top up the HostAfrica reseller balance before accepting more paid domain registrations, then return to the Domain Seller settings or domain-monitoring screen to confirm registrations and renewals can continue normally.

## AI provider connector settings

AI provider connector settings now expose only the supported OAuth account pools:

| Provider | Setup flow |
|---|---|
| **Anthropic Max** | Connect one or more Anthropic Max accounts with the OAuth button. Use the manual OAuth fallback when a sandboxed browser cannot complete the redirect automatically. |
| **OpenAI ChatGPT/Codex** | Connect ChatGPT accounts through the same OAuth pool workflow. Connector-supported operations can use ChatGPT Codex tool calls after the account is connected. |
| **Google AI Pro** | Connect Google AI Pro accounts through OAuth, then refresh the connector if the account list does not update immediately. |

Cursor Pro is no longer a supported provider. Remove old internal screenshots, runbooks, or onboarding steps that mention Cursor Pro setup fields or connector paths.

When adding or removing provider accounts, enter a valid email address for the account being refreshed or deleted and save the provider settings before testing connector-backed operations.

## Gratis AI Translations Server queue controls

Gratis AI Translations Server exposes queue controls and status context for administrators who manage server-side plugin and theme translation jobs.

| Control or status | Description |
|---|---|
| **Delete All Pending** | Removes all jobs that are still pending approval or processing. Use it when the queue contains obsolete requests, test batches, or jobs that should be recreated with updated source data. Completed packages are not the target of this cleanup action. |
| **Source badges** | Identifies whether each queued package came from WordPress.org or a premium/private source. WordPress.org jobs can import available community translations before AI gap-filling; premium jobs depend on the uploaded or detected package strings. |
| **Remaining/total string counts** | Shows how many strings still need translation compared with the total string count for the package and locale. Use this to estimate the amount of AI work left after human translations are imported. |
| **Completed today** | Reports recent queue health by showing how many jobs completed during the current day. A non-zero count confirms that recurring processing is active; a stale value can indicate a cron, approval, or service-connection issue. |

Translation jobs require manual approval before the queue processes them. Review source badges and string counts before approving a batch so WordPress.org packages can benefit from imported human translations and only the remaining gaps are sent for AI translation.
