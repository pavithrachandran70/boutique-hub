## Checks

- C1 (callers of `getShippingQuote` not planned): the spec's 2.3 now lists both callers with quoted lines and what each becomes.
- The `viewCartHandler` call line, `money.IsZero(*shippingCost)` and `money.Sum(totalPrice, *shippingCost)` match `repo-file/ui/handlers.go`.
- The `placeOrderHandler` `InvalidArgument` branch quotes `shippingCost, shipErr := fe.getShippingQuote(...)`, which matches the code. Its template map is cut off in the file view, and the spec says "verify", which is acceptable.
- The new `rpc.go` signature `(shippingQuoteResult, error)` is consistent between spec 2.3 and story `02-ui`. No other callers appear in the outline or the visible `handlers.go`.
- The "3.1" and "3.2" cross-references in the new text point to existing sections in the spec. Both describe the same `QuoteErr` behaviour: log a warning, zero cost, no shipping message, no delivery line.
- The zero-cost fallback `&pb.Money{CurrencyCode: currency}` sums correctly with the item totals, which are in the shopper's currency, so `money.Sum` does not break.
- AC trace on the cart with a failed quote at 100 USD: `QuoteErr` is set, the message block is skipped, the page returns 200, and there is no delivery line. This matches AC-7.
- The new text does not contradict the HLD or the breakdown.
