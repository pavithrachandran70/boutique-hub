# Requirements — Add promo codes at checkout

## Scope

Shoppers can enter an optional promo code at checkout and receive a percentage off their item subtotal. The discount is calculated by the checkout service, so the shopper cannot change the price from the browser.

In scope:

- An optional "Promo code" field on the checkout form (ui).
- Two valid codes for this release: `WELCOME10` (10% off) and `HOLIDAY25` (25% off). Codes are case-insensitive. The list is configured in the checkout service, not in the frontend.
- The discount applies to the item subtotal only, not to shipping or gift wrapping. It is calculated in the shopper's currency.
- An unknown or empty code places the order with no discount and does not fail the checkout.
- Order confirmation page: a "Discount (<CODE>)" row, a "Promo code not recognized" message when a code was entered but not applied, and a Total Paid that includes the discount.
- The charge sent to the payment service is the discounted total.
- The order confirmation email shows the discount.
- A contract change between the frontend and the checkout service: the order request carries the code, and the order result returns the discount applied. The change is backward compatible.

Repos affected, from the repo map: `ui`, `checkout`, `email` (`payment` receives a different amount but its contract is unchanged by this ticket).

Names of new request, result and message fields are decided in the HLD. They are not named here.

## Acceptance criteria

**AC-1: Optional promo code field on the checkout form**
- Given a shopper is on the checkout page
- When the form is displayed
- Then it has an optional "Promo code" field
- And the shopper can submit the form with that field left empty.

**AC-2: Valid codes and where they are configured**
- Given the checkout service is configured with the valid codes `WELCOME10` (10% off) and `HOLIDAY25` (25% off)
- When a shopper places an order with `WELCOME10`
- Then 10% is taken off the item subtotal
- And when a shopper places an order with `HOLIDAY25`, 25% is taken off the item subtotal
- And the list of valid codes and their percentages is held in the checkout service, not in the frontend.

**AC-3: Codes are case-insensitive**
- Given a shopper enters a valid code in lower case, for example `welcome10`
- When the order is placed
- Then the code is accepted and the same discount applies as for `WELCOME10`.

**AC-4: Discount applies to item subtotal only, in the shopper's currency**
- Given an order with a valid code, shipping cost and gift wrapping
- When the checkout service calculates the charge
- Then the discount is the code's percentage of the item subtotal only
- And shipping and gift wrapping are not discounted
- And the discount is calculated in the shopper's currency.

**AC-5: Unknown or empty code does not fail checkout**
- Given a shopper enters an unknown code, or leaves the field empty
- When the order is placed
- Then the order is placed successfully with no discount
- And the checkout does not fail because of the code.

**AC-6: "Promo code not recognized" message**
- Given a shopper entered a code that was not applied
- When the order confirmation page is shown
- Then it says "Promo code not recognized"
- And given no code was entered, the message is not shown.

**AC-7: Discount row and Total Paid on the confirmation page**
- Given an order placed with a valid code
- When the order confirmation page is shown
- Then it shows a "Discount (<CODE>)" row with the amount taken off
- And Total Paid includes the discount.

**AC-8: Charge to the payment service is the discounted total**
- Given an order placed with a valid code
- When the checkout service charges the payment service
- Then the amount charged is the discounted total.

**AC-9: Confirmation email shows the discount**
- Given an order placed with a valid code
- When the order confirmation email is sent
- Then the email shows the discount.

**AC-10: Backward compatible contract changes**
- Given an order request placed without a promo code, as made today
- When the order is placed
- Then it behaves exactly as today: no discount, no discount row, no "Promo code not recognized" message, and the same total charged
- And the additions to the order request and order result do not break existing callers.

**AC-11: Tests in each service**
- Given the checkout, ui and email services each change for this ticket
- When their tests run
- Then the tests in each service cover a valid code, a lower-case code, an unknown code, no code, and that shipping is never discounted.

## Out of scope

- Codes per customer.
- Expiry dates or usage limits for codes.
- Fixed-amount discounts (only percentage discounts are included).
- Any valid codes other than `WELCOME10` and `HOLIDAY25` in this release.
- Discounting shipping or gift wrapping.

## Test plan

| Check | Verifies |
|---|---|
| Form shows the optional "Promo code" field and submits with it empty | AC-1 |
| `WELCOME10` gives 10% off and `HOLIDAY25` gives 25% off the item subtotal; valid codes come from checkout service configuration | AC-2 |
| Lower-case code gives the same discount as the upper-case code | AC-3 |
| Discount is on item subtotal only, with shipping and gift wrapping unchanged, in the shopper's currency | AC-4 |
| Unknown code and empty code place the order with no discount | AC-5 |
| Confirmation page shows "Promo code not recognized" only when a code was entered and not applied | AC-6 |
| Confirmation page shows "Discount (<CODE>)" row with the amount, and Total Paid includes the discount | AC-7 |
| Amount sent to the payment service equals the discounted total | AC-8 |
| Confirmation email shows the discount | AC-9 |
| Order without a promo code behaves as today in each service | AC-10 |
| Each service's tests include valid, lower-case, unknown, no code, and shipping-never-discounted cases | AC-11 |
