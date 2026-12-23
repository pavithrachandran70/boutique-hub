# Proposed tickets

## T1
- title: Checkout service: promo code contract, discount calculation and discounted charge
- repo: checkout
- ac: AC-2, AC-3, AC-4, AC-5, AC-8, AC-10, AC-11 (checkout slice). Covers adding the promo code to the order request and the applied discount to the order result as backward-compatible additions. The valid code list (`WELCOME10`, `HOLIDAY25`) and percentages are configured here, with case-insensitive matching. The discount applies to the item subtotal only, in the shopper's currency. An unknown or empty code gives no discount and does not fail the order. The payment charge is the discounted total. The discounted amount and code are passed on for the email. Tests cover a valid code, a lower-case code, an unknown code, no code, shipping never discounted, and an order without a code behaving as today.

## T2
- title: Email service: show the discount in the order confirmation email
- repo: email
- ac: AC-9, AC-10 (email slice), AC-11 (email slice). Covers an additive change to the order confirmation message so the email shows the discount when one was applied. An order without a discount renders the email as today. Tests cover a valid code, a lower-case code, an unknown code, no code, and shipping never discounted, as they apply to the data the email shows. Depends on T1 for the contract.

## T3
- title: Frontend: promo code field and discount display on checkout and confirmation
- repo: ui
- ac: AC-1, AC-6, AC-7, AC-10 (ui slice), AC-11 (ui slice). Covers the optional "Promo code" field on the checkout form, sending the entered code with the order request, and the order confirmation page. The confirmation page shows a "Discount (<CODE>)" row with the amount taken off, a Total Paid that includes the discount, and "Promo code not recognized" only when a code was entered but not applied. An order without a code looks and behaves as today. The frontend holds no code list or percentages. Tests cover a valid code, a lower-case code, an unknown code, no code, and shipping never discounted. Depends on T1 for the contract.
