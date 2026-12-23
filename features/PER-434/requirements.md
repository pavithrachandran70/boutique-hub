# Requirements — Low-stock badge and sold-out add-to-cart block

## Scope

Shoppers currently cannot tell when a product is about to sell out or has sold out, and can add sold-out products to their cart. This change adds a stock count to each product and uses it in the shop.

In scope:

- The product catalog service (`catalog`) holds a stock count for each product and returns it with the product.
- The `Product` message between the product catalog service and the frontend (`ui`) gains a `stock` field. The change is backward compatible: callers that ignore the field keep working.
- Existing products start with stock 20, except "Mug" with 3 and "Salt & Pepper Shakers" with 0, so each case can be seen.
- Product cards and product pages show a stock badge:
  - "Only N left" for stock 1–5.
  - "Sold out" for stock 0, with the "Add to cart" button disabled.
  - No badge for stock above 5.
- The frontend refuses to add a sold-out product to the cart, even when the form is posted directly, with the message "This product is sold out". Nothing is added.
- When the catalog returns no stock value (an older version), the frontend shows no badge and allows adding to the cart.
- Automated tests in the catalog and in the frontend cover the behavior above.

The repos `recommendation-service` and `checkout` only read the product catalog. They need no behavior change; because the contract change is backward compatible they keep working.

## Acceptance criteria

The ticket's acceptance criteria are numbered AC-1 to AC-8 in the order they are listed in the ticket.

**AC-1 — Stock count in the catalog's product data**
- Given the catalog's product data
- When any product is read
- Then it has a stock count
- And existing products have stock 20, except "Mug" with stock 3 and "Salt & Pepper Shakers" with stock 0

**AC-2 — `Product` message gains a `stock` field, backward compatible**
- Given the `Product` message between the product catalog service and the frontend
- When the contract is changed
- Then the `Product` message has a `stock` field carrying the stock count
- And callers that ignore the field keep working

**AC-3 — Low-stock badge**
- Given a product with stock from 1 to 5
- When a shopper views its product card or its product page
- Then the card and the page show "Only N left", where N is the stock count

**AC-4 — Sold-out badge and disabled button**
- Given a product with stock 0
- When a shopper views its product card or its product page
- Then the card and the page show "Sold out"
- And the "Add to cart" button is disabled

**AC-5 — Refused add of a sold-out product**
- Given a product with stock 0
- When an add to the cart is made through the frontend (for example by posting the form directly)
- Then the add is refused with the message "This product is sold out"
- And nothing is added to the cart

**AC-6 — No badge above 5**
- Given a product with stock above 5
- When a shopper views its product card or its product page
- Then no badge is shown

**AC-7 — Missing stock value**
- Given the catalog returns no stock value for a product (an older version)
- When a shopper views its product card or its product page
- Then no badge is shown
- And adding the product to the cart is allowed

**AC-8 — Tests**
- Given the catalog and the frontend
- When their test suites run
- Then the catalog tests cover reading the stock and returning it
- And the frontend tests cover each badge ("Only N left", "Sold out", no badge above 5), the disabled button, the refused add and a missing stock value

## Out of scope

- Reducing stock when an order is placed.
- Restocking or an admin page for stock.
- Changes to the behavior of `recommendation-service` and `checkout`, which only read the catalog.

## Test plan

| Check | Repo | Verifies |
|---|---|---|
| Reading the stock of each product returns the seeded values (20, Mug 3, Salt & Pepper Shakers 0) | catalog | AC-1, AC-8 |
| Products returned by the catalog carry the `stock` field | catalog | AC-2, AC-8 |
| Stock 1–5 shows "Only N left" on the card and on the page | ui | AC-3, AC-8 |
| Stock 0 shows "Sold out" on the card and on the page, with "Add to cart" disabled | ui | AC-4, AC-8 |
| Posting an add for a sold-out product is refused with "This product is sold out" and the cart is unchanged | ui | AC-5, AC-8 |
| Stock above 5 shows no badge on the card and on the page | ui | AC-6, AC-8 |
| A product with no stock value shows no badge and can be added to the cart | ui | AC-7, AC-8 |
