# Story PER-421: Move shipping rate rules into one rate table and add a large-order rate

**Track:** Quick | **Repo:** `ship` | **Loop:** quick_fix

## Overview

The shipping price rules are written inline in `GetQuote` (`main.go`): free at $75 USD or more, $8.99 otherwise, $0 for an empty cart. This story moves them into one rate table in `quote.go` and adds a large-order rate.

- **Constants:** the table is four named constants in `quote.go`.
- **New function:** a new function in `quote.go` takes the item count and the USD subtotal and returns the quote.
- **Call site:** `GetQuote` calls the new function instead of deciding the price inline.
- **Large-order rate:** $14.99 applies to more than 10 items in total, after the free-by-subtotal rule.
- **Unchanged:** the `GetQuoteRequest` and `GetQuoteResponse` messages and the gRPC interface. Only the price calculation inside the shipping service changes.

> `repo-outline` and `repo-file` for `ship` were not available. File names below come from the ticket. Before editing, verify the exact directory of `main.go`, `quote.go` and `shippingservice_test.go`, and the existing names, types and signatures in them. If `quote.go` does not exist yet, create it in the same package and directory as `main.go`.

## Acceptance criteria

These are the ticket and requirements ACs, with the same IDs and wording.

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
- "Items in total" counts units: the sum of the quantities of all cart items, not the number of distinct entries.
- Rule 2 comes before rule 3, so a large order with a USD subtotal of $75.00 or more is free.
- Rule 1 comes before all others, so an empty cart is $0.00 whatever the subtotal.

## File plan

| File | Change |
|---|---|
| `quote.go` | Add the four named constants and the new quote function. |
| `main.go` | In `GetQuote`, replace the inline price decision with a call to the new function. |
| `shippingservice_test.go` | Add the unit tests for the seven cases in AC-6. |

No other files change. `GetQuoteRequest`, `GetQuoteResponse`, the proto definitions and the generated code are not touched.

## Implementation notes

1. **Constants in `quote.go`.** Define four named constants, one each for:
   - the free shipping threshold ($75.00 USD);
   - the standard rate ($8.99);
   - the large-order rate ($14.99);
   - the large-order item count (10; a quote is large-order when the item count is greater than this value).

   Use the same representation of money that `GetQuote` uses today (verify in `main.go`, for example whole units plus fractional part). Do not use floating point for the threshold comparison, so that $75.00 compares as "at or above" and $74.99 as "below".

2. **New function in `quote.go`.** It takes the item count and the USD subtotal and returns the quote.
   - Use the parameter and return types that fit what `GetQuote` already receives and builds (verify in `main.go`).
   - It decides the price with the first matching rule, in this order:
     1. If the item count is 0, return $0.00.
     2. Else, if the subtotal is present, in USD, and at or above the free threshold, return $0.00.
     3. Else, if the item count is greater than the large-order item count, return the large-order rate ($14.99).
     4. Else, return the standard rate ($8.99).
   - **Missing or non-USD subtotal:** treat the subtotal as below the free threshold, so rule 2 does not match. A subtotal that is absent (nil or empty, as `GetQuote` passes today when the request has none) and a subtotal whose currency is not USD behave the same way. They fall through to rules 3 and 4. An empty cart is still $0.00 by rule 1.
   - No currency conversion is done.

3. **`GetQuote` in `main.go`.**
   - Compute the item count as the total quantity across all cart items, then call the new function with that count and the USD subtotal as `GetQuote` already obtains it today.
   - Replace the inline if/else price decision with this call and return its result in the existing response shape.
   - If the current empty-cart check counts distinct entries instead of total quantity, switch it to the total so "items in total" means units. An empty cart gives 0 either way.
   - Do not change the request or response fields, the method signature or the gRPC service registration. The rest of the quote behavior stays as it is.

4. **Tests in `shippingservice_test.go`.** Add one test per case in AC-6 (seven), using the style and helpers already in that file (verify). Each asserts the exact quote value. Do not change or remove existing tests.

## API changes

- **New (package-internal) function** in `quote.go`: takes the item count and the USD subtotal and returns the quote. The exact name and signature are for Dev to define, following the types used in `main.go`.
- **Public interface:** None. `GetQuoteRequest`, `GetQuoteResponse` and the gRPC `ShippingService` interface (`GetQuote`, `ShipOrder`) are unchanged.
- The only change in `GetQuote` is its internal price calculation, which now includes the $14.99 large-order rate. The new function raises no errors of its own.

## Data model changes

None — the rates are code constants. No messages, fields, stored data or file formats change.

## Tests

Seven new unit tests in `shippingservice_test.go`, plus the existing suite. The test count here matches the seven cases in AC-6.

| # | Test case | Input | Expected | Verifies |
|---|---|---|---|---|
| 1 | Empty cart | 0 items | $0.00 | AC-3 (rule 1), AC-6 |
| 2 | Subtotal exactly $75.00 | USD $75.00 | $0.00 | AC-3 (rule 2), AC-6 |
| 3 | Subtotal $74.99 | USD $74.99 | $8.99 | AC-3 (rule 4), AC-6 |
| 4 | 11 items, subtotal under $75 | 11 items, USD below $75 | $14.99 | AC-3 (rule 3), AC-6 |
| 5 | 11 items, subtotal over $75 | 11 items, USD above $75 | $0.00 | AC-3 (rule 2 before rule 3), AC-6 |
| 6 | Missing subtotal | no subtotal | below the free threshold (rules 3 and 4 apply) | AC-4, AC-6 |
| 7 | Non-USD subtotal | non-USD amount at or above 75 in its own currency | below the free threshold (rules 3 and 4 apply) | AC-4, AC-6 |

For cases 1 to 3, 6 and 7 use an item count of 10 or fewer where the expected value is $8.99.

Review and run checks:

- Review `quote.go` and `main.go`: four named constants in `quote.go`; `GetQuote` calls the new function with no inline price values. Verifies AC-1, AC-2.
- Review: no change to the `GetQuoteRequest` / `GetQuoteResponse` messages or the gRPC interface. Verifies AC-5.
- Run the full existing test suite, which must pass. Verifies AC-7.

## Out of scope

- Any change to the `GetQuoteRequest` / `GetQuoteResponse` messages or to the gRPC interface (including `ShipOrder`).
- Changes to other repos, including callers of the shipping service such as `checkout` and `ui`.
- Rates or rules beyond the four listed (for example, per-destination or per-weight pricing), and currency conversion of non-USD subtotals.
- Changing any shipping price other than adding the large-order rate: the free threshold ($75.00), the standard rate ($8.99) and the empty-cart price ($0.00) keep their current values.
