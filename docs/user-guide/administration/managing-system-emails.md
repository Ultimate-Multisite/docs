---
title: "Managing System Emails"
sidebar_position: 13
---

# Managing System Emails

Ultimate Multisite sends various system emails for events like signup confirmations, payment receipts, and membership changes. You can customize these email templates to match your brand.

## Viewing System Emails

Navigate to **Ultimate Multisite → Settings** and click on the **Emails** tab to see email-related settings.

![Settings - Emails tab](/img/admin/settings-emails.png)

From there, you can access the **System Emails** page to see all email templates.

![System Emails list](/img/admin/system-emails-list.png)

You can also edit individual email templates using the system email editor:

![System email editor](/img/admin/system-email-editor.png)

## Email Options

Each system email has its own options in the email editor (available since v2.18.0).

### Delayed sending

Turn on **Schedule?** to delay an email by a number of hours or days after its event. Delayed emails are queued and checked again when they are due, so they use the membership's current details, and are skipped if the customer no longer matches the product filter.

### Product targeting

Use **Products** to limit an email to customers with certain products, for example to send a welcome series only to free trials:

- **Send for all products** (default)
- **Only for the selected products**
- **For all products except the selected ones**

### Trial or Membership Expiring event

The **Trial or Membership Expiring** event fires for free trials and for memberships that do not renew automatically. Choose when it fires with **Days to Expire** under **Ultimate Multisite → Settings → Emails**. For example, 3 fires once in the 3 days before the end, and 0 fires when it ends. Memberships are checked hourly.

### Network name subject prefix

**Start the Subject with the Network Name?** is on by default and sends the subject as "Network Name - Subject". Turn it off per email when the email speaks for a different brand, such as a subsite with its own name.

## Importing New Email Templates

New Ultimate Multisite versions and add-ons may register new email templates. To prevent conflicts, new templates are not automatically added — you need to import them manually.

To import new email templates:

1. Go to the **System Emails** page
2. Click the **Reset & Import** button at the top of the page
3. Toggle the **Import Emails** option to see available templates
4. Select the templates you want to import and confirm

## Resetting Email Templates

If you've customized an email template and want to revert to the default content, you have two options:

1. **Delete and re-import** — Delete the system email and import it again (this erases send metrics)
2. **Reset via the tool** — Use the **Reset & Import** tool, toggle the **Reset** option, and select the emails you want to reset

The Reset option is preferred as it preserves send metrics and other metadata while restoring the default content.

## Mailer Errors Log

When an email cannot be sent, Ultimate Multisite writes an entry to the **mailer-errors** log (**Ultimate Multisite > Settings > Other > Logs**). Since 2.22.0, each entry also records the recipient, sender, subject and transport of the email that failed, which helps you find the affected customer and the mail plugin involved.

These details include personal data. Developers can remove or change them with the `wu_mailer_failure_log_context` filter:

```php
add_filter('wu_mailer_failure_log_context', function ($context) {
	unset($context['recipient']);

	return $context;
});
```

## Configuring OCI Email Delivery

Ultimate Multisite can use Oracle Cloud Infrastructure (OCI) Email Delivery to create email domains, request DKIM, and provide the DNS records needed for transactional email. Create an OCI IAM user that can manage Email Delivery domains and DKIM in the target compartment.

In the Network Admin, go to **Ultimate Multisite > Settings > Integrations**, find **Oracle OCI Email Delivery Integration**, and click **Configuration**. Click **Activate**, then **Continue** to reach the configuration form. Enter the required values there, or define the following constants in the network's `wp-config.php` file immediately above the `/* That's all, stop editing! Happy publishing. */` line:

```php
define('WU_OCI_TENANCY_OCID', 'your-tenancy-ocid');
define('WU_OCI_USER_OCID', 'your-user-ocid');
define('WU_OCI_KEY_FINGERPRINT', 'your-api-key-fingerprint');
define('WU_OCI_PRIVATE_KEY', 'your-pem-private-key');
define('WU_OCI_COMPARTMENT_OCID', 'your-compartment-ocid');
```

These are placeholders only. Store the actual credentials securely and never commit them to a repository. The API private key is the PEM key associated with the OCI user's API signing key, not an SMTP password.

The following constants are optional:

- `WU_OCI_REGION` — the Email Delivery region; defaults to `eu-zurich-1`. Use the same region as your SMTP configuration.
- `WU_OCI_EMAIL_SPF_INCLUDE` — an SPF include override; defaults to `rp.oracleemaildelivery.com`.
- `WU_OCI_EMAIL_DOMAIN_ENDPOINT` — an advanced override for the generated Email Delivery API endpoint.
- `WU_OCI_EMAIL_APPROVED_SENDER_LOCAL_PART` — the approved sender name before `@`; defaults to `support`.

After entering the values in the configuration form, click **Test Configuration →**. The wizard saves the credentials and opens **Testing the Integration**, where it sends a test API call. Once the test succeeds, verify a transactional email domain and publish the SPF, DKIM, and DMARC records returned by OCI.

If the domain already has an SPF TXT record, merge OCI's `include:` value into that record rather than creating a second SPF record. Before adding the DMARC record, check `_dmarc` for an existing TXT or CNAME record. Retain the existing DMARC policy and add OCI's supplied DMARC record only when no DMARC record exists; publishing multiple DMARC policies makes DMARC validation fail. SMTP credentials are configured separately in OCI IAM and in your server's mail transport.
