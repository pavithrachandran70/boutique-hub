## Notes for the gate

- Story 01 says test 8 needs Redis for its unknown-session assertion, while the breakdown says tests 1–7 run on Redis. The story text is correct, since all of tests 1–8 are skipped without `WISHLIST_TEST_REDIS_ADDR`. The breakdown could say 1–8.
- The validator test's over-long `product_id` case (101 characters) assumes the `AddToCartPayload` tag has `max=100`. The story already tells the developer to adjust that case to the real tag. Verify `validator/validator.go`.
- `placeOrderHandler` and `assistantHandler` bodies are cut off in the provided files, so the exact render branches that get `withWishlist` cannot be confirmed. The stories flag this as "verify".


## What would go wrong

### C1
- file: stories/01-cart-service.md
- section: ## Tests
- quote: private static async Task<List<string>> ListAsync(CartServiceClient c, string user)
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C2
- file: stories/01-cart-service.md
- section: ## Tests
- quote: foreach (var id in await ListAsync(c, user))
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C3
- file: stories/01-cart-service.md
- section: ## Tests
- quote: Assert.Equal(new List<string> { "P1" }, await ListAsync(client, user));
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C4
- file: stories/01-cart-service.md
- section: ## Tests
- quote: Assert.Equal(new List<string> { "P2" }, await ListAsync(client, user));
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C5
- file: stories/01-cart-service.md
- section: ## Tests
- quote: Assert.Equal(new List<string> { "C", "B", "A" }, await ListAsync(client, user));
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C6
- file: stories/01-cart-service.md
- section: ## Tests
- quote: Assert.Equal(new List<string> { "B", "C", "A" }, await ListAsync(client, user));
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C7
- file: stories/01-cart-service.md
- section: ## Tests
- quote: var before = await ListAsync(client, user);
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C8
- file: stories/01-cart-service.md
- section: ## Tests
- quote: var after = await ListAsync(client, user);
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C9
- file: stories/01-cart-service.md
- section: ## Tests
- quote: Assert.Equal(before, await ListAsync(client, user));
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C10
- file: stories/01-cart-service.md
- section: ## Tests
- quote: Assert.Equal(new List<string> { "B", "A" }, await ListAsync(client, user));
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C11
- file: stories/01-cart-service.md
- section: ## Tests
- quote: Assert.Equal(new List<string> { "WISH_ONLY" }, await ListAsync(client, user));
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C12
- file: stories/01-cart-service.md
- section: ## Tests
- quote: Assert.Equal(new List<string> { "B", "A" }, await ListAsync(client2, user));
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C13
- file: stories/01-cart-service.md
- section: ## Tests
- quote: var listNoUser = await Assert.ThrowsAsync<RpcException>(() => ListAsync(client, ""));
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C14
- file: stories/01-cart-service.md
- section: ## Tests
- quote: Assert.Empty(await ListAsync(client, Guid.NewGuid().ToString()));
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

### C15
- file: stories/01-cart-service.md
- section: ## Tests
- quote: var list = await Assert.ThrowsAsync<RpcException>(() => ListAsync(client, user));
- match: stories/01-cart-service.md › ## File plan › ### `src/cartstore/IWishlistStore.cs` (new)
- severity: blocking
- found by: code check
- blocks because: Dev would write code that does not compile: the call does not match the method the same story declares.
- problem: This calls `ListAsync` with 2 argument(s), but the same story declares it with 1: `Task<IReadOnlyList<string>> ListAsync(string userId);`.
- change: Make the call and the declaration of `ListAsync` agree on its parameters.

VERDICT: FAIL
