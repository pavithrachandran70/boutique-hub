# Critic notes for PER-429

Not blocking. For whoever reviews the specs at the gate.

## Decisions the fixer made (15)

- **C1** · `stories/01-cart-service.md` › ## Tests: `ListAsync(CartServiceClient c, string user)` in `tests/WishlistTests.cs` is a private test helper, not the `IWishlistStore.ListAsync(string userId)` interface method. I renamed the helper to `ListIdsAsync` so the two no longer share a name.
- **C2** · `stories/01-cart-service.md` › ## Tests: Same decision as C1. Every call site of the helper now uses `ListIdsAsync`.
- **C3** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C4** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C5** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C6** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C7** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C8** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C9** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C10** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C11** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C12** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C13** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C14** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
- **C15** · `stories/01-cart-service.md` › ## Tests: Same decision as C1.
