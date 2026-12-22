# HLD: PER-418 Show estimated delivery date in the cart and on the order confirmation

## 1. Summary

The shipping service (`ship`) decides the estimated delivery window and returns it in `GetQuote`. The frontend (`ui`) only displays it, in the cart and on the order confirmation page.

- **Repos changed:** `ship` and `ui`. `checkout` is not changed (see ADR-2).
- **Contract change:** `GetQuoteResponse` gains `delivery_earliest = 2` and `delivery_latest = 3`, both `YYYY-MM-DD` strings in UTC. This is additive, so callers that read only `cost_usd` keep working.
- **Delivery order:** `ship` first, then `ui`. Any deploy order is safe (section 8).

## 2. Components and responsibilities

| Component | Repo | Responsibility | Change |
|---|---|---|---|
| `ShippingService.GetQuote` (`server.GetQuote` in `main.go`) | ship | Returns `cost_usd` as today. Now also returns the delivery window computed from the current UTC time and the total item quantity. | Modified |
| Delivery window calculation | ship | A pure calculation from an order date (UTC) and an item count to an earliest and latest date. The clock is passed in, so tests are deterministic. | New file `delivery.go` |
| `protos/demo.proto` and `genproto/*` | ship | Contract source and regenerated Go code (via `genproto.sh`). | Modified |
| `getShippingQuote` (`rpc.go`) | ui | Calls `GetQuote`. It must now surface the delivery window as well as the converted cost. | Modified |
| `viewCartHandler` (`handlers.go`) and `templates/cart.html` | ui | Show "Estimated delivery: <earliest> – <latest>" under the shipping cost. | Modified |
| `placeOrderHandler` (`handlers.go`) and `templates/order.html` | ui | After a successful order, fetch the window best-effort and show it next to the tracking number. | Modified |
| Date display formatting | ui | Turns two `YYYY-MM-DD` strings into "Mon, Dec 28 – Wed, Dec 30". This is formatting only, with no date arithmetic. | New helper in `handlers.go` (the LLD may move it) |
| `protos/demo.proto` and `genproto/*` | ui | Same contract change, regenerated. | Modified |
| `CheckoutService.PlaceOrder` | checkout | Calls `GetQuote` and `ShipOrder` today. It ignores the new fields. | **Not changed** |

## 3. Contract: `GetQuoteResponse`

The proto change applies to the `protos/demo.proto` copies in `ship` and `ui`. Verify the current message text in `protos/demo.proto`; the existing field is `cost_usd = 1`.

| Field | Number | Type | Meaning |
|---|---|---|---|
| `cost_usd` | 1 | unchanged | Unchanged |
| `delivery_earliest` | 2 | `string` | Earliest delivery date, `YYYY-MM-DD`, UTC |
| `delivery_latest` | 3 | `string` | Latest delivery date, `YYYY-MM-DD`, UTC |

Generated Go accessors are expected to be `GetDeliveryEarliest()` and `GetDeliveryLatest()`. Verify in the regenerated `genproto/demo.pb.go`.

**Backward compatibility (AC-1):**
- Proto3 fields added with new numbers are ignored by older readers. `checkout`, which keeps its old proto copy, and any other `cost_usd`-only caller see no change.
- A newer reader talking to an older `ship` gets empty strings for fields 2 and 3. Empty means "no window", and `ui` omits the delivery line (AC-7).
- `ship` always sets both fields together, or leaves both empty. It never returns one without the other.
- Date strings are used instead of a timestamp type so that no time zone or time-of-day semantics leak into the contract, and so the format matches the ticket exactly.

`GetQuoteRequest` and `ShipOrder` are not changed.

## 4. Delivery window rules (`ship`)

**Inputs:**
- **Order date:** the current time in UTC at the moment `GetQuote` is handled, reduced to its calendar date. The request carries no date, so `ship` uses its own clock. The UTC date is used even if the host is in another time zone.
- **Item count:** the sum of `quantity` over all items in the request. This is units, not distinct products (requirements clarification on AC-3). Verify in `main.go` how `GetQuote` derives its count today for `CreateQuoteFromCount`. The window uses the sum of quantities and does **not** change how the cost is computed.

**Counting rule (resolves the Friday/Saturday ambiguity):** "N business days after date D" means stepping forward one calendar day at a time from D, counting only Monday–Friday days, until N have been counted. The Nth counted day is the result. D itself is never counted, whether or not it is a weekday. Weekends are skipped and public holidays are ignored (out of scope).

**Offsets:**

| Order size | Earliest | Latest |
|---|---|---|
| ≤ 10 items in total (including 10 and 0) | +3 business days | +5 business days |
| > 10 items in total (11 and up) | +5 business days | +7 business days |

**Worked examples** (these are the expected values for the LLD and tests):

| Order date (UTC) | Items | Earliest | Latest |
|---|---|---|---|
| Wed 2026-12-23 | 1 | Mon 2026-12-28 | Wed 2026-12-30 |
| Fri 2026-12-25 | 1 | Wed 2026-12-30 | Fri 2027-01-01 |
| Sat 2026-12-26 | 1 | Wed 2026-12-30 | Fri 2027-01-01 |
| Wed 2026-12-23 | 10 | Mon 2026-12-28 | Wed 2026-12-30 |
| Wed 2026-12-23 | 11 | Wed 2026-12-30 | Fri 2027-01-01 |

Saturday and Sunday orders give the same result as Friday, because counting starts from the next weekday. The first row is the same window as the ticket's "Mon, Dec 28 – Wed, Dec 30" example.

**Empty request:** `ship` returns the window for 0 items (the ≤ 10 row). The empty-cart rule (AC-6) is enforced in `ui`, not in `ship`.

## 5. Display rules (`ui`)

- **Format:** "Estimated delivery: <earliest> – <latest>", with an en dash and spaces around it. Each date is shown as abbreviated weekday, abbreviated month and day, for example "Mon, Dec 28". The year is not shown. Dates are parsed and formatted as plain UTC calendar dates, with no local-time conversion, so a date never shifts by a day.
- **When the line is shown:** both strings are non-empty and both parse as `YYYY-MM-DD`. Otherwise the line is omitted (AC-7). The frontend never computes, adjusts or substitutes a date.
- **Cart (AC-4, AC-6):** the line appears under the shipping cost when the cart has items. With an empty cart it never appears, regardless of what `ship` returns.
- **Confirmation (AC-5):** the same line and format, next to the tracking number.
- **Currency:** the shipping cost is converted to the shopper's currency as today. The dates are not affected by currency.

## 6. Data flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant U as ui
    participant S as ship
    participant C as checkout

    Note over B,S: Cart page
    B->>U: GET cart
    U->>S: GetQuote(items, address)
    S-->>U: cost_usd, delivery_earliest, delivery_latest
    U-->>B: cart with shipping cost and (if dates valid and cart not empty) delivery line

    Note over B,S: Order confirmation
    B->>U: POST place order
    U->>C: PlaceOrder
    C->>S: GetQuote, ShipOrder (new fields ignored)
    C-->>U: order result (tracking id, items, address)
    U->>S: GetQuote(order items, order address) best effort
    S-->>U: delivery_earliest, delivery_latest
    U-->>B: confirmation with tracking number and (if dates valid) delivery line
```

**Confirmation page source (the planner's question).** `checkout`'s `PlaceOrder` result does not carry the window and is not changed. After `PlaceOrder` succeeds, `placeOrderHandler` makes one extra best-effort `GetQuote` call to `ship`:
- It builds the request from the items and shipping address in the order result. `checkout` empties the cart during `PlaceOrder`, so the cart cannot be re-read. Verify the exact order-result field names in `protos/demo.proto`.
- It uses only the delivery fields from the response and ignores the cost. The quote's cost is not shown, so there is no mismatch with the cost already charged.
- Any error, or missing or invalid dates, means the line is omitted and the confirmation still renders. A failure here never fails or blocks an order that is already placed.

## 7. Failure and fallback behavior (AC-7)

| Situation | Cart page | Confirmation page |
|---|---|---|
| `ship` returns valid dates | Line shown | Line shown |
| `ship` is an older version (empty dates) | Page loads, no line | Page loads, no line |
| `GetQuote` call fails | Page returns 200 and has no line. The failure is logged. | Page renders, no line. The failure is logged. |
| Dates present but malformed | Treated as no dates | Treated as no dates |

For the cart on `GetQuote` failure, the LLD must read the current error branch in `viewCartHandler`. If today it returns an error page when the quote fails, it must change to log the failure and render the cart. The shipping cost is then shown as a zero amount in the selected currency, and the delivery line is omitted. This is the minimum change that makes AC-7 true. The side effect (an understated total when `ship` is down) is recorded as a risk. If the current code already renders the cart on quote failure, keep that behavior unchanged and only omit the line.

## 8. Rollout and deploy order

| Order | Result |
|---|---|
| `ship` first, then `ui` (recommended) | While `ui` is old, it ignores the new fields. After `ui` deploys, lines appear. |
| `ui` first, then `ship` | `ui` receives empty dates and shows no line (AC-7). Lines appear once `ship` deploys. |
| `checkout` at any version | No dependency. It ignores fields 2 and 3 and needs no redeploy. |

No feature flag is needed. There is no data migration and no persistent state.

## 9. ADRs

**ADR-1: Compute the window in `ship`, from the server's UTC clock.**
- Decision: the window is computed in `ship` as a pure function of the UTC order date and the item count. The request carries no date.
- Reason: the ticket says the frontend must not calculate dates, and `ship` owns shipping decisions.
- Consequence: the function takes the date as an input, so tests control it without clock mocking.

**ADR-2: Confirmation page gets the window by a best-effort `GetQuote` call from `ui`, not by extending `checkout`'s `PlaceOrder`.**
- Alternative considered: add the window to `checkout`'s order result. That changes a third repo outside the ticket's two repos, adds a cross-repo contract change and a deploy-order dependency, and a `ship` failure there would sit inside the order path.
- Decision: keep `checkout` untouched.
- Consequence: the confirmation window is calculated at confirmation time, seconds after the order. In the rare case that the two calls straddle midnight UTC, the window can differ by a day from what a quote at order time would give. This is accepted.

**ADR-3: Dates are `YYYY-MM-DD` strings, empty meaning absent.**
- Reason: no time-of-day or time-zone semantics, matches the ticket, and proto3 default handling gives free backward compatibility.

**ADR-4: Counting rule is "step forward, count only Monday–Friday, order date never counted".**
- Reason: it removes the Friday/Saturday ambiguity. Friday, Saturday and Sunday orders all start counting from the next Monday.

## 10. Child ticket coverage

**PER-418-ship (AC-1, AC-2, AC-3, AC-8):**
- `protos/demo.proto`: add the two string fields. Regenerate `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go` with `genproto.sh`.
- `delivery.go` (new): pure window calculation per section 4.
- `main.go`: `server.GetQuote` fills both fields on the response. The cost logic (`quote.go`, `CreateQuoteFromCount`, `CreateQuoteFromFloat`) is unchanged.
- Tests in `shippingservice_test.go`, per the requirements test plan:
  - weekday order
  - Friday order
  - Saturday order
  - more than 10 items
  - exactly 10 items adds nothing
  - the response keeps `cost_usd` and has both dates in `YYYY-MM-DD`

**PER-418-ui (AC-4, AC-5, AC-6, AC-7, AC-9):**
- `protos/demo.proto` and `genproto/*`: same change as in `ship`, regenerated.
- `rpc.go`: `getShippingQuote(ctx, items, currency)` currently returns `(*pb.Money, error)`. It must also return the window. Every caller changes with it. The known caller is `viewCartHandler`. Verify in `handlers.go` for any others, such as `placeOrderHandler`. The confirmation path uses the same function or a small sibling that returns only the window (the LLD decides).
- `handlers.go`: `viewCartHandler` passes the window to the cart template when the cart is not empty. `placeOrderHandler` adds the best-effort call from section 6.
- `templates/cart.html` and `templates/order.html`: render the delivery line only when a window is present.
- Tests in `handlers_test.go`, per the requirements test plan:
  - dates shown in the cart
  - dates shown on the confirmation page
  - empty cart shows no line
  - no dates, or a failed call, still loads without the line

  `cartQuoteSpy.GetQuote` must be able to return dates, an error, or none.

## 11. Risks

| Risk | Mitigation |
|---|---|
| The cart's current behavior on `GetQuote` failure may be an error page, which conflicts with AC-7. | Section 7 states the required outcome. The LLD verifies and changes `viewCartHandler` minimally. |
| On quote failure the cart total is understated, because the shipping cost falls back to zero. | Accepted as the minimum change for AC-7. Logged as a warning. Cost display on failure is not otherwise redesigned. |
| The confirmation call may straddle midnight UTC. | Accepted (ADR-2). |
| The `checkout` proto copy drifts, since it does not have fields 2 and 3. | Harmless on the wire. Refreshing it is a later, optional change and is not part of this ticket. |
| Holidays are ignored, so estimates can fall on public holidays. | Out of scope per the ticket. |
| A proto regeneration mismatch between `ship` and `ui` (different field numbers or names). | Both repos use field numbers 2 and 3 exactly as in section 3. Check the names against the regenerated code. |

## 12. Out of scope

- Public holidays.
- Different delivery speeds (express, overnight).
- Delivery estimates per country.
- Any date calculation in the frontend.
- Changes to `checkout`.
