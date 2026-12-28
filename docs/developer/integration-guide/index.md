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

## Provisioning Progress and Custom Pipelines

Since v2.18.0, the checkout thank-you page can show customers step-by-step provisioning progress with an estimated completion time. The enhancement is opt-in and is off by default. Enable it with the `wu_checkout_provisioning_enabled` filter, which receives the membership and payment:

```php
add_filter('wu_checkout_provisioning_enabled', '__return_true');
```

Ultimate Multisite ships a `site` pipeline (queued, creating, copy files, copy data, configuring, finishing). Register your own pipelines with `wu_provisioning_pipelines`. Pipeline and step keys must match `[a-z0-9][a-z0-9_-]*` (up to 64 characters). `duration` is the default estimate in seconds, used until the install has recorded enough real runs.

```php
add_filter('wu_provisioning_pipelines', function ($pipelines) {
    $pipelines['crm-sync'] = [
        'label' => __('CRM sync', 'my-addon'),
        'steps' => [
            'queued'   => ['label' => __('Waiting to start', 'my-addon'), 'duration' => 2],
            'exporting' => ['label' => __('Exporting your data', 'my-addon'), 'duration' => 10],
            'done'     => ['label' => __('Finishing up', 'my-addon'), 'duration' => 2],
        ],
    ];

    return $pipelines;
});
```

Report progress for a membership with these functions:

| Function | Purpose |
|----------|---------|
| `wu_provisioning_progress_start($membership, $pipeline, $args)` | Starts a run. `$args` accepts `template`, `step`, `at`, `queue_ahead` and `restart`. A running record of the same pipeline is kept, so it is safe to call from several places. |
| `wu_provisioning_progress_step($membership, $step, $args)` | Moves to a later step. It never rewinds. Pass `retrying` to tell the customer the step is being retried. |
| `wu_provisioning_progress_complete($membership)` | Completes the run and records its timings, which improve later estimates. Runs that were retried are not recorded. |
| `wu_provisioning_progress_fail($membership, $args)` | Marks the run as failed. `error` is a short machine-readable reason and is never shown verbatim. |
| `wu_get_provisioning_progress($membership)` | Returns the customer-safe payload (step x of y, ETA, percent). Filter it with `wu_provisioning_progress_payload`. |
| `wu_with_provisioning_progress($membership, $callback)` | Runs a callback with the run open, so deep code can call `wu_provisioning_progress_step_current($step, $pipeline)` without the membership. |

```php
wu_provisioning_progress_start($membership, 'crm-sync', ['template' => '12']);
wu_provisioning_progress_step($membership, 'exporting');
wu_provisioning_progress_complete($membership);
```

Actions `wu_provisioning_progress_started`, `wu_provisioning_progress_completed` and `wu_provisioning_progress_failed` fire with the membership ID and the record. See the [Hooks Reference](/developer/hooks).

### Signed site handoff

When a checkout form's after-checkout action is **redirect to site**, the thank-you page can send the customer to their new site already signed in. The handoff uses a signed, single-use link that expires after at most 120 seconds, and needs Ultimate Multisite's SSO feature to be enabled. Tune it with these filters:

- `wu_checkout_handoff_token_lifetime`: lifetime in seconds. Values are capped at 120.
- `wu_checkout_handoff_enforce_ip`: return `true` to also require the same client IP (default `false`).
- `wu_checkout_handoff_login` (action): fires after a customer is logged in through a handoff, with the user ID and site ID.

The core SSO handler creates the link (`generate_checkout_handoff_url($user_id, $site_id, $landing_path)` on the Magic Link class). Its signing and verification internals are not a stable public API, so integrate through the filters and action above.

## Next Steps

- [Custom Gateway Development](./custom-gateway) — Build your own payment gateway
- [Webhook Handling](./webhooks) — Create custom webhook endpoints
- [Multi-Tenancy Integration](./multi-tenancy) — Integrate with sovereign tenant lifecycle flows
