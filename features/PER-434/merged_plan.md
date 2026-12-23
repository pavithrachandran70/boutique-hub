# Merged plan — PER-434

Execution order (2 ticket(s)):

1. `T1`
2. `T2`

Specs (2): `specs/T1.md`, `specs/T2.md`

---

## Spec `specs/T1.md`

# T1 — catalog: store stock per product and return it in `Product`

Repo: `catalog`
Covers: AC-1, AC-2 and the catalog half of AC-8 (HLD §3, §4, §6 T1).
Depends on: nothing. T2 (`ui`) depends on this ticket for the contract.

## 1. Stack

Taken from the repo tree and the code (`repo-context/catalog.md` has no stack description).

- Go service in `package main`. Files: `server.go`, `product_catalog.go`, `catalog_loader.go`, `go.mod`.
- gRPC service `ProductCatalogService` with `ListProducts`, `GetProduct` and `SearchProducts`. Generated code is in `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go`, Go package `hipstershop`, imported as `pb`.
- Catalog data is loaded in `catalog_loader.go`:
  - `loadCatalogFromLocalFile` reads `products.json` with `jsonpb.Unmarshal` from `github.com/golang/protobuf/jsonpb` into `*pb.ListProductsResponse`.
  - `loadCatalogFromAlloyDB` is used when `ALLOYDB_CLUSTER_NAME` is set.
- Tests are in `product_catalog_test.go`, using standard `testing`. A package-level `mockProductCatalog` is built in `TestMain`. The existing tests build `productCatalog` literals directly.
- The test and lint commands are empty in `repo-context`. Use `go test ./...` from the repo root. Verify in the repo's CI or README.
- The `genproto/demo.pb.go` header shows `protoc-gen-go v1.34.2` and `protoc v6.31.1`. Both support proto3 `optional`.

## 2. Contract

### 2.1 Proto change

In `protos/demo.proto`, add one field to `message Product`. The highest existing number is 6 (`categories`), so the next unused number is 7:

```proto
message Product {
    string id = 1;
    string name = 2;
    string description = 3;
    string picture = 4;
    Money price_usd = 5;
    repeated string categories = 6;

    // Units available. Unset means the catalog does not know the stock.
    optional int32 stock = 7;
}
```

- Keep the existing `categories` comment and fields as they are. Add only the new field.
- Field number 7 and the type `optional int32` must be identical in `ui/protos/demo.proto` (T2). Never reuse a number.
- Generated Go in `genproto/demo.pb.go`:
  - `Product` gains `Stock *int32` with the tag `protobuf:"varint,7,opt,name=stock,proto3,oneof"`.
  - `GetStock() int32` returns 0 when unset, so presence must be checked with `p.Stock != nil`.
- No RPC, request message or other message changes. `demo_grpc.pb.go` is regenerated, but no diff is expected.

### 2.2 Regeneration

- `genproto.sh` uses `protodir=../../protos`, a monorepo layout that this standalone repo does not have. Run the same `protoc` command with `--proto_path=protos` and source `protos/demo.proto`. Keep `--go_opt=paths=source_relative`, `--go-grpc_out` and `--go-grpc_opt=paths=source_relative`, with output to `./genproto`.
- Do not hand-edit the generated files. The raw descriptor must be regenerated.
- Check the installed `protoc` and `protoc-gen-go` versions. The result must still carry `protoc-gen-go v1.34.2`/`protoc v6.31.1` or newer, and no unrelated diff may appear in the generated files.

### 2.3 Backward compatibility (AC-2)

- Adding field 7 is wire compatible. Old callers skip the unknown field.
- `recommendation-service` (Python `demo_pb2.py`) and `checkout` (`genproto/demo.pb.go`) keep their own generated copies and are not changed. They decode `Product` and ignore `stock`.

## 3. Data and behavior

### 3.1 Seed data (AC-1)

Add `"stock": <n>` to every product in `products.json`. The values:

| Product (`name`) | `id` | `stock` |
|---|---|---|
| Mug | `6E92ZMYYFZ` | 3 |
| Salt & Pepper Shakers | `LS4PSXUNUM` | 0 |
| Sunglasses, Tank Top, Watch, Loafers, Hairdryer, Candle Holder, Bamboo Glass Jar | `OLJCESPC7Z`, `66VCHSJNUP`, `1YMWWN1N4O`, `L9ECAV7KIM`, `2ZYFJ3GM2N`, `0PUK6V6EV0`, `9SIQT8TOJO` | 20 |

- All 9 products get the key. `"stock": 0` must be written explicitly for the shakers.
- With `optional`, 0 parses as "set to 0" (sold out), which is different from the key being absent.
- Order matters. `jsonpb.Unmarshal` rejects unknown JSON keys by default (`AllowUnknownFields` is false). Regenerate `genproto` before editing `products.json`, or loading the catalog fails with a parse error.
- Verify in `go.mod` that the `github.com/golang/protobuf` version delegates to protobuf-go. Then `jsonpb` fills `Stock` with presence from the `stock` key. The new test in §5 proves this.

### 3.2 Reading and returning (AC-1, AC-2)

- `product_catalog.go` and `catalog_loader.go` need no logic change.
  - `parseCatalog` calls `loadCatalog`, which calls `loadCatalogFromLocalFile` and fills the `pb.Product` values.
  - `ListProducts`, `GetProduct` and `SearchProducts` return those same `*pb.Product` values, so `Stock` is returned once it is populated.
- AlloyDB path (clarification, no new AC): `loadCatalogFromAlloyDB` selects fixed columns and has no stock column. `Stock` stays nil there. The frontend then shows no badge and allows adding (AC-7 behavior). Do not change the query or the schema.

## 4. File touch list

From `repo-tree/catalog`. All files exist.

| File | Change |
|---|---|
| `protos/demo.proto` | Add `optional int32 stock = 7;` to `Product` |
| `genproto/demo.pb.go` | Regenerated: `Product.Stock *int32`, `GetStock()` |
| `genproto/demo_grpc.pb.go` | Regenerated, no diff expected |
| `products.json` | Add `stock` to all 9 products (§3.1) |
| `product_catalog_test.go` | New tests (§5) |

Not changed: `product_catalog.go`, `catalog_loader.go`, `server.go`, `genproto.sh`, `Dockerfile`. Verify in `Dockerfile` that `products.json` is already copied into the image.

Other repos: no changes in `recommendation-service` or `checkout`. They only read the catalog (`ListProducts` and `GetProduct`) and ignore the new field.

## 5. Tests (AC-8, catalog half)

Add 2 tests to `product_catalog_test.go`. This matches the 2 catalog checks in the HLD (§4.3).

1. **`TestSeededStockIsRead`**
   - Load `products.json` into a fresh `productCatalog`, by calling `loadCatalogFromLocalFile(&pc.catalog)`. `go test` runs in the package directory, so the relative path resolves. `log` is initialised in `server.go`.
   - Call `GetProduct` for `6E92ZMYYFZ`, `LS4PSXUNUM` and one 20-stock product such as `OLJCESPC7Z`.
   - Assert `Stock != nil` for each, and that `*Stock` is 3, 0 and 20 respectively.
   - The zero case asserts presence as well as the value.
   - Also assert that every product in the loaded catalog has `Stock != nil`, which covers all 9 entries (AC-1).

2. **`TestStockIsReturnedInResponses`**
   - Build a `productCatalog` literal with products carrying `Stock` set via `proto.Int32(n)` (package `google.golang.org/protobuf/proto`, an existing transitive dependency; verify in `go.mod`), including a product with `Stock` set to 0 and one left nil.
   - Assert that `ListProducts`, `GetProduct` and `SearchProducts` results preserve `Stock` for each product, including `Stock != nil` with value 0 for the zero product, and nil for the unset one (AC-2).

The existing tests are unaffected, because their `pb.Product` literals have no `Stock`.

## 6. Risks

| Risk | Mitigation |
|---|---|
| `jsonpb` rejects `"stock"` if `products.json` is edited before regeneration | Regenerate first (§3.1). The seed test fails loudly if parsing breaks. |
| `genproto.sh` path (`../../protos`) does not exist in this repo | Run `protoc` with `--proto_path=protos` (§2.2). |
| Regeneration introduces unrelated diffs from tool-version drift | Use the versions recorded in the generated header and review the diff to `demo.pb.go` and `demo_grpc.pb.go`. |
| A plain `int32` is used by mistake, so 0 and "absent" look the same | Use `optional`. Tests assert `Stock != nil` for the 0 case. |
| The field number or type diverges from the `ui` copy (T2) | Number 7 and `optional int32` are fixed here and must be copied exactly. |
| A name typo in the seed data gives the wrong product 3 or 0 stock | `TestSeededStockIsRead` asserts the three values by ID. |
| The AlloyDB catalog has no stock | Stock stays unset there and the frontend treats it as unknown. Adding stock to AlloyDB is out of scope. |
| Orders do not reduce stock | Out of scope for this ticket. |

## 7. Out of scope

- Reducing stock when an order is placed.
- Restocking or an admin page for stock.
- A stock column or schema change for AlloyDB.
- Code changes in `recommendation-service` and `checkout`.

## Spec `specs/T2.md`

# T2 tech stub: ui, show stock badges, disable "Add to cart" and refuse sold-out adds

Repo: `ui` (remote `boutique-frontend`, base branch `main`). Depends on T1 (catalog), which adds the `stock` field and the seed data.

## 1. Stack

`repo-context/ui.md` has no stack text and empty test and lint commands. The stack below comes from the repo tree and outline only.

- **Language:** Go. The repo has `go.mod`, `main.go`, `handlers.go` and `rpc.go`, and the package is `main`.
- **HTTP:** `net/http` handlers on `frontendServer` (`gorilla/mux` for routes).
- **Templates:** `html/template`, parsed from `templates/*.html` into the package-level `templates`. The `FuncMap` has `renderMoney` and `renderCurrencyLogo`. This change does not touch it.
- **RPC:** gRPC clients generated into `genproto/` (`demo.pb.go`, `demo_grpc.pb.go`, from `protos/demo.proto`). The catalog client is `pb.NewProductCatalogServiceClient(fe.productCatalogSvcConn)`, used in `rpc.go`.
- **Tests:** Go `testing` with `httptest`, in `handlers_test.go` and `wishlist_test.go`. They use in-process gRPC stubs such as `homeCatalogStub`, `cartCatalogStub`, `wlCatalogStub`, `wlCartStub` and `cartServiceStub`.
- **Codegen:** `genproto.sh` runs `protoc` with `protoc-gen-go` and `protoc-gen-go-grpc`.

## 2. Contract

### 2.1 `Product.stock` (identical to T1)

In `protos/demo.proto`, add to `message Product` after `categories = 6`:

```proto
// Units available. Unset means the catalog does not know the stock.
optional int32 stock = 7;
```

- `Product` currently uses field numbers 1–6, so the next unused number is 7. T1 must use the same number and type in `catalog/protos/demo.proto`.
- `optional` gives explicit presence. After regeneration the Go struct has `Stock *int32`.
- `GetStock()` returns 0 for an unset value, so code must check `p.Stock != nil` for presence. It must not decide from `GetStock()` alone.
- Wire compatibility: the field is additive. No RPC signature or other message changes.
- Regenerate `genproto/demo.pb.go`. Regenerate `genproto/demo_grpc.pb.go` too, with no expected diff.
- `genproto.sh` uses `protodir=../../protos`. That path may not exist in this standalone repo, so verify it. If it does not, run `protoc` against the local `protos/demo.proto`.

### 2.2 Stock classification rule (single source of truth)

One pure helper in `handlers.go`. The name is a proposal for the LLD to confirm: `stockInfoFor(p *pb.Product) stockInfo`, with `type stockInfo struct { Label string; SoldOut bool }`.

| `p.Stock` | `Label` | `SoldOut` | Add allowed |
|---|---|---|---|
| `nil` (absent) | "" | false | yes (AC-7) |
| `<= 0` (0 per contract, negative fails safe) | "Sold out" | true | no (AC-4, AC-5) |
| 1–5 | `Only N left` (N = stock) | false | yes (AC-3) |
| `> 5` | "" | false | yes (AC-6) |

A stock of 1 renders as "Only 1 left". No other label text is used.

### 2.3 View and template data

- `homeHandler` and `searchHandler` each define a local `productView{Item, Price}`. Add `Stock stockInfo` to both, set from `stockInfoFor(p)` where the views are built. `product_card.html` reads `.Stock.Label` for each product.
- `renderProductPage` adds two keys to the payload for `product.html`: `"stock_label"` (string) and `"sold_out"` (bool), from `stockInfoFor(p)`.
- No change to the template `FuncMap`.

### 2.4 Refusal behavior (AC-5)

- **`addToCartHandler`:** it already calls `fe.getProduct` after `payload.Validate()` and before `fe.insertCart`. Insert the guard between them: if `stockInfoFor(p).SoldOut`, log at debug level, call `fe.renderProductPage(w, r, log, p, "This product is sold out")`, and return without calling `insertCart`.
  - This is the same render path as the cart-limit refusal, which goes through `cartLimitMessage` and re-renders with the HTTP status from the default render.
  - The stock comes from the catalog, not from the form.
  - A `getProduct` failure keeps its current 500 behavior. An absent stock never blocks.
- **`wishlistMoveHandler`:** it also reaches `fe.insertCart`. Apply the same guard there, and surface "This product is sold out" through that handler's existing notice or error mechanism (`wishlistRedirect` / `renderWishlistPage` with `errorMessage`). The wishlist must stay unchanged on refusal. The handler body is not in the supplied files, so verify it in `handlers.go`.
- **Quantity:** only stock 0 blocks. Quantity against remaining stock for 1–5 is not checked, because no AC asks for it.

## 3. File touch list

Every path is in the `ui` repo tree.

| File | Change |
|---|---|
| `protos/demo.proto` | Add `optional int32 stock = 7;` to `Product`. |
| `genproto/demo.pb.go` | Regenerate (the `Product` struct gains `Stock *int32` and `GetStock()`). |
| `genproto/demo_grpc.pb.go` | Regenerate. No diff expected. |
| `handlers.go` | Add `stockInfo` and `stockInfoFor`. Add `Stock` to the `productView` types in `homeHandler` and `searchHandler`. Add `stock_label` and `sold_out` to the `renderProductPage` payload. Add the sold-out guard to `addToCartHandler` and `wishlistMoveHandler`. |
| `templates/product_card.html` | Print the badge when `.Stock.Label` is non-empty. This template currently has no "Add to cart" control, so there is nothing to disable on the card. |
| `templates/product.html` | Print the badge when `$.stock_label` is set. Add `{{ if $.sold_out }}disabled{{ end }}` to the "Add To Cart" button, and to the quantity `select` beside the existing `at_limit` check. The existing `error_message` block already shows the refusal text. |
| `templates/home.html`, `templates/search.html` | Verify only. They include the `product_cards` template and must pass the `productView` with the new field (the `range $.products` data). Edit only if they build the card data differently. |
| `templates/recommendations.html`, `templates/wishlist.html` | Verify only. If they render product cards with their own view types, the card badge is not required by the ACs. Leave them unchanged unless they include `product_card.html`. |
| `static/styles/styles.css` | Optional: small badge style. No AC requires styling. |
| `handlers_test.go` | Add the five checks in §4. |
| `wishlist_test.go` | No change expected. `wlCatalogStub` returns products with no stock, so existing tests are unaffected. Verify. |

No change in `rpc.go`, `main.go`, `validator/`, or other repos. `getProducts`, `getProduct` and `searchCatalog` already return `*pb.Product`, so `Stock` comes through once the generated code has it.

## 4. Tests (AC-8, ui half: 5 checks, matching the HLD)

Reuse the existing stub and fixture style (`homeCatalogStub`, `newHomeFrontend`, `homeRequest`, `cartCatalogStub`, `cartServiceStub`, and the `wl*` helpers). Set stock on stub products with `proto.Int32(n)`, or leave it nil. If `google.golang.org/protobuf/proto` is not yet a direct import, check `go.mod`.

1. **Stock 1–5:** the card (home) and the product page show "Only N left", for example with stock 3 and with stock 1 and 5 at the boundaries.
2. **Stock 0:** the card and the page show "Sold out", and the page's "Add To Cart" button is rendered `disabled`.
3. **Stock above 5:** for example 6 and 20, neither the card nor the page shows a badge.
4. **No stock value (nil):** no badge on the card or the page, and a POST to add the product succeeds (302 to `/cart`, and the cart stub records an `AddItem`).
5. **Refused add:** a POST for a sold-out product returns the product page containing "This product is sold out", and the cart stub records no `AddItem` call.

The existing cart-stub types may not record `AddItem` calls (`cartServiceStub` shows only `GetCart`). `wlCartStub` does record them (`callList`). The LLD must pick a stub that records `AddItem`, or extend one without breaking existing tests. A helper test for `stockInfoFor` may sit inside checks 1–4.

## 5. Impact on other repos

- **catalog (T1):** must ship the same `stock = 7` definition, plus the seed values: 20 for all products, "Mug" 3, "Salt & Pepper Shakers" 0. T2's unit tests use stubs and do not need a running catalog.
- **recommendation-service:** reads `ListProducts` through its own generated `demo_pb2.py`. It ignores the new field. No code or proto change.
- **checkout:** reads `GetProduct` for price through its own `genproto/demo.pb.go`. It ignores the new field. No code or proto change. It does not block orders of sold-out products, because that is out of scope.
- **Rollout:** deploy order does not matter. New ui with an old catalog gets `Stock == nil`, so there is no badge and adding is allowed. Old ui with a new catalog ignores the field.

## 6. Risks

| Risk | Mitigation |
|---|---|
| `GetStock()` treated as presence, which would make an old catalog's products show as sold out. | Check `p.Stock != nil` in `stockInfoFor` only. Tests cover nil and 0 separately. |
| The `Product` field number or type differs from T1. | Use `optional int32 stock = 7` in both repos. |
| `genproto.sh` path (`../../protos`) or `protoc` version does not support `optional` or does not resolve here. | Check before regenerating. The generated files already target `SupportPackageIsVersion9`. Run `protoc` on the local `protos/demo.proto` if needed. |
| `home.html` or `search.html` pass card data without the new view field, so the badge is missing. | Check how each template calls `product_cards`. Cover the home and search cases in tests. |
| The wishlist move bypasses the guard. | Guard `wishlistMoveHandler` as well. Check its error and notice path. |
| Existing tests that render templates directly (for example `TestProductTemplateQuantityAndLimit`) break if the template needs new keys. | Missing keys evaluate to false or empty in `html/template`, so the template stays valid without them. Run the full ui test suite. |
| The card has no "Add to cart" button to disable (AC-4 mentions the card). | The page's button is disabled and the card shows the "Sold out" badge. Raise it in the LLD if a card button is expected. |
| Stock is not enforced at checkout. | Accepted. Reducing stock on an order is out of scope. |

---

# Story summaries

- `01-catalog`: Story 01-catalog: The catalog holds a stock count for each product and returns it in the `Product` message
- `02-ui`: Story 02-ui: Shoppers see low-stock and sold-out badges, "Add to cart" is disabled for sold-out products, and sold-out adds are refused

---

## Why this order

Follow breakdown.md dependencies; tickets listed above match scrum→Linear story order.
