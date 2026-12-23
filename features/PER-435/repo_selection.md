# Repo selection for PER-435

From the repo graph, providers first.

## Changes

(none: no code changes)

## Read for context

1. **cart-service**: Option 3 would reuse the Redis instance used by the cart service; it must be read to see how that store and session IDs are used and how risky sharing it would be.
2. **catalog**: Option 1 would extend ProductCatalogService with review storage and new methods; it must be read to assess proto and store changes and the effect of a store outage.
3. **recommendation-service**: Depends on catalog ListProducts and feeds the product page; it must be checked for impact if the catalog API or data changes under option 1.
4. **ui**: Frontend that renders product pages; the HLD must describe which services it calls for product page data (catalog, ads, recommendation, currency, cart) and where reviews and ratings would be shown and submitted, including session ID use.

Not involved: boutique, shop-assistant-service, ads-service, email, ship, payment, checkout
