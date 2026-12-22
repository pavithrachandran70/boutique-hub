# Repo selection for PER-418

From the repo graph, providers first:

1. **ship**: Extend GetQuoteResponse with delivery_earliest (field 2) and delivery_latest (field 3). Calculate the UTC business-day window (3 to 5 days, plus 2 days for orders over 10 items). Add unit tests for a weekday, Friday, Saturday and an order with more than 10 items.
2. **ui**: ui already calls ship GetQuote directly. Update its ship client and proto, show 'Estimated delivery' on the cart page (hidden when the cart is empty) and next to the tracking number on the order confirmation page. Omit the line when dates are missing or the call fails. Add frontend unit tests.

Not changed: boutique, shop-assistant-service, recommendation-service, cart-service, ads-service, catalog, email, payment, checkout
