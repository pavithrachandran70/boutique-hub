# Tech stub: PER-418-ui — Show the estimated delivery window in the cart and on the order confirmation page

- Ticket: PER-418-ui (child of PER-418)
- Repo: `ui` (base branch `main`)
- Covers: AC-4, AC-5, AC-6, AC-7, AC-9
- Depends on: PER-418-ship (contract and calculation). Any deploy order is safe; see Rollout.

## 1. Stack

`repo-context/ui.md` only says "Describe this repo's stack…", and its Test and Lint fields are empty. The stack below is read from the repo tree and files, not from the context.

- Language: Go, a single `main` package with `go.mod` at the repo root. Sub-packages are `money/` and `validator/`.
- HTTP: `gorilla/mux` routes in `main.go`. Pages are rendered with `html/template` from `templates/*.html`, loaded in `handlers.go` via `ParseGlob`.
- Backend calls: gRPC with generated code in `genproto/` (imported as `pb "github.com/GoogleCloudPlatform/microservices-demo/src/frontend/genproto"`, Go package `hipstershop`). The shipping connection is `frontendServer.shippingSvcConn`.
- Logging: `logrus` (`logrus.FieldLogger` from the request context via `ctxKeyLog{}`).
- Tests: Go `testing` in `handlers_test.go`. The cart tests use in-process stubs (`cartQuoteSpy`, `cartCatalogStub`, `cartServiceStub`, `cartCurrencyStub`, `cartRecommendationStub`). Run with `go test ./...`; the repo context has no test command, so verify.

## 2. Contracts

### 2.1 Proto change (this repo's copy: `protos/demo.proto`)

The message currently has only `Money cost_usd = 1;`. Add the two fields exactly as in the HLD:

```proto
message GetQuoteResponse {
    Money cost_usd = 1;
    string delivery_earliest = 2;  // YYYY-MM-DD, UTC; empty = no window
    string delivery_latest = 3;    // YYYY-MM-DD, UTC; empty = no window
}
```

- Field names and numbers must match `ship`'s copy (PER-418-ship).
- `ui`'s `protos/demo.proto` already differs from `ship`'s (it has `category` on `SearchProductsRequest` and `gift_wrap` fields). Edit only `GetQuoteResponse`; do not copy the whole file from `ship`.
- Regenerate `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go`. Never hand-edit them.
  - `genproto.sh` uses `protodir=../../protos`, which does not exist in this repo. Run `protoc` against the local `protos/` directory with the same `--go_out`/`--go-grpc_out` options and `paths=source_relative`.
  - Use the toolchain versions in the existing file headers (protoc-gen-go v1.34.2, protoc-gen-go-grpc v1.5.1, protoc v6.31.1) to keep the diff small.
  - `demo_grpc.pb.go` is expected to be unchanged because no service changed. Commit it only if the diff is non-empty.
- Expected accessors: `GetDeliveryEarliest()` and `GetDeliveryLatest()`. Verify in the regenerated `demo.pb.go`.

### 2.2 Compatibility

- Fields 2 and 3 are additive. An older `ship` returns empty strings, which `ui` treats as "no window" (AC-7).
- `checkout` is not touched. Its `PlaceOrder` result does not carry the window (HLD ADR-2).
- `GetQuoteRequest`, `ShipOrder` and `PlaceOrder` are unchanged.

### 2.3 Internal contracts in `ui`

**Window formatting** (new helper in `handlers.go`, following the HLD):

`formatDeliveryWindow(earliest, latest string) string`
- Returns `""` unless both strings are non-empty and both parse as `YYYY-MM-DD` (`time.Parse("2006-01-02", …)`, which gives UTC with no local conversion).
- Otherwise returns `"<Mon, Jan 2> – <Mon, Jan 2>"`, using layout `"Mon, Jan 2"` for each date and an en dash (U+2013) with spaces around it. Example: `"Mon, Dec 28 – Wed, Dec 30"`.
- No date arithmetic, no year, and no substitution of a missing date.
- Templates add the label: `Estimated delivery: {{ .delivery_estimate }}`.

**Quote result** (`rpc.go`). `getShippingQuote(ctx, items, currency) (*pb.Money, error)` today returns the converted cost only. Change it to:

```go
type shippingQuoteResult struct {
    Cost     *pb.Money // converted to the shopper's currency; zero Money in that currency if GetQuote failed
    Delivery string    // formatted window, "" when absent, invalid, or items is empty
    QuoteErr error     // non-nil only when the ShippingService GetQuote call itself failed
}
func (fe *frontendServer) getShippingQuote(ctx context.Context, items []*pb.CartItem, currency string) (shippingQuoteResult, error)
```

- The returned `error` is for failures other than the `GetQuote` call, and callers keep today's HTTP 500 handling for them. These are the `getProduct` failure while computing the subtotal and the `convertCurrency` failure.
- When `GetQuote` fails, do not return an error. Set `QuoteErr`, set `Cost` to `&pb.Money{CurrencyCode: currency}` (zero, so `money.Sum` with the item totals still works), and leave `Delivery` empty.
- When `len(items) == 0`, `Delivery` is always `""` (AC-6), whatever `ship` returns.
- On success, set `Delivery = formatDeliveryWindow(quote.GetDeliveryEarliest(), quote.GetDeliveryLatest())`.

**Callers of `getShippingQuote`** (both in `handlers.go`; there are no others in the code shown, and the compiler flags any missed one). Each call changes as follows:

1. `viewCartHandler`: the line `shippingCost, err := fe.getShippingQuote(r.Context(), cart, currentCurrency(r))` becomes `result, err := fe.getShippingQuote(r.Context(), cart, currentCurrency(r))`. The `if err != nil` that follows keeps the HTTP 500 path with `"failed to get shipping quote"`. After it, add the `result.QuoteErr` handling from 3.1. Every later use of `*shippingCost` becomes `*result.Cost`: the `money.IsZero(*shippingCost)` condition and `totalPrice = money.Must(money.Sum(totalPrice, *shippingCost))`. In the `ExecuteTemplate(w, "cart", …)` map, `"shipping_cost": shippingCost` becomes `"shipping_cost": result.Cost`, and `"delivery_estimate": result.Delivery` is added.
2. `placeOrderHandler`, `codes.InvalidArgument` branch: the line `shippingCost, shipErr := fe.getShippingQuote(r.Context(), cart, currentCurrency(r))` becomes `shipResult, shipErr := fe.getShippingQuote(r.Context(), cart, currentCurrency(r))`. The `if shipErr != nil` that follows keeps the HTTP 500 path with `"failed to get shipping quote"`. After it, add the `shipResult.QuoteErr` handling from 3.2 (log a warning, zero cost, no shipping message, no delivery line). `totalPrice = money.Must(money.Sum(totalPrice, *shippingCost))` becomes `totalPrice = money.Must(money.Sum(totalPrice, *shipResult.Cost))`. In the `ExecuteTemplate(w, "cart", …)` data map of that branch (cut off in the file view; verify), the `shipping_cost` value becomes `shipResult.Cost` and `"delivery_estimate": shipResult.Delivery` is added.

**Confirmation window** (`rpc.go`, new): `getDeliveryWindow(ctx, items []*pb.CartItem, address *pb.Address) (string, error)`
- Calls `GetQuote` with `Address` and `Items` only. `Subtotal` is left nil, which `ship` already handles; the cost in the response is ignored.
- Returns `formatDeliveryWindow(...)`, or `""` plus the error when the call fails.

## 3. Behavior

### 3.1 Cart page (`viewCartHandler`)

- Call `getShippingQuote`. Keep the existing 500 path only for its returned `error`.
- If `QuoteErr != nil`:
  - Log it with `log.WithField("error", …).Warn("failed to get shipping quote")` and render the cart with HTTP 200.
  - The delivery line is omitted.
  - `shippingMessage` is left empty. With a zero cost, the current logic (`money.IsZero(*shippingCost)` and the subtotal threshold) would claim "Free shipping" or "Add … more for free shipping" when the quote is unknown.
- Replace uses of `*shippingCost` with `*result.Cost`. Replace the `"shipping_cost": shippingCost` template key value with `result.Cost`.
- Add the template key `"delivery_estimate": result.Delivery`.

### 3.2 Cart re-render after a payment error (`placeOrderHandler`, the `codes.InvalidArgument` branch)

This branch also calls `getShippingQuote` and renders `cart`.
- Apply the same changes as 3.1: use `result.Cost`, pass `delivery_estimate`, and treat `QuoteErr` the same way (log, zero cost, no message, no line).
- Verify in `handlers.go` that no other call to `getShippingQuote` exists; the file view was cut off. Every caller must be updated.

### 3.3 Order confirmation (`placeOrderHandler`, success path)

- After `PlaceOrder` succeeds, make one best-effort call to `getDeliveryWindow`.
  - The items come from `order.GetOrder().GetItems()`, using each `OrderItem.GetItem()` (a `*pb.CartItem`).
  - The address is `order.GetOrder().GetShippingAddress()`.
  - The cart cannot be re-read, because `checkout` empties it.
  - Use the existing `ctx`, which carries `x-request-id`, with a short timeout (for example 2 s) so a slow `ship` does not hold up confirmation.
- On error or an empty result, log a warning and continue. A failure here never fails the order.
- Add the template key `"delivery_estimate"` to the data passed to `ExecuteTemplate(w, "order", …)`. Verify the exact call in the success branch, which was cut off.

### 3.4 Templates

- `templates/cart.html`: inside the `cart-summary-shipping-row` right column, after `{{ renderMoney .shipping_cost }}`, add
  `{{ if .delivery_estimate }}<div class="delivery-estimate">Estimated delivery: {{ .delivery_estimate }}</div>{{ end }}`.
  It sits inside the non-empty-cart branch, so it can never appear for an empty cart.
- `templates/order.html`: directly after the "Tracking #" row, add a row with the same `border-bottom-solid padding-y-24` classes, shown only `{{ if .delivery_estimate }}`, containing `Estimated delivery: {{ .delivery_estimate }}`.
- No stylesheet changes are required. Reuse the existing classes.

## 4. File touch list

| File | Change |
|---|---|
| `protos/demo.proto` | Add `delivery_earliest = 2` and `delivery_latest = 3` to `GetQuoteResponse` |
| `genproto/demo.pb.go` | Regenerated (do not edit by hand) |
| `genproto/demo_grpc.pb.go` | Regenerated; expected no diff |
| `rpc.go` | `shippingQuoteResult`; new `getShippingQuote` signature and behavior; new `getDeliveryWindow` |
| `handlers.go` | `formatDeliveryWindow`; update `viewCartHandler` and the `InvalidArgument` branch of `placeOrderHandler` for the new return type and `QuoteErr`; success-path best-effort window call and the `delivery_estimate` key |
| `templates/cart.html` | Delivery line under the shipping cost |
| `templates/order.html` | Delivery row next to the tracking number |
| `handlers_test.go` | New and extended tests (section 5) |

No other repo is changed. `checkout` is not touched.

## 5. Tests (`handlers_test.go`)

The cases map to AC-9 and the requirements test plan:

1. **Dates shown in the cart (AC-4, AC-9).** `cartQuoteSpy` returns `delivery_earliest="2026-12-28"` and `delivery_latest="2026-12-30"`. The rendered cart contains `Estimated delivery: Mon, Dec 28 – Wed, Dec 30` after the shipping cost.
2. **Dates shown on the confirmation (AC-5, AC-9).** The confirmation renders `Estimated delivery: …` in the same format, next to the tracking number. The `getDeliveryWindow` request is built from the order's items and address.
3. **Empty cart (AC-6, AC-9).** There is no `Estimated delivery` text, even if the spy returns dates.
4. **No dates or failed call (AC-7, AC-9).**
   - Dates empty: the page loads and has no line.
   - `GetQuote` returns an error: the cart returns 200 with no line and a zero shipping cost.
   - The same two cases apply to the confirmation.
5. **Unit test of `formatDeliveryWindow`.** Valid input gives the expected string; empty, partial or malformed input gives `""`.

Test setup changes:
- Extend `cartQuoteSpy` so the `GetQuoteResponse` can carry dates, an error, or neither. Extend `renderViewCart` or add a variant, and keep the existing `TestViewCartHandler*` tests green. Verify the current spy fields in `handlers_test.go`, which was not included.
- The confirmation tests need a checkout stub (a new `PlaceOrder` stub returning an `OrderResult` with tracking id, items and address). If driving `placeOrderHandler` end to end needs too much setup (form validation, session), test the confirmation data and template through `getDeliveryWindow` plus rendering the `order` template. The LLD decides.

## 6. Rollout

| Order | Result |
|---|---|
| `ship` first, then `ui` (recommended) | The old `ui` ignores the new fields. Lines appear once `ui` deploys. |
| `ui` first, then `ship` | `ui` receives empty dates and shows no line (AC-7). Lines appear once `ship` deploys. |

There is no feature flag, no migration and no persistent state.

## 7. Risks

- **AC-7 changes today's cart behavior.** The cart now returns 200 when `GetQuote` fails, where it used to render a 500 error page. Mitigation: only the `GetQuote` RPC failure is softened; product lookup and currency conversion failures keep the 500 path.
- **Understated total on quote failure.** The total excludes shipping when `ship` is down. This is accepted as the minimum change for AC-7 (HLD risks). It is logged at warn level, and the free-shipping message is suppressed so the page does not mislead.
- **Signature change of `getShippingQuote`.** Every caller must be updated, and the compiler will flag any missed one. `placeOrderHandler`'s error branch is known; check for others in the cut-off part of `handlers.go`.
- **Proto regeneration.** `genproto.sh` points at a path that does not exist here, and `ui`'s proto has diverged from `ship`'s. Regenerate from the local `protos/` with the pinned versions, and check the regenerated field names and numbers against `ship`.
- **Confirmation window can differ from the quote at order time.** The two calls can straddle midnight UTC, so the dates can differ by a day (HLD ADR-2, accepted).
- **Confirmation latency.** The extra `GetQuote` call adds latency to the confirmation page. The short timeout bounds it, and failures are ignored.
- **Date display.** Parsing and formatting must stay in UTC with no `time.Local` conversion, or a date could shift by a day. The unit test in section 5 covers this.
- **Out of scope:** holidays, delivery speeds, per-country estimates, any date calculation in `ui`, and changes to `checkout`.

## 8. Items to verify during implementation

- All callers of `getShippingQuote` in `handlers.go`.
- The success branch of `placeOrderHandler`: the `ExecuteTemplate(w, "order", …)` data map and where the order result is used.
- The `cartQuoteSpy` and `renderViewCart` definitions in `handlers_test.go`.
- The regenerated accessor names in `genproto/demo.pb.go`.
- The test command (the repo context is empty).
