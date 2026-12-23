# Proposed tickets

## T1
- title: Store stock per product in the catalog and return it in the Product message
- repo: catalog
- ac: AC-1 (stock count on every product; seeded 20, "Mug" 3, "Salt & Pepper Shakers" 0), AC-2 (the `Product` message gains a backward-compatible `stock` field), and the catalog half of AC-8 (tests for reading the stock and returning it)

## T2
- title: Show low-stock and sold-out badges, disable "Add to cart" and refuse adding sold-out products
- repo: ui
- ac: AC-3 ("Only N left" for stock 1–5 on card and page), AC-4 ("Sold out" for stock 0 on card and page, with "Add to cart" disabled), AC-5 (a direct add of a sold-out product is refused with "This product is sold out" and nothing is added), AC-6 (no badge above 5), AC-7 (no stock value: no badge, adding allowed), and the frontend half of AC-8 (tests for each badge, the disabled button, the refused add and a missing stock value). Depends on T1 for the `stock` field in the contract.
