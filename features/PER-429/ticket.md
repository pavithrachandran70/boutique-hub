---
key: PER-429
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: 'Title: Add a wishlist so shoppers can save products for later'
---

Shoppers who like a product but are not ready to buy can only add it to the

cart or lose it. Add a wishlist: shoppers save products with a heart button and

see them later on a "Wishlist" page.

The wishlist must survive a frontend restart, so it cannot live in the

frontend's memory. The cart service already stores each shopper's cart in

Redis by session ID; the wishlist should be stored the same way, which means

new gRPC methods on the cart service and a new contract with the frontend.

## Acceptance Criteria

* Every product card and product page has a heart button. Clicking it adds the

  product to the wishlist; clicking it again removes it. The heart is filled

  when the product is in the wishlist.
* The header shows a "Wishlist" link with the number of saved products.
* A new "Wishlist" page lists the saved products, newest first, with picture,

  name, price in the shopper's selected currency, a "Move to cart" button and a

  "Remove" button.
* "Move to cart" adds the product to the cart with quantity 1 and removes it

  from the wishlist.
* A shopper can save at most 50 products; saving a 51st shows "Your wishlist is

  full" and saves nothing.
* The wishlist is kept per shopper session in the cart service's Redis store,

  separate from the cart. Emptying the cart or placing an order does not change

  the wishlist.
* The wishlist survives a restart of the frontend and of the cart service.
* A product that the catalog no longer returns is left out of the Wishlist page,

  and the page still loads.
* If the cart service is down, product pages still load (hearts shown empty),

  and the Wishlist page shows an error message instead of a 500 page.
* The proto change is backward compatible: existing cart methods and callers

  (frontend, checkout) work unchanged.
* Tests in the cart service cover add, remove, list order, the 50-item limit

  and adding the same product twice. Tests in the frontend cover the heart

  state, the Wishlist page, "Move to cart" and the cart service being down.

## Out of scope

* Sharing a wishlist or keeping it across devices (there are no accounts).
* Price-drop or back-in-stock notifications.
