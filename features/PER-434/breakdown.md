# Breakdown — Low-stock badge and sold-out add-to-cart block (PER-434)

## Execution order

1. Story 1 — `catalog`: store stock per product and return it in `Product` (provider of the contract and data)
2. Story 2 — `ui`: show stock badges, disable "Add to cart" and refuse sold-out adds (consumer; depends on Story 1)

`recommendation-service` and `checkout` only read the catalog and ignore the new field, so they get no story.

### Story 1: The catalog holds a stock count for each product and returns it in the `Product` message

**Repo:** `catalog`

#### Context
Stock is not stored anywhere today. The catalog owns product data, so it must hold each product's stock and return it with the product. This story provides the contract change (`Product.stock`) and the seed data that the frontend story consumes.

#### Scope
- `protos/demo.proto`
- `genproto/demo.pb.go` (regenerated)
- `genproto/demo_grpc.pb.go` (regenerated, no diff expected)
- `products.json`
- `product_catalog_test.go`

#### Implementation Pointers
- `protos/demo.proto`, `message Product`: add `optional int32 stock = 7;` (the highest existing number is 6, `categories`). Use explicit presence so that "absent" can be told from 0. Story 2 must copy the same number and type.
- `genproto/demo.pb.go`: regenerate with `protoc` and `protoc-gen-go`, so that `Product` gains `Stock *int32` and `GetStock()`. `genproto.sh` points to `../../protos`, so run the same `protoc` command against the local `protos/demo.proto` if that path does not exist. Do not hand-edit generated files.
- `products.json`: add a `stock` value to all 9 products. "Mug" (`6E92ZMYYFZ`) gets 3, "Salt & Pepper Shakers" (`LS4PSXUNUM`) gets 0 (written explicitly as `"stock": 0`), and all others get 20. Regenerate `genproto` first, because `loadCatalogFromLocalFile` (using `jsonpb.Unmarshal`) rejects unknown keys.
- `product_catalog.go` (`parseCatalog`, `ListProducts`, `GetProduct`, `SearchProducts`) and `catalog_loader.go`: no logic change is expected, because they already return the loaded `*pb.Product` values. Verify this in those files.
- The AlloyDB path (`loadCatalogFromAlloyDB`) has no stock column; `Stock` stays unset there. This is a clarification, not a new change.
- `product_catalog_test.go`: add `TestSeededStockIsRead` and `TestStockIsReturnedInResponses`.

#### Acceptance Criteria
1. Given the catalog's product data, when any product is read, then it has a stock count; existing products have stock 20, except "Mug" with 3 and "Salt & Pepper Shakers" with 0. (AC-1)
2. Given the `Product` message between the product catalog service and the frontend, when the contract is changed, then `Product` has a `stock` field carrying the stock count, and callers that ignore the field keep working. (AC-2)
3. Given the catalog's test suite, when it runs, then it covers reading the stock and returning it. (AC-8, catalog half)

#### Dependencies
`None`

#### Out of Scope
- Anything in the frontend: badges, the disabled button and the refused add (Story 2).
- Reducing stock when an order is placed, restocking, and an admin page for stock.
- A stock column or schema change for AlloyDB.
- Code changes in `recommendation-service` and `checkout`.

#### Verification Approach
2 tests, both in `product_catalog_test.go`:
1. `TestSeededStockIsRead` — loads `products.json` through `loadCatalogFromLocalFile`; `GetProduct` returns `Stock != nil` with 3 for `6E92ZMYYFZ` ("Mug"), 0 for `LS4PSXUNUM` ("Salt & Pepper Shakers") and 20 for a normal product such as `OLJCESPC7Z`; every loaded product has `Stock != nil`.
2. `TestStockIsReturnedInResponses` — with products built using `proto.Int32(n)` (including 0 and one left unset), `ListProducts`, `GetProduct` and `SearchProducts` preserve `Stock`, including `Stock != nil` with value 0 and nil for the unset one.

### Story 2: Shoppers see low-stock and sold-out badges, "Add to cart" is disabled for sold-out products, and sold-out adds are refused

**Repo:** `ui`

#### Context
Shoppers cannot tell when a product is about to sell out or has sold out, and can add sold-out products to their cart. This story reads the new `stock` field from the catalog (Story 1) and shows it on product cards and pages, and refuses sold-out adds on the server side.

#### Scope
- `protos/demo.proto`
- `genproto/demo.pb.go` (regenerated)
- `genproto/demo_grpc.pb.go` (regenerated, no diff expected)
- `handlers.go`
- `templates/product_card.html`
- `templates/product.html`
- `templates/home.html`, `templates/search.html` (verify only; edit only if they do not pass the card view data through)
- `static/styles/styles.css` (optional badge style)
- `handlers_test.go`

#### Implementation Pointers
- `protos/demo.proto`, `message Product`: add `optional int32 stock = 7;`, identical to the `catalog` copy from Story 1. Regenerate `genproto/demo.pb.go`. `genproto.sh` points to `../../protos`, so run `protoc` against the local `protos/demo.proto` if that path does not exist.
- `handlers.go`: add the helper `stockInfoFor(p *pb.Product) stockInfo` (with `type stockInfo struct { Label string; SoldOut bool }`) as the single source of the rule. Presence is checked with `p.Stock != nil` and not with `GetStock()`. Nil gives no label and not sold out. A value of 0 or below gives "Sold out" and sold out. 1–5 gives "Only N left". Above 5 gives no label.
- `handlers.go`, `homeHandler` and `searchHandler`: add a `Stock stockInfo` field to each local `productView` and set it from `stockInfoFor`.
- `handlers.go`, `renderProductPage`: add `stock_label` and `sold_out` to the payload passed to `product.html`.
- `handlers.go`, `addToCartHandler`: after `fe.getProduct` and before `fe.insertCart`, if `stockInfoFor(p).SoldOut`, call `fe.renderProductPage(w, r, log, p, "This product is sold out")` and return without calling `insertCart`. A `getProduct` failure keeps its current behavior.
- `handlers.go`, `wishlistMoveHandler`: apply the same guard before its `fe.insertCart`, surface "This product is sold out" through the handler's existing notice or error mechanism, and leave the wishlist unchanged. Verify in `handlers.go`.
- `templates/product_card.html`: print the badge when `.Stock.Label` is non-empty. It has no "Add to cart" control to disable (verify).
- `templates/product.html`: print the badge when `stock_label` is set, and render the "Add To Cart" button `disabled` when `sold_out` is true.
- `handlers_test.go`: add the five tests below, reusing `homeCatalogStub`, `newHomeFrontend`, `cartCatalogStub` and a cart stub that records `AddItem` (extend one without breaking existing tests, or use the recording pattern of `wlCartStub`).

#### Acceptance Criteria
1. Given a product with stock from 1 to 5, when a shopper views its product card or its product page, then both show "Only N left", where N is the stock count. (AC-3)
2. Given a product with stock 0, when a shopper views its product card or its product page, then both show "Sold out" and the "Add to cart" button is disabled. (AC-4)
3. Given a product with stock 0, when an add to the cart is made through the frontend (for example by posting the form directly), then the add is refused with the message "This product is sold out" and nothing is added to the cart. (AC-5)
4. Given a product with stock above 5, when a shopper views its product card or its product page, then no badge is shown. (AC-6)
5. Given the catalog returns no stock value for a product (an older version), when a shopper views its product card or its product page, then no badge is shown and adding the product to the cart is allowed. (AC-7)
6. Given the frontend's test suite, when it runs, then it covers each badge, the disabled button, the refused add and a missing stock value. (AC-8, frontend half)

#### Dependencies
- Story 1 — provides the `Product.stock` field (number 7, `optional int32`) and the seeded values that this story consumes. This story's tests use stubs, so they need no running catalog.

#### Out of Scope
- Storing stock, seed data and the catalog tests (Story 1).
- Reducing stock when an order is placed, restocking, and an admin page for stock.
- Checking the quantity against the remaining stock for stock 1–5.
- Changes in `recommendation-service` and `checkout`.

#### Verification Approach
5 tests, all in `handlers_test.go`:
1. Stock 1–5 (for example 1, 3 and 5) shows "Only N left" on the card and on the page.
2. Stock 0 shows "Sold out" on the card and on the page, and the page's "Add To Cart" button is rendered `disabled`.
3. Stock above 5 (for example 6 and 20) shows no badge on the card or on the page.
4. A product with no stock value shows no badge on the card or on the page, and posting an add succeeds (302 to `/cart`, and the cart stub records an `AddItem`).
5. Posting an add for a sold-out product returns the product page with "This product is sold out", and the cart stub records no `AddItem` call.

## Cross-story dependencies

- Story 2 depends on Story 1 for the `Product.stock` contract. The field number (7) and type (`optional int32`) must be identical in `catalog/protos/demo.proto` and `ui/protos/demo.proto`.
- Deployment order does not matter: a new `ui` with an old catalog sees no stock value (no badge, adding allowed); an old `ui` with a new catalog ignores the field.
- Each story contains its own tests (2 in Story 1, 5 in Story 2), giving 7 verification checks in total, matching the 2 catalog and 5 frontend checks of the test plan.

## Risks

- Plain proto3 `int32` would make "absent" and 0 look the same, so an old catalog's products would show as sold out. Mitigation: use `optional` and check `p.Stock != nil`; tests cover both nil and 0.
- Editing `products.json` before regenerating `genproto` makes catalog loading fail on the unknown `stock` key. Mitigation: regenerate first (Story 1).
- `genproto.sh` uses a `../../protos` path that may not exist in the standalone repos. Mitigation: run `protoc` against the local `protos/demo.proto`.
- The wishlist move could bypass the sold-out guard. Mitigation: Story 2 guards `wishlistMoveHandler` as well.
- A template that includes `product_card.html` may not get the new view field. Mitigation: Story 2 checks every template that uses the card and covers the home and search cases in tests.
- Stock is not enforced at order time. Accepted; reducing stock on an order is out of scope.

## Open questions

- None that change an acceptance criterion. The cart stub that records `AddItem` for Story 2's tests is chosen in the story's LLD.
