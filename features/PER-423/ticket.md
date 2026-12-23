---
key: PER-423
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: 'Title: Add promo codes at checkout'
---

Marketing wants to run discount campaigns. Shoppers should be able to enter a

promo code at checkout and get a percentage off their items.

The checkout page sends the order to the checkout service, which calculates

what is charged. The discount must be calculated in the checkout service, so

the shopper cannot change the price from the browser. That means a contract

change between the frontend and the checkout service: the order request needs

to carry the code, and the order result needs to return the discount applied.

## Acceptance Criteria

* The checkout form has an optional "Promo code" field.
* Valid codes for this release: `WELCOME10` (10% off) and `HOLIDAY25` (25% off).

  Codes are case-insensitive. The list is configured in the checkout service,

  not in the frontend.
* The discount applies to the item subtotal only, not to shipping or gift

  wrapping, and is calculated in the shopper's currency.
* An unknown or empty code places the order with no discount and does not fail

  the checkout. The confirmation page says "Promo code not recognized" when a

  code was entered but not applied.
* The order confirmation page shows a "Discount (<CODE>)" row with the amount

  taken off, and Total Paid includes the discount.
* The charge sent to the payment service is the discounted total.
* The order confirmation email shows the discount.
* The changes to the order request and result are backward compatible: an

  order placed without a promo code behaves exactly as today.
* Tests in each service cover a valid code, a lower-case code, an unknown code,

  no code, and that shipping is never discounted.

## Out of scope

* Codes per customer, expiry dates or usage limits.
* Fixed-amount discounts.
