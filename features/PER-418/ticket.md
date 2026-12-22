---
key: PER-418
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: 'Title: Show estimated delivery date in the cart and on the order confirmation'
---

Shoppers see the shipping cost in their cart but not when the order will

arrive. Show an estimated delivery window in the cart and on the order

confirmation page.

The shipping service's `GetQuote` returns only `cost_usd` today. It should also

return the delivery window, so the frontend displays what the shipping service

decides and does not calculate dates itself.

## Acceptance Criteria

* `GetQuoteResponse` gains two fields: `delivery_earliest` (field 2) and

  `delivery_latest` (field 3), each a date string in `YYYY-MM-DD` format (UTC).

  Existing callers that read only `cost_usd` keep working.
* The shipping service calculates the window from the order date in UTC:

  earliest is 3 business days later and latest is 5 business days later.

  Business days are Monday to Friday; weekends are skipped.
* Orders with more than 10 items in total add 2 business days to both dates.
* The cart page shows "Estimated delivery: <earliest> – <latest>" under the

  shipping cost, formatted like "Mon, Dec 28 – Wed, Dec 30".
* The order confirmation page shows the same delivery window next to the

  tracking number.
* The cart page shows no delivery line when the cart is empty.
* If the shipping service returns no dates (an older version) or fails, the

  cart and confirmation pages still load and leave out the delivery line.
* Unit tests in the shipping service cover: a weekday order, an order placed

  on Friday, an order placed on Saturday, and an order with more than 10 items.
* Unit tests in the frontend cover: dates shown, empty cart, and the shipping

  service returning no dates.

## Out of scope

* Public holidays.
* Different delivery speeds (express, overnight).
* Delivery estimates per country.
