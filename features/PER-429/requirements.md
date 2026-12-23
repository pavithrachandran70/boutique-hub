# Requirements — PER-429: Wishlist so shoppers can save products for later

## Scope

Shoppers can save products to a per-session wishlist and view them later. The change spans the `cart-service` (stores the wishlist, separate from the cart, and exposes new methods to the frontend) and the `ui` (heart button, header link, Wishlist page, "Move to cart").

In scope:

- A heart button on every product card and product page that adds or removes the product from the wishlist, and shows whether the product is saved.
- A "Wishlist" link in the header with the number of saved products.
- A "Wishlist" page listing saved products, newest first, with picture, name, price in the shopper's selected currency, a "Move to cart" button and a "Remove" button.
- "Move to cart": adds the product to the cart with quantity 1 and removes it from the wishlist.
- A limit of 50 saved products per shopper.
- Storage per shopper session in the cart service's store, separate from the cart, kept across restarts of the frontend and of the cart service.
- Degraded behavior: a product the catalog no longer returns, and the cart service being down.
- Backward compatibility of the cart service contract for existing callers (frontend, checkout).
- Tests in the cart service and the frontend.

Existing code named by the ticket: the cart service (`CartService`, with methods `AddItem`, `GetCart`, `EmptyCart`) and the product catalog (`ProductCatalogService`, with `GetProduct`). The wishlist methods and contract are new; their names are decided in the HLD.

## Acceptance criteria

Ticket ACs are numbered in the order they appear in the ticket.

**AC-1 — Heart button on product cards and product pages**
- Given a shopper views a product card or a product page, When the page renders, Then a heart button is shown for that product.
- Given a product is not in the wishlist, When the shopper clicks its heart, Then the product is added to the wishlist and the heart is shown filled.
- Given a product is in the wishlist, When the shopper clicks its heart, Then the product is removed from the wishlist and the heart is shown empty.
- Given a product is in the wishlist, When a product card or product page for it is shown, Then its heart is filled.

**AC-2 — Header link with count**
- Given a shopper has N products in the wishlist, When any page with the header renders, Then the header shows a "Wishlist" link with the number N.
- Given the shopper adds or removes a product, When the next page renders, Then the number reflects the change.

**AC-3 — Wishlist page**
- Given a shopper has saved products, When they open the "Wishlist" page, Then the products are listed newest first (most recently saved at the top).
- Given the page lists a product, Then it shows the product's picture, name, and price in the shopper's selected currency, plus a "Move to cart" button and a "Remove" button.
- Given the shopper clicks "Remove" on a product, When the page reloads, Then the product is no longer listed and no longer counted in the header.

**AC-4 — Move to cart**
- Given a product is in the wishlist, When the shopper clicks "Move to cart", Then the product is added to the cart with quantity 1 and removed from the wishlist.

**AC-5 — 50-product limit**
- Given a shopper has 50 products in the wishlist, When they try to save a 51st product, Then the message "Your wishlist is full" is shown and nothing is saved (the wishlist still holds the same 50 products).

**AC-6 — Stored per session, separate from the cart**
- Given a shopper has a session, Then the wishlist is stored for that session in the cart service's store, separate from the cart.
- Given a shopper has products in the wishlist, When the cart is emptied or an order is placed, Then the wishlist is unchanged.

**AC-7 — Survives restarts**
- Given a shopper has products in the wishlist, When the frontend restarts, Then the same session still shows the same wishlist.
- Given a shopper has products in the wishlist, When the cart service restarts, Then the same session still shows the same wishlist.

**AC-8 — Product missing from the catalog**
- Given a saved product is no longer returned by the catalog, When the shopper opens the "Wishlist" page, Then that product is left out of the list and the page still loads with the remaining products.

**AC-9 — Cart service down**
- Given the cart service is down, When a shopper opens a product page, Then the page still loads and the hearts are shown empty.
- Given the cart service is down, When a shopper opens the "Wishlist" page, Then an error message is shown instead of a 500 page.

**AC-10 — Backward-compatible contract**
- Given the cart service contract is extended for the wishlist, When existing callers (frontend, checkout) use the existing cart methods (`AddItem`, `GetCart`, `EmptyCart`), Then they work unchanged, without modification.

**AC-11 — Tests**
- Given the cart service, Then automated tests cover: add, remove, list order, the 50-product limit, and adding the same product twice.
- Given the frontend, Then automated tests cover: heart state, the Wishlist page, "Move to cart", and the cart service being down.

### Clarifications (no new ACs)

- "Adding the same product twice" (AC-11) is a cart-service test case. The ticket does not state the expected outcome; the HLD decides it. The wishlist count and list must stay consistent with the 50-product limit (AC-5) and the header count (AC-2).
- Wishlist behavior in the degraded case where the cart service is down applies to reading the wishlist; hearts are shown empty because the state cannot be read (AC-9).
- "Price in the shopper's selected currency" (AC-3) uses the currency selection the frontend already provides to shoppers; this change adds no new currency behavior.

## Out of scope

- Sharing a wishlist or keeping it across devices (there are no accounts).
- Price-drop or back-in-stock notifications.
- Any change to the behavior of existing cart methods, checkout, or the catalog beyond what AC-10 requires (they stay unchanged).
- Quantities in the wishlist: a wishlist holds products, and "Move to cart" always uses quantity 1.

## Test plan

| Check | Repo | Verifies |
|---|---|---|
| Add a product to the wishlist | cart-service | AC-1, AC-6, AC-11 |
| Remove a product from the wishlist | cart-service | AC-1, AC-3, AC-11 |
| List returns newest first | cart-service | AC-3, AC-11 |
| 51st product is rejected, wishlist unchanged | cart-service | AC-5, AC-11 |
| Adding the same product twice | cart-service | AC-11 (outcome per HLD) |
| Wishlist is separate from the cart; emptying the cart leaves it unchanged | cart-service | AC-6 |
| Wishlist is kept after a cart service restart | cart-service | AC-7 |
| Existing cart methods still work unchanged | cart-service, checkout (existing callers) | AC-10 |
| Heart is filled/empty according to wishlist state; click toggles | ui | AC-1, AC-11 |
| Header shows "Wishlist" link with the count | ui | AC-2 |
| Wishlist page lists items newest first with picture, name, price, buttons | ui | AC-3, AC-11 |
| Wishlist page omits a product the catalog no longer returns and still loads | ui | AC-8 |
| "Move to cart" adds quantity 1 to the cart and removes from the wishlist | ui | AC-4, AC-11 |
| "Your wishlist is full" shown on the 51st product | ui | AC-5 |
| Cart service down: product pages load with empty hearts; Wishlist page shows an error message | ui | AC-9, AC-11 |
| Wishlist is kept after a frontend restart | ui | AC-7 |
