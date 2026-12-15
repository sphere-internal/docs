---
description: >-
  Move your Stripe integration from Stripe Tax to Sphere's Flexible mode. Most
  flows just require one extra API call.
---

# Switch to Flexible Mode

## Switching to Flexible mode

In Flexible mode, Sphere writes tax directly onto your Stripe invoices and Checkout Sessions. For most billing flows, including every renewal, this happens automatically. Flows that finalise or charge straight away need one API call to Sphere first.

This guide shows how to find those flows and what to add to each one.

### Before you start

1. **Use an API key from your Stripe connection.** Generate it from the Stripe integration in Sphere. This key gives Sphere access to your Stripe invoices and Checkout Sessions; keys from other Sphere connections don't.
2. **Give every product a tax code** in Sphere's Products tab.
3. **Make sure customers have an address** (billing or shipping) before their first invoice is created.

## Find your flows

| Where you charge customers                                      | What to do                     |
| --------------------------------------------------------------- | ------------------------------ |
| Renewal invoices for existing subscriptions                     | Nothing                        |
| Subscriptions or invoices you create with the Stripe API        | Add tax before you finalise    |
| Invoices created by Metronome or another billing system         | Hold invoices as drafts        |
| Stripe Checkout in `setup` mode                                 | Nothing                        |
| Stripe-hosted Checkout (`payment` or `subscription` mode)       | Use a Sphere-hosted checkout   |
| Your own checkout UI on Checkout Sessions (`ui_mode: "custom"`) | Add tax as the address changes |

```mermaid
flowchart TD
    A[How do you charge the customer?] --> B{Stripe Checkout?}
    B -->|No| C{Who creates the invoice?}
    C -->|Stripe, on renewal| N1[Nothing to do]
    C -->|Your code| S1[1. Add tax before you finalise]
    C -->|Metronome or another<br/>billing system| S2[2. Hold invoices as drafts]
    B -->|Yes| D{Which mode?}
    D -->|setup| N2[Nothing to do]
    D -->|payment or subscription| E{Whose checkout UI?}
    E -->|Stripe-hosted page| S3[3. Use a Sphere-hosted checkout]
    E -->|Your own UI,<br/>ui_mode: custom| S4[4. Add tax as the address changes]
    S3 --> H[Hand off the completed session]
    S4 --> H
```

**Renewals need no work.** Stripe holds each renewal invoice as a draft for about an hour. Sphere adds tax during that time, then Stripe finalises and charges as usual.

### 1. Invoices you create

Before you finalise an invoice, send its ID to Sphere. Sphere calculates tax from the invoice's lines and the customer's address, then writes the tax onto the invoice.

```javascript
await fetch('https://api.getsphere.com/v1/stripe/calculate_invoice_tax', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', 'X-API-KEY': SPHERE_API_KEY },
  body: JSON.stringify({ external_id: invoice.id }),
});
await stripe.invoices.finalizeInvoice(invoice.id);
```

If the call succeeds, the response `status` is `applied`, `unchanged` or `no_tax`. You can finalise safely after any of the three. Calling Sphere twice is also safe.

**New subscriptions:** create them through a Subscription Schedule rather than `stripe.subscriptions.create`. This gives you the first invoice as a draft, so you can add tax and finalise it in the same flow. For the full pattern, see [Custom Checkout with Stripe Elements, Step 2b](custom-checkout-with-stripe-elements.md#step-2b-subscription).

### 2. Invoices from another billing system

If your billing system, such as Metronome, finalises invoices in Stripe as it creates them, set it to leave them as drafts. A small webhook handler then adds tax and finalises each invoice.

1. In your billing system, turn on its option to leave invoices as drafts. In Metronome this is **Developer → Integrations → Stripe → Leave invoices as drafts**.
2. Add a Stripe webhook for `invoice.created`:

```javascript
const invoice = event.data.object;
if (invoice.status !== 'draft') return;

const response = await fetch('https://api.getsphere.com/v1/stripe/calculate_invoice_tax', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', 'X-API-KEY': SPHERE_API_KEY },
  body: JSON.stringify({ external_id: invoice.id }),
});

if (response.ok) {
  await stripe.invoices.finalizeInvoice(invoice.id);
  await stripe.invoices.pay(invoice.id); // omit for send_invoice customers
} else {
  // Alert, so you can retry. The draft stays open until you do.
}
```

{% hint style="info" %}
The drafts setting covers every invoice, renewals included, so this handler finalises and charges all of them. Deploy it before you turn the setting on.
{% endhint %}

### 3. Stripe-hosted Checkout

Swap Stripe's hosted page for a Sphere-hosted checkout. You make one call with the same Checkout Session parameters you use today, then redirect the buyer to the URL it returns. Sphere's page collects the address, shows tax live, and takes payment with Stripe's Payment Element.

```javascript
const response = await fetch('https://api.getsphere.com/v1/stripe/checkout/hosted_sessions', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', 'X-API-KEY': SPHERE_API_KEY },
  body: JSON.stringify({
    success_url: 'https://example.com/order/complete',
    publishable_key: STRIPE_PUBLISHABLE_KEY,
    checkout_session: { mode: 'subscription', line_items: [{ price: priceId, quantity: 1 }] },
  }),
});
const { url } = await response.json();
// Redirect the buyer to url
```

After payment, h[and off the completed session](https://app.gitbook.com/o/4lrYRIUyuCuf53DoHI2D/sites/site_47sZe/s/CwrKUWiKw8qxo6t83mBG/~/edit/~/changes/203/features/integrations/api/switch-to-flexible-mode#hand-off-completed-sessions).

For the full set of options, see Sphere-hosted Checkout.

### 4. Your own checkout UI

If you build your own checkout UI on Checkout Sessions (`ui_mode: "custom"`), keep creating the session with Stripe. Each time the buyer enters or changes their address, send it to Sphere. Sphere sets the session's tax and returns the new totals to display.

```javascript
const response = await fetch(
  `https://api.getsphere.com/v1/stripe/checkout_sessions/${session.id}/tax`,
  {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'X-API-KEY': SPHERE_API_KEY },
    body: JSON.stringify({
      shipping_address: { line1, city, state, postal_code, country },
      tax_ids: [], // e.g. [{ value: 'DE123456789', country: 'DE' }]
    }),
  },
);
const { stripe: totals } = await response.json(); // amount_tax, amount_total, tax_lines
```

After payment, [hand off the completed session](https://app.gitbook.com/o/4lrYRIUyuCuf53DoHI2D/sites/site_47sZe/s/CwrKUWiKw8qxo6t83mBG/~/edit/~/changes/203/features/integrations/api/switch-to-flexible-mode#hand-off-completed-sessions).

### Hand off completed sessions

To tax the first payment, Sphere puts Stripe Tax Rates on the Checkout Session. Stripe copies those rates onto the subscription it creates. When the session completes, Sphere removes the rates so that renewals get fresh tax. Call this from your `checkout.session.completed` handler:

```javascript
await fetch(
  `https://api.getsphere.com/v1/stripe/checkout_sessions/${session.id}/complete`,
  { method: 'POST', headers: { 'Content-Type': 'application/json', 'X-API-KEY': SPHERE_API_KEY }, body: '{}' },
);
```

Sphere also does this from its own webhook, so the call is a guarantee rather than a requirement. It is safe to repeat. For one-time payments it does nothing.

## Go live

1. Test each flow you changed in Stripe test mode. Use a taxable address, and check that tax appears on the invoice or session.
2.  Agree a switchover time with your Sphere representative. At that time, do all three of these together:

    * Deploy your changes.
    * Turn off automatic tax in the Stripe Dashboard, and remove `automatic_tax` from your API calls. Sphere now handles tax on these invoices.
    * Have Sphere switch your account to Flexible mode.

    Doing all three together keeps the switchover window short. We can also provide assistance in migrating e.g. invoices and subscriptions from the old `automatic_tax` to the new integration.
