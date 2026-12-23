# Requirements — Show "Free" instead of $0.00 for shipping in the cart

## Scope

When a cart qualifies for free shipping, the Shipping row on the cart page currently shows "$0.00", which shoppers read as an error. This change shows the word "Free" in that row when the shipping cost (`.shipping_cost`) is zero, meaning both its units and nanos are 0. The change is limited to the Shipping row in `templates/cart.html`, where the amount is currently rendered with `renderMoney`.

In scope:
- The Shipping row shows "Free" when the shipping cost is zero.
- The Shipping row shows the amount exactly as today when the shipping cost is above zero.

Unchanged:
- The shipping message under the amount (`.shipping_message`).
- The cart total.
- Any handler, proto or other service.

## Acceptance criteria

- **AC-1**: A cart whose shipping cost is zero shows "Free" in the Shipping row.
  - Given a cart whose shipping cost has units 0 and nanos 0
  - When the cart page is shown
  - Then the Shipping row shows "Free"
  - And the Shipping row does not show "$0.00"

- **AC-2**: A cart whose shipping cost is above zero shows the amount as today, for example "$8.99".
  - Given a cart whose shipping cost is above zero, for example $8.99
  - When the cart page is shown
  - Then the Shipping row shows the amount as it does today, for example "$8.99"
  - And the Shipping row does not show "Free"

- **AC-3**: The shipping message under the amount (`.shipping_message`) still shows as today.
  - Given a cart with a shipping message
  - When the cart page is shown, whether the shipping cost is zero or above zero
  - Then the shipping message appears under the Shipping row amount exactly as it does today

- **AC-4**: The cart total is unchanged.
  - Given any cart
  - When the cart page is shown
  - Then the cart total is the same value as before this change

- **AC-5**: No change to any handler, proto or other service.
  - Given the delivered change
  - When the changed files are reviewed
  - Then only the Shipping row in `templates/cart.html` differs
  - And no handler, proto or other service has changed

## Out of scope

- Changing how shipping cost is calculated or when a cart qualifies for free shipping.
- Showing "Free" anywhere other than the Shipping row on the cart page (for example checkout or order confirmation pages).
- Changing the wording, styling or position of the shipping message (`.shipping_message`).
- Changes to the cart total, other cart rows, or currency formatting.
- Changes to any handler, proto, or other service.

## Test plan

| Check | Verifies |
|---|---|
| Render the cart page with a shipping cost of units 0 and nanos 0; the Shipping row shows "Free" and not "$0.00" | AC-1 |
| Render the cart page with a shipping cost above zero (for example $8.99); the Shipping row shows the amount as today and not "Free" | AC-2 |
| Render the cart page with a shipping message for both a zero and a non-zero shipping cost; the message appears as today | AC-3 |
| Compare the cart total for the same cart before and after the change; it is the same | AC-4 |
| Review the changed files; only the Shipping row in `templates/cart.html` differs | AC-5 |
