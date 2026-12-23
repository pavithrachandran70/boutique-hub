---
key: PER-432
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: 'Title: Show "Free" instead of $0.00 for shipping in the cart'
---

When a cart qualifies for free shipping, the cart page shows the shipping cost

as "$0.00". Shoppers read that as an error. Show the word "Free" instead.

Change the Shipping row in `templates/cart.html`: where it renders

`{{ renderMoney .shipping_cost }}`, show "Free" when the shipping cost is zero

(units and nanos both 0), and the amount as today otherwise.

## Acceptance Criteria

* A cart whose shipping cost is zero shows "Free" in the Shipping row.
* A cart whose shipping cost is above zero shows the amount as today, for

  example "$8.99".
* The shipping message under the amount (`.shipping_message`) still shows as

  today.
* The cart total is unchanged.
* No change to any handler, proto or other service.
