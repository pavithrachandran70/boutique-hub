# Repo selection for PER-429

From the repo graph, providers first.

## Changes

1. **cart-service**: Add wishlist gRPC methods (add, remove, list) with Redis storage separate from the cart, a 50-item limit, newest-first order and deduplication, plus tests; the proto change must stay backward compatible.
2. **ui**: Add heart buttons, a header Wishlist link with count, a Wishlist page, Move to cart and Remove, a new cart-service client for the wishlist methods, and graceful handling when the cart service is down, plus tests.

## Read for context

1. **catalog**: The Wishlist page resolves saved product IDs through the existing ProductCatalogService GetProduct, and products the catalog no longer returns are omitted. The API is unchanged.
2. **checkout**: It consumes the cart service's CartService GetCart and EmptyCart, so check that the proto change doesn't break it and that placing an order leaves the wishlist alone.

Not involved: boutique, shop-assistant-service, recommendation-service, ads-service, email, ship, payment
