# Requirements — PER-421: Move shipping rate rules into one rate table and add a large-order rate

## Scope

**In scope (repo `ship`, shipping service):**

- Move the shipping price rules out of the inline logic in `GetQuote` (`main.go`) into one rate table in `quote.go`.
- The rate table holds four values, each a named constant: the free shipping threshold, the standard rate, the large-order rate and the large-order item count.
- Add a new function in `quote.go` that takes the item count and the USD subtotal and returns the quote. `GetQuote` calls it instead of deciding the price inline.
- Add a large-order rate: $14.99 for more than 10 items in total (when the order is not free by subtotal).
- Pricing rules, applied in this order:
  1. Empty cart (0 items): $0.00.
  2. USD subtotal of $75.00 or more: free ($0.00).
  3. More than 10 items in total: $14.99.
  4. Otherwise: $8.99.
- A missing or non-USD subtotal counts as below the free threshold, as today.
- Add unit tests in `shippingservice_test.go`.

**Unchanged:** the `GetQuoteRequest` and `GetQuoteResponse` messages and the gRPC interface. Only the price calculation inside the shipping service changes.

> Note: `repo-outline` and `repo-file` for `ship` were not provided, so no existing code names are quoted in backticks beyond those the ticket names (`GetQuote`, `GetQuoteRequest`, `GetQuoteResponse`). Exact names, types and signatures of the constants and the new function are for the design step to define in `quote.go`; verify existing names in `main.go`, `quote.go` and `shippingservice_test.go`.

## Acceptance criteria

- **AC-1 (rates in one place):**
  Given the shipping service code,
  When a reader looks in `quote.go`,
  Then the free shipping threshold, the standard rate, the large-order rate and the large-order item count are each defined as a named constant there, and the price rules in `GetQuote` (`main.go`) no longer hold those values inline.

- **AC-2 (new quote function):**
  Given a caller that has an item count and a USD subtotal,
  When it calls the new function in `quote.go`,
  Then the function returns the quote for those inputs, and `GetQuote` in `main.go` calls this function instead of deciding the price inline.

- **AC-3 (rules and their order):**
  Given an item count and a USD subtotal,
  When the quote is calculated,
  Then the first matching rule decides the price, in this order:
  1. Given an empty cart (0 items), the quote is $0.00.
  2. Given a USD subtotal of $75.00 or more, the quote is free ($0.00).
  3. Given more than 10 items in total, the quote is $14.99.
  4. Otherwise, the quote is $8.99.

- **AC-4 (missing or non-USD subtotal):**
  Given a subtotal that is missing or is not in USD,
  When the quote is calculated,
  Then the subtotal is treated as below the free threshold, so rules 3 and 4 apply (the quote is $14.99 for more than 10 items, otherwise $8.99), and an empty cart is still $0.00. This is the same as today.

- **AC-5 (interface unchanged):**
  Given the `GetQuoteRequest` and `GetQuoteResponse` messages and the gRPC interface,
  When this change is made,
  Then they are unchanged; only the price calculation inside the shipping service changes.

- **AC-6 (unit tests):**
  Given `shippingservice_test.go`,
  When the tests run,
  Then there are unit tests covering each of these cases:
  - empty cart: $0.00;
  - subtotal exactly $75.00: free ($0.00);
  - subtotal $74.99: $8.99;
  - 11 items with a subtotal under $75: $14.99;
  - 11 items with a subtotal over $75: free ($0.00);
  - a missing subtotal: treated as below the free threshold;
  - a non-USD subtotal: treated as below the free threshold.

- **AC-7 (existing tests):**
  Given the tests that exist before this change,
  When the full test suite runs,
  Then they still pass.

### Clarifications (no new ACs)

- "More than 10 items" means 11 or more items in total.
- The free-by-subtotal rule (rule 2) comes before the large-order rule (rule 3), so a large order with a USD subtotal of $75.00 or more is free.
- The empty-cart rule (rule 1) comes before all others, so an empty cart is $0.00 whatever the subtotal.

## Out of scope

- Any change to the `GetQuoteRequest` / `GetQuoteResponse` messages or to the gRPC interface (including `ShipOrder`).
- Changes to other repos, including callers of the shipping service such as `checkout` and `ui`.
- Rates or rules beyond the four listed (for example, per-destination or per-weight pricing), and currency conversion of non-USD subtotals.
- Changing any shipping price other than adding the large-order rate: the free threshold ($75.00), the standard rate ($8.99) and the empty-cart price ($0.00) keep their current values.

## Test plan

| Check | Verifies |
|---|---|
| Unit test: empty cart returns $0.00 | AC-3 (rule 1), AC-6 |
| Unit test: subtotal exactly $75.00 returns $0.00 | AC-3 (rule 2), AC-6 |
| Unit test: subtotal $74.99 returns $8.99 | AC-3 (rule 4), AC-6 |
| Unit test: 11 items, subtotal under $75 returns $14.99 | AC-3 (rule 3), AC-6 |
| Unit test: 11 items, subtotal over $75 returns $0.00 | AC-3 (rule 2 before rule 3), AC-6 |
| Unit test: missing subtotal treated as below the threshold | AC-4, AC-6 |
| Unit test: non-USD subtotal treated as below the threshold | AC-4, AC-6 |
| Review of `quote.go` and `main.go`: four named constants in `quote.go`; `GetQuote` calls the new function | AC-1, AC-2 |
| Review: no change to the `GetQuoteRequest` / `GetQuoteResponse` messages or the gRPC interface | AC-5 |
| Run the full existing test suite | AC-7 |
