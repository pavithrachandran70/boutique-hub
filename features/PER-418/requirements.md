# Requirements — PER-418: Show estimated delivery date in the cart and on the order confirmation

## Scope

Shoppers see the shipping cost in their cart but not when the order will arrive. This change adds an estimated delivery window, decided by the shipping service, and shows it in two places:

- The shipping service's quote (`GetQuote`) returns a delivery window in addition to the shipping cost (`cost_usd`). The response type `GetQuoteResponse` gains `delivery_earliest` (field 2) and `delivery_latest` (field 3). Verify the exact names and field numbers in the shipping service's proto when writing the design.
- The shipping service calculates the window from the order date in UTC, skipping weekends. Orders with more than 10 items in total get 2 extra business days.
- The cart page shows the window under the shipping cost.
- The order confirmation page shows the same window next to the tracking number.
- The cart and confirmation pages keep working when the shipping service returns no dates or fails.

The frontend displays what the shipping service returns and does not calculate dates itself.

Repos affected: `ship` (shipping service) and `ui` (frontend).

## Acceptance criteria

The AC IDs below follow the order of the ticket's Acceptance Criteria list.

**AC-1 — `GetQuoteResponse` carries the delivery window**
- Given a caller requests a shipping quote through `GetQuote`
- When the shipping service responds
- Then `GetQuoteResponse` contains `delivery_earliest` (field 2) and `delivery_latest` (field 3), each a date string in `YYYY-MM-DD` format (UTC)
- And callers that read only `cost_usd` keep working unchanged.

**AC-2 — Window calculated from the order date in business days**
- Given an order with 10 items or fewer, placed on a given date in UTC
- When the shipping service calculates the window
- Then `delivery_earliest` is 3 business days after the order date
- And `delivery_latest` is 5 business days after the order date
- And business days are Monday to Friday, so Saturdays and Sundays are skipped.

**AC-3 — Large orders get extra days**
- Given an order with more than 10 items in total
- When the shipping service calculates the window
- Then 2 business days are added to both `delivery_earliest` and `delivery_latest`.

**AC-4 — Cart page shows the window**
- Given a cart with items, and the shipping service returned a delivery window
- When the shopper views the cart page
- Then the line "Estimated delivery: <earliest> – <latest>" appears under the shipping cost
- And dates are formatted like "Mon, Dec 28 – Wed, Dec 30".

**AC-5 — Order confirmation page shows the window**
- Given an order was placed and the shipping service returned a delivery window
- When the shopper views the order confirmation page
- Then the same delivery window, in the same format as AC-4, appears next to the tracking number.

**AC-6 — Empty cart shows no delivery line**
- Given the cart is empty
- When the shopper views the cart page
- Then no delivery line is shown.

**AC-7 — Graceful fallback**
- Given the shipping service returns no dates (an older version) or the call fails
- When the shopper views the cart page or the order confirmation page
- Then the page still loads
- And the delivery line is left out.

**AC-8 — Shipping service unit tests**
- Given the shipping service's unit test suite
- When the tests run
- Then they cover: a weekday order, an order placed on Friday, an order placed on Saturday, and an order with more than 10 items.

**AC-9 — Frontend unit tests**
- Given the frontend's unit test suite
- When the tests run
- Then they cover: dates shown, empty cart, and the shipping service returning no dates.

### Clarifications (of the ACs above, not new criteria)

- "Items in total" in AC-3 means the sum of item quantities in the order, not the number of distinct products. Verify how the shipping service counts items in the `GetQuote` request when designing.
- The order date in AC-2 and AC-3 is the date in UTC; a time-of-day that falls on a different calendar date in a local time zone does not change the UTC date used.
- For an order placed on a Saturday or Sunday, the count of business days starts from the next weekday boundary, because weekends are skipped. The HLD/LLD must state the exact counting rule so that the Friday and Saturday test cases are unambiguous.
- Exactly 10 items is not "more than 10", so no extra days are added at 10 items.

## Out of scope

- Public holidays: only weekends are skipped.
- Different delivery speeds (express, overnight).
- Delivery estimates per country.
- Date calculation in the frontend: the frontend only displays what the shipping service returns.

## Test plan

| Check | Verifies |
|---|---|
| Shipping service unit test: weekday order | AC-1, AC-2, AC-8 |
| Shipping service unit test: order placed on Friday | AC-2, AC-8 |
| Shipping service unit test: order placed on Saturday | AC-2, AC-8 |
| Shipping service unit test: order with more than 10 items | AC-3, AC-8 |
| Shipping service unit test: order with exactly 10 items adds no extra days (clarification) | AC-3 |
| Shipping service check: response keeps `cost_usd` and adds both date fields in `YYYY-MM-DD` | AC-1 |
| Frontend unit test: dates shown in the cart in the "Mon, Dec 28 – Wed, Dec 30" format | AC-4, AC-9 |
| Frontend unit test: dates shown on the order confirmation next to the tracking number | AC-5, AC-9 |
| Frontend unit test: empty cart shows no delivery line | AC-6, AC-9 |
| Frontend unit test: shipping service returns no dates, or fails, and the pages still load without the delivery line | AC-7, AC-9 |
