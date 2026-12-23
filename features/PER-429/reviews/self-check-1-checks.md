## Checks

- **ACs → stories (cart-service):** AC-5, AC-6, AC-7, AC-10 and the cart-service half of AC-11 map to Story 01 ACs 1–8 and its 10 tests. The count matches the breakdown's 10.
- **ACs → stories (ui):** AC-1, AC-2, AC-3, AC-4, AC-5, AC-7, AC-8, AC-9 and the frontend half of AC-11 map to Story 02 ACs 1–12 and its 14 tests. The count matches the breakdown's 14.
- **Proto copies:** the HLD, spec 1, spec 2 and both stories give identical rpc names, message names, field numbers and enum values. Names are consistent: `IWishlistStore`, `RedisWishlistStore`, `UnavailableWishlistStore`, `MaxWishlistItems = 50`.
- **Existing code in cart-service:** `RedisCartStore` uses the bare `userId` as its key and sets no TTL. `EmptyCartAsync` only overwrites that key, so `wishlist:*` is untouched. Story 01 states this correctly.
- **Constructor change:** `CartService` is built only by DI via `MapGrpcService<CartService>`, and `CartServiceTests` never calls `new CartService`. Every `Startup` branch registers an `IWishlistStore`, so the existing tests still resolve.
- **Lua script:** the order is already present → full → add as newest, with score = top + 1. A re-add at 50 returns `ALREADY_PRESENT` as test 4 expects, and a removed-then-re-added product becomes the newest as test 3 expects.
- **Story 01 tests through the host:** the `HostBuilder` takes no env vars, so an empty `REDIS_ADDR` selects the in-memory fallback and `UnavailableWishlistStore`. Argument validation runs before the store, so test 9 gets `UNIMPLEMENTED` for valid arguments. Test 8 `INVALID_ARGUMENT` for empty ids is also correct.
- **Story 02 stubs and helpers:** the stubs embed the `Unimplemented*` servers by value, and every service the pages call is registered. `wlRequest` sets the logger and session context keys the handlers read. The `wl*` helper names do not clash with `handlers_test.go`. All imports in `wishlist_test.go` are used.
- **Tests 1–2:** the `home` and `product` templates render `value="P1"` and `action="/wishlist/remove"` as the assertions expect. `wlHeartForm` selects on `wishlist-heart-form`, so it skips the "Add To Cart" form. `return_to` is `/` on home and `/product/P1` on the product page.
- **Test 3:** the exact `<span class="wishlist-count">N</span>` markup matches the header template. Count 2 → 3 → 2 follows the stub, which prepends new ids.
- **Test 4:** a cookie sets EUR and the currency stub returns EUR 10, so the price appears 3 times. There are 3 move forms and 3 remove forms, because the heart is not on this page.
- **Tests 5–7:** `wishlistRedirect` returns `/wishlist` and the stub call order is `AddItem:P1:1,RemoveFromWishlist:P1`.
- **Test 8:** the cart-limit text passes through `cartLimitMessage`, and the apostrophe in `wishlistMoveErrorMessage` escapes the same way in the template and in `HTMLEscapeString`.
- **Test 9:** the redirect is `/?wishlist_notice=full`, and the next GET shows the notice with count 0 and an empty heart. An empty `wishlist_ids` map is falsy, so `$saved` stays false.
- **Tests 10–11:** with the stub down, `renderProductPage` tolerates `getCart` and `wishlistData` falls back to defaults. The Wishlist page returns 200 with the load-error message and no list.
- **Test 12:** the restart test builds a new frontend over the same cart stub. Test 13's cases all fall back correctly, including `/\evil.com` and a path containing a newline.
- **Callers of changed code:** only `renderProductPage`'s `getCart` branch changes. `addToCartHandler` calls it, so the fixed `returnTo` is right. The `homeHandler` and `viewCartHandler` snippets stay as today, matching HLD §6.4.
- **Header link wording:** the breakdown phrases the Wishlist link as shown "when `$.wishlist_available`". Story 02 and spec 2 always show the link and show the count only when available, which matches HLD §6.1. This is a wording difference only.
