---
title: Integration Guide
sidebar_position: 1
---

# Integration Guide

This guide covers common integration patterns with Ultimate Multisite, including connecting to external services, building custom payment gateways, and handling webhooks.

For isolated tenant infrastructure, see [Multi-Tenancy Integration](./multi-tenancy) for sovereign tenant bootstrap, migration verification, SSO, and teardown guidance.

## CRM Integration

Sync customer data to your CRM when new customers sign up:

```php
add_action('wu_customer_post_create', 'sync_customer_to_crm');

function sync_customer_to_crm($customer) {
    $crm_api = new Your_CRM_API();

    $crm_api->create_contact([
        'email' => $customer->get_email(),
        'name' => $customer->get_display_name(),
        'signup_date' => $customer->get_date_registered(),
        'plan' => $customer->get_membership()->get_plan()->get_name()
    ]);

    // Store CRM ID for future reference
    $customer->add_meta('crm_contact_id', $crm_api->get_last_contact_id());
}
```

## Analytics Integration

Track key business events across the customer lifecycle:

```php
add_action('wu_checkout_completed', 'track_conversion', 10, 3);
add_action('wu_membership_status_to_cancelled', 'track_churn');
add_action('wu_payment_failed', 'track_payment_failure');

function track_conversion($payment, $customer, $membership) {
    // Google Analytics 4
    gtag('event', 'purchase', [
        'transaction_id' => $payment->get_id(),
        'value' => $payment->get_total(),
        'currency' => $payment->get_currency(),
        'items' => [
            [
                'item_id' => $membership->get_plan()->get_id(),
                'item_name' => $membership->get_plan()->get_name(),
                'category' => 'subscription',
                'quantity' => 1,
                'price' => $payment->get_total()
            ]
        ]
    ]);
}
```

## Reverse Proxies and CDNs

Since v2.19.0, Ultimate Multisite only trusts forwarding headers (`CF-Connecting-IP`, `X-Forwarded-For`, `X-Real-IP`, `True-Client-IP`) when the connecting peer (`REMOTE_ADDR`) is a trusted proxy. Otherwise the client IP is `REMOTE_ADDR`, so spoofed headers cannot change the IP used for geolocation, rate limits and logs.

Trusted by default: loopback and private ranges, and Cloudflare's edge ranges. If your site sits behind another public CDN or load balancer, add its ranges with the `wu_trusted_proxies` filter (or the `WU_TRUSTED_PROXIES` constant, a comma-separated list or array of IPs/CIDRs). Without this, every visitor appears with the proxy's IP.

```php
add_filter('wu_trusted_proxies', function ($proxies) {
    // Example ranges: use the ranges published by your CDN or load balancer.
    $proxies[] = '203.0.113.0/24';
    $proxies[] = '2001:db8:1234::/48';

    return $proxies;
});
```

The filter receives an array of IP addresses or CIDR ranges and must return one. Return an empty array to always use `REMOTE_ADDR`.

## Next Steps

- [Custom Gateway Development](./custom-gateway) — Build your own payment gateway
- [Webhook Handling](./webhooks) — Create custom webhook endpoints
- [Multi-Tenancy Integration](./multi-tenancy) — Integrate with sovereign tenant lifecycle flows
