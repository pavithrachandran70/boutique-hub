# Story 01-checkout: Checkout service accepts a promo code, discounts the item subtotal, charges the discounted total and returns the discount

**Repo:** `checkout` (Go, gRPC, protobuf; package `main` at the repo root)

## Overview

Checkout owns the valid code list and the discount calculation, so the shopper cannot change the price from the browser. This story adds the following to `checkout`:

- an optional `promo_code` on `PlaceOrderRequest`;
- a code list held in `checkoutService` (default `WELCOME10`=10, `HOLIDAY25`=25, overridable by env `PROMO_CODES`);
- a discount on the item subtotal only, in the shopper's currency;
- a charge to `payment` equal to the discounted total;
- `promo_code`, `discount` and `promo_code_not_recognized` on `OrderResult`.

`OrderResult` is the object already passed to `sendOrderConfirmation`, so `email` receives the new fields with no change to `SendOrderConfirmationRequest`.

The `ui` and `email` stories (02 and 03) copy the field names, types and numbers defined here. Story 01 is the provider and wins any disagreement.

## Acceptance criteria

1. Given the checkout service is configured with `WELCOME10` (10% off) and `HOLIDAY25` (25% off), when an order is placed with one of them, then that percentage is taken off the item subtotal. The code list and percentages are held in the checkout service. (AC-2)
2. Given an order is placed with a valid code in lower case, for example `welcome10`, then the code is accepted and the same discount applies as for `WELCOME10`. (AC-3)
3. Given an order with a valid code, shipping cost and gift wrapping, then the discount is the code's percentage of the item subtotal only, calculated in the shopper's currency. Shipping and gift wrapping are not discounted. (AC-4)
4. Given an order with an unknown code or no code, then the order is placed successfully with no discount, and the checkout does not fail because of the code. When a code was entered but not applied, the order result says so, so the confirmation page can show the message. (AC-5, contract part of AC-6)
5. Given an order placed with a valid code, then the amount charged to the payment service is the discounted total. (AC-8)
6. Given the order request now carries the promo code and the order result returns the discount applied (with the applied code), then an order request without a promo code behaves exactly as today: no discount, and the same total charged. (AC-10, checkout slice)
7. The checkout tests cover a valid code, a lower-case code, an unknown code, no code, and that shipping is never discounted. (AC-11, checkout slice)

**Clarifications** (they explain the ACs above and are not new ACs):

- A recognized code always sets `PromoCode` and `Discount`, even when a tiny subtotal rounds the discount to 0.00.
- A whitespace-only code counts as no code: no discount and the flag stays false.
- An unknown code never returns an error.

## File plan

The paths below exist in `repo-tree/checkout`, except `promo.go`, which is new. No change to `money/money.go`, `go.mod`, `go.sum`, `Dockerfile` or `README.md`.

### `protos/demo.proto`

Additive changes only. Do not renumber or edit existing fields.

- `message PlaceOrderRequest`: after `bool gift_wrap = 7;` add `string promo_code = 8;  // as typed by the shopper; empty means no code`.
- `message OrderResult`: after `Money gift_wrap_fee = 6;` add:
  - `string promo_code = 7;  // canonical upper-case code that was applied; empty when none`
  - `Money discount = 8;  // taken off the item subtotal, shopper's currency; unset when none applied`
  - `bool promo_code_not_recognized = 9;  // true only when a non-blank code was submitted and not applied`
- `SendOrderConfirmationRequest` is unchanged. It already has `OrderResult order = 2`.

### `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go`

Regenerate with `genproto.sh` (verify the script in `genproto.sh`). Do not hand-edit. Keep the generator versions in the existing file headers (protoc-gen-go v1.34.2, protoc-gen-go-grpc v1.5.1, protoc v6.31.1) so the diff stays small. `demo_grpc.pb.go` is expected to be unchanged or nearly unchanged.

New generated members:

- on `PlaceOrderRequest`: field `PromoCode string` and `GetPromoCode()`;
- on `OrderResult`: fields `PromoCode string`, `Discount *Money` and `PromoCodeNotRecognized bool`, with `GetPromoCode()`, `GetDiscount()` and `GetPromoCodeNotRecognized()`.

### `promo.go` (new, `package main`)

Imports: `fmt`, `strconv`, `strings`, and `pb` (same import path as in `main.go`).

#### Function: `defaultPromoCodes`

`func defaultPromoCodes() map[string]int32` returns a new map each call, exactly `{"WELCOME10": 10, "HOLIDAY25": 25}`.

#### Function: `parsePromoCodes`

`func parsePromoCodes(raw string) (map[string]int32, error)`

- Called only with a non-empty string.
- Split `raw` on `,`. For each entry, apply `strings.TrimSpace`.
- Return an error when:
  - the entry is empty (this includes a trailing comma or `,,`);
  - there is no `=` (use `strings.SplitN(entry, "=", 2)`);
  - the code is empty after trim;
  - the percent is not an integer (`strconv.ParseInt(strings.TrimSpace(v), 10, 32)` fails, which includes `10.5`);
  - the percent is outside 1–100;
  - the upper-cased code is already in the result.
- Store `strings.ToUpper(code)` → `int32(percent)`.
- Error messages include the offending entry, for example `fmt.Errorf("promo code entry %q: ...", entry)`.

#### Function: `resolvePromo`

`func (cs *checkoutService) resolvePromo(raw string) (code string, percent int32, notRecognized bool)`

```go
c := strings.ToUpper(strings.TrimSpace(raw))
if c == "" {
    return "", 0, false
}
if pct, ok := cs.promoCodes[c]; ok {
    return c, pct, false
}
return "", 0, true
```

Reading a nil map is safe and gives "not found".

#### Function: `computeDiscount`

`func computeDiscount(subtotal pb.Money, percent int32) pb.Money`

Add two package constants:

```go
const (
    nanosPerUnit = 1_000_000_000
    centNanos    = 10_000_000 // 0.01 of the currency
)
```

Body:

```go
n := subtotal.GetUnits()*nanosPerUnit + int64(subtotal.GetNanos())
cents := (n*int64(percent) + 50*centNanos) / (100 * centNanos)
d := cents * centNanos
return pb.Money{
    CurrencyCode: subtotal.GetCurrencyCode(),
    Units:        d / nanosPerUnit,
    Nanos:        int32(d % nanosPerUnit),
}
```

- Assumes a non-negative subtotal.
- `int64` is safe up to about 9.2e7 whole units at 100%. Percents are at most 100, and the configured codes are 10 and 25.
- The result has non-negative units and nanos, with nanos below 1e9, so `money.IsValid` holds.
- Verify in `main.go` and `main_test.go` that `nanosPerUnit` and `centNanos` do not clash with existing identifiers. Today `main.go` has only `listenPort` and `usdCurrency`, and `main_test.go` has `sampleRequestID`.

### `main.go`

#### Type: `checkoutService`

Add `promoCodes map[string]int32` to the struct, after `paymentSvcConn`. Today `checkoutService` is built in two places:

- `new(checkoutService)` in `main()`, which now sets `promoCodes` (below);
- the test fixture in `main_test.go`, which sets it too (see that file).

#### Function: `main`

After the last `mustConnGRPC(...)` call and before `log.Infof("service config: %+v", svc)`, add:

```go
svc.promoCodes = defaultPromoCodes()
if v := os.Getenv("PROMO_CODES"); v != "" {
    codes, err := parsePromoCodes(v)
    if err != nil {
        panic(errors.Wrap(err, "invalid PROMO_CODES"))
    }
    svc.promoCodes = codes
}
```

- `errors` is already `github.com/pkg/errors` in this file.
- A bad value stops the service at startup, in the style of `mustMapEnv`.
- An unset `PROMO_CODES` uses the default, so no deployment change is needed.

#### Function: `PlaceOrder`

Four edits, in order. Existing lines stay as they are unless a replacement is stated.

1. **Resolve the code.** After the `for _, item := range prep.cartItems { ... }` loop that returns `codes.InvalidArgument` ("Order contains item with quantity over 10"), add:
   ```go
   promoCode, promoPercent, promoNotRecognized := cs.resolvePromo(req.GetPromoCode())
   ```
2. **Track the item subtotal in the shopper's currency.**
   - Just before `for _, it := range prep.orderItems {`, add `itemsSubtotal := pb.Money{CurrencyCode: req.UserCurrency}`.
   - Inside that loop, immediately after the `total = money.Must(money.Sum(total, multPrice))` line, add `itemsSubtotal = money.Must(money.Sum(itemsSubtotal, multPrice))`.
   - Leave the `total` line as it is. `multPrice` is `MultiplySlow(*it.Cost, quantity)`, so this sums price × quantity (units), not distinct items.
3. **Apply the discount to the charge.** After the gift-wrap `if req.GetGiftWrap() { ... } else { ... }` block and before `txID, err := cs.chargeCard(ctx, &total, req.CreditCard)`, add:
   ```go
   var discount *pb.Money
   if promoPercent > 0 {
       d := computeDiscount(itemsSubtotal, promoPercent)
       discount = &d
       total = money.Must(money.Sum(total, money.Negate(d)))
       reqLog.Infof("promo code %s applied (%d%%)", promoCode, promoPercent)
   } else if promoNotRecognized {
       reqLog.Info("promo code not recognized")
   }
   ```
   `chargeCard(ctx, &total, req.CreditCard)` is unchanged and now receives the discounted total.
4. **Return the discount.** In the `orderResult := &pb.OrderResult{ ... }` literal, after `GiftWrapFee: giftWrapFee,` add:
   ```go
   PromoCode:              promoCode,
   Discount:               discount,
   PromoCodeNotRecognized: promoNotRecognized,
   ```
   This is the same object passed to `cs.sendOrderConfirmation`, so email gets the fields.

Do not log card data, and do not log the raw typed code.

Not changed, and this is how the discount stays off shipping:

- `prepOrderItems` still returns the **USD** subtotal, which is used only for the shipping quote.
- `prepareOrderItemsAndShippingQuoteFromCart` is unchanged.
- `quoteShipping` still receives the undiscounted USD subtotal, so a code can never change the shipping cost or the free-shipping outcome.
- `prep.shippingCostLocalized` and the gift-wrap fee are added to `total` before the discount step and are not touched by it.

Callers: `PlaceOrder` is called by the `ui` service and by tests. A caller that sends no `promo_code` takes the empty-code path. The charge and the `OrderResult` are then as before, with only the new zero-valued fields added. No other function signature changes.

### `main_test.go`

Verify the current shapes of these fixtures in `main_test.go` before editing. Add the new tests described in `## Tests`; their code is given there once.

#### Function: `newCheckoutFixture`

Set `promoCodes: defaultPromoCodes()` on the fixture's `checkoutService`. Existing tests send no code, so they are unaffected.

#### Function: `(*countingPayment).Charge`

Record the last `ChargeRequest.Amount` (use the existing lock, if any). Add an accessor `lastAmount() *pb.Money`. The existing `chargeCount()` is unchanged.

#### Function: `(*countingEmail).SendOrderConfirmation`

Record the last `SendOrderConfirmationRequest.Order`. Add an accessor `lastOrder() *pb.OrderResult`.

#### Function: `(*countingShipping).GetQuote`

Record the last `GetQuoteRequest.Subtotal`. Add an accessor `lastSubtotal() *pb.Money`. The existing `counts()` is unchanged.

## API changes

gRPC contract (additive, proto3):

| Message | New field | Type | Number |
|---|---|---|---|
| `PlaceOrderRequest` | `promo_code` | `string` | 8 |
| `OrderResult` | `promo_code` | `string` | 7 |
| `OrderResult` | `discount` | `Money` | 8 |
| `OrderResult` | `promo_code_not_recognized` | `bool` | 9 |

- `CheckoutService.PlaceOrder`:
  - It adds no new error code, and an unknown code never raises an error.
  - It returns the existing errors as before.
- `SendOrderConfirmationRequest` is unchanged.

New package-internal functions in `promo.go`: `defaultPromoCodes`, `parsePromoCodes`, `(*checkoutService).resolvePromo` and `computeDiscount` (signatures above). No public function signature changes.

## Data model changes

- Proto fields as in the table above. No existing field is changed or renumbered.
- New in-memory field `checkoutService.promoCodes map[string]int32` (upper-case code → integer percent).
- Config format: env `PROMO_CODES`, comma-separated `CODE=PERCENT` pairs (for example `WELCOME10=10,HOLIDAY25=25`). Default when unset: `WELCOME10=10,HOLIDAY25=25`.
- Nothing is stored or persisted.

## Algorithm

Charge = (item subtotal − discount) + shipping + gift wrap. In `PlaceOrder`:

1. `resolvePromo` trims and upper-cases `req.PromoCode`. The result is no code, a valid code with its percent, or not recognized.
2. `total` is built as today: shipping, plus the sum of price × quantity per item. In the same loop, `itemsSubtotal` (shopper's currency) accumulates only the item part.
3. Gift wrap, if requested, is added to `total` as today. It is priced by unit count and converted to the shopper's currency. It is not part of `itemsSubtotal`.
4. If a code matched, `discount = computeDiscount(itemsSubtotal, percent)` and `total = total − discount`. Only the item part is reduced, because `itemsSubtotal` excludes shipping and gift wrap.
5. `chargeCard` gets `total`. `OrderResult` gets `PromoCode` (canonical), `Discount` (nil if none) and `PromoCodeNotRecognized`.

`computeDiscount` is integer-only:

- `n` = subtotal in nanos.
- `cents = (n × percent + half a cent) / (100 × 1 cent)`, which rounds half-up to 0.01.
- The result has the subtotal's currency code.

| Subtotal | Code | Discount |
|---|---|---|
| 100.00 USD | WELCOME10 | 10.00 |
| 100.00 USD | HOLIDAY25 | 25.00 |
| 19.99 USD | WELCOME10 | 2.00 (1.999 rounded) |
| 0.05 USD | WELCOME10 | 0.01 (0.005 rounded half-up) |

Worked example, with items 100.00, shipping 5.00, gift wrap 3.00 and `welcome10`:

- Pre-discount total: 108.00.
- Discount: 10% of 100.00 = 10.00.
- Charged: 98.00.
- Shipping stays 5.00, gift wrap stays 3.00, and the shipping quote saw the undiscounted USD subtotal.

## Tests

Nine tests in `main_test.go`, run with `go test ./...`. The count matches the breakdown Verification Approach (9). Each test maps to the acceptance criteria of this story as follows:

| # | Test | Story AC | Requirements AC |
|---|---|---|---|
| 1 | `TestComputeDiscount` | 3 (item subtotal only, shopper's currency, rounding) | AC-4 |
| 2 | `TestParsePromoCodes` | 1 (code list and percentages are configured in checkout) | AC-2 |
| 3 | `TestResolvePromo` | 2 (lower-case accepted), 4 (unknown or empty code is not an error) | AC-3, AC-5 |
| 4 | `TestPlaceOrder_PromoCode_Valid` | 1 (valid code), 5 (discounted charge) | AC-2, AC-8 |
| 5 | `TestPlaceOrder_PromoCode_LowerCase` | 2 (lower-case code) | AC-3 |
| 6 | `TestPlaceOrder_PromoCode_Unknown` | 4 (unknown code) | AC-5, AC-6 (contract part) |
| 7 | `TestPlaceOrder_PromoCode_None` | 4 and 6 (no code, backward compatibility) | AC-5, AC-10 |
| 8 | `TestPlaceOrder_PromoCode_ShippingNeverDiscounted` | 3 (shipping and gift wrap not discounted) | AC-4 |
| 9 | `TestPlaceOrder_PromoCode_NonUSD` | 3 (shopper's currency) | AC-4 |

Story AC 7 (test coverage) is met by tests 4 (valid code), 5 (lower-case code), 6 (unknown code), 7 (no code) and 8 (shipping never discounted). Test 7 is also the backward-compatibility case: an order without a code gets the same charge and `OrderResult` as before this change.

**Verify before coding.** The helper code below assumes these names, which the outline does not show:

- the fixture fields `fx.svc` (the `*checkoutService`), `fx.payment` (`*countingPayment`), `fx.email` (`*countingEmail`) and `fx.shipping` (`*countingShipping`);
- that the `countingCatalog` fake accepts product IDs `OLJCESPC7Z` and `66VCHSJNUP`;
- that `placeOrderRequest` defaults to USD (see `TestPlaceOrder_GiftWrap_NonUSD` for how a non-USD currency is set).

Expected amounts are derived from the returned `OrderResult` (relative assertions), so they do not depend on fixture prices. Imports to add where missing: `fmt`, `reflect`, and `google.golang.org/protobuf/proto`. `main_test.go` also needs the `money` package import (same path as in `main.go`).

```go
// ---- shared helpers ----

func promoItems() []*pb.CartItem {
	return []*pb.CartItem{
		{ProductId: "OLJCESPC7Z", Quantity: 3},
		{ProductId: "66VCHSJNUP", Quantity: 2},
	}
}

func placeWithPromo(t *testing.T, code string, mutate func(*pb.PlaceOrderRequest)) (*checkoutFixture, *pb.OrderResult) {
	t.Helper()
	fx := newCheckoutFixture(t, promoItems())
	req := placeOrderRequest("user-promo")
	req.PromoCode = code
	if mutate != nil {
		mutate(req)
	}
	resp, err := fx.svc.PlaceOrder(context.Background(), req)
	if err != nil {
		t.Fatalf("PlaceOrder(%q): %v", code, err)
	}
	return fx, resp.GetOrder()
}

// itemsSubtotalOf is the sum of price x quantity over the result items.
func itemsSubtotalOf(o *pb.OrderResult) pb.Money {
	sub := pb.Money{CurrencyCode: o.GetShippingCost().GetCurrencyCode()}
	for _, it := range o.GetItems() {
		sub = money.Must(money.Sum(sub, money.MultiplySlow(*it.GetCost(), uint32(it.GetItem().GetQuantity()))))
	}
	return sub
}

// preDiscountTotalOf is items + shipping + gift wrap, as charged before any promo code.
func preDiscountTotalOf(o *pb.OrderResult) pb.Money {
	total := money.Must(money.Sum(itemsSubtotalOf(o), *o.GetShippingCost()))
	if o.GetGiftWrapFee() != nil {
		total = money.Must(money.Sum(total, *o.GetGiftWrapFee()))
	}
	return total
}

func requireMoneyEqual(t *testing.T, what string, got, want pb.Money) {
	t.Helper()
	if !money.AreEquals(got, want) {
		t.Fatalf("%s = %v, want %v", what, &got, &want)
	}
}

// ---- 1 ----

func TestComputeDiscount(t *testing.T) {
	tests := []struct {
		name                       string
		cur                        string
		units                      int64
		nanos                      int32
		percent                    int32
		wantUnits                  int64
		wantNanos                  int32
	}{
		{"100.00 WELCOME10", "USD", 100, 0, 10, 10, 0},
		{"100.00 HOLIDAY25", "USD", 100, 0, 25, 25, 0},
		{"19.99 rounds to 2.00", "USD", 19, 990000000, 10, 2, 0},
		{"0.05 half-up to 0.01", "USD", 0, 50000000, 10, 0, 10000000},
		{"zero subtotal", "USD", 0, 0, 10, 0, 0},
		{"currency carried through", "EUR", 50, 0, 25, 12, 500000000},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			got := computeDiscount(pb.Money{CurrencyCode: tc.cur, Units: tc.units, Nanos: tc.nanos}, tc.percent)
			if got.GetUnits() != tc.wantUnits || got.GetNanos() != tc.wantNanos || got.GetCurrencyCode() != tc.cur {
				t.Fatalf("got %v, want %d.%09d %s", &got, tc.wantUnits, tc.wantNanos, tc.cur)
			}
			if !money.IsValid(got) {
				t.Fatalf("result is not a valid Money: %v", &got)
			}
		})
	}
}

// ---- 2 ----

func TestParsePromoCodes(t *testing.T) {
	tests := []struct {
		name    string
		raw     string
		want    map[string]int32
		wantErr bool
	}{
		{"valid", "WELCOME10=10,HOLIDAY25=25", map[string]int32{"WELCOME10": 10, "HOLIDAY25": 25}, false},
		{"spaces and lower case normalized", " welcome10 = 10 , holiday25=25 ", map[string]int32{"WELCOME10": 10, "HOLIDAY25": 25}, false},
		{"percent 1 allowed", "A=1", map[string]int32{"A": 1}, false},
		{"percent 100 allowed", "A=100", map[string]int32{"A": 100}, false},
		{"missing equals", "WELCOME10", nil, true},
		{"empty code", "=10", nil, true},
		{"non-integer percent", "A=abc", nil, true},
		{"fractional percent", "A=10.5", nil, true},
		{"percent 0", "A=0", nil, true},
		{"percent 101", "A=101", nil, true},
		{"empty entry", "A=10,,B=5", nil, true},
		{"trailing comma", "A=10,", nil, true},
		{"duplicate after upper-casing", "A=10,a=20", nil, true},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			got, err := parsePromoCodes(tc.raw)
			if tc.wantErr {
				if err == nil {
					t.Fatalf("expected an error, got %v", got)
				}
				return
			}
			if err != nil {
				t.Fatalf("unexpected error: %v", err)
			}
			if !reflect.DeepEqual(got, tc.want) {
				t.Fatalf("got %v, want %v", got, tc.want)
			}
		})
	}
}

// ---- 3 ----

func TestResolvePromo(t *testing.T) {
	cs := &checkoutService{promoCodes: defaultPromoCodes()}
	tests := []struct {
		name    string
		svc     *checkoutService
		raw     string
		code    string
		percent int32
		notRec  bool
	}{
		{"upper case", cs, "WELCOME10", "WELCOME10", 10, false},
		{"lower case", cs, "welcome10", "WELCOME10", 10, false},
		{"padded mixed case", cs, " HolIday25 ", "HOLIDAY25", 25, false},
		{"unknown", cs, "BOGUS", "", 0, true},
		{"empty", cs, "", "", 0, false},
		{"whitespace only", cs, "   ", "", 0, false},
		{"nil map, code entered", &checkoutService{}, "WELCOME10", "", 0, true},
		{"nil map, empty", &checkoutService{}, "", "", 0, false},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			code, pct, notRec := tc.svc.resolvePromo(tc.raw)
			if code != tc.code || pct != tc.percent || notRec != tc.notRec {
				t.Fatalf("resolvePromo(%q) = (%q, %d, %v), want (%q, %d, %v)",
					tc.raw, code, pct, notRec, tc.code, tc.percent, tc.notRec)
			}
		})
	}
}

// ---- 4 ----

func TestPlaceOrder_PromoCode_Valid(t *testing.T) {
	for _, tc := range []struct {
		code    string
		percent int32
	}{{"WELCOME10", 10}, {"HOLIDAY25", 25}} {
		t.Run(tc.code, func(t *testing.T) {
			fx, o := placeWithPromo(t, tc.code, nil)
			wantDiscount := computeDiscount(itemsSubtotalOf(o), tc.percent)

			if o.GetPromoCode() != tc.code || o.GetPromoCodeNotRecognized() {
				t.Fatalf("PromoCode=%q notRecognized=%v", o.GetPromoCode(), o.GetPromoCodeNotRecognized())
			}
			if o.GetDiscount() == nil {
				t.Fatal("Discount is nil")
			}
			requireMoneyEqual(t, "Discount", *o.GetDiscount(), wantDiscount)

			wantCharge := money.Must(money.Sum(preDiscountTotalOf(o), money.Negate(wantDiscount)))
			requireMoneyEqual(t, "charged amount", *fx.payment.lastAmount(), wantCharge)

			if !proto.Equal(fx.email.lastOrder(), o) {
				t.Fatalf("email received a different OrderResult:\n%v\nvs\n%v", fx.email.lastOrder(), o)
			}
		})
	}
}

// ---- 5 ----

func TestPlaceOrder_PromoCode_LowerCase(t *testing.T) {
	fxUpper, upper := placeWithPromo(t, "WELCOME10", nil)
	fxLower, lower := placeWithPromo(t, "welcome10", nil)

	if lower.GetPromoCode() != "WELCOME10" {
		t.Fatalf("PromoCode = %q, want canonical WELCOME10", lower.GetPromoCode())
	}
	requireMoneyEqual(t, "Discount", *lower.GetDiscount(), *upper.GetDiscount())
	requireMoneyEqual(t, "charged amount", *fxLower.payment.lastAmount(), *fxUpper.payment.lastAmount())
}

// ---- 6 ----

func TestPlaceOrder_PromoCode_Unknown(t *testing.T) {
	fx, o := placeWithPromo(t, "BOGUS", nil)

	if o.GetDiscount() != nil || o.GetPromoCode() != "" {
		t.Fatalf("Discount=%v PromoCode=%q, want none", o.GetDiscount(), o.GetPromoCode())
	}
	if !o.GetPromoCodeNotRecognized() {
		t.Fatal("PromoCodeNotRecognized = false, want true")
	}
	requireMoneyEqual(t, "charged amount", *fx.payment.lastAmount(), preDiscountTotalOf(o))
	if fx.payment.chargeCount() != 1 {
		t.Fatalf("charge count = %d, want 1", fx.payment.chargeCount())
	}
}

// ---- 7 ----

func TestPlaceOrder_PromoCode_None(t *testing.T) {
	for _, code := range []string{"", "   "} {
		t.Run(fmt.Sprintf("%q", code), func(t *testing.T) {
			fx, o := placeWithPromo(t, code, nil)
			if o.GetDiscount() != nil || o.GetPromoCode() != "" || o.GetPromoCodeNotRecognized() {
				t.Fatalf("got Discount=%v PromoCode=%q flag=%v, want all empty",
					o.GetDiscount(), o.GetPromoCode(), o.GetPromoCodeNotRecognized())
			}
			requireMoneyEqual(t, "charged amount", *fx.payment.lastAmount(), preDiscountTotalOf(o))
		})
	}
}

// ---- 8 ----

func TestPlaceOrder_PromoCode_ShippingNeverDiscounted(t *testing.T) {
	for _, giftWrap := range []bool{false, true} {
		t.Run(fmt.Sprintf("giftWrap=%v", giftWrap), func(t *testing.T) {
			setGift := func(r *pb.PlaceOrderRequest) { r.GiftWrap = giftWrap }
			fxBase, base := placeWithPromo(t, "", setGift)
			fxPromo, promo := placeWithPromo(t, "WELCOME10", setGift)

			requireMoneyEqual(t, "shipping cost", *promo.GetShippingCost(), *base.GetShippingCost())
			requireMoneyEqual(t, "gift wrap fee", *promo.GetGiftWrapFee(), *base.GetGiftWrapFee())
			if !proto.Equal(fxPromo.shipping.lastSubtotal(), fxBase.shipping.lastSubtotal()) {
				t.Fatalf("shipping quote subtotal differs with a code: %v vs %v",
					fxPromo.shipping.lastSubtotal(), fxBase.shipping.lastSubtotal())
			}

			// The charge drops by exactly the discount, so shipping and gift wrap
			// are still added in full.
			dropped := money.Must(money.Sum(*fxPromo.payment.lastAmount(), *promo.GetDiscount()))
			requireMoneyEqual(t, "charge + discount", dropped, *fxBase.payment.lastAmount())
		})
	}
}

// ---- 9 ----

func TestPlaceOrder_PromoCode_NonUSD(t *testing.T) {
	// Verify in main_test.go how countingCurrency.Convert treats a target currency.
	fx, o := placeWithPromo(t, "WELCOME10", func(r *pb.PlaceOrderRequest) { r.UserCurrency = "EUR" })

	if o.GetDiscount().GetCurrencyCode() != "EUR" {
		t.Fatalf("discount currency = %q, want EUR", o.GetDiscount().GetCurrencyCode())
	}
	requireMoneyEqual(t, "Discount", *o.GetDiscount(), computeDiscount(itemsSubtotalOf(o), 10))

	charged := fx.payment.lastAmount()
	if charged.GetCurrencyCode() != "EUR" {
		t.Fatalf("charge currency = %q, want EUR", charged.GetCurrencyCode())
	}
	sum := money.Must(money.Sum(*charged, *o.GetDiscount()))
	requireMoneyEqual(t, "charge + discount", sum, preDiscountTotalOf(o))
}
```

## Out of scope

- The confirmation email template (Story 02-email).
- The checkout form field and the confirmation page (Story 03-ui).
- Codes per customer, expiry dates, usage limits and fixed-amount discounts.
- Any change to the `payment` service.
- Documenting `PROMO_CODES` in `README.md`.
