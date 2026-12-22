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
