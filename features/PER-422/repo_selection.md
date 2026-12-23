# Repo selection for PER-422

From the repo graph, providers first:

1. **ui**: Frontend-only change: record product views in a session cookie (30 days), load recently viewed products from the existing catalog GetProduct call and convert prices with the existing currency service, render and style the 'Recently viewed' row on the home page, and add tests.

Not changed: boutique, shop-assistant-service, recommendation-service, cart-service, ads-service, catalog, email, ship, payment, checkout
