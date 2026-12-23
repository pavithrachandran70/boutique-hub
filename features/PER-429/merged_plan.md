# Merged plan — PER-429

Execution order (2 ticket(s)):

1. `PER-429-1`
2. `PER-429-2`

Specs (2): `specs/PER-429-1.md`, `specs/PER-429-2.md`

---

## Spec `specs/PER-429-1.md`

# PER-429-1 — Store a per-session wishlist in the cart service and expose it through new, backward-compatible gRPC methods

- repo: `cart-service`
- depends on: none (PER-429-2 in `ui` depends on this ticket)
- parent: PER-429 (HLD §4, §5, §8)

## 1. Acceptance criteria covered

Wording follows the approved requirements.

- **AC-5** — A shopper can save at most 50 products. A 51st product is rejected, nothing is saved, and the "full" outcome is returned to the caller. The message text "Your wishlist is full" is shown by `ui`, not here.
- **AC-6** — The wishlist is stored per session in the cart service's Redis store, separate from the cart. `EmptyCart` and order placement leave it unchanged.
- **AC-7** — The wishlist is kept after a restart of the cart service.
- **AC-10** — Existing `AddItem`, `GetCart` and `EmptyCart` callers (frontend, checkout) work unchanged.
- **AC-11 (cart-service part)** — Tests cover add, remove, list order, the 50-product limit, and adding the same product twice.
- Supports AC-1, AC-2 and AC-3 in `ui` by providing add, remove, list (newest first) and the saved count.

## 2. Stack (from the repo tree and files)

- C# on .NET (`net10.0` in `src/cartservice.csproj`), ASP.NET Core gRPC (`Grpc.AspNetCore` 2.83.0).
- The contract is `src/protos/Cart.proto`, package `hipstershop`. It has no `go_package` or `csharp_namespace` option, so generated C# types live in namespace `Hipstershop`. It is compiled via `<Protobuf Include="protos\Cart.proto" GrpcServices="Both" />`.
- Service class: `cartservice.services.CartService : Hipstershop.CartService.CartServiceBase`, with `AddItem`, `GetCart` and `EmptyCart` delegating to `ICartStore`.
- Store abstraction: `cartservice.cartstore.ICartStore`, with `RedisCartStore`, `AlloyDBCartStore` and `SpannerCartStore`. `ICartStore` has `AddItemAsync`, `EmptyCartAsync`, `GetCartAsync` and `Ping`.
- Wiring is in `Startup.ConfigureServices`:
  - When `REDIS_ADDR` is set, it calls `AddStackExchangeRedisCache` and registers `RedisCartStore`.
  - Else it uses Spanner, then AlloyDB.
  - Else it uses `AddDistributedMemoryCache` with `RedisCartStore` (the in-memory fallback).
- Redis access today goes through the `Microsoft.Extensions.Caching.StackExchangeRedis` distributed cache (`Microsoft.Extensions.Caching.StackExchangeRedis` 10.0.11).
- Tests: xunit 2.9.3, `Grpc.Net.Client`, and `Microsoft.AspNetCore.TestHost` 10.0.11 in `tests/`. `CartServiceTests` builds a `HostBuilder` with `UseStartup<Startup>().UseTestServer()` and calls the service through a `CartServiceClient`.
- `repo-context/cart-service.md` has empty test and lint commands. The LLD must state the test command.

## 3. Contract (backward-compatible additions to `src/protos/Cart.proto`)

Only new rpc methods, messages and one enum are added to the **existing** `CartService`. No existing field, field number, message, rpc or service name changes, and no new service is introduced.

```proto
// added inside service CartService
rpc AddToWishlist(AddToWishlistRequest) returns (AddToWishlistResponse) {}
rpc RemoveFromWishlist(RemoveFromWishlistRequest) returns (RemoveFromWishlistResponse) {}
rpc GetWishlist(GetWishlistRequest) returns (GetWishlistResponse) {}

enum WishlistAddStatus {
  WISHLIST_ADD_STATUS_UNSPECIFIED = 0;
  WISHLIST_ADD_STATUS_ADDED = 1;
  WISHLIST_ADD_STATUS_ALREADY_PRESENT = 2;
  WISHLIST_ADD_STATUS_FULL = 3;
}

message AddToWishlistRequest        { string user_id = 1; string product_id = 2; }
message AddToWishlistResponse       { WishlistAddStatus status = 1; int32 count = 2; }
message RemoveFromWishlistRequest   { string user_id = 1; string product_id = 2; }
message RemoveFromWishlistResponse  { int32 count = 1; }
message GetWishlistRequest          { string user_id = 1; }
message GetWishlistResponse         { repeated string product_ids = 1; }  // newest first
```

- `count` is the number of saved products after the operation.
- The C# generator strips the enum prefix. The generated values are `WishlistAddStatus.Added`, `AlreadyPresent`, `Full` and `Unspecified`. Verify the generated names after the build.
- The `ui` copy (`protos/demo.proto`) gets the same definitions with identical names, field numbers and enum values. That is PER-429-2, and reviewers diff the two copies.
- `checkout`, `catalog` and the other repos keep their own proto copies unchanged and are not regenerated.

### Method semantics (rules live only in the Redis store)

| Method | Behavior |
|---|---|
| `AddToWishlist` | Empty `user_id` or `product_id` → gRPC `INVALID_ARGUMENT`. Product already saved → `ALREADY_PRESENT`, order and count unchanged (success). Else the session already holds 50 → `FULL`, nothing saved. Else save as the newest → `ADDED`. The already-present check comes before the cap check, so re-adding a saved product at 50 returns `ALREADY_PRESENT`. |
| `RemoveFromWishlist` | Same argument validation. Removing a product that is not saved is a successful no-op. Returns the remaining count. |
| `GetWishlist` | Same argument validation (empty `user_id` → `INVALID_ARGUMENT`). Returns product IDs newest first. An unknown or empty session returns an empty list. |

- "Full" is a normal response status, not a gRPC error.
- The cart service does not check that a product exists in the catalog (same as `AddItem`) and adds no catalog dependency.
- Infrastructure failures (Redis unreachable) surface as gRPC errors, like the existing cart methods.

## 4. Data model (Redis)

One Redis **sorted set** per session.

| Aspect | Decision |
|---|---|
| Key | `wishlist:<user_id>`, a namespace distinct from the cart. Verify in `RedisCartStore` that cart keys cannot equal `wishlist:<id>`. |
| Member | `product_id` string. |
| Score | Per-set monotonic sequence: a new product gets (highest existing score) + 1, or 1 for an empty set. Newest = highest score. A removed product that is re-added becomes the newest. |
| List | Members in descending score order. |
| Count | Set cardinality. |
| Limit | Named constant `MaxWishlistItems = 50`, defined once in the Redis store. |
| Expiry | None, because the wishlist must survive restarts. Verify whether the cart sets a TTL. Do not copy one. |

- **Atomic add.** "Already present → full → save as newest" runs as one server-side Redis Lua script on the single key, executed with `IDatabase.ScriptEvaluateAsync`. The script checks the member's score (present), then the cardinality (≥ 50), reads the top score, and adds the member with the top score plus 1. It returns the status and the resulting count. Concurrent adds therefore cannot exceed 50 or share a score.
- **Remove** is a single sorted-set remove-member (idempotent). The returned count is the cardinality afterwards.
- **Separation.** Only the wishlist store touches `wishlist:*` keys, and cart code never does. `EmptyCart` must delete only the cart key. Verify in `RedisCartStore.EmptyCartAsync` that it does not flush the database or delete by pattern. If it does, that is a blocker to raise before coding.
- **Persistence.** The cart service keeps no wishlist state in process. Durability is that of the Redis instance, the same as the cart.

## 5. Failure behavior

Relevant to this repo and to the contract that `ui` relies on.

- **Cart service down or a wishlist call fails.** The frontend treats any wishlist RPC error as "cart service down" (empty hearts, error message on the Wishlist page, never a 500). This contract is fixed in HLD §6.4 and implemented in PER-429-2.
- **Cart service without Redis.** When `REDIS_ADDR` is not set, the cart service uses the Spanner, AlloyDB or in-memory-cache path and the wishlist has no store. The three wishlist methods return gRPC `UNIMPLEMENTED`. The cart methods work as before. The frontend treats this like a failed call.
- **Older cart service without the new methods.** The call returns `UNIMPLEMENTED`, which the frontend handles the same way. This makes the rollout order (cart-service first, then ui) safe.
- **Redis down when the service starts.** The wishlist connection must not stop the service from starting, so use `abortConnect=false` or an equivalent lazy connect. Cart behavior and the health check (`Ping` on `ICartStore`) are unchanged.
- **Catalog does not return a saved product.** This is handled in `ui` (the product is left out of the Wishlist page). The cart service never reads or changes the wishlist because of catalog state.
- **Checkout and catalog** are read-only context. Checkout calls only `GetCart` and `EmptyCart`, and `PlaceOrder` therefore never touches the wishlist.

## 6. File touch list

Existing files come from the repo tree. New files are marked.

| File | Change |
|---|---|
| `src/protos/Cart.proto` | Modify: add the rpcs, messages and enum from §3. |
| `src/cartstore/IWishlistStore.cs` | **New.** Interface with three operations: add (returns status and count), remove (returns count), list (IDs newest first). It is separate from `ICartStore`, so Spanner and AlloyDB stores are untouched. |
| `src/cartstore/RedisWishlistStore.cs` | **New.** Sorted-set and Lua-script implementation, owning the cap of 50 and the ordering. |
| `src/cartstore/UnavailableWishlistStore.cs` | **New.** Used when Redis is not configured. Every operation throws `RpcException(StatusCode.Unimplemented, ...)`. This keeps `CartService` constructor injection non-null on every store path. The LLD may choose an equivalent mechanism (for example an optional dependency). |
| `src/services/CartService.cs` | Modify: the constructor gains an `IWishlistStore` parameter. Add overrides `AddToWishlist`, `RemoveFromWishlist` and `GetWishlist`, which validate arguments and map store results to the proto. `AddItem`, `GetCart` and `EmptyCart` are unchanged. |
| `src/Startup.cs` | Modify: register `RedisWishlistStore` only in the `REDIS_ADDR` branch, and register `UnavailableWishlistStore` in every other branch, including the in-memory fallback. |
| `src/cartservice.csproj` | Modify only if needed: add an explicit `StackExchange.Redis` reference. The distributed-cache package brings it in transitively, but the wishlist store needs `IConnectionMultiplexer` and scripting, which `IDistributedCache` does not offer. Verify the resolved version. |
| `tests/WishlistTests.cs` | **New.** Wishlist tests (§7). |
| `tests/cartservice.tests.csproj` | Modify only if the new tests need a package. Verify that the project picks up the new file. |
| `tests/CartServiceTests.cs` | Not modified. Existing tests must pass unchanged (AC-10). |

No other repo is changed by this ticket. `checkout` and `catalog` stay read-only.

## 7. Tests (AC-11, AC-5, AC-6, AC-7, AC-10)

All tests go through the gRPC client against the real Redis store, so they exercise the real cap, ordering and idempotency logic and not a second in-memory copy.

| # | Test | Verifies |
|---|---|---|
| 1 | Add a product → `ADDED`, count 1, `GetWishlist` returns it | AC-11, AC-6 |
| 2 | Remove a saved product → not listed, count decremented. Removing an unsaved product succeeds and changes nothing | AC-11 |
| 3 | Add A, B, C → `GetWishlist` returns C, B, A. Remove B and re-add it → B is first | AC-11 (list order) |
| 4 | Add 50 distinct products, then the 51st → `FULL`, the list still has the same 50, and the count is 50. At 50, re-adding a saved product → `ALREADY_PRESENT`, not `FULL` | AC-5, AC-11 |
| 5 | Add the same product twice → the second call is `ALREADY_PRESENT`, no duplicate, order and count unchanged | AC-11 |
| 6 | Wishlist is separate from the cart: add to both, `EmptyCart` → cart empty, wishlist unchanged. Cart `GetCart` does not contain wishlist products | AC-6 |
| 7 | Restart persistence: add products, build a new host and store instance over the same Redis, and the same session returns the same list | AC-7 |
| 8 | Empty `user_id` or `product_id` → `INVALID_ARGUMENT` (add, remove, list). An unknown session → an empty list | Contract |
| 9 | Without a Redis address configured, the three wishlist methods return `UNIMPLEMENTED` and `AddItem`, `GetCart`, `EmptyCart` still work | AC-10, failure behavior |
| 10 | All existing tests in `tests/CartServiceTests.cs` pass unchanged | AC-10 |

Test environment notes:

- The existing tests build `HostBuilder` without environment configuration, so they always run on the in-memory fallback, and there is no Redis. Tests 1–7 need a Redis instance. The LLD defines how the Redis address is supplied (for example an environment variable mapped into `REDIS_ADDR` via `ConfigureAppConfiguration`) and how the Redis-backed tests are selected. The setup must not let those tests pass silently without Redis. Without a configured address they must be reported as skipped. With an address that is unreachable they must fail.
- Use a unique `user_id` (for example a GUID, as the existing tests do) per test and clean up the keys.

## 8. Risks

| # | Risk | Handling |
|---|---|---|
| R-1 | `IDistributedCache` cannot do sorted sets or scripts. The wishlist store needs its own `StackExchange.Redis` connection. | A separate lazy singleton connection built from `REDIS_ADDR`, with `abortConnect=false`. Verify the client version in `cartservice.csproj`. |
| R-2 | `RedisCartStore` key naming or `EmptyCart` might touch wishlist keys (a database flush or pattern delete). | Verify in `RedisCartStore.cs` before coding. If it does, raise it as a blocker. |
| R-3 | In-memory fallback and non-Redis stores (Spanner, AlloyDB) have no wishlist. | Wishlist methods return `UNIMPLEMENTED` through `UnavailableWishlistStore`. The frontend degrades (§5). The ticket asks for Redis only. |
| R-4 | Redis tests need Redis, and the repo has no Redis test setup or test command. | Rules live in one implementation. The LLD defines the setup and the command (§7). |
| R-5 | Constructor change in `CartService` breaks construction sites. | Verify construction sites in `Startup.cs`, DI and `tests/` (the existing tests use `Startup` and the DI container). Update every site. |
| R-6 | Proto copy drift between `cart-service` and `ui`. | Identical names, field numbers and enum values. Reviewers diff both files. |
| R-7 | Lua script and sequence-score correctness (ties, a re-added product, the cap at 50). | Covered by tests 3–5, which run against real Redis. |
| R-8 | Rollout order. | Deploy cart-service before ui (older cart service returns `UNIMPLEMENTED`, which the frontend tolerates). |
| R-9 | Saved products no longer in the catalog still count toward the 50 limit and the header count (HLD R-2). | Accepted for this change. No cleanup is added and the cart service does not read the catalog. |

## 9. Out of scope

- Any `ui` change (PER-429-2): heart button, header link, Wishlist page, "Move to cart" and the user-facing messages.
- Changes to `checkout`, `catalog` or any other repo.
- Changes to the behavior of `AddItem`, `GetCart`, `EmptyCart`, `ICartStore` and its three implementations.
- Wishlist support for Spanner or AlloyDB stores, sharing or cross-device wishlists, notifications, and quantities in the wishlist.

## Spec `specs/PER-429-2.md`

# Tech stub — PER-429-2: Heart button, header Wishlist link, Wishlist page and "Move to cart" in the frontend

- Repo: `ui`
- Depends on: PER-429-1 (cart-service adds the wishlist methods to `CartService`)
- ACs covered: AC-1, AC-2, AC-3, AC-4, AC-5, AC-7, AC-8, AC-9, AC-11 (frontend part)
- Read-only context: `checkout` and `catalog` are not modified. `EmptyCart` and `PlaceOrder` never touch the wishlist, and the frontend never calls a wishlist method from the cart-empty or order paths.

## 1. Stack (from the repo tree and outline)

- Go server-rendered frontend. Module files: `go.mod` and `go.sum`.
- Router: `gorilla/mux`, set up in `main()` in `main.go`.
- Templates: `html/template`, loaded by `templates.ParseGlob("templates/*.html")` in `handlers.go`.
- Logging: `logrus`, with the logger taken from `r.Context().Value(ctxKeyLog{})`.
- gRPC clients: `pb "github.com/GoogleCloudPlatform/microservices-demo/src/frontend/genproto"`. Connections live on `frontendServer`, including `cartSvcConn`.
- Proto copy: `protos/demo.proto`. Generated code in `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go` is produced by `genproto.sh`.
- Tests: Go `testing` in `handlers_test.go` (in-process gRPC stubs such as `cartServiceStub`, `cartCatalogStub`, helpers such as `newHomeFrontend`) and `validator/validator_test.go`. The test and lint commands are empty in repo-context, so use `go test ./...` (verify).
- No new language, framework, dependency, environment variable or gRPC connection. The wishlist reuses `cartSvcConn`.

## 2. Contracts

### 2.1 Proto additions (identical to PER-429-1)

Add to `protos/demo.proto`, using the package and `option go_package` already in that file (verify). Existing definitions are not changed.

```proto
// added to service CartService
rpc AddToWishlist(AddToWishlistRequest) returns (AddToWishlistResponse) {}
rpc RemoveFromWishlist(RemoveFromWishlistRequest) returns (RemoveFromWishlistResponse) {}
rpc GetWishlist(GetWishlistRequest) returns (GetWishlistResponse) {}

enum WishlistAddStatus {
  WISHLIST_ADD_STATUS_UNSPECIFIED = 0;
  WISHLIST_ADD_STATUS_ADDED = 1;
  WISHLIST_ADD_STATUS_ALREADY_PRESENT = 2;
  WISHLIST_ADD_STATUS_FULL = 3;
}

message AddToWishlistRequest        { string user_id = 1; string product_id = 2; }
message AddToWishlistResponse       { WishlistAddStatus status = 1; int32 count = 2; }
message RemoveFromWishlistRequest   { string user_id = 1; string product_id = 2; }
message RemoveFromWishlistResponse  { int32 count = 1; }
message GetWishlistRequest          { string user_id = 1; }
message GetWishlistResponse         { repeated string product_ids = 1; }  // newest first
```

- Field numbers, message names and enum values must match `src/protos/Cart.proto` in cart-service exactly (risk R-5 in the HLD). Diff the two copies in review.
- Regenerate with `genproto.sh`. Do not hand-edit `genproto/*.pb.go`.
- Resulting Go names: `pb.WishlistAddStatus_WISHLIST_ADD_STATUS_FULL` and so on, and on the client `AddToWishlist`, `RemoveFromWishlist` and `GetWishlist` on `pb.CartServiceClient`. Verify the exact generated names after regeneration.

### 2.2 Method semantics the frontend relies on

| Method | Frontend relies on |
|---|---|
| `GetWishlist` | Returns product IDs newest first. An empty or unknown session returns an empty list. The header count is the list length. |
| `AddToWishlist` | `ADDED`, `ALREADY_PRESENT` and `FULL` are normal responses, not gRPC errors. `FULL` means nothing was saved. Any gRPC error (including `UNIMPLEMENTED` from an older cart service) counts as "cart service unavailable". |
| `RemoveFromWishlist` | Idempotent. Removing a product that is not saved succeeds. |

### 2.3 New HTTP routes (registered in `main()` next to the existing cart routes, with the `baseUrl+` prefix)

| Route | Handler | Purpose |
|---|---|---|
| `GET` and `HEAD /wishlist` | `wishlistHandler` | Wishlist page |
| `POST /wishlist/add` | `wishlistAddHandler` | Heart click when the product is not saved |
| `POST /wishlist/remove` | `wishlistRemoveHandler` | Heart click when saved, and the "Remove" button |
| `POST /wishlist/move` | `wishlistMoveHandler` | "Move to cart" |

Form fields:
- `product_id`: all three POST routes.
- `return_to`: add and remove only, the local path to redirect back to.

## 3. Design details

### 3.1 `rpc.go` wrappers (next to `getCart`, `insertCart`, `emptyCart`)

```go
func (fe *frontendServer) getWishlist(ctx context.Context, userID string) ([]string, error)
// resp.GetProductIds(), err  (same shape as getCart)

func (fe *frontendServer) addToWishlist(ctx context.Context, userID, productID string) (pb.WishlistAddStatus, error)

func (fe *frontendServer) removeFromWishlist(ctx context.Context, userID, productID string) error
```

All three use `pb.NewCartServiceClient(fe.cartSvcConn)`. No wrapper passes anything for existing methods, and `getCart`, `insertCart` and `emptyCart` are unchanged.

### 3.2 `handlers.go` additions

Named constants:
- `wishlistTimeout = 2 * time.Second`, next to `searchTimeout`.
- `wishlistFetchConcurrency = 8` (bounded concurrency for catalog fetches on the page).
- Fixed message strings:
  - `wishlistFullMessage = "Your wishlist is full"`
  - `wishlistErrorMessage = "We couldn't update your wishlist. Please try again."`
  - `wishlistLoadErrorMessage = "We couldn't load your wishlist. Please try again."`
  - `wishlistMoveErrorMessage = "We couldn't move this product to your cart. Please try again."`

**`wishlistData(r, log, returnTo)`**, a new method on `frontendServer`. It returns a `map[string]interface{}` that handlers merge into their template payload before `injectCommonTemplateData`. The method:
1. Calls `fe.getWishlist` with `context.WithTimeout(r.Context(), wishlistTimeout)` and `sessionID(r)`.
2. On success it sets:
   - `wishlist_ids` (`map[string]bool` of saved product IDs)
   - `wishlist_count` (list length)
   - `wishlist_available = true`
3. On any error it logs a warning and sets an **empty non-nil** map, `wishlist_count = 0` and `wishlist_available = false`. It never returns an error and never causes a 500 (AC-9).
4. Always sets `return_to` to the `returnTo` argument.
5. Maps `r.URL.Query().Get("wishlist_notice")` to `wishlist_notice_message`. `full` maps to `wishlistFullMessage` and `error` maps to `wishlistErrorMessage`. Unknown or missing codes map to nothing. No user text is ever reflected.

Callers pass `returnTo`:
- GET pages pass `r.URL.RequestURI()`.
- `renderProductPage` passes `baseUrl + "/product/" + p.GetId()`. It is also invoked from the POST `/cart` handler (`addToCartHandler`) on a cart-limit error, so the request URI would be wrong there.

**Handlers that render `header.html` or product cards must call `wishlistData`** (AC-1, AC-2):
- `homeHandler`
- `searchHandler`
- `renderProductPage`
- `viewCartHandler`
- `placeOrderHandler` (its cart-empty, payment-error and order renders; verify the rendering branches in the part of the file not shown here)
- `assistantHandler`
- `wishlistHandler`

Verify the full list in `handlers.go`, including whether the error template includes the header. A page that does not call the helper shows the "Wishlist" link without a count, because `wishlist_available` is missing and so false.

**Product page when the cart service is down (AC-9).** In `renderProductPage`, change the existing `getCart` failure branch from `renderHTTPError(... "could not retrieve cart" ..., 500)` to: log a warning, set `cart = nil`, and continue. `quantityOptionsForCart(nil, id)` and `cartSize(nil)` already give default options and 0. Only this one call changes.
- `homeHandler`, `viewCartHandler` and the other pages keep their current cart-failure behavior (HLD §6.4). The home page therefore still fails when the cart service is down, as it does today. Do not extend the tolerance.
- `renderProductPage` is shared with `addToCartHandler`'s cart-limit re-render, so that path also tolerates the failed read. This is acceptable.

**`wishlistHandler` and `renderWishlistPage(w, r, log, errorMessage string)`:**
1. `getCurrencies` (failure is a 500 as on other pages, since it is not the cart service) and the shopper currency via `currentCurrency(r)`.
2. Cart count for the header: `getCart`. On error, log and use 0. This page must not 500 when the cart service is down.
3. `getWishlist` with `wishlistTimeout`. On error, log, render `wishlist.html` with `load_failed = true` and the message `wishlistLoadErrorMessage`, no list, HTTP 200. It does not call `renderHTTPError`.
4. For each ID, fetch `fe.getProduct` and `fe.convertCurrency(ctx, p.GetPriceUsd(), currentCurrency(r))`.
   - Fetches run concurrently, limited to `wishlistFetchConcurrency`, with a semaphore channel and `sync.WaitGroup`. Do not add a new dependency.
   - Each result is written to its index in a pre-sized slice, so the order stays newest first.
   - **Any** per-product failure (gRPC not-found, catalog unavailable, conversion failure) leaves only that product out. The failure is logged and the page still renders (AC-8). The wishlist is not modified by a read.
5. Render `wishlist.html` with `items` (a local `wishlistItemView` with `Item *pb.Product` and `Price *pb.Money`), `error_message`, `load_failed`, `show_currency: true`, `currencies`, `cart_size` and the `wishlistData` values. These are passed through `injectCommonTemplateData`.
6. The header count is the stored count. If products are omitted, the list can be shorter than the count (risk R-2, accepted).

**Heart handlers (`wishlistAddHandler`, `wishlistRemoveHandler`):**
1. Validate `product_id` with a new `validator.WishlistPayload` and return 422 through `renderHTTPError` and `validator.ValidationErrorResponse` on failure, exactly like `addToCartHandler`.
2. Call `addToWishlist` or `removeFromWishlist` with `sessionID(r)` and a `wishlistTimeout` context.
3. Redirect with 302 (`w.Header().Set("location", ...)` then `w.WriteHeader(http.StatusFound)`, as the existing handlers do) to the sanitized `return_to`:
   - `ADDED` or `ALREADY_PRESENT`, and a successful remove: redirect to `return_to` with any existing `wishlist_notice` parameter removed, so a stale notice does not persist.
   - `FULL`: redirect with `wishlist_notice=full`. Nothing was saved, so the heart stays empty and the count is unchanged (AC-5).
   - Any error: redirect with `wishlist_notice=error`.

**`safeReturnPath(raw string) string`** (new helper, unit tested). It returns `raw` only if all of these hold:
- it starts with `/`
- it does not start with `//` or `/\`
- `url.Parse` gives an empty `Scheme` and an empty `Host`

Otherwise it returns `baseUrl + "/"`. This prevents open redirects.

**`wishlistMoveHandler` (AC-4), cart first:**
1. Validate `product_id` with `validator.WishlistPayload`.
2. `fe.getProduct` (the same existence check `addToCartHandler` does). On error, call `renderWishlistPage` with `wishlistMoveErrorMessage`.
3. `fe.insertCart(ctx, sessionID(r), id, 1)`.
   - On error, if `cartLimitMessage(err)` returns ok, call `renderWishlistPage` with that message. Otherwise use `wishlistMoveErrorMessage`.
   - Do not remove from the wishlist. The response is HTTP 200, not a 500.
4. Only if step 3 succeeded: `fe.removeFromWishlist`. On error, call `renderWishlistPage` with `wishlistErrorMessage`. The product is then in both the cart and the wishlist, which is the accepted partial state.
5. Redirect 302 to `baseUrl + "/wishlist"`.

### 3.3 `main.go`

Register the four routes from §2.3 in `main()` next to the `/cart` routes. No other change: no new environment variable, no new field on `frontendServer`, and no wishlist state in process memory (AC-7).

### 3.4 `validator/validator.go`

Add `WishlistPayload` with a `ProductID` field and a `Validate() error` method, following the existing `AddToCartPayload` rule and tags for `product_id`. Verify the tag syntax in the file; it is not shown here.

### 3.5 Templates (no client-side script)

- **`templates/product_card.html`** (`define "product_cards"`). Inside the existing `range $.products` loop, outside the `<a>` link, add the heart form. Compute the flag with a guard, so existing tests that execute templates without wishlist data do not fail: `index` on a missing map errors, so the lookup is wrapped in `{{ if $.wishlist_ids }}`:
  ```
  {{ $saved := false }}
  {{ if $.wishlist_ids }}{{ $saved = index $.wishlist_ids .Item.Id }}{{ end }}
  <form method="POST" class="wishlist-heart-form"
        action="{{ $.baseUrl }}/wishlist/{{ if $saved }}remove{{ else }}add{{ end }}">
    <input type="hidden" name="product_id" value="{{ .Item.Id }}">
    <input type="hidden" name="return_to" value="{{ $.return_to }}">
    <button type="submit" class="wishlist-heart{{ if $saved }} filled{{ end }}"
            aria-pressed="{{ $saved }}"
            aria-label="{{ if $saved }}Remove from wishlist{{ else }}Add to wishlist{{ end }}">
      {{ if $saved }}♥{{ else }}♡{{ end }}
    </button>
  </form>
  ```
  `productView` in `homeHandler` and `searchHandler` is unchanged. A heart icon file under `static/icons/` may replace the glyphs; this is an implementation choice with no AC impact.
- **`templates/product.html`**. The same heart form for `$.product.Item.Id`, placed in the product info block as a **separate form** from the existing "Add To Cart" form (no nested forms).
- **`templates/header.html`**.
  - Add a "Wishlist" link to `{{ $.baseUrl }}/wishlist` in the `controls` block next to the cart link, with the count in a `<span class="wishlist-count">` when `$.wishlist_available`. The count is shown also when it is 0, because AC-2 says the link shows the number.
  - Add `{{ if $.wishlist_notice_message }}` a `<div class="wishlist-notice" role="alert">` with the message, inside `<header>`.
  - If a new `wishlist.css` is used, add its `<link>` next to the other stylesheet links.
- **`templates/wishlist.html`** (new, `define "wishlist"`), following the `cart.html` structure with the header and footer templates:
  - `error_message` shown inline.
  - If `load_failed`: only the error message, no list.
  - If `items` is empty and not `load_failed`: empty-state message and a "Continue Shopping" link.
  - Otherwise, one row per item with picture (`{{ $.baseUrl }}{{ .Item.Picture }}`), name, `renderMoney .Price`, a "Move to cart" form (POST `/wishlist/move`, `product_id`) and a "Remove" form (POST `/wishlist/remove`, `product_id`, `return_to` = `{{ $.baseUrl }}/wishlist`).
- **Styles**. Heart, filled-heart, count and notice styles in `static/styles/styles.css` or a new `static/styles/wishlist.css`. `styles.css` is not shown here; choose in the LLD.

## 4. File touch list (all paths exist in the repo tree unless marked new)

| File | Change |
|---|---|
| `protos/demo.proto` | Add the three rpcs, one enum and six messages (§2.1). |
| `genproto/demo.pb.go` | Regenerate. |
| `genproto/demo_grpc.pb.go` | Regenerate. |
| `rpc.go` | Add `getWishlist`, `addToWishlist`, `removeFromWishlist`. |
| `handlers.go` | Constants; `wishlistData`; `wishlistHandler`; `renderWishlistPage`; add, remove and move handlers; `safeReturnPath`; tolerant cart read in `renderProductPage`; call `wishlistData` in the page handlers listed in §3.2. |
| `main.go` | Four routes. |
| `validator/validator.go` | `WishlistPayload` and its `Validate`. |
| `validator/validator_test.go` | Pass and fail cases for `WishlistPayload`. |
| `templates/header.html` | Wishlist link, count, notice, optional stylesheet link. |
| `templates/product_card.html` | Heart form. |
| `templates/product.html` | Heart form. |
| `templates/wishlist.html` | **New.** |
| `static/styles/styles.css` or `static/styles/wishlist.css` (new) | Styles. |
| `handlers_test.go` and/or `wishlist_test.go` (new) | Tests (§5). |

Not touched: `checkout`, `catalog`, cart-service code, `ensureSessionID` and `logoutHandler` in `middleware.go`, `emptyCartHandler` and `placeOrderHandler` behavior. These two handlers only gain the display-only `wishlistData` call and never write to the wishlist.

## 5. Tests (AC-11 frontend, plus AC-1 to AC-5, AC-7, AC-8, AC-9)

Use in-process gRPC stubs as `handlers_test.go` does (verify its helper setup). Add a wishlist-capable cart stub that embeds `pb.UnimplementedCartServiceServer` by value and implements `GetCart`, `AddItem`, `AddToWishlist`, `RemoveFromWishlist` and `GetWishlist` over an in-memory list.

| # | Test | Verifies |
|---|---|---|
| 1 | Home page cards: saved product shows a filled heart posting to `/wishlist/remove`; unsaved shows an empty heart posting to `/wishlist/add`; both carry `product_id` and `return_to` | AC-1 |
| 2 | Product page shows a filled or empty heart for the product | AC-1 |
| 3 | Header shows a "Wishlist" link and the count N, and the count changes after add and remove | AC-2 |
| 4 | Wishlist page lists products newest first with picture, name, price in the selected currency, "Move to cart" and "Remove" | AC-3 |
| 5 | Remove handler calls `RemoveFromWishlist`, redirects, and the product is gone from the page and the count | AC-3 |
| 6 | Wishlist page omits a product the catalog returns not-found for and still returns 200 with the others | AC-8 |
| 7 | Move to cart calls `AddItem` with quantity 1, then `RemoveFromWishlist`, then redirects to `/wishlist` | AC-4 |
| 8 | Move to cart when `AddItem` fails: nothing is removed from the wishlist, HTTP 200, error message shown, and the cart-limit message is used when `cartLimitMessage` matches | AC-4 |
| 9 | Heart add with status `FULL` redirects with `wishlist_notice=full`; the next page shows "Your wishlist is full" and the heart stays empty | AC-5 |
| 10 | Cart service down (stub returns errors): the product page returns 200 with empty hearts and no count | AC-9 |
| 11 | Cart service down: the Wishlist page returns 200 with the load-error message, not the 500 page | AC-9 |
| 12 | A new `frontendServer` over the same stub shows the same wishlist (no in-process wishlist state) | AC-7 |
| 13 | `safeReturnPath`: accepts `/product/X?a=b`; rejects `//evil.com`, `https://evil.com`, `/\evil.com` and empty, falling back to `baseUrl+"/"` | Security clarification of AC-1 |
| 14 | `WishlistPayload` validation pass and fail | AC-1, AC-4 |

Existing tests (`TestProductTemplateQuantityAndLimit`, the cart, home and search handler tests, validator tests) must pass unchanged. This is why the template guards in §3.5 and the always-non-nil map from `wishlistData` matter.

## 6. Risks and notes

- **Stub compile break after regeneration.** The regenerated `CartServiceServer` interface gains three methods. Test stubs such as `cartServiceStub` in `handlers_test.go` must embed `pb.UnimplementedCartServiceServer` by value. Verify this before regenerating. If a stub does not embed it, add the embed.
- **Proto drift (HLD R-5).** The `ui` and `cart-service` copies must have identical field numbers, names and enum values. Diff them in review.
- **Existing template tests.** Tests that execute the `product` or `home` templates with hand-built data have no `wishlist_ids`. The guard `{{ if $.wishlist_ids }}` and the missing-key behavior of `wishlist_available` prevent template errors. `return_to` renders as empty there.
- **Product-page tolerance is narrow (HLD R-1).** Only the product page's `getCart` read becomes tolerant. Verify the current code path in the part of `handlers.go` not shown here before editing. Other pages still fail when the cart service is down.
- **Header count versus list (HLD R-2).** The count includes saved products that the catalog no longer returns, so the page can show fewer rows than the count. Accepted for this change.
- **Extra call per page (HLD R-6).** Each page render makes one `GetWishlist` call with a 2-second cap (`wishlistTimeout`). The payload is at most 50 short strings.
- **Rollout order (HLD R-7).** Deploy cart-service first. If the `ui` is deployed first, the new calls return `UNIMPLEMENTED` and the frontend degrades as when the cart service is down.
- **Shared session.** With `ENABLE_SINGLE_SHARED_SESSION=true`, `ensureSessionID` gives every browser the same session ID, so all of them share one wishlist, as they already share one cart. No change needed.
- **Partial move.** If removal fails after the cart add succeeded, the product is in both places. This is never data loss, and the shopper can click "Remove".
- **Notice parameter.** Only the fixed codes `full` and `error` are mapped to constant text. A stale `wishlist_notice` is stripped from `return_to` on a successful heart action.

## 7. Verify in code before the LLD is final

- Package and `go_package` option in `protos/demo.proto`, and the paths used by `genproto.sh` in `ui`.
- Whether the stubs in `handlers_test.go` embed `UnimplementedCartServiceServer`, and the helpers (`newHomeFrontend` and similar) available for the new tests.
- The remaining part of `handlers.go` that was cut off: the `placeOrderHandler` render branches, `assistantHandler`, `renderHTTPError` and `injectCommonTemplateData`.
- The `AddToCartPayload` tags in `validator/validator.go`.
- Whether `templates/error.html`, `order.html` and `assistant.html` include the `header` template.
- The structure and class names in `static/styles/styles.css` before choosing where the heart styles go.

---

# Story summaries

- `01-cart-service`: Story 01-cart-service: The cart service stores a per-session wishlist and exposes it through new, backward-compatible gRPC methods
- `02-ui`: Story 02-ui: Shoppers can save products with a heart, see the count in the header, and manage them on a Wishlist page

---

## Why this order

Follow breakdown.md dependencies; tickets listed above match scrum→Linear story order.
