# HLD — Low-stock badge and sold-out add-to-cart block (PER-434)

## 1. Summary

The `catalog` service gains a per-product stock count and returns it in the `Product` message through a new, optional `stock` field. The `ui` frontend reads that field and does three things:

- It shows a badge on product cards and product pages.
- It disables "Add to cart" for sold-out products.
- It refuses to add a sold-out product on the server side.

`Product.stock` is declared with explicit field presence. This lets the frontend tell "the catalog said 0" (sold out) from "the catalog sent nothing" (an older catalog: no badge, adding allowed). A plain proto3 `int32` cannot tell these apart.

Both repos are Go. The change touches `protos/demo.proto` and the generated code in `catalog` and `ui` only. `recommendation-service` (Python) and `checkout` (Go) only read the catalog, so they need no code change.

## 2. Context and components

```mermaid
flowchart LR
  subgraph catalog
    PJ[products.json<br/>+ stock per product] --> CL[catalog_loader.go<br/>loadCatalogFromLocalFile]
    CL --> PC[product_catalog.go<br/>ListProducts / GetProduct / SearchProducts]
  end
  PC -- "Product{..., stock}" --> RPC[ui rpc.go<br/>getProducts / getProduct / searchCatalog]
  subgraph ui
    RPC --> H[handlers.go<br/>stock helper + home/search/product handlers]
    H --> T[templates<br/>product_card.html, product.html]
    ADD[addToCartHandler] -->|getProduct then guard| RPC
  end
  PC -. "field ignored" .-> REC[recommendation-service]
  PC -. "field ignored" .-> CHK[checkout]
```

| Component | Repo | Change |
|---|---|---|
| `protos/demo.proto` and regenerated `genproto/demo.pb.go` | catalog, ui | `Product` gains the optional `stock` field |
| `products.json` | catalog | Each product gets a `stock` value (seed data) |
| `catalog_loader.go`, `product_catalog.go` | catalog | No logic change expected (see §4.2) |
| `product_catalog_test.go` | catalog | New tests for reading and returning stock |
| `handlers.go` | ui | Stock helper, view data for cards and page, guard in `addToCartHandler` |
| `templates/product_card.html`, `templates/product.html` | ui | Badge and disabled button |
| `handlers_test.go` | ui | New tests for badges, button, refused add and missing stock |
| `recommendation-service`, `checkout` | — | No code change |

## 3. Contract: `Product.stock`

### 3.1 Definition

Add to `message Product` in `protos/demo.proto`:

```proto
optional int32 stock = <next unused field number>;
```

- **Field number.** Use the next unused number in `Product`. Verify the current highest number in `protos/demo.proto`, and never reuse a number.
- **Type.** `int32`, like `CartItem.quantity`.
- **Presence.** The proto3 `optional` keyword gives explicit presence. In the generated Go struct the field becomes `Stock *int32`. `GetStock()` returns 0 for an unset value, so the frontend and tests must check `p.Stock != nil` for presence and must not rely on `GetStock()` alone.
- **Meaning.** Units available. Set means the catalog knows the stock. Unset means unknown.

### 3.2 Backward compatibility (AC-2)

- Adding a field with a new number is wire compatible. Old clients skip unknown fields.
- `recommendation-service` (`demo_pb2.py`) and `checkout` (`genproto/demo.pb.go`) keep their current generated code. They continue to decode `Product` and ignore `stock`.
- The `ProductCatalogService` RPCs and the other messages are unchanged.

### 3.3 Distribution of the proto

`demo.proto` is copied into each repo, and there is no shared package. Update `protos/demo.proto` in `catalog` and `ui` identically, then run each repo's `genproto.sh` to regenerate. Check that the repo's `protoc` and `protoc-gen-go` versions support proto3 `optional` (generated files already use `SupportPackageIsVersion9`, so this is expected). The copies in `checkout` and `recommendation-service` are deliberately left as they are, and they can drift until those repos need the field.

## 4. Data and catalog behavior (catalog repo)

### 4.1 Stock storage and seed values (AC-1)

Stock lives in the catalog's product data, `products.json`, as a `stock` number on every product. This is the file the local loader (`loadCatalogFromLocalFile`) already reads into `pb.ListProductsResponse`.

| Product | Stock |
|---|---|
| "Mug" | 3 |
| "Salt & Pepper Shakers" | 0 |
| every other existing product | 20 |

Match products by name when editing the file, and verify the exact entries in `products.json`. A `"stock": 0` entry must be written explicitly. With presence tracking it parses as "set to 0", which means sold out, not "absent".

### 4.2 Reading and returning (AC-1, AC-2)

- `parseCatalog` in `product_catalog.go` fills the catalog from the loaded JSON. Verify that it parses with protojson, which fills `stock` from the new key once the generated code knows the field. If it uses a different parser, it must populate `Stock` with presence.
- `ListProducts`, `GetProduct` and `SearchProducts` already return `*pb.Product` values. Once `Stock` is populated they return it with no further logic change.
- **AlloyDB path (clarification, no new AC).** `loadCatalogFromAlloyDB` builds products from a database query that has no stock column. Stock is not stored anywhere today and the ticket does not ask for a schema change. On that path `stock` stays unset, so the frontend shows no badge and allows adding (AC-7 behavior). Verify in `catalog_loader.go` that the query does not set it.

### 4.3 Catalog tests (AC-8, catalog half)

In `product_catalog_test.go`, using the existing `TestMain` catalog setup:

1. **Seeded stock is read.** `GetProduct` (and/or `ListProducts`) returns `Stock` set and equal to 20 for a normal product, 3 for "Mug" and 0 for "Salt & Pepper Shakers". The zero case asserts `Stock != nil`, not only the value.
2. **Stock is returned in the response.** Every product in `ListProducts` has `Stock` set. `GetProduct` and `SearchProducts` results carry it too.

## 5. Frontend behavior (ui repo)

### 5.1 Stock classification rule

One small pure function in `handlers.go` is the single source of truth for the rule. For example, `stockInfoFor(p *pb.Product)` returns a value with a label and a sold-out flag. The name is not binding; the LLD fixes it.

| `Product.stock` | Label | Sold out? | Add allowed |
|---|---|---|---|
| unset (nil) | none | no | yes (AC-7) |
| 0 | "Sold out" | yes | no (AC-4, AC-5) |
| 1–5 | "Only N left", N = stock | no | yes (AC-3) |
| above 5 | none | no | yes (AC-6) |

Clarification: a negative value is outside the contract and the catalog never emits it. The helper treats a value of 0 or below as sold out, so the block fails safe.

### 5.2 Rendering (AC-3, AC-4, AC-6, AC-7)

- Views that render `templates/product_card.html` carry the helper's result. These are the home and search handlers, which each define a local `productView` type. Add a field for the stock info to each view type. Verify in `handlers.go` and in the templates which other templates include `product_card.html`. Each of them must supply the new field to the card.
- `productHandler` calls `renderProductPage`. The payload given to `templates/product.html` carries the helper's result for the displayed product.
- The helper is called from handlers, not through a new template function. This leaves the template `FuncMap` untouched, so existing handler tests that build their own templates are not affected.
- Templates:
  - They print the label as the badge only when a label exists.
  - On `product.html`, the "Add to cart" button is rendered `disabled` when the product is sold out.
  - If `product_card.html` renders an "Add to cart" control, it is disabled the same way. Verify in that file.
- Badge text is exactly "Only N left" and "Sold out".

### 5.3 Refusing the add (AC-5)

In `addToCartHandler`:

- After the payload is validated and the product is loaded (`fe.getProduct`), check the helper's sold-out flag.
- If the product is sold out, do not call `fe.insertCart`. Re-render the product page through `renderProductPage` with the error message "This product is sold out". Use the same status code and render path as the existing cart-limit refusal (`cartLimitMessage`). Verify in `handlers.go`.
- If the handler does not currently fetch the product before `insertCart`, add that fetch. The stock must come from the catalog, not from the posted form, so that posting the form directly is also refused.
- An unset stock does not block, and a failure to load the product keeps its current behavior.
- Only sold out (stock 0) is blocked. A quantity above the remaining stock for 1–5 is not checked, because no AC asks for it.

**Other add paths (clarification of AC-5).** `wishlistMoveHandler` also adds a product to the cart through `fe.insertCart`. It uses the same guard and refuses a sold-out product with "This product is sold out", through that handler's existing notice or error mechanism, and leaves the wishlist unchanged. Verify in `handlers.go`. The existing wishlist stubs (`wlCatalogStub`) return products with no stock, so their tests stay unaffected.

### 5.4 Frontend tests (AC-8, ui half)

In `handlers_test.go`, reusing the existing stub and fixture pattern (`homeCatalogStub`, `newHomeFrontend`, `cartCatalogStub`, `cartServiceStub`). The stubs return `pb.Product` values with `Stock` set through `proto.Int32(n)` or left nil.

1. Stock 1–5 shows "Only N left" on the card and on the page.
2. Stock 0 shows "Sold out" on the card and on the page, with the "Add to cart" button disabled.
3. Stock above 5 shows no badge on the card and on the page.
4. A product with no stock value shows no badge, and adding it to the cart succeeds.
5. Posting an add for a sold-out product is refused with "This product is sold out", and the cart stub records no `AddItem` call.

## 6. Per proposed ticket

### T1 — catalog: store stock and return it in `Product` (AC-1, AC-2, catalog half of AC-8)

- **Contract.** Add `optional int32 stock` to `Product` in `catalog/protos/demo.proto`, then regenerate `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go` with `genproto.sh`.
- **Data.** Add `stock` to every entry in `products.json` with the values in §4.1.
- **Code.** Confirm that `parseCatalog` and the RPC handlers carry the field through. No new RPC is added.
- **Tests.** The two checks in §4.3.
- **Order.** T1 comes first, because T2 needs the regenerated contract.

### T2 — ui: badges, disabled button, refused add (AC-3 to AC-7, ui half of AC-8)

- **Contract.** Apply the same `Product` change in `ui/protos/demo.proto` and regenerate `ui/genproto`.
- **Code.** The stock helper, the view and payload fields, and the guard in `addToCartHandler` (and `wishlistMoveHandler`) in `handlers.go`.
- **Templates.** `templates/product_card.html` and `templates/product.html`, plus any other template that includes the card.
- **Tests.** The five checks in §5.4.
- **Depends on** T1 for the `stock` field in the contract. Unit tests in `ui` use stubs, so they do not need a running catalog.

## 7. Impact on other repos

| Repo | Reads catalog via | Impact |
|---|---|---|
| `recommendation-service` | `ListProducts` (`recommendation_server.py`) | None. The unknown `stock` field is ignored. No code or proto change. |
| `checkout` | `GetProduct` (`main.go`) | None. It reads price only. Orders for sold-out products are not blocked here, because that is out of scope. No code or proto change. |
| `cart-service`, `ads-service`, `boutique`, `email`, `ship`, `payment`, `shop-assistant-service` | not a consumer of `Product.stock` | None. |

**Rollout compatibility matrix**

| catalog | ui | Result |
|---|---|---|
| new | new | Badges, disabled button and refusal work. |
| old (no `stock`) | new | Stock is unset, so there is no badge and adding is allowed (AC-7). |
| new | old | The old ui ignores the field and behaves as today. |
| new | recommendation-service, checkout (unchanged) | Field ignored, no change. |

The two repos can be deployed in either order.

## 8. Risks

| Risk | Mitigation |
|---|---|
| Plain proto3 `int32` would make "absent" and 0 indistinguishable, showing every old-catalog product as sold out. | Use `optional` presence and check `p.Stock != nil`. Tests cover both the zero case and the nil case. |
| `protoc` or `protoc-gen-go` in a repo does not support `optional`. | Check the versions used by `genproto.sh` before regenerating. Generated files already target gRPC `SupportPackageIsVersion9`. |
| The proto copies in `catalog` and `ui` diverge (field number or type). | Apply the identical diff in both repos. The LLD names the number. |
| A template that includes `product_card.html` is not given the new view field, so the card renders wrongly. | Search all templates and handlers for `product_card.html` use and update each one. |
| The add can still reach the cart through the wishlist move. | Apply the same guard in `wishlistMoveHandler` (§5.3). |
| Stock is not enforced at order time. | Accepted. Reducing stock on an order is out of scope. `checkout` is untouched. |
| Seed data is wrong for the "Mug" or "Salt & Pepper Shakers" entries (typo in the name). | The catalog test asserts the three seeded values. |
| The AlloyDB catalog source has no stock. | Stock is unset there, so the frontend shows no badge (AC-7 behavior). Stored AlloyDB stock is not part of this ticket. |

## 9. ADRs

**ADR-1 — Use proto3 `optional int32 stock` for the field.**
- Why: a missing value must differ from 0 (AC-7 against AC-4).
- Alternatives:
  - Plain `int32` loses presence.
  - A `google.protobuf.Int32Value` wrapper gives presence but needs an extra import and is awkward in JSON.
  - A separate `in_stock` boolean duplicates data and cannot carry "N left".
- Decision: `optional int32`. It is simple, backward compatible and has a pointer-based presence check in Go.

**ADR-2 — Stock is owned by the catalog and seeded in `products.json`.**
- Why: the ticket says the catalog owns product data and holds stock.
- Alternatives: stock in `cart-service` or in the frontend, which would split ownership.
- Decision: keep it in the catalog data file. A mutable store and stock decrement are future work.

**ADR-3 — The frontend enforces the sold-out rule on the server side.**
- Why: AC-5 requires a direct form post to be refused, so a disabled button alone is not enough.
- Decision: the guard reads stock from the catalog in `addToCartHandler`, and a single helper decides label and sold-out state for both display and refusal. The catalog and `checkout` do not enforce stock in this change.

**ADR-4 — Compute the badge in handlers, not in a template function.**
- Why: it keeps one rule in one place and avoids changing the template `FuncMap`, which tests may build separately.
- Decision: the helper result is passed to the templates as view data.

## 10. Acceptance criteria traceability

| AC | Where addressed |
|---|---|
| AC-1 stock count, seed values | §4.1, §4.2, T1 |
| AC-2 backward-compatible `stock` field | §3, §7 |
| AC-3 "Only N left" for 1–5 | §5.1, §5.2 |
| AC-4 "Sold out" and disabled button | §5.1, §5.2 |
| AC-5 refused add, "This product is sold out" | §5.3 |
| AC-6 no badge above 5 | §5.1, §5.2 |
| AC-7 missing stock: no badge, add allowed | §3.1, §5.1, §5.3, §7 |
| AC-8 tests | §4.3 (2 catalog checks), §5.4 (5 ui checks) |

## 11. Out of scope

- Reducing stock when an order is placed.
- Restocking or an admin page for stock.
- Behavior changes in `recommendation-service` and `checkout`.
