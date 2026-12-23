---
key: PER-434
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: 'Title: Show a low-stock badge and block adding sold-out products'
---

Shoppers cannot tell when a product is about to sell out or has sold out, and

can add sold-out products to their cart. Show stock on product cards and pages.

Stock is not stored anywhere today. The product catalog service owns product

data, so it should hold each product's stock and return it with the product.

That means a contract change between the product catalog service and the

frontend: the Product message needs a stock count.

## Acceptance Criteria

* Each product in the catalog's product data has a stock count. Existing

  products start with stock 20, except "Mug" with 3 and "Salt & Pepper Shakers"

  with 0, so each case can be seen.
* The Product message gains a stock field. The change is backward compatible:

  callers that ignore the field keep working.
* A product with stock 1–5 shows "Only N left" on its product card and product

  page.
* A product with stock 0 shows "Sold out" on its card and page, and its "Add to

  cart" button is disabled.
* Adding a sold-out product to the cart through the frontend (for example by

  posting the form directly) is refused with the message "This product is sold

  out", and nothing is added.
* A product with stock above 5 shows no badge.
* If the catalog returns no stock value (an older version), the frontend shows

  no badge and allows adding to the cart.
* Tests in the catalog cover reading the stock and returning it. Tests in the

  frontend cover each badge, the disabled button, the refused add and a missing

  stock value.

## Out of scope

* Reducing stock when an order is placed.
* Restocking or an admin page for stock.
