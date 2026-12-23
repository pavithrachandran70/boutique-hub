# HLD — PER-429: Wishlist so shoppers can save products for later

## 1. Summary

Shoppers save products to a per-session wishlist and see them later on a "Wishlist" page.

- **Storage and rules.** `cart-service` owns the wishlist. It stores it in Redis under its own key per session, separate from the cart. It enforces the 50-product limit, idempotent add and newest-first order. It exposes three new methods on the existing `CartService` gRPC service (a purely additive change).
- **Frontend.** `ui` (the Go frontend) calls those methods with the shopper's session ID. It renders the heart button, header link and count, Wishlist page and "Move to cart". It degrades gracefully when the cart service or the catalog cannot answer.
- **Read-only context.** `checkout` and `catalog` are not changed. Checkout's cart calls (`GetCart`, `EmptyCart`) must not touch the wishlist, and nothing in checkout calls a wishlist method.

Child tickets covered: **PER-429-1** (cart-service) and **PER-429-2** (ui, depends on PER-429-1).

## 2. Context and existing code

Stack and layout come from the repo trees and outlines; nothing here introduces a new language or framework.

| Repo | Stack / relevant existing code |
|---|---|
| `cart-service` | C# / .NET gRPC service. Contract in `src/protos/Cart.proto`. Service class `CartService : Hipstershop.CartService.CartServiceBase` in `src/services/CartService.cs`, with methods `AddItem`, `GetCart`, `EmptyCart`. Store abstraction `ICartStore` in `src/cartstore/ICartStore.cs`, implemented by `RedisCartStore`, `AlloyDBCartStore` and `SpannerCartStore`. Wiring in `src/Startup.cs`. Health in `src/services/HealthCheckService.cs`. Tests in `tests/CartServiceTests.cs`. |
| `ui` | Go server-rendered frontend. `frontendServer` (in `main.go`) holds the gRPC connections. Handlers are in `handlers.go`, gRPC wrappers in `rpc.go` (`getCart`, `insertCart`, `emptyCart`, `getProduct`, `convertCurrency`). Helpers include `sessionID(r)`, `currentCurrency(r)`, `renderMoney`, `renderHTTPError`, `injectCommonTemplateData`, `cartLimitMessage`. The session ID is ensured by `ensureSessionID` in `middleware.go`. Templates are in `templates/`: `header.html`, `product_card.html`, `product.html`, `home.html`, `search.html`, `recommendations.html`, `cart.html`. The proto copy is `protos/demo.proto`, with generated code in `genproto/` produced by `genproto.sh`. Tests are in `handlers_test.go`, which has in-process stubs such as `cartServiceStub` and `cartCatalogStub`. |
| `checkout` | Calls `CartService.GetCart` and `EmptyCart`, and `ProductCatalogService.GetProduct`. **Not modified.** |
| `catalog` | Provides `ProductCatalogService.GetProduct`, which returns a gRPC not-found status for an unknown product (see `TestGetProductNotFound` in `product_catalog_test.go`). **Not modified.** |

Existing details this design relies on that are not visible in the outlines (marked "verify" where they matter):

- How `RedisCartStore` names its keys, whether it sets a TTL, and how `EmptyCart` deletes.
- How `Startup.cs` chooses the store.
- How `handlers.go` currently handles a `getCart` failure on the product page.

## 3. Architecture

```mermaid
flowchart LR
  Browser -->|HTTP forms, cookie session| UI[ui: frontendServer]
  UI -->|existing: AddItem / GetCart / EmptyCart| CS[cart-service: CartService]
  UI -->|NEW: AddToWishlist / RemoveFromWishlist / GetWishlist| CS
  UI -->|GetProduct| CAT[catalog]
  UI -->|Convert| CUR[currency service in boutique repo]
  CHK[checkout] -->|GetCart / EmptyCart only| CS
  CS --> CART[(Redis: cart data - existing keys)]
  CS --> WL[(Redis: wishlist data - NEW key per session)]
```

Components and changes:

| Component | Repo | Change |
|---|---|---|
| `Cart.proto` | cart-service | Add three rpc methods, six messages and one enum. Existing definitions are unchanged. |
| `IWishlistStore` + `RedisWishlistStore` | cart-service | **New.** Wishlist persistence and rules, kept separate from `ICartStore` (see ADR-2). |
| `CartService` | cart-service | Three new method overrides delegating to `IWishlistStore`. Existing three methods are unchanged. |
| `Startup` | cart-service | Register the wishlist store. |
| `demo.proto` + `genproto` | ui | Same additions as `Cart.proto` (same package, message names, field numbers and enum values). Regenerate with `genproto.sh`. |
| `rpc.go` | ui | Three thin wrappers over the new client methods. |
| `handlers.go`, `main.go` | ui | Wishlist page handler and add/remove/move handlers with routes. Existing page handlers also fetch wishlist state for the hearts and the header count. |
| `templates/*` | ui | Heart in `product_card.html` and `product.html`, header link and count and notice in `header.html`, **new** `templates/wishlist.html`. |
| `validator/validator.go` | ui | Payload types for the new POST forms, following the existing `AddToCartPayload` pattern. |

## 4. Contracts

### 4.1 `CartService` proto additions (backward compatible)

The additions go into `src/protos/Cart.proto` in cart-service and the same definitions into `protos/demo.proto` in ui. Verify the existing package and `option` lines in both files, and use the package already in use. Rules for compatibility:

- Only new rpc methods, messages and enum values are added. No existing message, field, field number, rpc or service name changes.
- The new methods go on the **existing** `CartService`. No new service is introduced.
- The cart-service `CartServiceBase` is generated, and the new methods are overridable with a default "unimplemented" behavior. Existing callers do not need to change.
- `checkout`, `catalog` and the other repos keep their own `demo.proto` copies untouched. Clients never need to know about methods they do not call, so they are not regenerated (AC-10).

New definitions (names follow the existing `user_id` / `product_id` conventions):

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

Enum value names carry the `WISHLIST_ADD_STATUS_` prefix because proto enum values share the package namespace. `count` is the number of saved products after the operation.

### 4.2 Method semantics

| Method | Behavior |
|---|---|
| `AddToWishlist` | Empty `user_id` or `product_id` → gRPC `INVALID_ARGUMENT`. If the product is already saved → status `ALREADY_PRESENT`, list order and count unchanged (success). Else if the session already holds 50 products → status `FULL`, nothing saved. Else save it as the newest → status `ADDED`. The "already present" check comes **before** the limit check, so re-adding a saved product at 50 is `ALREADY_PRESENT`, not `FULL`. |
| `RemoveFromWishlist` | Same argument validation. Removing a product that is not saved is a successful no-op (idempotent). Returns the remaining count. |
| `GetWishlist` | Same argument validation. Returns the saved product IDs, newest first. An unknown or empty session returns an empty list. The frontend derives both the heart state and the header count from this single result (count = list length). |

"Full" is a normal outcome in the response, not a gRPC error. The frontend can then tell "full" apart from "cart service unavailable" without parsing error text. Infrastructure failures (Redis unreachable and so on) surface as gRPC errors, as for the existing cart methods.

The cart service does **not** validate that a product exists, the same as `AddItem`. It has no catalog dependency, and this design adds none.

### 4.3 Frontend HTTP surface (ui)

Routes are registered in `main.go` next to the existing cart routes (verify how the router and any base path are set up there).

| Route | Purpose |
|---|---|
| `GET /wishlist` | Wishlist page. |
| `POST /wishlist/add` | Heart click when the product is not saved. Form field `product_id` and a local `return_to` path. |
| `POST /wishlist/remove` | Heart click when saved, and the "Remove" button. Same fields. |
| `POST /wishlist/move` | "Move to cart" button. Field `product_id`. |

Each heart is a small form. The template posts to `/wishlist/remove` when the product is in the wishlist and to `/wishlist/add` otherwise, so "click again removes" works without client-side script.

- `return_to` must be a local absolute path (starts with `/`, not `//`, no scheme). Otherwise it falls back to `/`. This prevents open redirects.
- After a heart POST the handler redirects (POST-redirect-GET) to `return_to`.
- A fixed-text notice is carried back as a short code query parameter. The handler adds `wishlist_notice=full` or `wishlist_notice=error`. `injectCommonTemplateData` maps the code to a constant message shown in `header.html`: "Your wishlist is full" or "We couldn't update your wishlist. Please try again." Unknown codes show nothing. No user text is ever reflected.

## 5. Data model (cart-service, Redis)

Each session's wishlist is one Redis **sorted set**.

| Aspect | Decision |
|---|---|
| Key | `wishlist:<user_id>`, a distinct namespace from the cart. `<user_id>` is the frontend session ID, the same value used for the cart. Verify in `RedisCartStore` that its keys cannot equal `wishlist:<id>`. Session IDs are generated by the frontend, so they cannot start with `wishlist:`. |
| Member | `product_id` string. |
| Score | A per-set monotonic sequence number. A newly saved product gets `(highest existing score) + 1`, or 1 if the set is empty. Newest = highest score. This avoids clock ties and clock skew. A removed product that is later re-added becomes the newest. |
| List | Members in descending score order (newest first). |
| Count | The set's cardinality. |
| Limit | 50 (a named constant in cart-service). |
| Expiry | None. The ticket requires the wishlist to survive restarts, and one session can hold at most 50 short strings. Verify whether the cart sets a TTL. This design deliberately does not copy one for the wishlist. |

**Atomic add.** The check order "already present → full → save as newest" must run as one atomic step per key, so two concurrent adds cannot push the set past 50 or assign the same score. Implement it as a single server-side Redis script (check membership, check cardinality, read the highest score, add). Managed Redis offerings support this. The client library is whatever `RedisCartStore` already uses (verify in `src/cartservice.csproj`).

**Remove** is a single remove-member operation and is naturally idempotent.

**Separation from the cart (AC-6).**

- `EmptyCart` is implemented by `RedisCartStore` against the cart's own key only (verify that it deletes that key and does not flush the database or delete by pattern). The wishlist key is never read or written by cart code.
- Checkout's `PlaceOrder` only calls `GetCart` and `EmptyCart` on the cart service. The wishlist is therefore untouched by orders.

**Persistence (AC-7).**

- The cart service keeps no wishlist state in process, so a cart-service restart loses nothing beyond what Redis keeps. Redis durability is the same as for the cart and is not changed by this design.
- The frontend keeps no wishlist state in memory. The wishlist is keyed by the session ID taken from the session cookie set by `ensureSessionID`. A frontend restart therefore shows the same wishlist to the same browser session. Verify in `middleware.go` that the session ID lives in a cookie and not in frontend memory.
- `logoutHandler` clears the session cookies. A new session therefore starts with an empty wishlist, exactly as it does for the cart. This is expected given "no accounts".

**Store selection.** `cart-service` may run with AlloyDB or Spanner instead of Redis for the cart (see `AlloyDBCartStore`, `SpannerCartStore`). The wishlist is Redis-only per the ticket. See ADR-2 and risk R-4.

## 6. Behavior

### 6.1 Heart state and header count (AC-1, AC-2)

Every page that renders `header.html` or a product card needs the saved-product ID set.

1. Add `fe.getWishlist(ctx, sessionID)` in `rpc.go`, returning the ordered ID list. Use a short per-call timeout, a named constant of about 2 seconds, following `searchTimeout`.
2. Each handler that renders a template containing the header or product cards (home, search, product, cart, order, assistant and the new Wishlist page; verify the full list in `handlers.go`) calls it. The result is made available to the template as the saved-ID set plus `wishlist_count` and `wishlist_available`.
3. `product_card.html` and `product.html` render a filled heart when the product ID is in the set, otherwise an empty heart. How the card receives its flag is decided in the LLD after checking how `product_card.html` is invoked.
4. `header.html` renders a "Wishlist" link to `/wishlist` and, when `wishlist_available`, the count N.

Because the count comes from a fresh `GetWishlist` on each render, "the next page renders" always reflects the change (AC-2).

### 6.2 Wishlist page (AC-3, AC-8)

```mermaid
sequenceDiagram
  participant B as Browser
  participant U as ui
  participant C as cart-service
  participant P as catalog
  B->>U: GET /wishlist
  U->>C: GetWishlist(session)
  C-->>U: product_ids (newest first)
  loop each id (bounded concurrency, order preserved)
    U->>P: GetProduct(id)
    P-->>U: product or not-found
  end
  U->>U: convert price to selected currency
  U-->>B: page (not-found products omitted)
```

- Products are shown in the order returned by `GetWishlist` (newest first). Concurrent catalog fetches must not reorder the list. With at most 50 products, sequential calls would be slow, so the fetches run concurrently with bounded concurrency and results are placed back by index.
- Each row shows the picture, name and price converted with `convertCurrency` to `currentCurrency(r)` and formatted with `renderMoney`. The row also has "Move to cart" and "Remove" buttons.
- **Catalog does not return a product (AC-8).** A gRPC not-found from `GetProduct` leaves that product out of the page, and the page renders with the remaining products. Any other per-product failure (catalog unavailable, currency conversion failure) also leaves only that product out. The page does not fail and the failure is logged. The stored wishlist is **not** modified by a read.
- Header count versus page list: the header count is the number of saved products stored in the cart service. If some saved products are omitted because the catalog no longer returns them, the page lists fewer products than the count (see R-2).
- Empty wishlist: the page shows an empty-state message.

### 6.3 Add, remove, move (AC-1, AC-4, AC-5)

- **Heart add.**
  - `ADDED` or `ALREADY_PRESENT`: redirect to `return_to` (the heart is now filled).
  - `FULL`: redirect to `return_to` with `wishlist_notice=full`. Nothing was saved, so the heart stays empty and the header count is unchanged (AC-5).
  - Any error: redirect with `wishlist_notice=error`.
- **Heart remove and "Remove" button.** Call `RemoveFromWishlist`, then redirect. On error, redirect with `wishlist_notice=error`.
- **Move to cart (AC-4).** The order of operations protects against losing the product:
  1. Add to the cart with `insertCart(ctx, sessionID, productID, 1)`.
  2. Only if that succeeds, call `RemoveFromWishlist`.
  3. Redirect to `/wishlist`.
  - If step 1 fails, nothing is removed from the wishlist and the Wishlist page is rendered with an error message (for the existing per-item cart limit, reuse `cartLimitMessage`; verify its input and output in `handlers.go`).
  - If step 2 fails after step 1 succeeded, the product is in both the cart and the wishlist. The page shows the same `error` notice and the shopper can click "Remove". This partial state is acceptable and is never data loss.
  - Quantity is always 1, and the existing cart rules are unchanged.

### 6.4 Failure behavior

| Situation | Behavior |
|---|---|
| Cart service down or `GetWishlist` fails or times out, on any page with hearts (AC-9) | The wishlist read is treated as an empty set. Hearts are shown empty, and `wishlist_available` is false so the header count is hidden. The failure is logged. The wishlist read never causes a 500. |
| Cart service down, product page | The product page must load (AC-9). If `productHandler` or `renderProductPage` currently fails the whole page when its existing `getCart` call fails, this change makes that cart read tolerant on the **product page only**: the cart is treated as empty, so default quantity options and a cart count of 0 are used. This is the minimum needed for AC-9. The behavior of other pages when the cart service is down is not changed. |
| Cart service down, Wishlist page (AC-9) | Render `wishlist.html` with an error message such as "We couldn't load your wishlist. Please try again." and no list. The response is HTTP 200 with the message shown, as with the error message that `renderProductPage` already accepts. It is not the `renderHTTPError` 500 page. |
| Cart service down, heart or "Remove" or "Move to cart" | Redirect or render with the `error` notice. No 500 page. |
| Cart service running an older version without the new methods | The call returns gRPC `UNIMPLEMENTED`. The frontend treats any wishlist RPC error the same as "cart service down". This makes the rollout order (cart-service first, then ui) safe. |
| Catalog does not return a product | See 6.2. |
| Redis unreachable inside cart-service | gRPC error from the wishlist methods. The frontend treats it as above. |

## 7. Backward compatibility (AC-10)

- Proto changes are additive only (§4.1). `AddItem`, `GetCart`, `EmptyCart`, `CartItem`, `Cart` and the request messages are untouched.
- `ICartStore` and its three implementations do not change. The wishlist has its own interface (ADR-2).
- The `CartService` constructor gains a wishlist-store dependency. Verify in `Startup.cs` and `tests/CartServiceTests.cs` how `CartService` is constructed today and update every construction site.
- In ui, the regenerated `genproto` adds methods to the `CartServiceServer` interface. Existing test stubs in `handlers_test.go`, such as `cartServiceStub`, must still compile. The generated code requires embedding `UnimplementedCartServiceServer` (verify that the stubs embed it).
- `checkout`'s `fakeCart` in `main_test.go` implements checkout's **own** generated interface, which is unchanged.

## 8. Child ticket notes

### PER-429-1 — cart-service

Files (existing unless marked new):

- `src/protos/Cart.proto` (modify)
- `src/cartstore/IWishlistStore.cs` (**new**)
- `src/cartstore/RedisWishlistStore.cs` (**new**)
- `src/services/CartService.cs` (modify)
- `src/Startup.cs` (modify)
- tests, in `tests/CartServiceTests.cs` and/or a new `tests/WishlistTests.cs` (the LLD decides; verify that `tests/cartservice.tests.csproj` picks up new files)

API and schema notes:

- The store contract mirrors the method semantics in §4.2: add returns one of added / already present / full plus the count, remove returns the count, and list returns IDs newest first.
- The cap of 50 and the ordering rule live in one place, the Redis implementation. The service layer only validates arguments and maps results to the proto.
- Tests must exercise the real cap, ordering and idempotency logic. If the existing test setup has no Redis (verify in `tests/CartServiceTests.cs`), the LLD adds a Redis-backed test run that is clearly selected by configuration, instead of testing a second copy of the rules. See R-3.

### PER-429-2 — ui

Files (existing unless marked new):

- `protos/demo.proto`, `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go` (regenerated)
- `rpc.go`, `handlers.go`, `main.go`, `validator/validator.go`
- `templates/header.html`, `templates/product_card.html`, `templates/product.html`
- `templates/wishlist.html` (**new**)
- a heart icon and styles in `static/styles/styles.css` or a new `static/styles/wishlist.css` (the LLD decides)
- tests in `handlers_test.go` and/or a new `wishlist_test.go`

Notes:

- The frontend sends `product_id` values from forms. New payload types in `validator/validator.go` follow the existing `AddToCartPayload` rules for `product_id`, verified in that file.
- Heart toggling, notices and the Wishlist page all use POST-redirect-GET or direct render. No client-side script is required.

## 9. Acceptance criteria traceability

| AC | Where addressed |
|---|---|
| AC-1 | §4.3 forms, §6.1 heart state, §6.3 add/remove |
| AC-2 | §6.1 header link and count |
| AC-3 | §6.2 Wishlist page, newest-first order from §5 |
| AC-4 | §6.3 Move to cart |
| AC-5 | §4.2 `FULL` outcome and cap, §5 atomic add, §6.3 message |
| AC-6 | §5 separate key, `EmptyCart` and `PlaceOrder` untouched |
| AC-7 | §5 persistence, no in-memory state in either service |
| AC-8 | §6.2 not-found products omitted |
| AC-9 | §6.4 |
| AC-10 | §7 |
| AC-11 | §10 |

## 10. Test strategy

Cart-service (AC-11, AC-5, AC-6, AC-7):

- add
- remove
- list order is newest first
- the 51st product is rejected and the list is unchanged
- adding the same product twice returns `ALREADY_PRESENT` with no duplicate and unchanged order
- the wishlist is separate from the cart: `EmptyCart` leaves it unchanged

Wishlist survival across a cart-service restart is verified against the persisted store, by re-creating the store or service over the same Redis data.

UI (AC-11, plus AC-2, AC-5, AC-8):

- heart state filled and empty, and the add/remove form target
- Wishlist page: order, picture, name, converted price, buttons
- "Move to cart": cart gets quantity 1 and the wishlist loses the product, and nothing is removed if the cart add fails
- cart service down: product page loads with empty hearts, and the Wishlist page shows the error message and not a 500
- header link and count
- the "Your wishlist is full" notice
- a catalog-missing product omitted from the page

Existing cart and checkout tests must pass unchanged (AC-10).

## 11. Architecture decisions (ADRs)

**ADR-1 — Extend `CartService` rather than add a new gRPC service.**
- The ticket asks for new methods on the cart service. Adding methods to an existing service is wire-compatible, and the frontend already has a connection to it.
- Trade-off: the cart service's responsibility widens. A separate service would add a deployment unit for no benefit.

**ADR-2 — A separate `IWishlistStore` instead of extending `ICartStore`.**
- Adding methods to `ICartStore` would force `AlloyDBCartStore` and `SpannerCartStore` to implement behavior the ticket does not require.
- The wishlist is Redis-only. `Startup.cs` registers `RedisWishlistStore` when the Redis store is configured (verify the config switch). Otherwise the wishlist methods return gRPC `UNIMPLEMENTED` and the frontend degrades as in §6.4.

**ADR-3 — Redis sorted set with a sequence-number score, not a hash with timestamps.**
- A sorted set gives ordered reads, an O(1) membership check and an atomic cap check in one key.
- A sequence score avoids ties and clock dependence. A re-added product becomes the newest.

**ADR-4 — Idempotent add; "full" is a normal response outcome.**
- Adding a saved product is `ALREADY_PRESENT`, so the double-click and retry case is safe and the count never inflates.
- The already-present check precedes the cap check.
- `FULL` is a response status, so the frontend can show the fixed message without parsing error text.

**ADR-5 — State kept in cart-service only, session ID as key.**
- There are no accounts, and the frontend must survive restarts. The session ID from the cookie is the only identifier available, and it is the one the cart already uses.

**ADR-6 — Cart service read failures degrade to "empty" for hearts and to an inline error on the Wishlist page.**
- This is required by AC-9. The wishlist read must never turn a working page into a 500.

**ADR-7 — Move to cart is cart-first, then remove.**
- A failure between the two steps leaves the product in both places and never loses it. The reverse order could lose a product the shopper wanted.

## 12. Risks and open items

| # | Risk or item | Handling |
|---|---|---|
| R-1 | The product page may today fail when `getCart` fails, which would break AC-9. | §6.4 requires a tolerant cart read on the product page only. The LLD verifies the current code in `handlers.go` first. |
| R-2 | Saved products that the catalog no longer returns are hidden on the page but still count toward the header count and the 50-product limit. The shopper could not remove them from the UI. | Accepted for this change, since the ACs say they are "left out" and do not ask for cleanup. Pruning is possible later. This is recorded as a follow-up and is not an AC. |
| R-3 | Tests of the Redis script need Redis. Testing a second in-memory copy of the rules could drift. | The rules live in one implementation (§8). The LLD picks the Redis-backed test setup after checking `tests/CartServiceTests.cs`. |
| R-4 | If cart-service runs with AlloyDB or Spanner for the cart, there is no wishlist. | The wishlist is Redis-only per the ticket. The degraded behavior is defined in ADR-2. |
| R-5 | `ui`, `checkout` and `catalog` each carry their own copy of the proto. Drift is possible. | Only `ui` and `cart-service` copies change, with identical field numbers and enum values. Reviewers must diff the two. |
| R-6 | One extra `GetWishlist` call on each page render. | The call is bounded by a short timeout, and the payload is at most 50 short strings. |
| R-7 | Rolling deployment order. | Deploy cart-service before ui. If ui is deployed first, the new calls fail with `UNIMPLEMENTED` and the frontend degrades per §6.4. |

Items to verify in the code before the LLD is final:

- `Cart.proto` and `demo.proto` package and options.
- Key naming, TTL and `EmptyCart` deletion in `RedisCartStore`.
- The store-selection logic in `Startup.cs`.
- The redis client version.
- How the session cookie is set in `ensureSessionID`.
- How each page handler currently renders the header and cards, and what `injectCommonTemplateData` receives.
- The existing `getCart` failure handling in `productHandler` and `renderProductPage`.
- The existing router setup in `main.go`.

## 13. Out of scope

- Sharing a wishlist or keeping it across devices.
- Price-drop or back-in-stock notifications.
- Changes to the behavior of existing cart methods, `checkout` or `catalog`.
- Quantities in the wishlist: it holds products, and "Move to cart" always uses quantity 1.
