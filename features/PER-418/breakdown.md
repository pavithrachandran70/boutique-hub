# Breakdown: PER-418 Show estimated delivery date in the cart and on the order confirmation

## Execution order

1. Story 1 (`ship`): `GetQuote` returns the delivery window
2. Story 2 (`ui`): cart and order confirmation show the delivery window

Story 1 is the provider and lands first. Story 2 consumes the new fields. Any deploy order is safe, because the fields are additive and the `ui` omits the line when it receives no dates.

Two stories is the minimum: the change touches two repos (`ship` and `ui`), and each repo's code can be built and tested on its own. `checkout` is not changed.

---

### Story 1: Shipping service returns an estimated delivery window in `GetQuote`

**Repo:** `ship`

#### Context
Shoppers see the shipping cost but not when the order will arrive. The shipping service decides the delivery window, so `GetQuote` must return it alongside `cost_usd`. This story provides the contract and the calculation that the `ui` story consumes.

#### Scope
- `protos/demo.proto` (modify: `GetQuoteResponse` only)
- `genproto/demo.pb.go` (regenerate, do not hand-edit)
- `genproto/demo_grpc.pb.go` (regenerate; expected to be unchanged)
- `delivery.go` (new)
- `main.go` (modify: `server.GetQuote` and its doc comment)
- `shippingservice_test.go` (modify: add tests)

#### Implementation Pointers
- `protos/demo.proto`, message `GetQuoteResponse`: keep `Money cost_usd = 1;` and add `string delivery_earliest = 2;` and `string delivery_latest = 3;`, each with a comment saying the format is `YYYY-MM-DD` in UTC and that empty means "no window". No other message or service changes.
- Regenerate `genproto/demo.pb.go` with `protoc`, keeping the tool versions in the file headers (protoc-gen-go v1.34.2, protoc-gen-go-grpc v1.5.1). `genproto.sh` uses `protodir=../../protos`, which comes from the monorepo layout; verify the path and, if it does not resolve, point `protoc` at `./protos`. Expected accessors are `GetDeliveryEarliest()` and `GetDeliveryLatest()`; verify in the regenerated file.
- `delivery.go` (new, package `main`):
  - `var nowUTC = func() time.Time { return time.Now().UTC() }`, the clock seam that tests replace and restore.
  - `func DeliveryWindow(orderDate time.Time, itemCount int) (earliest, latest time.Time)`: a pure function. It converts `orderDate` to UTC. It uses offsets +3 and +5 business days, or +5 and +7 when `itemCount > 10`.
  - `func addBusinessDays(d time.Time, n int) time.Time`: step forward one calendar day at a time from `d`, counting only Monday to Friday, until `n` days are counted. The order date itself is never counted, so Friday, Saturday and Sunday orders all start counting from the next Monday. Holidays are ignored.
  - Constants for the date layout `"2006-01-02"` and the large-order threshold (10).
- `main.go`, `server.GetQuote`:
  - Leave the cost logic untouched (everything up to the `// 2. Generate a response.` comment, including the `var quote Quote` and `if in.Subtotal == nil ...` chain).
  - Before the `return`, add a separate sum of `item.GetQuantity()` over `in.Items` (units, not distinct products; nil-safe). Do not reuse the quantity loop inside the subtotal-fallback branch, because it only runs when the subtotal is missing or zero.
  - Call `DeliveryWindow(nowUTC(), count)`.
  - In the returned `&pb.GetQuoteResponse{...}`, keep the existing `CostUsd:` unchanged and add `DeliveryEarliest:` and `DeliveryLatest:`, each formatted with the date layout. Both are always set together.
  - Update the `GetQuote` doc comment to mention the delivery window.
- `ShipOrder`, `Check`, `Watch`, `main()`, `quote.go` and `tracker.go` are not changed.

#### Acceptance Criteria
1. Given a caller requests a shipping quote through `GetQuote`, when the shipping service responds, then `GetQuoteResponse` contains `delivery_earliest` (field 2) and `delivery_latest` (field 3), each a date string in `YYYY-MM-DD` format (UTC), and callers that read only `cost_usd` keep working unchanged. (AC-1)
2. Given an order with 10 items or fewer placed on a given date in UTC, when the shipping service calculates the window, then `delivery_earliest` is 3 business days after the order date and `delivery_latest` is 5 business days after it, where business days are Monday to Friday and weekends are skipped. (AC-2)
3. Given an order with more than 10 items in total, when the shipping service calculates the window, then 2 business days are added to both `delivery_earliest` and `delivery_latest`. (AC-3)
4. Given the shipping service's unit test suite, when the tests run, then they cover a weekday order, an order placed on Friday, an order placed on Saturday, and an order with more than 10 items. (AC-8)

Clarifications (of the ACs above, not new criteria):
- "Items in total" means the sum of item quantities, not distinct products. Exactly 10 items adds no extra days.
- The counting rule is the one in Implementation Pointers. Expected values used by the tests:

  | Order date (UTC) | Items | Earliest | Latest |
  |---|---|---|---|
  | Wed 2026-12-23 | 1 | 2026-12-28 | 2026-12-30 |
  | Fri 2026-12-25 | 1 | 2026-12-30 | 2027-01-01 |
  | Sat 2026-12-26 | 1 | 2026-12-30 | 2027-01-01 |
  | Wed 2026-12-23 | 10 | 2026-12-28 | 2026-12-30 |
  | Wed 2026-12-23 | 11 | 2026-12-30 | 2027-01-01 |

#### Dependencies
None

#### Out of Scope
- Showing the window in the cart or on the order confirmation page: Story 2.
- Public holidays, delivery speeds (express, overnight) and per-country estimates.
- Any change to the shipping cost rules, `ShipOrder`, or the `checkout` repo.

#### Verification Approach
6 tests in `shippingservice_test.go`. The clock is fixed by replacing `nowUTC` and restoring it with `t.Cleanup`. Existing tests must keep passing unmodified.
1. `TestDeliveryWindowWeekdayOrder`: Wed 2026-12-23, 1 item, expects 2026-12-28 and 2026-12-30.
2. `TestDeliveryWindowFridayOrder`: Fri 2026-12-25, 1 item, expects 2026-12-30 and 2027-01-01.
3. `TestDeliveryWindowSaturdayOrder`: Sat 2026-12-26, 1 item, expects 2026-12-30 and 2027-01-01.
4. `TestDeliveryWindowMoreThanTenItems`: Wed 2026-12-23, 11 items (calling `DeliveryWindow` directly), expects 2026-12-30 and 2027-01-01.
5. `TestDeliveryWindowExactlyTenItems`: Wed 2026-12-23, 10 items, expects the same dates as test 1.
6. `TestGetQuoteReturnsDeliveryWindow`: calls `server.GetQuote` with the clock fixed and a multi-line request whose quantities sum to more than 10 (for example lines of 6 and 5). It checks that `CostUsd` is still returned as before, that both date fields are set in `YYYY-MM-DD` format, and that they match the expected dates for 11 items.

---

### Story 2: Cart and order confirmation show the estimated delivery window

**Repo:** `ui`

#### Context
Once `ship` returns the delivery window, shoppers should see it in the cart and next to the tracking number on the order confirmation page. The frontend only displays what the shipping service returns and never calculates dates. The pages must keep working when the dates are missing or the call fails.

#### Scope
- `protos/demo.proto` (modify: `GetQuoteResponse` only)
- `genproto/demo.pb.go` (regenerate, do not hand-edit)
- `genproto/demo_grpc.pb.go` (regenerate; expected to be unchanged)
- `rpc.go` (modify)
- `handlers.go` (modify)
- `templates/cart.html` (modify)
- `templates/order.html` (modify)
- `handlers_test.go` (modify: add and extend tests)

#### Implementation Pointers
- `protos/demo.proto`, message `GetQuoteResponse`: add `string delivery_earliest = 2;` and `string delivery_latest = 3;`, with the same names and numbers as the `ship` copy (Story 1). Edit only this message, because this repo's proto already differs from `ship`'s elsewhere. Regenerate `genproto/demo.pb.go` with the pinned versions in the file headers; `genproto.sh` points at `../../protos`, which does not exist here, so run `protoc` against the local `protos/` directory. Verify the accessors `GetDeliveryEarliest()` and `GetDeliveryLatest()`.
- `handlers.go`, new helper `formatDeliveryWindow(earliest, latest string) string`: returns `""` unless both strings are non-empty and both parse with `time.Parse("2006-01-02", ...)`. Otherwise returns the two dates formatted with layout `"Mon, Jan 2"`, joined by an en dash (U+2013) with a space on each side, for example `Mon, Dec 28 – Wed, Dec 30`. No date arithmetic, no year, no local-time conversion.
- `rpc.go`, `getShippingQuote(ctx, items, currency)`: it currently returns `(*pb.Money, error)`. Change it to return `(shippingQuoteResult, error)`, with a new type `shippingQuoteResult{Cost *pb.Money; Delivery string; QuoteErr error}`.
  - The returned `error` still covers the product lookup (subtotal) and `convertCurrency` failures, which keep today's HTTP 500 handling.
  - When the `GetQuote` call itself fails, do not return an error. Set `QuoteErr`, set `Cost` to `&pb.Money{CurrencyCode: currency}`, and leave `Delivery` empty.
  - When `len(items) == 0`, `Delivery` is `""`, whatever `ship` returns.
  - On success, `Delivery = formatDeliveryWindow(quote.GetDeliveryEarliest(), quote.GetDeliveryLatest())`.
- `rpc.go`, new `getDeliveryWindow(ctx, items []*pb.CartItem, address *pb.Address) (string, error)`: calls `GetQuote` with `Items` and `Address` only (`Subtotal` nil), ignores the cost, and returns `formatDeliveryWindow(...)`, or `""` and the error on failure.
- `handlers.go`, `viewCartHandler`: use the new `getShippingQuote` result. Keep the 500 path only for the returned `error`. Replace uses of `*shippingCost` with `*result.Cost` and pass `result.Cost` as the `"shipping_cost"` template value. Add the template key `"delivery_estimate": result.Delivery`. When `QuoteErr != nil`, log it with a warning, render the cart with HTTP 200, and leave `shippingMessage` empty so the page does not claim free shipping for an unknown cost.
- `handlers.go`, `placeOrderHandler`, `codes.InvalidArgument` branch (re-renders the cart): apply the same changes as in `viewCartHandler` (use `result.Cost`, pass `delivery_estimate`, treat `QuoteErr` the same way). This story owns every caller of `getShippingQuote`; verify in `handlers.go` that there are no others.
- `handlers.go`, `placeOrderHandler` success path: after `PlaceOrder` succeeds, call `getDeliveryWindow` once, with the items from `order.GetOrder().GetItems()` (each `OrderItem.GetItem()`) and the address from `order.GetOrder().GetShippingAddress()`. The cart cannot be re-read because `checkout` empties it. Use the request `ctx` with a short timeout (for example 2 s). On error or an empty result, log a warning and continue; the order is never failed. Add `"delivery_estimate"` to the data passed to `ExecuteTemplate(w, "order", ...)`; verify the exact call.
- `templates/cart.html`: in the `cart-summary-shipping-row` right column, after `{{ renderMoney .shipping_cost }}`, add `{{ if .delivery_estimate }}<div class="delivery-estimate">Estimated delivery: {{ .delivery_estimate }}</div>{{ end }}`, inside the non-empty-cart branch.
- `templates/order.html`: directly after the "Tracking #" row, add a row with the same `border-bottom-solid padding-y-24` classes, shown only `{{ if .delivery_estimate }}`, containing `Estimated delivery: {{ .delivery_estimate }}`.
- `handlers_test.go`: extend `cartQuoteSpy` so its `GetQuote` can return dates, an error, or neither (verify its current fields), and add a checkout stub with a `PlaceOrder` result if the confirmation is tested through `placeOrderHandler`. Keep the existing `TestViewCartHandler*` tests passing.
- `checkout` is not changed.

#### Acceptance Criteria
1. Given a cart with items and the shipping service returned a delivery window, when the shopper views the cart page, then the line "Estimated delivery: <earliest> – <latest>" appears under the shipping cost, with dates formatted like "Mon, Dec 28 – Wed, Dec 30". (AC-4)
2. Given an order was placed and the shipping service returned a delivery window, when the shopper views the order confirmation page, then the same delivery window, in the same format, appears next to the tracking number. (AC-5)
3. Given the cart is empty, when the shopper views the cart page, then no delivery line is shown. (AC-6)
4. Given the shipping service returns no dates (an older version) or the call fails, when the shopper views the cart page or the order confirmation page, then the page still loads and the delivery line is left out. (AC-7)
5. Given the frontend's unit test suite, when the tests run, then they cover dates shown, empty cart, and the shipping service returning no dates. (AC-9)

Clarifications (of the ACs above, not new criteria):
- Dates are parsed and formatted as plain UTC calendar dates, so a date never shifts by a day.
- Malformed dates are treated as no dates.
- A failed `GetQuote` on the cart page renders the cart with HTTP 200 and a zero shipping cost, without the delivery line. A failure on the confirmation page never fails an order that is already placed.

#### Dependencies
- Story 1 — provides the `delivery_earliest` and `delivery_latest` fields and the calculation this story displays. This story's own proto copy must use the same field names and numbers.

#### Out of Scope
- Calculating or adjusting any date in the frontend.
- Changing `checkout`'s `PlaceOrder` or its result.
- Public holidays, delivery speeds and per-country estimates.
- Redesigning how the shipping cost or total is shown when `ship` is down.

#### Verification Approach
5 tests in `handlers_test.go` (the confirmation cases may render the `order` template through `getDeliveryWindow` if driving `placeOrderHandler` end to end needs too much setup):
1. Dates shown in the cart: `cartQuoteSpy` returns `2026-12-28` and `2026-12-30`; the cart contains `Estimated delivery: Mon, Dec 28 – Wed, Dec 30` after the shipping cost.
2. Dates shown on the confirmation: the page contains the same line next to the tracking number, and the `getDeliveryWindow` request is built from the order's items and address.
3. Empty cart: there is no `Estimated delivery` text, even if the spy returns dates.
4. No dates or failed call: with empty dates the cart and the confirmation load without the line; when `GetQuote` returns an error the cart returns 200 with no line and a zero shipping cost, and the confirmation still renders without the line.
5. `formatDeliveryWindow` unit test: valid input gives `Mon, Dec 28 – Wed, Dec 30`; empty, partial or malformed input gives `""`.

---

## Cross-story dependencies

- Story 2 depends on Story 1 for the contract (`GetQuoteResponse` fields 2 and 3, `YYYY-MM-DD` in UTC). The two repos keep separate proto copies, so both must use `delivery_earliest = 2` and `delivery_latest = 3` exactly.
- `getShippingQuote` and `viewCartHandler` are touched only by Story 2; Story 1 touches only `ship` files. No function or file is shared between the two stories.

## Risks

- The cart currently may return an error page when `GetQuote` fails. Story 2 softens only the `GetQuote` failure to meet the fallback criterion; product lookup and currency conversion failures keep the 500 path. The cart total is understated while `ship` is down, which is accepted as the minimum change and logged as a warning.
- `genproto.sh` in both repos points at `../../protos`, a monorepo path that does not exist in the standalone repos. Regenerate from the local `protos/` with the pinned tool versions and review the diff for unrelated changes.
- The `ui` proto differs from the `ship` proto elsewhere. Edit only `GetQuoteResponse` in each.
- The confirmation window is computed at confirmation time, so across midnight UTC it can differ by a day from a quote at order time. Accepted.
- Holidays are ignored, so estimates can fall on public holidays. Out of scope per the ticket.

## Open questions

- None that block the acceptance criteria. Items to verify during implementation: all callers of `getShippingQuote` in `handlers.go`, the `ExecuteTemplate(w, "order", ...)` call in the success path of `placeOrderHandler`, the `cartQuoteSpy` and `renderViewCart` definitions in `handlers_test.go`, and the test and lint commands for both repos (the repo contexts are empty).
