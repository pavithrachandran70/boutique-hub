# Repo selection for PER-433

From the repo graph, providers first.

## Changes

1. **ui**: Home page handler, sorting logic, sort control template, URL-persisted sort choice, styles and tests all live in the frontend.

## Read for context

1. **catalog**: ui consumes ProductCatalogService ListProducts, which already returns each product with its USD price; it must be checked but not changed.

Not involved: boutique, shop-assistant-service, recommendation-service, cart-service, ads-service, email, ship, payment, checkout
