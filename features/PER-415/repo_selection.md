# Repo selection for PER-415

From the repo graph, providers first:

1. **ui**: Add the header search box, the /search handler and results template with a category filter, the empty-query redirect, error handling and unit tests. Update the frontend's copy of demo.proto to add `category` to SearchProductsRequest (backward compatible) and call catalog SearchProducts.

Not changed: boutique, shop-assistant-service, recommendation-service, cart-service, ads-service, catalog, email, ship, payment, checkout
