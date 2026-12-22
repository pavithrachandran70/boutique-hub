# Story 01-ship: Shipping service returns an estimated delivery window in `GetQuote`

**Repo:** `ship` (Go, gRPC/protobuf). Base branch: `main`.
**ACs covered:** AC-1, AC-2, AC-3, AC-8 (see Acceptance Criteria).
**Companion story:** `02-ui` consumes the new fields. This story lands first.

## Context

Shoppers see the shipping cost but not when the order will arrive. The shipping service decides the delivery window, so `GetQuote` must return it next to `cost_usd`. This story adds the contract fields and the calculation. The `ui` only displays the result.

## Acceptance Criteria

1. Given a caller requests a shipping quote through `GetQuote`, when the shipping service responds, then `GetQuoteResponse` contains `delivery_earliest` (field 2) and `delivery_latest` (field 3), each a date string in `YYYY-MM-DD` format (UTC), and callers that read only `cost_usd` keep working unchanged. (AC-1)
2. Given an order with 10 items or fewer placed on a given date in UTC, when the shipping service calculates the window, then `delivery_earliest` is 3 business days after the order date and `delivery_latest` is 5 business days after it. Business days are Monday to Friday and weekends are skipped. (AC-2)
3. Given an order with more than 10 items in total, when the shipping service calculates the window, then 2 business days are added to both `delivery_earliest` and `delivery_latest`. (AC-3)
4. Given the shipping service's unit test suite, when the tests run, then they cover a weekday order, an order placed on Friday, an order placed on Saturday, and an order with more than 10 items. (AC-8)

Clarifications (of the ACs above, not new criteria):
- "Items in total" means the sum of item quantities, not the number of distinct products. Exactly 10 items adds no extra days.
- The order date is the current UTC calendar date. The time of day does not change the result.
- Counting rule: "N business days after D" steps forward one calendar day at a time from D and counts only Monday to Friday until N days are counted. D itself is never counted. Orders on Friday, Saturday and Sunday therefore all start counting from the next Monday. Public holidays are ignored.
- Expected values used by the tests:

  | Order date (UTC) | Items | Earliest | Latest |
  |---|---|---|---|
  | Wed 2026-12-23 | 1 | 2026-12-28 | 2026-12-30 |
  | Fri 2026-12-25 | 1 | 2026-12-30 | 2027-01-01 |
  | Sat 2026-12-26 | 1 | 2026-12-30 | 2027-01-01 |
  | Wed 2026-12-23 | 10 | 2026-12-28 | 2026-12-30 |
  | Wed 2026-12-23 | 11 | 2026-12-30 | 2027-01-01 |

## Dependencies

None.

## File plan

All paths exist in `repo-tree/ship`, except `delivery.go`, which is new. `repo-context/ship.md` gives no test or lint command. Use `go test ./...` and `go vet ./...`, and verify against the CI configuration.

### `protos/demo.proto`

Only the `GetQuoteResponse` message changes. No other message or service changes. The current message has `Money cost_usd = 1;`.

#### Message: `GetQuoteResponse`

Keep `cost_usd = 1` and add the two fields below with their comments. Only those lines are added; nothing else in the file changes.

```proto
message GetQuoteResponse {
    Money cost_usd = 1;
    string delivery_earliest = 2;  // YYYY-MM-DD, UTC; empty = no window
    string delivery_latest = 3;    // YYYY-MM-DD, UTC; empty = no window
}
```

### `genproto/demo.pb.go`

Generated file, so do not hand-edit it. Regenerate it after the proto edit.

- Use the tool versions in the file header: `protoc-gen-go v1.34.2`, `protoc v6.31.1`.
- `genproto.sh` sets `protodir=../../protos`, a monorepo path. Verify whether it resolves.
- If it does not, run the same command with `--proto_path=./protos` and the file argument `./protos/demo.proto`. Keep `--go_out=./genproto --go_opt=paths=source_relative --go-grpc_out=./genproto --go-grpc_opt=paths=source_relative`.
- Review the diff. Only the `GetQuoteResponse` struct, its raw descriptor bytes and its accessors should change.

#### Function: `GetDeliveryEarliest` (generated)

New accessor `func (x *GetQuoteResponse) GetDeliveryEarliest() string`, nil-safe. The struct gains the field `DeliveryEarliest string` with protobuf tag number 2. Verify the generated name.

#### Function: `GetDeliveryLatest` (generated)

New accessor `func (x *GetQuoteResponse) GetDeliveryLatest() string`, nil-safe. The struct gains the field `DeliveryLatest string` with protobuf tag number 3. Verify the generated name.

### `genproto/demo_grpc.pb.go`

Regenerate it together with the file above. No service or method changed, so expect no diff. Commit it only if the diff is non-empty.

### `delivery.go` (new, `package main`)

It uses only the standard `time` package. No `go.mod` change is needed.

#### Constants

- `deliveryDateLayout = "2006-01-02"`, the response date format.
- `largeOrderThreshold = 10`, the "more than 10 items" boundary.
- Offsets: earliest 3 and latest 5 business days. Large orders add `largeOrderExtraDays = 2` to each.

#### Function: `nowUTC`

`var nowUTC = func() time.Time { return time.Now().UTC() }`

This is the clock seam. Production code calls `nowUTC()`. Tests replace it and restore it in `t.Cleanup`.

#### Function: `DeliveryWindow`

`func DeliveryWindow(orderDate time.Time, itemCount int) (earliest, latest time.Time)`

Pure function. Steps:
1. Reduce `orderDate` to its UTC calendar date: `time.Date(y, m, d, 0, 0, 0, 0, time.UTC)` built from `orderDate.UTC()`.
2. Set `earliestDays = 3` and `latestDays = 5`.
3. If `itemCount > largeOrderThreshold`, add `largeOrderExtraDays` to both.
4. Return `addBusinessDays(date, earliestDays)` and `addBusinessDays(date, latestDays)`.

An `itemCount` of 0 or less takes the default offsets.

#### Function: `addBusinessDays`

`func addBusinessDays(d time.Time, n int) time.Time`

```go
for n > 0 {
    d = d.AddDate(0, 0, 1)
    if wd := d.Weekday(); wd != time.Saturday && wd != time.Sunday {
        n--
    }
}
return d
```

- The starting day is never counted.
- Only Saturday and Sunday are skipped.
- `n <= 0` returns `d` unchanged, though `DeliveryWindow` never passes that.
- `d` is already UTC, so `AddDate` keeps UTC calendar days.

### `main.go`

#### Function: `GetQuote`

On `server`: `func (s *server) GetQuote(ctx context.Context, in *pb.GetQuoteRequest) (*pb.GetQuoteResponse, error)`. The signature does not change.

- Leave the request-ID logging and the cost logic untouched. The cost logic is everything from `var quote Quote` through the closing brace of the `if in.Subtotal == nil ...` chain.
- Do not reuse the `count := 0` loop inside the subtotal-fallback branch. It only runs when the subtotal is missing or zero.
- After the comment `// 2. Generate a response.` and before `return &pb.GetQuoteResponse{`, insert:

```go
	// Delivery window: total units across all items, independent of the cost logic.
	unitCount := 0
	for _, item := range in.Items {
		unitCount += int(item.GetQuantity())
	}
	earliest, latest := DeliveryWindow(nowUTC(), unitCount)
```

- In the returned literal, keep the existing `CostUsd: &pb.Money{...},` exactly as it is. Add these two lines after it:

```go
		DeliveryEarliest: earliest.Format(deliveryDateLayout),
		DeliveryLatest:   latest.Format(deliveryDateLayout),
```

- Both fields are always set together.
- Replace the doc comment `// GetQuote produces a shipping quote (cost) in USD.` with a comment that says it produces a shipping quote (cost in USD) and an estimated delivery window (UTC dates, `YYYY-MM-DD`).
- `ShipOrder`, `Check`, `Watch`, `main()`, `initStats`, `initTracing` and `initProfiling` are not changed.

### `shippingservice_test.go`

Add the 6 tests listed and written out under `## Tests`. Existing tests must keep passing unmodified. Verify the file's existing imports (`context`, `testing`, the `pb` alias) and how existing tests construct `server`. Add `time` to the imports if it is missing. The new test names do not clash with existing ones such as `TestGetQuote` and `TestGetQuoteEmptyCart`.

### Not touched

`quote.go`, `tracker.go`, `Dockerfile`, `go.mod`, `genproto.sh` (do not edit it; only adjust the command you run), and everything in `checkout` and `ui`.

## API changes

- **gRPC `ShippingService.GetQuote`:**
  - The request `GetQuoteRequest` is unchanged.
  - The response `GetQuoteResponse` keeps `cost_usd = 1` and gains `string delivery_earliest = 2` and `string delivery_latest = 3`.
  - Both are `YYYY-MM-DD` in UTC. Both are always set together by this service. An empty string means "no window" to readers.
  - No new errors are raised.
- **Go (package `main`), new:**
  - `DeliveryWindow(orderDate time.Time, itemCount int) (earliest, latest time.Time)`.
  - `addBusinessDays(d time.Time, n int) time.Time` (unexported).
  - `nowUTC` clock variable.
- **Unchanged:** `ShipOrder`, `ShipOrderRequest` and `ShipOrderResponse`.
- **Compatibility:**
  - Readers that use only `cost_usd`, including `checkout`, are unaffected on the wire because the fields are additive.
  - A newer `ui` that talks to an older `ship` sees empty strings. That fallback is owned by story `02-ui`.

## Data model changes

The only change is the two new string fields on `GetQuoteResponse`, described under API changes. There is no stored data, no file format change and no migration. `GetQuoteRequest` has no new field: the order date comes from the server's UTC clock.

## Algorithm notes

1. Date: `nowUTC()` gives the UTC instant. `DeliveryWindow` keeps only the calendar date, so 23:30 UTC on Wed 2026-12-23 counts as Wed 2026-12-23.
2. Item count: the sum of `GetQuantity()` over `in.Items` as `int`. It is units, not distinct products, and `GetQuantity()` is nil-safe for nil items.
3. Offsets: 3 and 5 business days. If the count is greater than 10, they become 5 and 7. 10 is not "more than 10".
4. Counting follows the rule in the Clarifications. Worked example, Fri 2026-12-25 with 1 item:
   - Earliest: Mon 28, Tue 29, Wed 30, so 2026-12-30.
   - Latest: Thu 31, Fri Jan 1, so 2027-01-01.
5. The cost computation is untouched. A request with a non-zero subtotal still skips the fallback quantity loop, and the window uses its own sum.

## Tests

6 tests in `shippingservice_test.go`, matching the breakdown Verification Approach count. Each test maps to the story ACs as follows:

| # | Test | Story AC (requirements AC) |
|---|---|---|
| 1 | `TestDeliveryWindowWeekdayOrder` | 2 (AC-2), 4 (AC-8) |
| 2 | `TestDeliveryWindowFridayOrder` | 2 (AC-2), 4 (AC-8) |
| 3 | `TestDeliveryWindowSaturdayOrder` | 2 (AC-2), 4 (AC-8) |
| 4 | `TestDeliveryWindowMoreThanTenItems` | 3 (AC-3), 4 (AC-8) |
| 5 | `TestDeliveryWindowExactlyTenItems` (boundary: 10 adds nothing, 11 adds 2 in test 4) | 3 (AC-3) |
| 6 | `TestGetQuoteReturnsDeliveryWindow` (RPC level: `cost_usd` kept, both dates in `YYYY-MM-DD`, item count is the sum of quantities) | 1 (AC-1), 3 (AC-3 at RPC level) |

Adjust the imports to the file's existing ones. `quote.go` is not shown, so verify that `CreateQuoteFromFloat(8.99)` gives 8 dollars and 99 cents, which makes the expected `Units` 8 and `Nanos` 990000000 (the same value the existing quote tests expect). Fix the clock by replacing `nowUTC` and restoring it with `t.Cleanup`.

```go
func utcDate(y int, m time.Month, d int) time.Time {
	return time.Date(y, m, d, 0, 0, 0, 0, time.UTC)
}

func requireWindow(t *testing.T, orderDate time.Time, items int, wantEarliest, wantLatest string) {
	t.Helper()
	earliest, latest := DeliveryWindow(orderDate, items)
	if got := earliest.Format(deliveryDateLayout); got != wantEarliest {
		t.Errorf("earliest = %s, want %s", got, wantEarliest)
	}
	if got := latest.Format(deliveryDateLayout); got != wantLatest {
		t.Errorf("latest = %s, want %s", got, wantLatest)
	}
}

// AC-2, AC-8: weekday order (Wed 2026-12-23).
func TestDeliveryWindowWeekdayOrder(t *testing.T) {
	requireWindow(t, utcDate(2026, time.December, 23), 1, "2026-12-28", "2026-12-30")
}

// AC-2, AC-8: order placed on Friday (2026-12-25).
func TestDeliveryWindowFridayOrder(t *testing.T) {
	requireWindow(t, utcDate(2026, time.December, 25), 1, "2026-12-30", "2027-01-01")
}

// AC-2, AC-8: order placed on Saturday (2026-12-26).
func TestDeliveryWindowSaturdayOrder(t *testing.T) {
	requireWindow(t, utcDate(2026, time.December, 26), 1, "2026-12-30", "2027-01-01")
}

// AC-3, AC-8: more than 10 items adds 2 business days to both dates.
func TestDeliveryWindowMoreThanTenItems(t *testing.T) {
	requireWindow(t, utcDate(2026, time.December, 23), 11, "2026-12-30", "2027-01-01")
}

// AC-3 boundary: exactly 10 items adds nothing (same as the 1-item weekday case).
func TestDeliveryWindowExactlyTenItems(t *testing.T) {
	requireWindow(t, utcDate(2026, time.December, 23), 10, "2026-12-28", "2026-12-30")
}

// AC-1 (and AC-3 at RPC level): cost_usd kept, both dates set in YYYY-MM-DD,
// item count is the sum of quantities (6 + 5 = 11) even though the subtotal is non-zero.
func TestGetQuoteReturnsDeliveryWindow(t *testing.T) {
	orig := nowUTC
	nowUTC = func() time.Time { return time.Date(2026, time.December, 23, 23, 30, 0, 0, time.UTC) }
	t.Cleanup(func() { nowUTC = orig })

	s := &server{}
	resp, err := s.GetQuote(context.Background(), &pb.GetQuoteRequest{
		Items: []*pb.CartItem{
			{ProductId: "A", Quantity: 6},
			{ProductId: "B", Quantity: 5},
		},
		Subtotal: &pb.Money{CurrencyCode: "USD", Units: 50},
	})
	if err != nil {
		t.Fatalf("GetQuote returned error: %v", err)
	}

	cost := resp.GetCostUsd()
	if cost.GetCurrencyCode() != "USD" || cost.GetUnits() != 8 || cost.GetNanos() != 990000000 {
		t.Errorf("cost_usd = %v, want USD 8.99", cost)
	}
	for name, got := range map[string]string{
		"delivery_earliest": resp.GetDeliveryEarliest(),
		"delivery_latest":   resp.GetDeliveryLatest(),
	} {
		if _, err := time.Parse(deliveryDateLayout, got); err != nil {
			t.Errorf("%s = %q, not YYYY-MM-DD: %v", name, got, err)
		}
	}
	if got := resp.GetDeliveryEarliest(); got != "2026-12-30" {
		t.Errorf("delivery_earliest = %s, want 2026-12-30", got)
	}
	if got := resp.GetDeliveryLatest(); got != "2027-01-01" {
		t.Errorf("delivery_latest = %s, want 2027-01-01", got)
	}
}
```

Run `go test ./...` and `go vet ./...` in `ship`. Existing tests must pass without edits.

## Out of scope

- Showing the window in the cart or on the order confirmation page (story `02-ui`).
- Public holidays, delivery speeds (express, overnight) and per-country estimates.
- Any change to the shipping cost rules, `ShipOrder`, `quote.go`, `tracker.go`, or the `checkout` and `ui` repos.

## Risks and checks

- **Item count source:** the window sum is separate from the cost branch (see `Function: GetQuote`). Test 6 sends a non-zero subtotal to prove it.
- **Generated file drift:** pin the tool versions, review the `demo.pb.go` diff, and confirm the accessor names `GetDeliveryEarliest` and `GetDeliveryLatest`.
- **Proto copies:** `ui` must use exactly `delivery_earliest = 2` and `delivery_latest = 3`.
- **`genproto.sh` path:** `../../protos` may not resolve in this standalone repo, so use `./protos` if needed.
- **Clock:** only `nowUTC` reads the system time, so no test depends on the real clock.
