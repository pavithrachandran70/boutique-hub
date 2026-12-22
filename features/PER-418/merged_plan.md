# Merged plan — PER-418

Execution order (2 ticket(s)):

1. `PER-418-ship`
2. `PER-418-ui`

Specs (2): `specs/PER-418-ship.md`, `specs/PER-418-ui.md`

---

## Spec `specs/PER-418-ship.md`

# PER-418-ship: Shipping service returns an estimated delivery window in GetQuote

- Repo: `ship`
- Base branch: `main`
- ACs covered: AC-1, AC-2, AC-3, AC-8 (requirements for PER-418)
- Companion ticket: `PER-418-ui`, which consumes the new fields. `ship` lands first.

## 1. Stack (from the repo as it exists)

`repo-context/ship.md` gives no stack description, so this is read from the tree and code:

- Go service (`go.mod`, `main.go`, `quote.go`, `tracker.go`).
- gRPC with protobuf. The contract lives in `protos/demo.proto` and the generated code in `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go`, regenerated with `genproto.sh` (`protoc`, `protoc-gen-go`, `protoc-gen-go-grpc`).
- Logging uses `logrus`. Tests are plain Go tests in `shippingservice_test.go`.
- The repo-context test and lint commands are empty. Use `go test ./...` and `go vet ./...` and verify against the CI config.
- No new dependencies are needed. Date arithmetic uses the standard `time` package.

## 2. Contract

### 2.1 Proto change (`protos/demo.proto`)

Only `GetQuoteResponse` changes. Today it has `Money cost_usd = 1;`. Add two fields:

| Field | Number | Type | Meaning |
|---|---|---|---|
| `cost_usd` | 1 | `Money` | Unchanged |
| `delivery_earliest` | 2 | `string` | Earliest delivery date, `YYYY-MM-DD`, UTC |
| `delivery_latest` | 3 | `string` | Latest delivery date, `YYYY-MM-DD`, UTC |

Add a short comment on each new field stating the format and that empty means "no window".

`GetQuoteRequest`, `ShipOrderRequest`, `ShipOrderResponse` and the service definition are not changed.

Generated accessors are expected to be `GetDeliveryEarliest()` and `GetDeliveryLatest()`, with struct fields `DeliveryEarliest` and `DeliveryLatest`. Verify in the regenerated `genproto/demo.pb.go`.

### 2.2 Backward compatibility (AC-1)

- The fields are additive with new numbers, so readers of only `cost_usd` (including `checkout`, which keeps its old proto copy) are unaffected on the wire.
- `server.GetQuote` always sets both dates together. It never returns one without the other.
- A newer `ui` talking to an older `ship` gets empty strings and omits the delivery line. That behavior is owned by `PER-418-ui`.

### 2.3 Where the window is computed and how the confirmation page gets it

- **Computed here, in `ship`**, from the server's UTC clock and the total item quantity. The request carries no date, and `ui` never calculates dates.
- **Confirmation page:** `checkout`'s `PlaceOrder` does not carry the window and is **not changed** (HLD ADR-2). `ui` makes a best-effort `GetQuote` call after the order succeeds. From `ship`'s side nothing extra is needed: `GetQuote` is stateless and takes the order's items and address like any other quote request.
- `ShipOrder` is **not** changed. It must not return or require the window.

## 3. Behavior

### 3.1 Inputs

- **Order date:** `time.Now().UTC()` at the time `GetQuote` is handled, reduced to its calendar date. It is read through a package-level clock function so tests can fix it (see 4.1).
- **Item count:** the sum of `item.GetQuantity()` over `in.Items`. This is units, not distinct products. It is computed **independently** of the cost logic.
  - Today `server.GetQuote` sums quantities only inside the `Subtotal == nil or zero` fallback branch. `ui` always sends a `Subtotal`, so that loop is usually skipped.
  - Do not reuse or move that loop, and do not change how the cost is computed. Add a separate sum for the window.
  - Use `GetQuantity()` so a nil item does not panic.

### 3.2 Counting rule

"N business days after date D" means stepping forward one calendar day at a time from D, counting only Monday to Friday, until N days have been counted. The Nth counted day is the result. D itself is never counted, whether or not it is a weekday. Public holidays are ignored.

| Total items | Earliest | Latest |
|---|---|---|
| 10 or fewer (including 0 and exactly 10) | +3 business days | +5 business days |
| More than 10 (11 and up) | +5 business days | +7 business days |

### 3.3 Expected values (used by the tests)

| Order date (UTC) | Items | Earliest | Latest |
|---|---|---|---|
| Wed 2026-12-23 | 1 | 2026-12-28 | 2026-12-30 |
| Fri 2026-12-25 | 1 | 2026-12-30 | 2027-01-01 |
| Sat 2026-12-26 | 1 | 2026-12-30 | 2027-01-01 |
| Wed 2026-12-23 | 10 | 2026-12-28 | 2026-12-30 |
| Wed 2026-12-23 | 11 | 2026-12-30 | 2027-01-01 |

Fri, Sat and Sun orders give the same result because counting starts from the next Monday.

### 3.4 Output format

Each date is formatted with the Go layout `"2006-01-02"` on a UTC time.

## 4. Code design

### 4.1 New file `delivery.go` (package `main`)

- `var nowUTC = func() time.Time { return time.Now().UTC() }`: the clock seam. Tests replace it and restore it afterwards.
- `func DeliveryWindow(orderDate time.Time, itemCount int) (earliest, latest time.Time)`:
  - A pure function. It converts `orderDate` to UTC, then picks offsets (3 and 5, or 5 and 7 when `itemCount > 10`).
  - It calls `addBusinessDays` for each.
- `func addBusinessDays(d time.Time, n int) time.Time`: the step-and-count loop from 3.2. It skips `time.Saturday` and `time.Sunday`.
- Define a constant for the date layout, `"2006-01-02"`, and a constant for the large-order threshold (10). Keep naming consistent with the style in `quote.go`.

### 4.2 Change in `main.go` (`server.GetQuote`)

- Leave everything up to the comment `// 2. Generate a response.` as is. That is the cost logic: the `var quote Quote` and `if in.Subtotal == nil ...` chain.
- Before the `return`, add a sum of `item.GetQuantity()` over `in.Items`, then call `DeliveryWindow(nowUTC(), count)`.
- In the returned `&pb.GetQuoteResponse{ ... }`, keep the existing `CostUsd:` literal unchanged and add `DeliveryEarliest:` and `DeliveryLatest:`, each the matching returned date formatted with the layout from 4.1.
- Update the doc comment on `GetQuote` ("produces a shipping quote (cost) in USD") to mention the delivery window.
- `ShipOrder`, `Check`, `Watch` and `main()` are not changed.

### 4.3 Proto regeneration

- Edit `protos/demo.proto`, then regenerate `genproto/demo.pb.go`. Do not hand-edit the generated file.
- `genproto/demo_grpc.pb.go` should be unchanged, since the service and method signatures do not change. Check the diff.
- `genproto.sh` reads `protodir=../../protos`, which comes from the monorepo layout. In this standalone repo the proto is at `protos/demo.proto`. Verify the path, and if it does not resolve, run `protoc` with `--proto_path=./protos`. Keep the same `--go_opt=paths=source_relative` and `--go-grpc_opt=paths=source_relative` options and the same `protoc-gen-go` and `protoc-gen-go-grpc` versions as the file headers (`v1.34.2` and `v1.5.1`) to avoid unrelated diff noise.
- Verify the import alias path in `main.go` (`.../src/shippingservice/genproto`) still resolves against `go.mod`.

## 5. File touch list

| File | Change |
|---|---|
| `protos/demo.proto` | Modify: add fields 2 and 3 to `GetQuoteResponse` |
| `genproto/demo.pb.go` | Regenerate |
| `genproto/demo_grpc.pb.go` | Regenerate; expect no diff |
| `delivery.go` | New: `nowUTC`, `DeliveryWindow`, `addBusinessDays`, constants |
| `main.go` | Modify: `server.GetQuote` response and doc comment |
| `shippingservice_test.go` | Modify: add the tests in section 6 |

Not touched: `quote.go`, `tracker.go`, `Dockerfile`, `go.mod` (unless regeneration needs a `google.golang.org/protobuf` bump; verify), and any file in `checkout` or `ui`.

## 6. Tests (6 in total, in `shippingservice_test.go`)

Existing tests (`TestGetQuote`, `TestGetQuoteEmptyCart`, the `TestGetQuoteWithSubtotal*` tests) must keep passing unmodified. Verify in the file how they build the server and requests, and follow that style. Use the expected values from 3.3 and fix the clock by replacing `nowUTC` and restoring it with `t.Cleanup`.

| # | Test (suggested name) | Verifies |
|---|---|---|
| 1 | `TestDeliveryWindowWeekdayOrder`: Wed 2026-12-23, 1 item, expects 2026-12-28 and 2026-12-30 | AC-2, AC-8 |
| 2 | `TestDeliveryWindowFridayOrder`: Fri 2026-12-25, 1 item, expects 2026-12-30 and 2027-01-01 | AC-2, AC-8 |
| 3 | `TestDeliveryWindowSaturdayOrder`: Sat 2026-12-26, 1 item, expects 2026-12-30 and 2027-01-01 | AC-2, AC-8 |
| 4 | `TestDeliveryWindowMoreThanTenItems`: Wed 2026-12-23, 11 items (quantities summed, e.g. two lines of 6 and 5), expects 2026-12-30 and 2027-01-01 | AC-3, AC-8 |
| 5 | `TestDeliveryWindowExactlyTenItems`: Wed 2026-12-23, 10 items, expects the same dates as test 1 | AC-3 (boundary clarification) |
| 6 | `TestGetQuoteReturnsDeliveryWindow`: calls `server.GetQuote` with the clock fixed. It checks that `CostUsd` is still returned as before, that both date fields are set, and that they match `YYYY-MM-DD` and the expected dates | AC-1 |

Tests 1 to 5 call `DeliveryWindow` directly. Test 4 should also go through `server.GetQuote`, or be covered by test 6 with a multi-line request, so that "items in total means quantities" is verified at the RPC level. Keep the total at 6 tests: use a case table or a second request inside test 6 rather than adding more test functions.

## 7. Rollout and deploy order

| Order | Result |
|---|---|
| `ship` first, then `ui` (recommended) | The old `ui` ignores fields 2 and 3 and nothing changes for shoppers. Once the new `ui` deploys, the delivery lines appear. |
| `ui` first, then `ship` | The new `ui` gets empty date strings and omits the line (AC-7 behavior, owned by `PER-418-ui`). Lines appear when `ship` deploys. |
| `checkout` at any version | No dependency. It ignores the new fields and needs no redeploy. |

There is no feature flag, no data migration and no persistent state. Rolling back `ship` returns empty dates, which `ui` already handles.

## 8. Risks and things to verify

| Risk | Mitigation |
|---|---|
| Item count taken from the cost branch, which only runs when the subtotal is missing or zero | Compute the window count separately from all of `in.Items` (3.1) and test it through `GetQuote` (test 4 or 6) |
| Nil entry in `in.Items` | Use `GetQuantity()`, which is nil-safe |
| Regenerated `demo.pb.go` differs from the old file beyond the two fields (tool version drift, a different proto copy) | Pin tool versions to the file headers and review the diff. Only `GetQuoteResponse`, its raw descriptor bytes and its accessors should change |
| The `genproto.sh` proto path (`../../protos`) does not exist in this standalone repo | Verify and adjust the `protoc` path (4.3) |
| Proto copies drift between `ship` and `ui` (names or numbers) | Use exactly `delivery_earliest = 2` and `delivery_latest = 3` in both repos |
| Midnight UTC race between the cart quote and the confirmation quote | Accepted in HLD ADR-2. The window is computed per call |
| Holidays are ignored, so estimates can land on public holidays | Out of scope per the ticket |
| Tests that depend on the real clock are flaky | All window tests fix `nowUTC` or call `DeliveryWindow` directly |

## 9. Out of scope

- Public holidays.
- Delivery speeds (express, overnight).
- Per-country estimates.
- Any change to the shipping cost rules.
- Any change to `ShipOrder`, `checkout` or `ui`.

## Spec `specs/PER-418-ui.md`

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

---

# Story summaries

- `01-ship`: Story 01-ship: Shipping service returns an estimated delivery window in `GetQuote`
- `02-ui`: Story 02-ui: Cart and order confirmation show the estimated delivery window

---

## Why this order

Follow breakdown.md dependencies; tickets listed above match scrum→Linear story order.
