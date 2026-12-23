# Repo selection for PER-434

From the repo graph, providers first.

## Changes

1. **catalog**: Owns product data: add a stock count to each product, add the stock field to the Product message and return it from GetProduct, ListProducts and SearchProducts, with tests.
2. **ui**: Frontend: show 'Only N left' and 'Sold out' badges on cards and product pages, disable Add to cart when sold out, refuse adding a sold-out product with 'This product is sold out', and treat a missing stock value as no badge and add allowed. Tests included.

## Read for context

1. **recommendation-service**: Consumes ProductCatalogService ListProducts, whose Product message gains a backward-compatible stock field. It must be checked to confirm it keeps working, but needs no code change.
2. **checkout**: Consumes ProductCatalogService GetProduct, which returns the changed Product message. It must be checked to confirm it keeps working, and it is not changed because reducing stock on order is out of scope.

Not involved: boutique, shop-assistant-service, cart-service, ads-service, email, ship, payment
