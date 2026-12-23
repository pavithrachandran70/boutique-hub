## Checks

- AC-1: HLD §2 and the spec's §3 both name the services `ui` calls for a product page: catalog, boutique (CurrencyService), cart-service, recommendation-service and ads-service, plus the optional packaging HTTP service. These match `renderProductPage`, `getProduct`, `getCurrencies`, `convertCurrency`, `getCart`, `getRecommendations` and `getAd` in `ui`.
- Failure behavior on the page: the spec says cart errors are tolerated (the AC-9 comment in `renderProductPage`), recommendation errors are only logged, and currency errors give a 500. All three match `handlers.go`. The `chooseAd` fallback is marked "verify", which is honest because that code is not shown.
- Session identity: `cookieSessionID`, `cookieMaxAge` (48h) and `ENABLE_SINGLE_SHARED_SESSION` all exist in `main.go` and `middleware.go` as the spec describes. `sessionID(r)` is passed as `user_id` to cart calls.
- Proto drift claim: the catalog and recommendation generated cart clients have no wishlist methods, and the recommendation `SearchProductsRequest` has no `category`. Both match the repo files and outlines.
- Wishlist precedent: `IWishlistStore` with `RedisWishlistStore` and `UnavailableWishlistStore`, the `AddScript` Lua script, `MaxWishlistItems = 50` and the `wishlist:` prefix all match `RedisWishlistStore.cs` and `Startup.cs`. The Redis-only constraint for Option 3 is correct, since the in-memory, Spanner and AlloyDB paths all register `UnavailableWishlistStore`.
- Catalog facts: `products.json` and AlloyDB loaders, with no write path, are correct. The HLD says "verify" on reload and health behavior, which is appropriate.
- AC-2 coverage: HLD §4 has one table per dimension 2a–2f with all three options and no empty cells. The spec's §4 summary table agrees with the HLD on every cell, including sizes of L, L and M.
- AC-3: the recommendation is Option 2 and follows from the comparison (failure isolation, no environment limits, no shared-proto spread). The open questions come after it. The HLD's open-question list and the spec's agree, except that the spec splits out the shared-session question (spec Q7) and the HLD folds it into the risks.
- AC-4: the six follow-up tickets in HLD §9 match the spec's §9, each with a title and one line.
- AC-5: the file plans in the HLD, spec and story list no repo changes. The proto snippets are labelled "proposed, not created by this ticket".
- Test count: the requirements test plan, the spec's §11 and the story's Tests section all list 7 checks with the same wording.
- Contracts: the HLD §5 and spec §6 proto sketches agree on RPC names, message names and the status values CREATED, UPDATED and RATE_LIMITED.
