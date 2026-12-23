# HLD — PER-435: Decide how to add product reviews and ratings

## 1. Purpose and scope

This is a research-only ticket. It ships no code, protos, stores or deployments in any repo. Repos are read for context only. The HLD answers one question: **where should product reviews live, and which service should own them?**

The feature behind the question is:
- Shoppers leave a 1-5 star rating with a short comment.
- Product pages show the average rating and the latest reviews.
- Nothing stores reviews today.

Stack facts below come from the repo trees and outlines, which show `ui` and `catalog` as Go, `cart-service` as C#/.NET, and `recommendation-service` as Python. Repo context files do not describe stacks. Anything I could not confirm from the outlines is marked "verify in `<path>`".

## 2. How a product page gets its data today (AC-1)

`ui` is a Go server, `frontendServer` in `main.go`. `productHandler` in `handlers.go` fetches the product and then calls `renderProductPage`. The `ui` helpers in `rpc.go` correspond to these gRPC services (HTTP session handling is separate):

| Data on the page | Helper in `ui` (`rpc.go`) | Service called | Notes |
|---|---|---|---|
| The product itself | `getProduct` | `catalog` `ProductCatalogService.GetProduct` | The page cannot render without it. |
| Currency list and price conversion | `getCurrencies`, `convertCurrency` | `boutique` `CurrencyService` (`GetSupportedCurrencies`, `Convert`) | |
| Cart size, header and quantity options | `getCart` | `cart-service` `CartService.GetCart` | |
| Wishlist heart state | `wishlistData` then `getWishlist` | `cart-service` `CartService.GetWishlist` | |
| "You may also like" | `getRecommendations` | `recommendation-service` `RecommendationService.ListRecommendations` | That service calls `catalog` `ListProducts`. |
| Ad | `chooseAd`, `getAd` | `ads-service` `AdService.GetAds` | |
| Packaging info | `httpGetPackagingInfo` | Optional HTTP service | Used only if `isPackagingServiceConfigured` is true. |

Which of these failures `renderProductPage` tolerates must be confirmed in `handlers.go`.

Other facts that matter for reviews:
- **Session ID.** The `ensureSessionID` middleware in `middleware.go` sets a session ID in a cookie. `sessionID(r)` returns it. It is passed as `user_id` to cart and wishlist calls. It is the only shopper identity, and it is unauthenticated and client-held.
- **Existing degradation.** `TestWishlistProductPageLoadsWhenCartServiceDown` in `wishlist_test.go` shows the product page already loads when the wishlist data from `cart-service` is unavailable. Wishlist is the precedent for "optional data on the product page".
- **Search timeout.** `handlers.go` has `searchTimeout` (3 s) for the search RPC. This is a precedent for a short timeout on a non-critical call.
- **Catalog shape.** `catalog` is read-only today. `catalog_loader.go` has `loadCatalogFromLocalFile` (`products.json`) and `loadCatalogFromAlloyDB`. It fills one in-memory `ListProductsResponse`. Whether it ever reloads is "verify in `catalog_loader.go`". `catalog` has no write path.
- **Wishlist storage precedent.** `cart-service` already added wishlist alongside the cart:
  - `IWishlistStore` has `RedisWishlistStore` and `UnavailableWishlistStore`.
  - `RedisWishlistStore` uses a key prefix (`wishlist:`), an atomic Lua `AddScript` and a cap, `MaxWishlistItems = 50`.
  - Cart storage is selectable (`RedisCartStore`, `AlloyDBCartStore`, `SpannerCartStore`), but wishlist works only with Redis.
- **Proto copies.** Each repo keeps its own copy of the proto and generated code: `protos/demo.proto` plus `genproto/` in `ui`, `catalog` and `recommendation-service`, and `src/protos/Cart.proto` in `cart-service`. The copies drift. The `catalog` generated `CartServiceClient` has no wishlist methods while `ui` does. Additive proto changes are therefore safe for services that do not regenerate.

```mermaid
flowchart LR
  B[Browser] --> UI[ui: productHandler / renderProductPage]
  UI -->|GetProduct| CAT[catalog]
  UI -->|GetSupportedCurrencies, Convert| CUR[boutique CurrencyService]
  UI -->|GetCart, GetWishlist| CART[cart-service]
  UI -->|ListRecommendations| REC[recommendation-service]
  REC -->|ListProducts| CAT
  UI -->|GetAds| ADS[ads-service]
  CART --> R[(Redis, or AlloyDB/Spanner for cart)]
```

`checkout` also calls `catalog.GetProduct` and `cart-service` (`GetCart`, `EmptyCart`). Anything that destabilises `catalog` or `cart-service` therefore also affects order placement.

## 3. Options

All three options share the same `ui` work:
- a review section on `templates/product.html`
- a submit handler plus validation in the `validator` package
- a client call in `rpc.go`
- regenerated proto code in `genproto/`

They differ in which service and store sit behind that call.

### Option 1 — Extend the catalog service

`catalog` gains a write path and a store for reviews. New catalog RPCs would be `AddReview` and a read RPC returning summary plus latest reviews, e.g. `GetProductReviews`.

### Option 2 — New reviews service

A new `ReviewService` with its own store is called directly by `ui`.

### Option 3 — Reviews in the cart service's Redis

`cart-service` adds review methods to `CartService`, following the wishlist pattern: a new store interface, a Redis implementation, and an "unavailable" implementation for configs without Redis.

Option 3 could also mean a separate service sharing the same Redis instance. That is strictly worse than option 2: it has option 3's data coupling plus a new service.

## 4. Comparison

### AC-2a — Services and protos that change

| | Option 1: catalog | Option 2: new service | Option 3: cart-service Redis |
|---|---|---|---|
| Services changed | `catalog` (new RPCs, write path, store access). `ui`. | New `reviews-service` (new repo). `ui`. `catalog` and `cart-service` untouched. | `cart-service` (new RPCs and store classes). `ui`. |
| Protos | `catalog/protos/demo.proto` plus regenerated `genproto/`. `ui/protos/demo.proto` plus `genproto/`. If review data went into the `Product` message, `checkout` and `recommendation-service` copies would also need regenerating. New methods alone are additive and need nothing from them. | New proto owned by `reviews-service`. `ui` copy plus `genproto/`. No change to shared messages. | `cart-service/src/protos/Cart.proto` plus `ui/protos/demo.proto`. The rest of `CartService` stays as is. |
| Existing files touched | `catalog`: `product_catalog.go`, `catalog_loader.go`, `server.go`. `ui`: `rpc.go`, `handlers.go`, `templates/product.html`, `validator/validator.go`. | `ui`: `main.go` (new connection and env var), `rpc.go`, `handlers.go`, `templates/product.html`, `validator/validator.go`. | `cart-service`: `src/services/CartService.cs`, `src/Startup.cs` (store registration, verify). New store files under `src/cartstore/`. `ui`: `rpc.go`, `handlers.go`, `templates/product.html`, `validator/validator.go`. |
| Blast radius of the change | `catalog` is used by `ui`, `checkout` and `recommendation-service`. | New code only. | `cart-service` is used by `ui` and `checkout`. |

### AC-2b — New infrastructure

| | Option 1 | Option 2 | Option 3 |
|---|---|---|---|
| Store | A writable, durable store reachable from `catalog`. The local `products.json` mode cannot hold writes. The AlloyDB mode may be reusable (verify in `catalog_loader.go`). | A new store owned by the service. The product is an open question, see section 10. | None. The existing Redis is used. |
| New service | No | Yes: new repo, build, image, health check | No |
| Deployment | `catalog` needs store credentials and write access. Manifest location is not visible in the provided repos (verify). | A new deployment, an address env var for `ui`, store provisioning and credentials. | None, other than confirming Redis memory and persistence. |
| Constraint | Reviews would only work where `catalog` runs in the DB-backed mode. | None beyond the above. | Only works when `cart-service` runs with Redis. The wishlist already behaves this way via `UnavailableWishlistStore`. If cart uses AlloyDB or Spanner, reviews are unavailable in that environment. |

### AC-2c — Product page when the review store is down

The rule in all options: reviews must be an optional dependency of the page. `ui` calls with a short timeout and, on failure, renders the page without the review section, or with "Reviews are unavailable right now". This is the same approach as the wishlist.

| | Option 1 | Option 2 | Option 3 |
|---|---|---|---|
| Page loads? | Yes, if reviews use a separate read RPC and `ui` degrades. No, if reviews were folded into `GetProduct`, because that call is required for the page. | Yes. `ui` degrades when `reviews-service` or its store fails. | Yes. `ui` degrades when the review call fails. |
| What else breaks | A review-store problem inside `catalog` can drag down `GetProduct`, which `ui` and `checkout` both need. This depends on whether `catalog` start-up or health depends on the store. Verify in `catalog_loader.go` and `product_catalog.go` (`Check`). | Nothing else. | Redis down already breaks the cart. A review write storm or memory pressure on shared Redis could hurt carts, and so checkout. |

### AC-2d — Shopper identity, spam and repeat reviews

The same identity model applies to all three options: the session ID from `ensureSessionID` and `sessionID(r)`, sent as `user_id` as it is for cart and wishlist. There are no accounts, so the identity is anonymous and not authenticated.

Proposed rules (one set; the options differ only in where they are enforced):
- **One review per (product, session).** A second submission replaces the first. This keeps repeat reviews from inflating the average.
- **Rate limit per session**, e.g. a small number of review writes per hour. The number is an open question.
- **Validation:**
  - rating is an integer from 1 to 5
  - comment is non-empty or optional (open question)
  - comment has a maximum length (proposed 500 characters, to confirm)
  - rating and comment are checked in the `ui` `validator` package, and checked again in the owning service
- **Output encoding** of comments in the page template (verify `ui` uses Go `html/template`).

Where each option enforces them:

| | Option 1 | Option 2 | Option 3 |
|---|---|---|---|
| Uniqueness | Unique key in the new store | Unique key in the new store | Redis hash or sorted set keyed by product with the session as the field or member |
| Rate limit | In `catalog` (needs new state) | In `reviews-service` | Counter with expiry in Redis, set atomically by a Lua script (as `AddScript` does for wishlist) |

**Limits that remain in all options:**
- A shopper can get a new session ID by clearing cookies, so determined spam is not stopped.
- A per-IP throttle at `ui` or at the edge helps.
- "Verified purchase only" would need order history. This HLD does not confirm that `checkout` stores orders. It is an open question.
- Accounts are out of scope.

### AC-2e — Average rating: computed and kept current

All options keep a **per-product aggregate (review count and rating sum)** updated in the same atomic operation as the review write. This is the proposed approach.
- **New review:** count + 1, sum + rating.
- **Replacement by the same session:** sum + (new rating − old rating), count unchanged.
- **Read:** average = sum / count, returned with the count. With zero reviews no average is shown. `ui` formats it, e.g. to one decimal.

Per option:
- **Option 1:** transaction in the `catalog` store. `catalog`'s in-memory catalog does not store this, so reads come from the store, not from the cached product list.
- **Option 2:** transaction in the reviews store.
- **Option 3:** a Lua script on Redis updates the review entry, the summary hash and the "latest" ordering in one step.

Computing the average on every read is possible at demo scale but gives no advantage. Not recommended.

### AC-2f — Effort

| | Option 1 | Option 2 | Option 3 |
|---|---|---|---|
| Size | **L** | **L** | **M** |
| Why | The read-only in-memory `catalog` becomes stateful. It needs a store, a write path, a safe rollout for a service shared with `checkout` and `recommendation-service`, and `ui` work. | A new repo, pipeline, deployment, store and proto, plus `ui` work. The most pieces, but each is routine and independent. | Reuses a known pattern: new store interface, Redis implementation and Lua script in `cart-service`, plus `ui` work. No new infrastructure. |

## 5. Contracts (proposed for the recommended option; not created by this ticket)

Names follow the existing proto style (`user_id` carries the session ID). Field numbers and final names are for the follow-up ticket.

```
service ReviewService {
  rpc AddReview(AddReviewRequest) returns (AddReviewResponse);
  rpc GetProductReviews(GetProductReviewsRequest) returns (GetProductReviewsResponse);
}
AddReviewRequest         { user_id, product_id, rating (1-5), comment }
AddReviewResponse        { status (CREATED | UPDATED | RATE_LIMITED), summary }
GetProductReviewsRequest { product_id, limit }
GetProductReviewsResponse{ summary { average_rating, review_count }, reviews[] { rating, comment, created_at } }
```

- Reviews returned to `ui` never include the session ID.
- One read call per product page keeps the page to one extra RPC.
- Invalid input returns an `InvalidArgument` gRPC status.

## 6. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Session ID can be reset by the shopper | Repeat and spam reviews | Per-session limit plus per-IP throttle. Accept that this is not a hard guarantee. |
| Comment content (XSS, abuse) | Safety and brand | Template escaping, length cap. Moderation is an open question. |
| Proto copies drift | Wrong calls | Additive changes only. Regenerate in `ui` and the owning service. |
| New dependency slows the page | Slower product pages | Short timeout, as `searchTimeout` does. Render without reviews on failure. |
| Option 3: Redis persistence and memory unknown | Lost reviews or evicted carts | Verify Redis configuration before any decision to use it. |
| Option 1: `catalog` startup depends on the new store | Whole shop down | Do not make `catalog` health depend on reviews. |
| Manifest and deployment location not visible in the provided repos | Estimates for deployment may be off | Confirm in the first follow-up ticket. |

## 7. Decisions (proposed, pending the open questions in section 10)

- **ADR-1 — Reviews are owned by a dedicated reviews service.** Reviews are durable user content with their own lifecycle. They should not share a store or a failure domain with the catalog (`checkout`, `recommendation-service`) or the cart (`checkout`). Status: proposed.
- **ADR-2 — Identify shoppers by the existing session ID; one review per (product, session), replacement on resubmit.** No accounts are introduced. Status: proposed.
- **ADR-3 — Maintain a per-product count and sum at write time.** Reads return the average with the count. Status: proposed.
- **ADR-4 — `ui` treats reviews as optional.** It calls with a short timeout and renders the page without the review section on failure, as it does for wishlist data. Status: proposed.
- **ADR-5 — One read call returns summary and latest reviews.** The page makes one extra RPC. Status: proposed.

## 8. Recommendation

**Recommend Option 2: a new reviews service with its own store, called by `ui`.**

Reasons:
1. **Ownership and lifecycle fit.** Reviews are durable user content. `catalog` is a read-only product list today, and the cart's Redis is shopper-scoped, short-lived data.
2. **Failure isolation.** A reviews outage affects only the review section. Option 1 puts new write-path risk into a service that `checkout` and `recommendation-service` need. Option 3 shares Redis with carts, so a review problem can hurt checkout.
3. **No environment limits.** Option 3 only works where `cart-service` runs with Redis. Option 1 only works where `catalog` is DB-backed.
4. **No proto spread.** The new proto lives only in the new service and `ui`.
5. **Cost is acceptable.** It is L, the same as Option 1, and larger than Option 3's M. The extra work is routine: a new service, store and deployment.

**Fallback:** if the team will not add a service, Option 3 is the better of the other two, but only once Redis persistence and memory headroom are confirmed. Option 1 is the weakest.

## 9. Proposed follow-up tickets (to build Option 2)

1. **Define the ReviewService proto and scaffold `reviews-service`.** Create the new repo with the service skeleton, health check and the contract in section 5.
2. **Implement review storage and rating aggregate.** Add the store, `AddReview` and `GetProductReviews`, the per-(product, session) replace rule, the per-session rate limit and the count/sum aggregate, with tests.
3. **Deploy `reviews-service`.** Provision the store, add the image, deployment, health check and address env var for `ui`, and credentials.
4. **ui: connect to ReviewService and show reviews on the product page.** Add the connection in `main.go`, the `rpc.go` client call, the average and latest reviews in `templates/product.html`, a short timeout, and a fallback when the call fails.
5. **ui: add the review submission form and handler.** Add the 1-5 star and comment form, a `validator` payload, safe redirect back to the product page, and a per-IP throttle (if chosen).
6. **Reviews failure-mode and end-to-end tests.** Cover the product page when `reviews-service` is down, repeat reviews from one session, and average updates after a replacement.

Each ticket stays additive, so none needs a coordinated release.

## 10. Open questions (a person must answer before building)

1. **Which store product** will `reviews-service` use, and is an existing instance (e.g. the AlloyDB used by `catalog`) allowed? What are the durability and backup needs?
2. **Which language and repo conventions** should the new service follow? The existing repos are mixed.
3. **Where do deployment manifests live**, and who owns them? They are not visible in the provided repos.
4. **Resubmission:** replace the earlier review (proposed) or reject it?
5. **Comment rules:** is a comment required or optional, and what is the maximum length (500 proposed)?
6. **Spam limits:** what per-session and per-IP limits, and is stopping cookie resets worth more effort?
7. **Verified purchase:** should only shoppers with a completed order be allowed to review? Does `checkout` keep order history we can use?
8. **Moderation:** is any review moderation or profanity handling needed at launch?
9. **Display:** should reviews show an author name or stay anonymous? How many "latest" reviews does the page show?
10. **Rating on other pages:** should home or search cards show the average? If so, a batch read of summaries would be needed.
11. **Review editing or deletion** by the shopper: needed, or out of scope?
12. **If Option 3 is ever chosen instead:** is the cart Redis persistent, what is its eviction policy, and does every environment run `cart-service` on Redis?
