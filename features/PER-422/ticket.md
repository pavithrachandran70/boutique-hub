---
key: PER-422
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: Show a "Recently viewed" row on the home page
---

Shoppers who look at a few products and go back to the home page have to find

those products again by scrolling. Show the products they viewed most recently

in a "Recently viewed" row at the top of the home page.

This stays inside the frontend: the product catalog already returns everything

needed, and no other service or API changes. The work touches several parts of

the frontend (recording a view when a product page opens, keeping the list per

shopper, loading the products for the home page, rendering the row and styling

it), so it needs a file-by-file design before coding.

## Acceptance Criteria

* Opening a product page adds that product to the shopper's recently viewed

  list.
* The home page shows a "Recently viewed" row above the product grid with up to

  4 products, the most recent first.
* Viewing a product that is already in the list moves it to the front; it does

  not appear twice.
* Each product in the row shows its picture, name and price in the shopper's

  selected currency, and links to its product page.
* A shopper who has viewed nothing does not see the row.
* The list belongs to the shopper's browser session and is kept for 30 days;

  nothing is stored in a backend service.
* A product that the catalog no longer returns is left out of the row; the home

  page still loads.
* The row looks right on mobile (products scroll sideways) and on desktop.
* Tests cover adding a view, the order and the limit of 4, the duplicate case,

  the empty case and a product missing from the catalog.
* No new routes, no changes to any proto or to other services.
