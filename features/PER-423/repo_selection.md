# Repo selection for PER-423

From the repo graph, providers first:

1. **email**: Update the order confirmation email template to show the discount from the extended order result. Add tests.
2. **checkout**: Add promo_code to the PlaceOrder request and discount fields to the order result. Keep the case-insensitive WELCOME10/HOLIDAY25 list in config. Apply the discount to the item subtotal only, in the shopper's currency, never to shipping. Charge payment the discounted total. Unknown or empty codes place the order with no discount. Add tests.
3. **ui**: Add an optional Promo code field to the checkout form and send it in PlaceOrder. Show a 'Discount (<CODE>)' row on the confirmation page, include the discount in Total Paid, and show 'Promo code not recognized' when a code was not applied. Add tests.

Not changed: boutique, shop-assistant-service, recommendation-service, cart-service, ads-service, catalog, ship, payment
