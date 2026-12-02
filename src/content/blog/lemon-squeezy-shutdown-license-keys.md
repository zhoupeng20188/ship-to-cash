---
title: "Lemon Squeezy Shutdown: Save Your License Keys"
description: "Lemon Squeezy stops processing payments on March 31, 2027. Managed Payments delivers no license keys or files. What to export, rebuild, and verify before then."
pubDate: 2026-12-02
updatedDate: 2026-12-02
category: payments
difficulty: intermediate
author: "Peng Zhou"
image: /og-lemon-squeezy-shutdown-license-keys.jpg
faq:
  - question: "Does the migration tool move my license keys?"
    answer: "No. The official comparison table lists digital fulfillment and license keys as included with Lemon Squeezy and not included with Managed Payments. The migration tooling creates a Stripe sandbox with copies of products and payment links, migrates customers with an ID-mapping report, and moves eligible subscriptions. It does not set up fulfillment for migrated products, and the FAQ states that digital fulfillment is not migrated automatically."
  - question: "Will the Lemon Squeezy License API still work after March 31, 2027?"
    answer: "The official wind-down pages do not say. The License API reference describes endpoints, request formats, and a rate limit, but carries no shutdown statement, and neither the migration guide nor the FAQ answers this. Treat that silence as an open question rather than a promise: plan for a validator you control instead of assuming a remote endpoint will keep answering."
  - question: "Does the orders CSV include license keys or activation records?"
    answer: "No. The documented export columns cover order number, product and variant names, customer name and email, country, amounts in USD cents, tax details, and UTC date. There is no license key, activation limit, instance ID, or status column. License keys are a separate object in the main API and need a separate export."
  - question: "Do my customers have to change their license keys?"
    answer: "Nothing in the official pages requires it. A key is a string your software checks; if your new validator stores and accepts the existing key text, the buyer keeps the same key. What has to change is where the check runs and where the customer retrieves the key, not necessarily the key itself. Import the original text rather than generating a fresh set."
  - question: "Can I keep selling on Lemon Squeezy while I prepare?"
    answer: "Yes. The announcement and the migration guide both say stores keep working until March 31, 2027, and that payments continue during preparation. The same pages say the deadline will not be extended and recommend starting no later than mid-January 2027."
  - question: "Do I have to move to Stripe Managed Payments?"
    answer: "No. The official guide says to use another provider if Managed Payments is unavailable where your business is based or does not support features you rely on. If that provider is not a merchant of record, the guide states that your business becomes responsible for tax compliance in every applicable jurisdiction."
  - question: "What happens to PayPal subscribers?"
    answer: "PayPal subscriptions cannot migrate to Managed Payments, and customers must start a new subscription with a supported payment method before theirs can move. The official guide suggests removing PayPal from your Lemon Squeezy checkout now so new subscribers use a method that can migrate."
---

Today, December 2, 2026, Lemon Squeezy opens its guided migration tooling. The deadline is fixed: stores keep working until March 31, 2027, and the company will not extend it.

Most migration coverage is about money — cards, subscriptions, fees. That is the easy half. The harder half is what your software checks every time somebody starts it: the license key, and the file behind it.

This is a documentation-based guide, not a migration I ran. No store, customer, key, or subscription was moved here. Claims are tied to current official pages; where those pages are silent, I say so. The code is an illustrative shape, not a tested handler. Lemon Squeezy says more detailed fulfillment guidance is coming around the tooling release, so re-check the docs before acting.

## What the migration actually moves

The official [feature comparison](https://docs.lemonsqueezy.com/migration/comparison) is blunt: Lemon Squeezy bundles merchant of record services with storefronts, file delivery, and affiliates; Managed Payments bundles merchant of record services with Stripe's payments platform. The commerce tools are yours to connect.

| Capability | Lemon Squeezy | Managed Payments |
|---|---|---|
| Digital fulfillment and license keys | Included | Not included — bring your own |
| Storefront and affiliates | Included | Not included |
| Checkout | Hosted links, overlays, APIs | Stripe Checkout and Payment Links |
| Downloads and license keys for buyers | Lemon Squeezy customer pages | Through the fulfillment solution you connect |

The [migration tooling](https://docs.lemonsqueezy.com/migration) creates a Stripe sandbox with copies of products and payment links, migrates customers with a report mapping old IDs to new ones, and moves eligible subscriptions after 14 days' notice.

Notice what is absent. Nothing copies a license key. Nothing uploads a ZIP. The [FAQ](https://docs.lemonsqueezy.com/migration/faq) says it directly: "Digital fulfillment isn't automatically set up for migrated products." Variants become individual Stripe products; checkout links, API endpoints, and webhook events need hand edits — the FAQ says there are no automatic redirects.

"I migrated" and "my product still works" are two different statements. The first can be true today. The second depends on work nobody has done for you.

## Three things that can fail on April 1

The official [digital fulfillment page](https://docs.lemonsqueezy.com/migration/digital-fulfillment) puts it carefully: without a completed migration, customers **may** lose access to keys, files, and links after March 31. Three separate failures hide in that sentence.

**The check your app performs.** If your CLI calls the Lemon Squeezy License API to validate a key, that check depends on a remote endpoint. The [License API reference](https://docs.lemonsqueezy.com/api/license-api) documents `activate`, `validate`, and `deactivate` on `api.lemonsqueezy.com`, a 60-per-minute limit, and four statuses — but no shutdown statement. Neither the guide nor the FAQ answers this. I will not predict what the endpoint does on April 1. A licensing check that rests on an unanswered question is a design problem today either way.

**The place buyers retrieve what they own.** A buyer currently finds a key or download on Lemon Squeezy's purchase pages. After migration, access comes "through the fulfillment solution you connect." If you have not connected one, there is no page to send them to. This is the failure most likely to become support email: the buyer does not care which processor charged them, only that the key in their receipt no longer opens anything.

**The files and links themselves.** Managed Payments delivers none of them. If Lemon Squeezy hosted your ZIP, you need a new home for those bytes and an authorization boundary in front of them. That is a different problem from gating a page; [the static-site paywall boundary](/payments/static-site-paywall-no-server/) separates the two.

## Export the data your fulfillment layer needs

"Back up your data" is correct and incomplete for a licensed product. The [order export guide](https://docs.lemonsqueezy.com/help/orders/exporting-orders) lists columns for order number, product and variant, customer email, country, amounts in USD cents, tax fields, and UTC date. No license key. No activation limit. No instance ID. No status.

Keys live in the main API as their own object. [List All License Keys](https://docs.lemonsqueezy.com/api/license-keys/list-all-license-keys) is a paginated `GET /v1/license-keys` behind a bearer token, filterable by store, order, product, and status. The [License Key object](https://docs.lemonsqueezy.com/api/license-keys/the-license-key-object) carries `key`, `key_short`, `activation_limit`, `instances_count`, `disabled`, `status`, `expires_at`, customer and product IDs, and a link to license key instances.

What to pull before trusting any vendor's importer:

1. **The order CSV**, for who bought what.
2. **Every page of the key list** — the response has `lastPage` and `total`, so you can prove you got all of it.
3. **The license key instances relationship** — `instances_count` is a number, not the records that preserve machine bindings.
4. **Active subscriptions with paid-through dates**, especially discounted or non-card subscribers.
5. **The files and versions you actually serve**, plus shared download links.

Keep the raw export outside the new provider. The key text is what lets an existing customer keep the same key. If a tool generates fresh keys instead, you have turned a payment migration into a support event for everyone who already installed your software.

That API key can also change things. Keep the export read-only and the credential out of your frontend. If configuration passes IDs around, [the Cloudflare Pages environment variable guide](/deploy/cloudflare-pages-environment-variables-not-working/) covers the version of this mistake where the dashboard looks right and the runtime sees nothing.

## The two routes the official guide allows

The digital fulfillment page offers two routes. Both start from the same fact: you now own fulfillment.

**Third-party provider.** The official test is specific: confirm it can "migrate your historical orders, subscriptions, license keys, and customer entitlements" and support your workflows. That is a demo request, not a feature-list comparison. Ask them to import one real old key and one subscription with a known paid-through date, and show you the result before you point a customer at it. Several providers are marketing migration packages; the official page endorses none.

**Host it yourself.** The official bullet list doubles as an architecture review: store customer, order, subscription, and license data with product access; deliver files, links, and keys securely; keep access aligned with subscription status, removing it on cancellation; give customers a way to retrieve purchases. Four jobs, not one. A static page with a hidden download link solves none of them.

Either way, the source of truth for validity changes. Stripe's [fulfillment guide](https://docs.stripe.com/checkout/fulfillment) says webhooks are required and warns the function may be called more than once, possibly concurrently, for the same Checkout Session. The [Astro webhook signature walkthrough](/payments/lemon-squeezy-webhook-signature-astro/) covers the raw-body verification that must precede any entitlement write.

## The self-hosted shape, and the part people skip

A validator you control need not be clever: it reads a stored key record, checks the identifiers you imported, and answers a narrow question. What matters is what you keep in storage.

```js
// Illustrative shape only — not a tested handler, no live keys were used.
// The record comes from your own import of old Lemon Squeezy key data.
async function checkLicense(keyText, productId) {
  const row = await KEYS.getByText(keyText);
  if (!row || row.product_id !== productId) return { valid: false, reason: "no-match" };
  if (row.disabled) return { valid: false, reason: "disabled" };
  if (row.expires_at && Date.parse(row.expires_at) < Date.now()) {
    return { valid: false, reason: "expired" };
  }
  // Subscription-backed keys also need the current entitlement state.
  if (row.subscription_id) {
    const sub = await SUBS.get(row.subscription_id);
    if (!sub || sub.status !== "active") return { valid: false, reason: "not-current" };
  }
  return { valid: true, key_short: row.key_short };
}
```

People skip the second half. Importing the key string is easy; preserving `instance_id`, `status`, `expires_at`, product mapping, and subscription link decides whether an old customer's app still works. The [License Key API walkthrough](/payments/lemon-squeezy-license-key-api/) explains why: the instance ID appears once, in the activate response, and deactivation needs it. Never stored it, nothing to import.

The same principle applies to files. A signed link that redirects to a public object has no boundary; [the paid download lab](/payments/send-download-link-after-payment-no-backend/) reproduces that with a canary file and records what a private implementation returned. It used synthetic orders and a local server — evidence for its own setup, not a certificate for yours.

If the product is a page rather than a file, stop before writing any of this.

## Verify with old keys, not new ones

A fresh key proves your happy path, nothing about the customers you are about to disrupt. Run these against records imported from the old store:

| Check | What it proves |
|---|---|
| Validate an exact old key string | You preserved the text buyers already have |
| Validate that key against a different `product_id` | Your identifier check is not decorative |
| Validate a key whose imported status is `expired` | Status survived the import |
| Validate a key whose imported status is `disabled` | Manual revocations were not lost |
| Activate a key with a stored old `instance_id` | Machine bindings still resolve |
| Cancel a subscription in your new source of truth, then re-check | Access follows subscription status |
| Request a delivered file with a refunded order's token | Revocation reaches the download boundary |

These are checks for your stack, not results from this article. Run them before the subscription move. After customers are notified and payments arrive at the new provider, finding a broken import costs far more.

Test mode helps with the new checkout side — [the local walkthrough](/payments/lemon-squeezy-test-mode-local/) shows that loop — but it does not create your imported historical keys. The export matters more than the sandbox.

## A timeline that fits the official dates

The official guidance puts the full process at four to eight weeks and recommends starting no later than mid-January 2027.

- **Now to mid-December:** export the list above, count subscriptions by payment method, inventory every checkout link, webhook, and API call.
- **Mid-December to mid-January:** pick the fulfillment route, import old keys and instances, run the seven checks. This is the only quiet window to fix a bad import.
- **Mid-January:** start the guided migration if eligible. Products and customers move; fulfillment stays yours.
- **February to March 31:** switch new sales, run both systems long enough to see a renewal, update help pages, download final exports and tax documents.

Also worth doing now: re-read your old Lemon Squeezy tutorials. The checkout and webhook articles still describe a store that works today. What changes is where fulfillment lives and who answers a validation call — not that everything broke on November 16.

## Where this stops

This article does not pick a provider or make a tax judgement. One official boundary is worth repeating: with a provider that is not a merchant of record, tax compliance in every applicable jurisdiction becomes your responsibility. That is a conversation with an accountant.

It also does not predict the License API's status after March 31. If the official pages start answering, re-read them and update this guide — do not assume.

Fees changed too: Managed Payments lists 3.5% plus Stripe processing, with a promotional 1.5% rate through December 1, 2027 for migrating merchants. If your price assumed 5% + $0.50, [the pricing guide](/monetize/how-to-price-a-developer-template/) is where to redo the arithmetic.

Checkout is a separate task — the [static-site checkout guide](/payments/lemon-squeezy-checkout-astro-static-site/) still applies to the store running until the deadline.
