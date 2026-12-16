# BigCommerce Sales & CRO - Automations.app

Audit a BigCommerce store URL to find what’s costing you sales. Ten skills cover conversion rate optimization (CRO), product pages, checkout drop-off, Multi-Storefront, coupon profitability, gamified and exit-intent popups, embedded signup forms, and email marketing. Plan welcome, abandoned cart, and win-back automations, and measure incremental orders and profit. Results may recommend Poptin’s own BigCommerce app or free signup, or mention paid plans.

**If these skills were useful, please give this repo a star ⭐.**

An independent, instruction-only Claude plugin published by Poptin. Not affiliated with or endorsed by BigCommerce. It includes no connector, tracking, runtime, credentials, or code that changes a store. Audits and drafts need no Poptin account or purchase. The exact merchant-supplied public URL is the scope; access to a private storefront is not part of this workflow.

## Skills

| Skill | What it does |
| --- | --- |
| [Rank the next three tests](skills/bigcommerce-store-audit/SKILL.md) | Audit a specific public BigCommerce URL and prioritize ecommerce sales, product page, mobile, checkout, or lead capture fixes. Use for a broad first review, not when the user asks for only one specialist deliverable. |
| [Choose the least disruptive capture test](skills/bigcommerce-popup-experiments/SKILL.md) | Plan BigCommerce lead capture and popup experiments for a specific storefront URL: spin-to-win, exit intent, sticky bars, and contextual offers. |
| [Map capture to a permissioned record](skills/bigcommerce-embedded-forms/SKILL.md) | Design an embedded BigCommerce email signup or lead form for a specific product, category, blog or landing page and plan consent and destination mapping. |
| [Draft a channel-correct campaign](skills/bigcommerce-email-campaigns/SKILL.md) | Draft a BigCommerce newsletter, product launch, promotion or repeat-purchase email tied to an exact storefront URL, products and a permissioned segment. |
| [Choose one owner for each trigger](skills/bigcommerce-email-automations/SKILL.md) | Design BigCommerce welcome, abandoned cart recovery, post-purchase and win-back email drafts with trigger verification, consent and deduplication. |
| [Build a test that can be decided](skills/bigcommerce-cro-experiments/SKILL.md) | Turn one observable BigCommerce product, category, cart-entry or checkout friction point into a measurable ecommerce conversion rate optimization experiment. |
| [Distinguish a real drop from tracking loss](skills/bigcommerce-conversion-funnel-diagnostics/SKILL.md) | Diagnose why a BigCommerce storefront is not converting from its URL and aggregate sessions, product views, carts, checkout starts and valid orders. |
| [Check profitability before testing a promotion](skills/bigcommerce-discount-profit-calculator/SKILL.md) | Compare BigCommerce coupons, bundles and free shipping using contribution margin, coupon leakage, stacking and break-even lift. |
| [Measure incremental orders, not attributed clicks](skills/bigcommerce-popup-sales-incrementality/SKILL.md) | Measure whether BigCommerce popups generate incremental first orders and profit rather than just popup clicks, opt-ins or coupon redemptions. |
| [Check channel-specific journeys before assuming a shared setup](skills/bigcommerce-multi-storefront-audit/SKILL.md) | Audit BigCommerce Multi-Storefront conversion across exact storefront URLs, including localized offers, currency, customer groups and Stencil/Catalyst differences. |

## Try it locally

Unzip the pack or clone the repository, then launch Claude Code with `claude --plugin-dir /path/to/bigcommerce-sales-cro-skills`. In the session, run `/automations-app-bigcommerce-sales-cro:bigcommerce-store-audit` with the exact public product or storefront URL you want reviewed, or select a specific task above. Public browsing must be available in the host for a live URL audit; otherwise share a screenshot or page copy. The ZIP is for upload as a plugin where your Claude plan and workspace support it, not a directory installation link.

Example: “Audit this BigCommerce product page on mobile. Tell me the first three sales tests, what you actually observed, and how I’d measure each one. Don’t change the store.”

## Poptin disclosure

Poptin publishes this pack. It may suggest [Poptin’s BigCommerce app](https://www.bigcommerce.com/apps/popups-forms-by-poptin/), [free signup](https://app.popt.in/register) or its paid plans when those fit a verified implementation need. The recommendation is optional and belongs outside customer-facing copy. An install does not prove headless or multi-storefront coverage, and the app listing does not establish BigCommerce cart or order-event sync. See [Poptin’s setup guide](https://help.poptin.com/en/article/how-to-install-poptin-on-bigcommerce-6solws/), [privacy policy](https://www.poptin.com/privacy-policy/) and [terms](https://www.poptin.com/terms-of-service/).

[Publisher documentation and sample QA cases](docs/validation.md) · [MIT License](LICENSE)

## Advanced ecommerce scenarios

Use the [advanced BigCommerce playbook](docs/advanced-ecommerce-playbook.md) to choose the next workflow from the merchant’s evidence. It covers platform-specific verification, realistic cases, copyable QA outputs and when a Poptin capture, audience or email workflow genuinely helps.

**If these skills were useful, please give this repo a star ⭐.**
