## Checks

- Business-day arithmetic: I recomputed all five expected-value rows (Wed 12-23, Fri 12-25, Sat 12-26, with 1, 10 and 11 items) with the "step forward, count only Mon–Fri, order date never counted" rule. All match the ticket's "Mon, Dec 28 – Wed, Dec 30" example.
- Item count: the ship spec sums `GetQuantity()` separately from the cost branch. Today's `GetQuote` only sums inside the missing/zero-subtotal fallback, and `ui` always sends a `Subtotal`. Test 6 sends a non-zero subtotal with quantities 6+5, which would catch a reuse of the fallback loop. The count is units, as the ticket requires.
- Boundary: exactly 10 items adds no days (test 5) and 11 adds 2 (test 4). The ticket, requirements, HLD, breakdown and story all agree.
- Test 6 in ship, run through `GetQuote`: Subtotal USD 50 gives 8.99, so Units 8 and Nanos 990000000. Both dates are 2026-12-30 and 2027-01-01 at 23:30 UTC. The spec tells the developer to verify the 8.99 expectation against `quote.go`.
- Test counts: ship has 6 in the breakdown and 6 in the story. ui has 5 in the breakdown and 5 in the story, with matching descriptions. The file paths are the same everywhere.
- Contract: field names, numbers (2 and 3), `YYYY-MM-DD` and "empty means no window" agree across the HLD, both specs and both stories. `ui`'s proto copy already differs from `ship`'s, and both documents say to edit only `GetQuoteResponse`.
- The `getShippingQuote` signature change has two callers in `handlers.go`: `viewCartHandler` and the `InvalidArgument` branch of `placeOrderHandler`. The documents plan both and tell the developer to check for others. The empty-cart branch makes no shipping call.
- AC-7 trace in `ui`: on a failed `GetQuote`, `Cost` is a zero `Money` in the shopper's currency, so `money.Sum` still works. `shippingMessage` is suppressed so a zero cost does not print "Free shipping", and the cart returns 200. Product-lookup and currency-conversion failures keep the 500 path.
- AC-6 trace: `Delivery` is forced to `""` when `len(items)==0`, and the template block sits inside the non-empty branch.
- Confirmation path: `checkout` empties the cart during `PlaceOrder`, so the window comes from `order.GetOrder().GetItems()` and `GetShippingAddress()`. `OrderResult` has `shipping_address` and `items` in `ui`'s proto. The call uses the request-ID `ctx`, a 2 s timeout and ignores errors.
- Planned `ui` tests walked through the code: `deliveryStub` and `newDeliveryFrontend` need only `shippingSvcConn`. `deliveryTestOrder` leaves `GiftWrapFee` nil, so the `{{if .order.GiftWrapFee}}` block in `order.html` is skipped. The tracking number comes before the delivery row. The imports and the `TestFormatDeliveryWindow` cases look consistent.
- The documents depend on `handlers_test.go` content they could not see, namely the `cartQuoteSpy` return shape and `homeRequest`. They flag this as "verify".
- HLD, requirements and stories agree that `checkout` is unchanged, and the HLD and story rollout orders match.
