## Checks
- C1–C15 (all one problem: the test helper and the `IWishlistStore` interface method shared the name `ListAsync`). I read `stories/01-cart-service.md` › `## Tests` as it is now. The helper is declared once as `ListIdsAsync(CartServiceClient c, string user)`, and no `ListAsync(` call with that signature remains in the test file. All 14 call sites use `ListIdsAsync`. A prose bullet explains that it is distinct from `IWishlistStore.ListAsync(string userId)`.
- The remaining `ListAsync` mentions are the store interface, `RedisWishlistStore` and `UnavailableWishlistStore`, which use the `(string userId)` signature. These are consistent.
- `Assert.ThrowsAsync<RpcException>(() => ListIdsAsync(client, ""))` compiles, because a lambda returning `Task<List<string>>` converts to `Func<Task>`. Test 8 and test 9 behave as planned.
- Every changed line is a plain rename. The diff removes nothing the documents still need.
- Test count is 10 in the story and 10 in the breakdown. The story notes that test 8 needs Redis, a clarification of the breakdown's "1–7" that adds no new criterion.
