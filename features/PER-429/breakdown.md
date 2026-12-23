# Breakdown — PER-429: Wishlist so shoppers can save products for later

## Execution order

1. **Story 1** — `cart-service`: per-session wishlist storage and the new `CartService` gRPC methods (provider).
2. **Story 2** — `ui`: heart button, header link, Wishlist page and "Move to cart" (consumer, needs Story 1).

Two stories are the minimum under the splitting rules. Each repo change can be built and tested on its own, and each story's tests ship with its code. The cart-service proto and storage come first, so the frontend is built against a real contract.

---

### Story 1: The cart service stores a per-session wishlist and exposes it through new, backward-compatible gRPC methods

**Repo:** `cart-service`

#### Context
The wishlist must survive restarts, so it is stored in the cart service's Redis store, separate from the cart. This story builds the storage, the rules (50-product limit, add the same product twice, newest-first order) and the new gRPC methods on the existing `CartService`. Story 2 consumes them.

#### Scope
- `src/protos/Cart.proto` (modify)
- `src/cartstore/IWishlistStore.cs` (new)
- `src/cartstore/RedisWishlistStore.cs` (new)
- `src/cartstore/UnavailableWishlistStore.cs` (new)
- `src/services/CartService.cs` (modify)
- `src/Startup.cs` (modify)
- `src/cartservice.csproj` (modify only if an explicit `StackExchange.Redis` reference is needed)
- `tests/WishlistTests.cs` (new)
- `tests/cartservice.tests.csproj` (modify only if the new tests need a package)

`tests/CartServiceTests.cs` is not modified. Its existing tests must pass unchanged.

#### Implementation Pointers
- `src/protos/Cart.proto`, inside the existing `service CartService`:
  - add `rpc AddToWishlist(AddToWishlistRequest) returns (AddToWishlistResponse)`
  - add `rpc RemoveFromWishlist(RemoveFromWishlistRequest) returns (RemoveFromWishlistResponse)`
  - add `rpc GetWishlist(GetWishlistRequest) returns (GetWishlistResponse)`
- `src/protos/Cart.proto`, new definitions:
  - enum `WishlistAddStatus` with values `WISHLIST_ADD_STATUS_UNSPECIFIED = 0`, `_ADDED = 1`, `_ALREADY_PRESENT = 2`, `_FULL = 3`
  - messages `AddToWishlistRequest {user_id = 1; product_id = 2}`
  - messages `AddToWishlistResponse {status = 1; count = 2}`
  - messages `RemoveFromWishlistRequest {user_id = 1; product_id = 2}`
  - messages `RemoveFromWishlistResponse {count = 1}`
  - messages `GetWishlistRequest {user_id = 1}`
  - messages `GetWishlistResponse {repeated string product_ids = 1}`
  - No existing message, field, field number, rpc or service name changes.
- `IWishlistStore` (new, separate from `ICartStore`): three operations: add (returns status and count), remove (returns count) and list (product IDs, newest first).
- `RedisWishlistStore` (new):
  - One Redis sorted set per session under key `wishlist:<user_id>`. Members are product IDs. The score is a per-set monotonic sequence: highest existing score + 1, or 1 for an empty set.
  - Named constant `MaxWishlistItems = 50`, defined once here.
  - Add runs as one server-side Lua script via `IDatabase.ScriptEvaluateAsync`, in the order already present → full → save as newest.
  - Remove is a single sorted-set remove-member and is idempotent.
  - List returns members in descending score order.
  - No expiry is set.
  - Use a lazy singleton `StackExchange.Redis` connection built from `REDIS_ADDR` with `abortConnect=false`, so Redis being down at startup does not stop the service.
- `UnavailableWishlistStore` (new): every operation throws `RpcException(StatusCode.Unimplemented, ...)`. It is used when Redis is not configured.
- `CartService` in `src/services/CartService.cs`:
  - the constructor gains an `IWishlistStore` parameter; update every construction site (verify in `Startup.cs` and DI)
  - add overrides `AddToWishlist`, `RemoveFromWishlist` and `GetWishlist`
  - each override validates arguments (empty `user_id` or `product_id` → `INVALID_ARGUMENT`) and maps the store result to the proto response
  - `AddItem`, `GetCart` and `EmptyCart` are not changed
- `Startup.ConfigureServices`: register `RedisWishlistStore` only in the `REDIS_ADDR` branch. Register `UnavailableWishlistStore` in every other branch (Spanner, AlloyDB, in-memory fallback).
- Verify in `RedisCartStore` that its keys cannot equal `wishlist:<id>` and that `EmptyCartAsync` deletes only the cart key (no database flush, no pattern delete). If it does otherwise, raise it as a blocker before coding.

#### Acceptance Criteria
1. Given a shopper session, when products are saved, then the wishlist is stored for that session in the cart service's Redis store, separate from the cart. (AC-6)
2. Given a session has products in the wishlist, when the cart is emptied (`EmptyCart`, the only cart call checkout makes when an order is placed), then the wishlist is unchanged. (AC-6)
3. Given a session has 50 products in the wishlist, when a 51st product is added, then the service returns the "full" outcome, nothing is saved, and the wishlist still holds the same 50 products. (AC-5)
4. Given a session has products in the wishlist, when the cart service restarts, then the same session still returns the same wishlist. (AC-7)
5. Given existing callers (frontend, checkout) use `AddItem`, `GetCart` and `EmptyCart`, when the contract is extended for the wishlist, then those methods work unchanged and the proto change only adds methods, messages and an enum value set. (AC-10)
6. Given a session saves products, when the wishlist is listed, then product IDs are returned newest first, and the saved count is available after add and remove. This supports AC-1, AC-2 and AC-3 in `ui`.
7. Clarification of AC-11: when the same product is added twice, the second call returns "already present", no duplicate is stored, and the order and count are unchanged.
8. Given the cart service, then automated tests cover add, remove, list order, the 50-product limit and adding the same product twice. (AC-11)

#### Dependencies
`None`

#### Out of Scope
- Any `ui` change: heart button, header link, Wishlist page, "Move to cart" and user-facing messages such as "Your wishlist is full" (Story 2).
- Changes to `checkout`, `catalog` or other repos.
- Changes to the behavior of `AddItem`, `GetCart`, `EmptyCart`, `ICartStore` and its Spanner and AlloyDB implementations.
- Wishlist support for Spanner or AlloyDB stores (the methods return `UNIMPLEMENTED` there).
- A catalog check on product existence (the cart service has no catalog dependency).

#### Verification Approach
10 checks, in `tests/WishlistTests.cs` plus the existing tests. Tests 1–7 run through the gRPC client against real Redis and are skipped when no Redis address is configured. They must not pass silently without Redis, and they fail if the configured Redis is unreachable. Each test uses a unique GUID `user_id` and cleans up its keys.
1. Add a product → `ADDED`, count 1, and `GetWishlist` returns it. (AC-11, AC-6)
2. Remove a saved product → not listed and the count is decremented. Removing an unsaved product succeeds and changes nothing. (AC-11)
3. Add A, B, C → `GetWishlist` returns C, B, A. Remove B and re-add it → B is first. (AC-11, list order)
4. Add 50 distinct products, then a 51st → `FULL`, the list still has the same 50, and the count is 50. At 50, re-adding a saved product → `ALREADY_PRESENT`, not `FULL`. (AC-5, AC-11)
5. Add the same product twice → the second call is `ALREADY_PRESENT`, with no duplicate and unchanged order and count. (AC-11)
6. Wishlist is separate from the cart: add to both, `EmptyCart` → cart empty, wishlist unchanged. `GetCart` does not contain wishlist products. (AC-6)
7. Restart persistence: add products, build a new host and store instance over the same Redis, and the same session returns the same list. (AC-7)
8. Empty `user_id` or `product_id` → `INVALID_ARGUMENT` for add, remove and list. An unknown session returns an empty list. (contract)
9. Without a Redis address configured, the three wishlist methods return `UNIMPLEMENTED` and `AddItem`, `GetCart`, `EmptyCart` still work. (AC-10)
10. All existing tests in `tests/CartServiceTests.cs` pass unchanged. (AC-10)

---

### Story 2: Shoppers can save products with a heart, see the count in the header, and manage them on a Wishlist page

**Repo:** `ui`

#### Context
Shoppers need to save products from cards and product pages and review them later. This story adds the frontend that calls the new cart service methods from Story 1. It adds the heart button, header link and count, the Wishlist page, "Remove" and "Move to cart". It also handles the degraded cases (cart service down, catalog no longer returning a product).

#### Scope
- `protos/demo.proto` (modify)
- `genproto/demo.pb.go` (regenerate with `genproto.sh`)
- `genproto/demo_grpc.pb.go` (regenerate with `genproto.sh`)
- `rpc.go` (modify)
- `handlers.go` (modify)
- `main.go` (modify)
- `validator/validator.go` (modify)
- `validator/validator_test.go` (modify)
- `templates/header.html` (modify)
- `templates/product_card.html` (modify)
- `templates/product.html` (modify)
- `templates/wishlist.html` (new)
- `static/styles/styles.css` (modify) or `static/styles/wishlist.css` (new); choose one in the LLD
- `handlers_test.go` (modify) and/or `wishlist_test.go` (new)

#### Implementation Pointers
- `protos/demo.proto`: add the same three rpcs, enum `WishlistAddStatus` and six messages as Story 1, with identical names, field numbers and enum values, using the package already in that file. Regenerate `genproto/*` with `genproto.sh`; do not hand-edit generated files.
- `rpc.go`, next to `getCart`, `insertCart` and `emptyCart`:
  - `getWishlist(ctx, userID) ([]string, error)`
  - `addToWishlist(ctx, userID, productID) (pb.WishlistAddStatus, error)`
  - `removeFromWishlist(ctx, userID, productID) error`
  - All use `pb.NewCartServiceClient(fe.cartSvcConn)`. The existing wrappers do not change.
- `handlers.go`:
  - constants `wishlistTimeout` (2 seconds, beside `searchTimeout`) and `wishlistFetchConcurrency` (8), and the fixed message strings `wishlistFullMessage` ("Your wishlist is full"), `wishlistErrorMessage`, `wishlistLoadErrorMessage` and `wishlistMoveErrorMessage`
  - `frontendServer.wishlistData(r, log, returnTo)`:
    - reads `getWishlist` under `wishlistTimeout`
    - sets `wishlist_ids` (`map[string]bool`), `wishlist_count`, `wishlist_available`, `return_to` and `wishlist_notice_message`
    - on any error, logs and returns an empty non-nil map with `wishlist_available = false`, and never causes a 500
    - maps only the fixed notice codes `full` and `error` from the `wishlist_notice` query parameter to constant text
  - call `wishlistData` in `homeHandler`, `searchHandler`, `renderProductPage`, `viewCartHandler`, `placeOrderHandler` (render branches), `assistantHandler` and `wishlistHandler`. Verify the full list in `handlers.go`. `renderProductPage` passes `baseUrl + "/product/" + p.GetId()` as `returnTo`; GET pages pass `r.URL.RequestURI()`.
  - In `renderProductPage`, replace the existing `getCart` failure branch (currently `renderHTTPError(... "could not retrieve cart" ..., 500)`) with: log a warning, set `cart = nil` and continue. Only this call changes; other pages keep their cart-failure behavior.
  - `wishlistHandler` and `renderWishlistPage(w, r, log, errorMessage)`:
    - on `getWishlist` failure, render `wishlist.html` with `load_failed = true` and `wishlistLoadErrorMessage`, HTTP 200, not `renderHTTPError`
    - on a header `getCart` failure, use cart size 0
    - otherwise fetch `getProduct` and `convertCurrency(..., currentCurrency(r))` per ID concurrently (bounded by `wishlistFetchConcurrency`, with a semaphore channel and `sync.WaitGroup`)
    - results go into a pre-sized slice by index to keep newest-first order
    - any per-product failure leaves only that product out, is logged, and never changes the stored wishlist
    - render `items` as a local `wishlistItemView {Item *pb.Product; Price *pb.Money}`
  - `wishlistAddHandler` and `wishlistRemoveHandler`:
    - validate with `validator.WishlistPayload` (422 on failure, as `addToCartHandler` does)
    - call the wrapper under `wishlistTimeout`
    - 302-redirect to `safeReturnPath(return_to)`
    - on `FULL`, redirect with `wishlist_notice=full`; on any error, with `wishlist_notice=error`
    - on success, strip any stale `wishlist_notice` from the redirect target
  - `safeReturnPath(raw string) string`: accept only paths starting with `/`, not starting with `//` or `/\`, with empty `Scheme` and `Host` after `url.Parse`; otherwise return `baseUrl + "/"`.
  - `wishlistMoveHandler`, cart first:
    - validate `product_id`
    - `getProduct`
    - `insertCart(ctx, sessionID(r), id, 1)`
    - only on success, `removeFromWishlist`
    - then 302 to `baseUrl + "/wishlist"`
    - on `getProduct` failure, render `renderWishlistPage` with `wishlistMoveErrorMessage`
    - on `insertCart` failure, render `renderWishlistPage` with `cartLimitMessage(err)` when it matches, otherwise `wishlistMoveErrorMessage`; do not remove from the wishlist
    - on `removeFromWishlist` failure after a successful add, render `renderWishlistPage` with `wishlistErrorMessage`
- `main.go`, in `main()` beside the `/cart` routes (with the `baseUrl+` prefix): `GET`/`HEAD /wishlist` → `wishlistHandler`; `POST /wishlist/add`, `/wishlist/remove`, `/wishlist/move` → their handlers. No new environment variable, field or in-memory wishlist state.
- `validator/validator.go`: new `WishlistPayload` with `ProductID` and `Validate() error`, following the existing `AddToCartPayload` rules. Verify the tag syntax in the file.
- Templates (no client-side script):
  - `product_card.html`: inside the `range $.products` loop and outside the product link, a heart form posting to `/wishlist/remove` when saved and `/wishlist/add` otherwise. It carries hidden `product_id` and `return_to`, and a button with the filled class and `aria-pressed` when saved. Compute the flag under `{{ if $.wishlist_ids }}` so templates executed without wishlist data keep working.
  - `product.html`: the same heart form for the product, as a separate form from "Add To Cart".
  - `header.html`: "Wishlist" link to `/wishlist` with the count (also when 0) when `$.wishlist_available`, and a `wishlist-notice` block when `$.wishlist_notice_message` is set.
  - `wishlist.html` (new, `define "wishlist"`):
    - `error_message` shown inline
    - `load_failed` shows only the error
    - an empty list shows an empty state with a "Continue Shopping" link
    - otherwise one row per item with picture, name, `renderMoney .Price`, a "Move to cart" form (POST `/wishlist/move`) and a "Remove" form (POST `/wishlist/remove`, `return_to` = `/wishlist`)
- Verify in the code before editing: the package and `go_package` in `protos/demo.proto`, that test stubs such as `cartServiceStub` embed `pb.UnimplementedCartServiceServer` by value (add the embed if not), and which error, order and assistant templates include the header.

#### Acceptance Criteria
1. Given a shopper views a product card or a product page, when the page renders, then a heart button is shown for that product. (AC-1)
2. Given a product is not in the wishlist, when the shopper clicks its heart, then the product is added and the heart is filled. Given it is in the wishlist, when the shopper clicks its heart, then it is removed and the heart is empty. Given a product is in the wishlist, when its card or page is shown, then its heart is filled. (AC-1)
3. Given a shopper has N products in the wishlist, when any page with the header renders, then the header shows a "Wishlist" link with the number N, and the number reflects an add or remove on the next page render. (AC-2)
4. Given a shopper has saved products, when they open the "Wishlist" page, then the products are listed newest first, each with picture, name, price in the shopper's selected currency, a "Move to cart" button and a "Remove" button. (AC-3)
5. Given the shopper clicks "Remove" on a product, when the page reloads, then the product is no longer listed and no longer counted in the header. (AC-3)
6. Given a product is in the wishlist, when the shopper clicks "Move to cart", then the product is added to the cart with quantity 1 and removed from the wishlist. (AC-4)
7. Given a shopper has 50 products in the wishlist, when they try to save a 51st, then "Your wishlist is full" is shown and nothing is saved. (AC-5)
8. Given a shopper has products in the wishlist, when the frontend restarts, then the same session still shows the same wishlist, because the frontend keeps no wishlist state in memory. (AC-7)
9. Given a saved product is no longer returned by the catalog, when the shopper opens the "Wishlist" page, then that product is left out and the page still loads with the remaining products. (AC-8)
10. Given the cart service is down, when a shopper opens a product page, then the page still loads and the hearts are shown empty. (AC-9)
11. Given the cart service is down, when a shopper opens the "Wishlist" page, then an error message is shown instead of a 500 page. (AC-9)
12. Given the frontend, then automated tests cover heart state, the Wishlist page, "Move to cart" and the cart service being down. (AC-11)

#### Dependencies
- Story 1 — provides the `AddToWishlist`, `RemoveFromWishlist` and `GetWishlist` methods on `CartService` and the proto definitions that `ui/protos/demo.proto` must mirror.

#### Out of Scope
- Any cart-service change: proto, storage, the 50-product rule and the Redis wishlist store (Story 1).
- Changes to `checkout`, `catalog` or other repos.
- Changes to the behavior of `emptyCartHandler`, `placeOrderHandler` (apart from the display-only `wishlistData` call), `ensureSessionID` and `logoutHandler`.
- Tolerating a cart service outage on pages other than the product page and the Wishlist page.
- Removing saved products that the catalog no longer returns, from storage.
- Sharing or cross-device wishlists, and notifications.

#### Verification Approach
14 checks, in `handlers_test.go` and/or `wishlist_test.go`, and `validator/validator_test.go`. They use in-process gRPC stubs. The wishlist-capable cart stub embeds `pb.UnimplementedCartServiceServer` by value and implements `GetCart`, `AddItem` and the three wishlist methods over an in-memory list.
1. Home page cards: a saved product shows a filled heart posting to `/wishlist/remove`, an unsaved one an empty heart posting to `/wishlist/add`, and both carry `product_id` and `return_to`. (AC-1)
2. The product page shows a filled or empty heart for the product. (AC-1)
3. The header shows a "Wishlist" link and the count N, and the count changes after add and remove. (AC-2)
4. The Wishlist page lists products newest first with picture, name, price in the selected currency, "Move to cart" and "Remove". (AC-3)
5. The remove handler calls `RemoveFromWishlist` and redirects, and the product is gone from the page and the count. (AC-3)
6. The Wishlist page omits a product that the catalog returns not-found for, and returns 200 with the others. (AC-8)
7. Move to cart calls `AddItem` with quantity 1, then `RemoveFromWishlist`, then redirects to `/wishlist`. (AC-4)
8. Move to cart when `AddItem` fails: nothing is removed from the wishlist, the response is HTTP 200 with an error message, and the cart-limit message is used when `cartLimitMessage` matches. (AC-4)
9. Heart add with status `FULL` redirects with `wishlist_notice=full`. The next page shows "Your wishlist is full" and the heart stays empty. (AC-5)
10. Cart service down (stub returns errors): the product page returns 200 with empty hearts and no count. (AC-9)
11. Cart service down: the Wishlist page returns 200 with the load-error message and not the 500 page. (AC-9)
12. A new `frontendServer` over the same stub shows the same wishlist, so there is no in-process wishlist state. (AC-7)
13. `safeReturnPath` accepts `/product/X?a=b` and rejects `//evil.com`, `https://evil.com`, `/\evil.com` and empty, falling back to `baseUrl+"/"`. (security clarification of AC-1)
14. `WishlistPayload` validation pass and fail cases. (AC-1, AC-4)

Existing tests (`TestProductTemplateQuantityAndLimit`, the cart, home and search handler tests, validator tests) must pass unchanged.

---

## Cross-story dependencies

- Story 2 depends on Story 1 for the contract. The `ui` copy of the proto (`protos/demo.proto`) must have identical rpc names, message names, field numbers and enum values as `src/protos/Cart.proto` in cart-service. Reviewers diff the two files.
- Rollout order: deploy `cart-service` before `ui`. An older cart service returns `UNIMPLEMENTED`, and the frontend treats any wishlist RPC error as "cart service down" (empty hearts, error message on the Wishlist page, never a 500).
- `checkout` and `catalog` are read-only context. They keep their own proto copies and are not regenerated.

## Risks

- **Redis test setup.** The existing cart-service tests run on the in-memory fallback with no Redis, and `repo-context` has empty test and lint commands. The LLD must define how the Redis address is supplied to the wishlist tests, how those tests are selected, and the test commands for both repos (for `ui`, `go test ./...`; verify).
- **Separation from the cart.** If `RedisCartStore` key naming or `EmptyCartAsync` can touch `wishlist:*` keys (database flush or pattern delete), this is a blocker to raise before coding Story 1.
- **Stub compile break in `ui`.** Regenerating `genproto` adds methods to `CartServiceServer`. Test stubs must embed `pb.UnimplementedCartServiceServer`.
- **Product-page tolerance.** Only the product page's `getCart` read becomes tolerant. Verify the current code path in `renderProductPage` before editing.
- **Header count versus list.** Saved products that the catalog no longer returns are hidden on the page but still count toward the header count and the 50-product limit. This is accepted for this change, and it is a possible follow-up rather than an AC.
- **Proto drift.** Two copies of the new proto definitions must stay identical.
- **No wishlist on Spanner or AlloyDB.** Cart-service deployments without `REDIS_ADDR` return `UNIMPLEMENTED` for the wishlist methods. The ticket asks for Redis only.

## Open questions

- None that block an acceptance criterion. Items for the LLD to verify in code (as listed in each story's Implementation Pointers) are:
  - key naming, TTL and `EmptyCartAsync` deletion in `RedisCartStore`
  - the resolved `StackExchange.Redis` version
  - `go_package` and the stub setup in `ui`
  - which templates include the header
  - where the heart styles go
