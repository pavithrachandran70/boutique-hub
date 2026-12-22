---
key: PER-421
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: 'Title: Move shipping rate rules into one rate table and add a large-order
  rate'
---

The shipping service's pricing rules are written inline in `GetQuote`

(`main.go`): free at $75 USD or more, $8.99 otherwise, $0 for an empty cart.

Each new rule means editing a growing if/else chain. Move the rules into one

rate table in `quote.go` and add a rate for large orders.

The `GetQuote` request and response stay exactly as they are; only the price

calculation inside the shipping service changes.

## Acceptance Criteria

* The rates live in one place in `quote.go`: the free shipping threshold, the

  standard rate, the large-order rate and the large-order item count, each a

  named constant.
* A new function in `quote.go` takes the item count and the USD subtotal and

  returns the quote. `GetQuote` in `main.go` calls it instead of deciding the

  price inline.
* Rules, in order:
  1. Empty cart (0 items): $0.00.
  2. USD subtotal of $75.00 or more: free ($0.00).
  3. More than 10 items in total: $14.99.
  4. Otherwise: $8.99.
* A missing or non-USD subtotal is treated as below the free threshold, as

  today.
* The `GetQuoteRequest` / `GetQuoteResponse` messages and the gRPC interface

  are unchanged.
* Unit tests in `shippingservice_test.go` cover: empty cart, subtotal exactly

  $75.00, subtotal $74.99, 11 items under $75, 11 items over $75, a missing

  subtotal and a non-USD subtotal.
* Existing tests still pass.
