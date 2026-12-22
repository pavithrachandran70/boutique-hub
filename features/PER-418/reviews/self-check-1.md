## Notes for the gate

- `renderViewCart` today returns `(string, *pb.GetQuoteRequest)`. The story says it "delegates" to the new `renderViewCartWithSpy`, which returns `(int, string)`. The developer must recover the recorded request from the spy in `renderViewCart`, using whatever field the spy uses. The existing `requireQuoteSubtotal` tests depend on this.
- Test 3 assumes `renderViewCartWithSpy` with quantity 0 builds an empty cart, as `TestViewCartHandlerEmptyCart` does. `handlers_test.go` is not in the context. If quantity 0 instead produces a cart with one zero-quantity item, the test would not exercise the empty-cart template branch. The `len(items)==0` guard still protects the real empty case.
- The cart's current behavior on a failed `GetQuote` is not visible in the repo files shown. If it already renders the cart, the softening in Story 2 is simply a no-op there.


## What would go wrong

### C1
- file: specs/PER-418-ui.md
- section: ## 2. Contracts › ### 2.3 Internal contracts in `ui`
- quote: func (fe *frontendServer) getShippingQuote(ctx context.Context, items []*pb.CartItem, currency string) (shippingQuoteResult, error)
- match: code › getShippingQuote
- severity: blocking
- found by: code check
- blocks because: Every call to a function whose parameters or return type change must change with it; the calls the documents leave out stop building or pass the wrong thing.
- problem: This changes the signature of `getShippingQuote` (now `getShippingQuote(ctx context.Context, items []*pb.CartItem, currency string) (shippingQuoteResult, error)`), but 1 of its 2 call(s) in the code are in no document: `placeOrderHandler` in `ui/handlers.go`: `shippingCost, shipErr := fe.getShippingQuote(r.Context(), cart, currentCurrency(r))`.
- change: For each call listed, quote its line and say what replaces it (or keep `getShippingQuote`'s current signature and add a new function for the new shape).

VERDICT: FAIL
