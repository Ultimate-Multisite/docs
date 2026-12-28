---
title: "Managing Payments and Invoices"
sidebar_position: 15
---

# Managing Payments and Invoices

## Payment Settings

Before you start receiving payments, you'll need to configure the payment-related settings. Navigate to **Ultimate Multisite → Settings** and click on the **Payment** tab.

![Payment settings tab](/img/admin/settings-payments-top.png)

Here's a full view of the payment settings page:

![Payment settings full page](/img/admin/settings-payments-full.png)

### General Payment Options

In the general settings you can configure:

- **Currency** — The default currency used for transactions. The supported choices include **Iranian Toman (IRT)**.
- **Currency Position** — Where the currency symbol appears (before/after the amount)

![Payment gateway settings](/img/admin/settings-payments-options.png)

### Payment Gateways

Ultimate Multisite supports multiple payment gateways. You can enable and configure each one from the Payment settings tab.

![Payment gateway configuration](/img/admin/settings-payments-gateways.png)

Available gateways include:

- **Stripe** — Credit card payments via Stripe
- **PayPal** — PayPal payments
- **Manual** — For offline or custom payment processing

Each gateway has its own configuration section where you enter API keys and other settings.

![Additional gateway settings](/img/admin/settings-payments-gateways-2.png)

### Sandbox Mode

You can enable **Sandbox Mode** to test your payment integration before going live. When sandbox mode is active, no real charges will be made.

## Viewing Payments

Navigate to the **Payments** page under Ultimate Multisite to see all transactions across your network.

![Payments list](/img/admin/payments-list.png)

You can filter payments by status (completed, pending, failed, refunded) and search for specific transactions.

Click on a payment to see its full details including the line items, associated membership, customer information, and payment gateway data.

## Invoices

Ultimate Multisite can automatically generate invoices for payments. You can customize the invoice template and numbering format from the Payment settings.

Invoice customization options include:

- **Company name and address** displayed on invoices
- **Invoice numbering** format and sequence
- **Logo** displayed on the invoice header
- **Custom footer text** for terms, notes, or legal information

To customize the invoice template, go to **Ultimate Multisite → Settings → Payment** and look for the invoice-related settings.

### Languages and fonts

Since v2.18.0, invoice PDFs bundle fonts for more writing systems. Ultimate Multisite picks the font from the invoice language, so you do not need to select one.

- **Bundled Noto Sans fonts:** Devanagari (Hindi, Marathi, Nepali), Bengali, Gujarati, Gurmukhi (Punjabi), Tamil, Malayalam, Oriya, Thaana (Dhivehi), Telugu, Kannada, Sinhala, Thai, Lao, Khmer, Hebrew and Ethiopic (Amharic, Tigrinya).
- **Myanmar and Sindhi** use fonts that come with the PDF library.
- **Latin, Cyrillic, Greek, Armenian, Georgian, Arabic and Vietnamese** use DejaVu Sans Condensed.

Arabic and CJK invoices render more reliably in this version.

If an invoice contains text in a script that no bundled font can render, PDF generation stops with the error "The invoice contains text the bundled PDF fonts cannot render", followed by the affected scripts. Replace those characters, for example in the footer text, company name or product names, and generate the invoice again.
