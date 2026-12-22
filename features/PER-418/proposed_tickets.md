# Proposed tickets

## PER-418-ship
- title: Shipping service returns an estimated delivery window in GetQuote
- repo: ship
- ac: AC-1 (`GetQuoteResponse` gains `delivery_earliest` = field 2 and `delivery_latest` = field 3, `YYYY-MM-DD` in UTC, `cost_usd` callers unaffected), AC-2 (earliest = 3 and latest = 5 business days after the UTC order date, Monday to Friday, weekends skipped), AC-3 (more than 10 items in total adds 2 business days to both dates; exactly 10 adds none), AC-8 (unit tests: weekday order, Friday order, Saturday order, order with more than 10 items; plus the exactly-10 boundary and response-shape check from the Test plan)

## PER-418-ui
- title: Show the estimated delivery window in the cart and on the order confirmation page
- repo: ui
- ac: AC-4 (cart shows "Estimated delivery: <earliest> – <latest>" under the shipping cost, formatted like "Mon, Dec 28 – Wed, Dec 30"), AC-5 (order confirmation shows the same window next to the tracking number), AC-6 (no delivery line when the cart is empty), AC-7 (cart and confirmation still load and omit the delivery line when the shipping service returns no dates or fails), AC-9 (unit tests: dates shown, empty cart, shipping service returning no dates)
