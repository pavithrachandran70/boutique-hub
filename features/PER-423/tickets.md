# Child tickets

- `01-checkout` → `PER-424`
- `02-email` → `PER-425`
- `03-ui` → `PER-426`

## Sub-issues

| Sub-issue | Area | Repository | Title | Depends on | Order |
| --- | --- | --- | --- | --- | --- |
| PER-424 | app | `checkout` | Checkout service accepts a promo code, discounts the item subtotal, charges the discounted total and returns the discount | None | 1st |
| PER-425 | app | `email` | Order confirmation email shows the discount | PER-424 | 2nd (parallel) |
| PER-426 | app | `ui` | Checkout form has a promo code field and the confirmation page shows the discount | PER-424 | 2nd (parallel) |
