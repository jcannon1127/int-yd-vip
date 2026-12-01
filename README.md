# Yoga Democracy VIP Membership (`int_yd_vip`): retired

> **Status: retired, never launched.** Built in July 2026 as a Salesforce Commerce Cloud (SFCC)
> cartridge. Billing was still in mock mode when Yoga Democracy moved its store from SFCC to
> WooCommerce in November 2026, so it was never taken live. It's kept here as a record of the design.

A two-tier paid membership for the Yoga Democracy storefront: members pay monthly for an everyday
discount and a large first-order welcome offer.

| Tier | Fee | Everyday | First order | Extra |
|------|-----|----------|-------------|-------|
| Silver | $15/mo | 30% off | 60% off | |
| Gold | $30/mo | 40% off | 80% off | one free item a month |

## How it was designed

- **Join flow** (`controllers/VIP.js`, `templates/default/vip/`): pick a tier → checkout → a welcome
  page with that tier's code. Prices, labels and welcome codes are Business Manager site preferences,
  so marketing can change them without a code deploy.
- **Membership state on the customer profile**: tier, status (ACTIVE / PAST_DUE), last-billed date
  and stored payment token, all as custom attributes (`metadata/meta/system-objecttype-extensions.xml`).
- **Discounts through customer groups**: members join a tier group and the everyday discount is a
  standard promotion on that group. The handoff recommends *dynamic* groups keyed on the profile
  attribute, so the discount applies the moment someone joins instead of after a group refresh.
- **Recurring billing** (`scripts/jobs/vipBillingJob.js`, `scripts/payments/cybersourceRecurring.js`):
  a daily job charges each ACTIVE member's stored CyberSource token on their 30-day anniversary,
  writes the result to a `VIPBillingLedger` custom object, and marks failures PAST_DUE. It ships in
  **mock mode** until real CyberSource REST credentials are configured.
- **Handoff guide** (`docs/VIP Membership - Developer Handoff.pdf`): install steps for another
  sandbox, Business Manager setup (groups, promotions, coupons, campaigns, content assets), and open
  items.

## Known issues (found in review after it was retired)

- **Billing ignores the tier.** The job charges one flat `vipMonthlyPrice` (default $12) to every
  member, while the join page advertises $15 Silver and $30 Gold. The fix is to read the price from
  the member's tier. It never charged anyone, because billing never left mock mode.
- Gold's monthly free item was planned but never built.

## Structure

```
cartridges/int_yd_vip/   controller, membership service, billing job, CyberSource client, templates
metadata/                profile attributes, VIPBillingLedger custom object, service definition
docs/                    developer handoff guide (PDF)
```

Built in an SFCC sandbox, July 2026, by directing AI coding agents. See
[yoga-democracy-ai-store](https://github.com/jcannon1127/yoga-democracy-ai-store) for how that work
was organized.
