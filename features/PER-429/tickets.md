# Child tickets

- `01-cart-service` → `PER-430`
- `02-ui` → `PER-431`

## Sub-issues

| Sub-issue | Area | Repository | Title | Depends on | Order |
| --- | --- | --- | --- | --- | --- |
| PER-430 | app | `cart-service` | The cart service stores a per-session wishlist and exposes it through new, backward-compatible gRPC methods | None | 1st |
| PER-431 | app | `ui` | Shoppers can save products with a heart, see the count in the header, and manage them on a Wishlist page | PER-430 | 2nd |
