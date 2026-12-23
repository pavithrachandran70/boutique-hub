# Proposed tickets

## PER-429-1
- title: Store a per-session wishlist in the cart service and expose it through new, backward-compatible gRPC methods
- repo: cart-service
- ac: AC-5 (50-product limit enforced by the service, "Your wishlist is full" outcome returned to callers), AC-6 (wishlist stored per session in the cart service's Redis store, separate from the cart; `EmptyCart` and order placement leave it unchanged), AC-7 (wishlist kept after a restart of the cart service), AC-10 (existing `AddItem`, `GetCart`, `EmptyCart` callers work unchanged), AC-11 (cart-service tests: add, remove, list order, 50-product limit, adding the same product twice). Also supports AC-1, AC-2 and AC-3 by providing add, remove and list (newest first) and the saved count.

## PER-429-2
- title: Add the heart button, header Wishlist link, Wishlist page and "Move to cart" to the frontend
- repo: ui
- ac: AC-1 (heart button on product cards and product pages, toggles add/remove, filled when saved), AC-2 (header "Wishlist" link with the count), AC-3 (Wishlist page, newest first, picture, name, price in the selected currency, "Move to cart" and "Remove" buttons), AC-4 ("Move to cart" adds quantity 1 to the cart and removes from the wishlist), AC-5 (show "Your wishlist is full" on the 51st product, nothing saved), AC-7 (the same session still shows the same wishlist after a frontend restart), AC-8 (product missing from the catalog left out of the Wishlist page, page still loads), AC-9 (cart service down: product pages load with empty hearts, Wishlist page shows an error message instead of a 500 page), AC-11 (frontend tests: heart state, Wishlist page, "Move to cart", cart service down). Depends on PER-429-1 for the new cart service methods.
