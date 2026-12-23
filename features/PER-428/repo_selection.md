# Repo selection for PER-428

From the repo graph, providers first.

## Changes

(none: no code changes)

## Read for context

1. **boutique**: Offers CurrencyService (Convert, GetSupportedCurrencies) and holds the fixed exchange-rate table; the HLD must describe how conversion and rate sourcing work today.
2. **checkout**: Calls CurrencyService Convert when computing the order total; needed to describe call frequency, checkout latency, and whether the charged amount can differ from the cart price.
3. **ui**: Frontend calls Convert and GetSupportedCurrencies for product and cart pages; needed to describe call frequency, page latency, and cart-vs-checkout price consistency.

Not involved: shop-assistant-service, recommendation-service, cart-service, ads-service, catalog, email, ship, payment
