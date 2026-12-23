# Merged plan — PER-435

Execution order (1 ticket(s)):

1. `01`

Specs (1): `specs/01.md`

---

## Spec `specs/01.md`

# Tech stub: 01: Decide how to add product reviews and ratings

## 1. Nature of this ticket

Research only. The ticket ships no code, protos, stores or deployments in any repo (AC-5). The deliverables are spec documents: the HLD and this stub.

Everything under "Contracts" and "Proposed follow-up tickets" below describes work for later tickets. This ticket does not create it.

## 2. Stack

**Source rule.** The `repo-context` files for `cart-service`, `catalog`, `recommendation-service` and `ui` contain only the placeholder "Describe this repo's stack, layout, and constraints." They record base branch `main` and empty Test and Lint commands, and no stack. No stack is therefore declared in repo-context.

The language facts below come from `repo-tree` and `repo-outline`. They are context only. Nothing here prescribes a stack for new code.

| Repo | Observed from tree/outline | Relevant to reviews |
|---|---|---|
| `ui` | Go: `main.go`, `handlers.go`, `rpc.go`, `middleware.go`, `templates/*.html`, `validator/`, `genproto/`, `protos/demo.proto` | The only caller of any review API. It owns the session cookie. |
| `catalog` | Go: `server.go`, `product_catalog.go`, `catalog_loader.go`, `products.json`, `protos/demo.proto`, `genproto/` | Read-only product list loaded from `products.json` or AlloyDB. |
| `cart-service` | C#/.NET: `src/Startup.cs`, `src/services/CartService.cs`, `src/cartstore/*`, `src/protos/Cart.proto` | Redis, AlloyDB or Spanner cart stores. Wishlist works on Redis only. |
| `recommendation-service` | Python: `recommendation_server.py`, `demo_pb2*.py`, `protos/demo.proto` | Calls `catalog.ListProducts`. Not touched by any option unless `Product` changes. |

There are no declared test or lint commands in any repo-context. No code is written here, so none are needed.

## 3. Current product page data flow (AC-1)

`ui` registers `GET /product/{id}` in `main.go` and serves it with `productHandler` in `handlers.go`. That handler calls `getProduct` and then `renderProductPage`.

| Page data | `ui` helper (`rpc.go`) | Service and RPC | If it fails |
|---|---|---|---|
| Product | `getProduct` | `catalog` `ProductCatalogService.GetProduct` | HTTP 500 |
| Currency list | `getCurrencies` | `boutique` `CurrencyService.GetSupportedCurrencies` | HTTP 500 |
| Price conversion | `convertCurrency` | `boutique` `CurrencyService.Convert` | HTTP 500 |
| Cart size and quantity options | `getCart` | `cart-service` `CartService.GetCart` | Tolerated: the page renders with an empty cart, per the AC-9 comment in `renderProductPage`. |
| Wishlist heart state | `wishlistData` then `getWishlist` | `cart-service` `CartService.GetWishlist` | Tolerated: `TestWishlistProductPageLoadsWhenCartServiceDown`. |
| Recommendations | `getRecommendations` | `recommendation-service` `ListRecommendations`, then `catalog` `GetProduct` per ID | Tolerated: the error is logged only. |
| Ad | `chooseAd`, `getAd` | `ads-service` `AdService.GetAds`, 100 ms timeout in `getAd` | Verify the fallback in `chooseAd` in `handlers.go`. |
| Packaging info | `httpGetPackagingInfo` | Optional HTTP service, only if `isPackagingServiceConfigured` | Error printed, page continues. |

Facts that shape the options:
- **Session identity.** The `ensureSessionID` middleware in `middleware.go` reads or creates the cookie `shop_session-id` (`cookieSessionID`) and `sessionID(r)` returns it. The cookie lifetime is `cookieMaxAge`, 48 hours. When env `ENABLE_SINGLE_SHARED_SESSION` is `"true"`, every shopper gets the same hard-coded ID. The ID is unauthenticated and client-held.
- **Precedent for optional page data.** Cart and wishlist are already optional on the product page. Reviews should follow the same pattern.
- **Shared callers.** `checkout` calls `catalog.GetProduct` and `cart-service` (`GetCart`, `EmptyCart`). `recommendation-service` calls `catalog.ListProducts`.
- **Proto copies.** Each repo keeps its own copy of the proto and generated code. The copies already differ: the `catalog` and `recommendation-service` generated cart clients have no wishlist methods, and `recommendation-service`'s `SearchProductsRequest` has no `category`. Additive changes are safe for services that do not regenerate.

## 4. Option comparison summary (AC-2)

Full reasoning is in the HLD. This table is the contract the HLD and the checks below must agree on.

| Dimension | Option 1: extend `catalog` | Option 2: new reviews service | Option 3: cart-service Redis |
|---|---|---|---|
| 2a Services and protos that change | `catalog` (new RPCs, write path) and `ui`. `catalog/protos/demo.proto` and `ui/protos/demo.proto`, plus regenerated `genproto/`. Other proto copies change only if the `Product` message changes. | New service and its new proto. `ui` (proto copy, `main.go`, `rpc.go`, `handlers.go`, `templates/product.html`, `validator/validator.go`). `catalog` and `cart-service` untouched. | `cart-service` (`Cart.proto`, `CartService.cs`, new store classes, `Startup.cs`) and `ui`. |
| 2b New infrastructure | A durable writable store for `catalog`. `products.json` mode cannot hold writes. AlloyDB reuse is possible (verify in `catalog_loader.go`). Credentials and write access are needed. | New service (repo, image, deployment, health check), new store, address env var for `ui`. | None beyond the existing Redis. Works only where `cart-service` runs on Redis. |
| 2c Store down | The page loads only if reviews use a separate read RPC and `ui` degrades. A review-store problem can hurt `GetProduct`, which `ui` and `checkout` need. | The page loads. `ui` renders without reviews. Nothing else is affected. | The page loads if `ui` degrades. Redis down already breaks carts. Heavy review load can pressure the shared Redis and so affect checkout. |
| 2d Identity, spam, repeats | Session ID as `user_id`. One review per (product, session), replace on resubmit. Per-session rate limit. Both enforced in `catalog`, which needs new state. | Same rules, enforced in the reviews service. | Same rules, enforced in `cart-service` with Redis keys and an atomic Lua script, as the wishlist's `AddScript` does. |
| 2e Average rating | Count and sum kept per product, updated in the same transaction as the review write. Average = sum / count at read. | Same, in the reviews store. | Same, using a Lua script that updates review, summary and latest-order together. |
| 2f Effort | L | L | M |

**Limits common to all options:**
- Clearing cookies yields a new session ID, so determined spam is not stopped.
- The 48-hour cookie lifetime lets a returning shopper review again.
- With `ENABLE_SINGLE_SHARED_SESSION=true` all shoppers share one ID, so "one review per session" would mean one review per product in total. That mode is for demo or load use and must not be assumed in production.
- Accounts and "verified purchase" are out of scope and appear only as open questions.

## 5. Recommendation (AC-3)

**Option 2: a new reviews service with its own store, called by `ui`.**

1. Reviews are durable user content. `catalog` is a read-only list, and the cart's Redis is short-lived, shopper-scoped data.
2. A reviews outage then affects only the review section. Options 1 and 3 can reach `checkout` through `catalog` or the shared Redis.
3. It has no environment limits. Option 1 needs a DB-backed `catalog`, and Option 3 needs `cart-service` on Redis.
4. The proto stays in the new service and `ui`, so no shared proto spreads.
5. Its effort is L, the same as Option 1. The extra work is routine.

Fallback: Option 3, only after Redis persistence and memory headroom are confirmed. Option 1 is the weakest.

## 6. Contracts (proposed for follow-up; not created by this ticket)

Names follow the existing style, where `user_id` carries the session ID. Field numbers and final names belong to the follow-up ticket.

```proto
service ReviewService {
  rpc AddReview(AddReviewRequest) returns (AddReviewResponse) {}
  rpc GetProductReviews(GetProductReviewsRequest) returns (GetProductReviewsResponse) {}
}

enum AddReviewStatus { ADD_REVIEW_STATUS_UNSPECIFIED = 0; CREATED = 1; UPDATED = 2; RATE_LIMITED = 3; }

message AddReviewRequest          { string user_id = 1; string product_id = 2; int32 rating = 3; string comment = 4; }
message AddReviewResponse         { AddReviewStatus status = 1; ReviewSummary summary = 2; }
message GetProductReviewsRequest  { string product_id = 1; int32 limit = 2; }
message GetProductReviewsResponse { ReviewSummary summary = 1; repeated Review reviews = 2; }
message ReviewSummary             { double average_rating = 1; int32 review_count = 2; }
message Review                    { int32 rating = 1; string comment = 2; int64 created_at = 3; }
```

Rules:
- Rating is an integer from 1 to 5. Invalid input returns gRPC `InvalidArgument`.
- Comment has a maximum length (500 proposed; open question).
- `Review` never carries the session ID.
- `ui` makes one extra RPC per product page, with a short timeout.
- The average is shown only when `review_count` > 0.

Aggregate update at write time:
- New review: count + 1, sum + rating.
- Replacement by the same session: sum + (new − old), count unchanged.

## 7. File touch list

**This ticket**

| Path | Action |
|---|---|
| `specs/01.md` (this file) | Create |
| `hld.md` (ticket spec folder) | Created by the architect step |
| Any file in `ui`, `catalog`, `cart-service`, `recommendation-service`, `checkout`, or any other repo | **No change** |

**Read for context only (not modified)**
- `ui`: `main.go`, `handlers.go` (`productHandler`, `renderProductPage`, `wishlistData`), `rpc.go`, `middleware.go`, `wishlist_test.go`, `protos/demo.proto`, `templates/product.html`, `validator/validator.go`
- `catalog`: `server.go`, `product_catalog.go`, `catalog_loader.go`, `products.json`, `protos/demo.proto`
- `cart-service`: `src/protos/Cart.proto`, `src/services/CartService.cs`, `src/Startup.cs`, `src/cartstore/RedisWishlistStore.cs`
- `recommendation-service`: `recommendation_server.py`, `protos/demo.proto`

**Files the follow-up tickets would touch under Option 2 (listed for sizing only)**
- New repo: `reviews-service`. Its layout, language and store are open questions.
- `ui`: `protos/demo.proto`, `genproto/`, `main.go`, `rpc.go`, `handlers.go`, `templates/product.html`, `validator/validator.go`, new handlers and tests.
- Deployment manifests: location not visible in the provided repos, so verify.

## 8. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| The session ID can be reset by the shopper, and it expires after 48 hours | Repeat and spam reviews | Per-session limit plus per-IP throttle. State plainly that this is not a hard guarantee. |
| `ENABLE_SINGLE_SHARED_SESSION=true` makes all shoppers one identity | One review per product in total | Treat as a demo-only mode. Confirm in the open questions. |
| Comment content (XSS, abuse) | Safety and brand | Escaped by templates (`html/template` is imported in `handlers.go`). Length cap. Moderation is an open question. |
| Product page latency from a new dependency | Slower pages | Short timeout, as `searchTimeout` does. Render without reviews on failure. |
| Proto copies drift | Wrong calls | Additive changes only. Regenerate in `ui` and the owning service. |
| Redis persistence and eviction unknown (Option 3) | Lost reviews or evicted carts | Verify before choosing Option 3. |
| `catalog` startup or health coupled to a new store (Option 1) | Shop-wide outage | Keep the review store out of `catalog` health and startup. |
| Deployment manifests not visible | Deployment effort may be misjudged | Confirm in the first follow-up ticket. |
| Context cut-offs: `handlers.go` and `wishlist_test.go` were truncated in the provided files, and `protos/demo.proto`, `templates/product.html` and `validator/validator.go` were not included in `ui` | Details such as `chooseAd` fallback could be wrong | Mark "verify in `<path>`" where they matter. |

## 9. Proposed follow-up tickets (AC-4)

1. **Define the ReviewService proto and scaffold `reviews-service`.** New repo with service skeleton, health check and the contract above.
2. **Implement review storage and rating aggregate.** Store, `AddReview`, `GetProductReviews`, replace-per-(product, session), per-session rate limit, count and sum aggregate, tests.
3. **Deploy `reviews-service`.** Provision the store, image, deployment, health check, credentials and the `ui` address env var.
4. **ui: connect to ReviewService and show reviews on the product page.** Connection in `main.go`, client in `rpc.go`, average and latest reviews in `templates/product.html`, short timeout, fallback on failure.
5. **ui: add the review submission form and handler.** 1-5 star and comment form, `validator` payload, redirect back to the product page, per-IP throttle if chosen.
6. **Reviews failure-mode and end-to-end tests.** Product page with `reviews-service` down, repeat reviews from one session, average after a replacement.

## 10. Open questions for a person (before building)

1. Which store product will the reviews service use, and may an existing instance (for example the `catalog` AlloyDB) be reused? What are the durability and backup needs?
2. Which language and repo conventions should the new service follow? The existing repos are mixed.
3. Where do deployment manifests live, and who owns them?
4. Should a repeat review replace the earlier one (proposed) or be rejected?
5. Is the comment required or optional, and what is its maximum length (500 proposed)?
6. What per-session and per-IP limits apply, and is protection against cookie resets worth the effort?
7. Is `ENABLE_SINGLE_SHARED_SESSION` ever used in an environment where reviews will be live?
8. Should only shoppers with a completed order be able to review, and does `checkout` keep order history we can use?
9. Is moderation or profanity handling needed at launch?
10. Anonymous or named reviews, and how many "latest" reviews should the page show?
11. Should home and search cards show the average? That would need a batch read of summaries.
12. Do shoppers need to edit or delete their reviews?
13. If Option 3 is ever chosen: is the cart Redis persistent, what is its eviction policy, and does every environment run `cart-service` on Redis?

## 11. Verification checks (7)

These are reviews of the HLD against the criteria. The count matches the story's Tests section.

| # | Check | AC |
|---|---|---|
| 1 | The HLD has a current product page data flow section naming the services the frontend calls. | AC-1 |
| 2 | The comparison covers all three options on dimensions 2a–2e with no gaps. | AC-2 |
| 3 | Each option has an S, M or L size (2f). | AC-2f |
| 4 | The HLD ends with one recommendation, its reasons, and the open questions. | AC-3 |
| 5 | The recommendation follows from the comparison. | AC-3 |
| 6 | Each follow-up ticket has a title and a one-line description, and together they cover building the recommended option. | AC-4 |
| 7 | The change set contains no code changes in any repo. | AC-5 |

---

# Story summaries

- `01-ads-service`: Story — PER-435: Decide how to add product reviews and ratings

---

_Single-ticket pack: order is trivial (no multi-split)._
