# Merged plan — PER-423

Execution order (3 ticket(s)):

1. `T1`
2. `T2`
3. `T3`

Specs (3): `specs/T1.md`, `specs/T2.md`, `specs/T3.md`

---

## Spec `specs/T1.md`

# T1 Tech stub: Checkout service: promo code contract, discount calculation and discounted charge

- Ticket: T1 (repo `checkout`), part of PER-423
- Acceptance criteria covered (checkout slice): AC-2, AC-3, AC-4, AC-5, AC-8, AC-10, AC-11
- Depends on: nothing. T2 (email) and T3 (ui) consume the contract defined here.
- Source of truth: `hld.md` §2, §3.1 and §4. Two points where the real code differs from the HLD's assumptions are in §5.

## 1. Stack (from `repo-tree` / `repo-outline`; `repo-context/checkout.md` leaves the stack blank)

- Go service (`go.mod`, `main.go`, package `main`). It is a gRPC server implementing `CheckoutService.PlaceOrder`, with gRPC clients for the cart, catalog, currency, shipping, payment and email services.
- Contract in `protos/demo.proto`, with generated code in `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go` (package `hipstershop`, imported as `pb`). Regenerate with `genproto.sh`.
- Money helpers in `money/money.go` (`Sum`, `Negate`, `MultiplySlow`, `Must`, `IsValid`). All take `pb.Money` by value.
- Tests are in `main_test.go`, using in-process fakes: `checkoutFixture`, `newCheckoutFixture`, `countingPayment`, `countingEmail`, `countingShipping`, `countingCurrency`, `countingCatalog` and `fakeCart`.
- The repo context has no test or lint command. Use `go test ./...`.

## 2. Contract changes (additive only)

Use the next free field numbers in `protos/demo.proto`:

```proto
message OrderResult {
    // existing fields 1-6 unchanged (6 = gift_wrap_fee)
    string promo_code = 7;                 // canonical upper-case code that was applied; "" when none
    Money  discount = 8;                   // taken off the item subtotal, shopper's currency; unset when none applied
    bool   promo_code_not_recognized = 9;  // true only when a non-blank code was submitted and not applied
}

message PlaceOrderRequest {
    // existing fields 1,2,3,5,6,7 unchanged (7 = gift_wrap)
    string promo_code = 8;                 // as typed by the shopper; "" means no code
}
```

- `SendOrderConfirmationRequest` is **not changed**. It already carries `OrderResult`, so email receives the new fields through `sendOrderConfirmation(ctx, email, order)` unchanged.
- The `ui` and `email` copies of `demo.proto` must use these exact names, types and numbers (see §7). The `email` copy has no field 6 on `OrderResult` today. It must still use 7, 8, 9 so wire numbers match.
- Generated Go names: `PromoCode`, `Discount`, `PromoCodeNotRecognized` on `OrderResult`, and `PromoCode` on `PlaceOrderRequest`. Getters are `GetPromoCode()`, `GetDiscount()` and `GetPromoCodeNotRecognized()`.
- Regenerate `genproto/*.pb.go` with `genproto.sh`. Do not hand-edit generated files. Keep the generator versions in the existing file headers (protoc-gen-go v1.34.2, protoc-gen-go-grpc v1.5.1, protoc v6.31.1) so the diff stays minimal. Verify the script in `genproto.sh`.

## 3. Configuration of valid codes (AC-2, AC-3)

- New field on `checkoutService` in `main.go`: `promoCodes map[string]int32`, mapping upper-case code to integer percent.
- In `main()`, after the `mustMapEnv` / `mustConnGRPC` block and before `log.Infof("service config: %+v", svc)`:
  - Set `svc.promoCodes = defaultPromoCodes()`.
  - If env `PROMO_CODES` is non-empty, replace it with the result of `parsePromoCodes(v)`. On error, `panic(...)`, the same style as `mustMapEnv`, so a bad config stops the service at startup.
  - An unset or empty `PROMO_CODES` uses the default, so no deployment change is needed.
- `defaultPromoCodes()` returns exactly `{"WELCOME10": 10, "HOLIDAY25": 25}`.
- `parsePromoCodes` takes `CODE=PERCENT` pairs separated by commas, for example `WELCOME10=10,HOLIDAY25=25`:
  - Trim whitespace around each pair, code and percent. Upper-case the code.
  - Return an error for an empty entry (such as a trailing comma), a missing `=`, an empty code, a non-integer percent, a percent outside 1–100, or a duplicate code after upper-casing.
  - It is only called with a non-empty string.
- A nil `promoCodes` map is safe. Reads return "not found". Existing tests that build `checkoutService` without the field therefore see "no code" behaviour for an empty code, and "not recognized" for any non-empty code.
- No code list or percentage goes into `ui` or `email`.

## 4. New file `promo.go` (package `main`, repo root)

```go
const (
	nanosPerUnit = 1_000_000_000
	centNanos    = 10_000_000 // 0.01 of the currency
)

func defaultPromoCodes() map[string]int32
func parsePromoCodes(raw string) (map[string]int32, error)

// resolvePromo: strings.ToUpper(strings.TrimSpace(raw)).
//   ""        -> ("", 0, false)
//   in map    -> (CODE, pct, false)
//   otherwise -> ("", 0, true)
func (cs *checkoutService) resolvePromo(raw string) (code string, percent int32, notRecognized bool)

// computeDiscount: integer arithmetic only, half-up to 0.01, same CurrencyCode as subtotal.
func computeDiscount(subtotal pb.Money, percent int32) pb.Money {
	n := subtotal.GetUnits()*nanosPerUnit + int64(subtotal.GetNanos())
	cents := (n*int64(percent) + 50*centNanos) / (100 * centNanos)
	d := cents * centNanos
	return pb.Money{
		CurrencyCode: subtotal.GetCurrencyCode(),
		Units:        d / nanosPerUnit,
		Nanos:        int32(d % nanosPerUnit),
	}
}
```

- `computeDiscount` assumes a non-negative subtotal. The `int64` arithmetic is safe for subtotals up to about 3.7e8 whole units. Realistic carts are far below this.
- Results are valid `pb.Money`: units and nanos are both non-negative, and nanos is below 1e9.
- Verify in `main.go` that `nanosPerUnit` and `centNanos` do not clash with existing identifiers. The only consts today are `listenPort` and `usdCurrency`.

Examples (code, tests and the email must agree):

| Subtotal | Code | Discount |
|---|---|---|
| 100.00 USD | WELCOME10 | 10.00 |
| 100.00 USD | HOLIDAY25 | 25.00 |
| 19.99 USD | WELCOME10 | 2.00 (1.999 rounded half-up) |
| 0.05 USD | WELCOME10 | 0.01 (0.005 rounded half-up) |

## 5. Changes to `PlaceOrder` in `main.go`

### Where the HLD's assumptions differ from the code

- `orderPrep` holds `orderItems`, `cartItems` and `shippingCostLocalized`. It does **not** hold an item subtotal. The subtotal returned by `prepOrderItems` is **USD** and is used only for the shipping quote.
- The discount base must be the item subtotal in the **shopper's currency**. Compute it in `PlaceOrder` from `prep.orderItems`, using the same quantity-weighted sum the existing loop already performs: `money.MultiplySlow(*it.Cost, uint32(quantity))`. This counts units, not distinct items.
- Do not change `prepOrderItems`, `prepareOrderItemsAndShippingQuoteFromCart` or `quoteShipping`. The shipping quote keeps receiving the undiscounted USD subtotal, so shipping never depends on the code.

### Edits, in order inside `PlaceOrder`

1. **Resolve the code.** After the `for _, item := range prep.cartItems` quantity check (the one returning `InvalidArgument`), add:
   `promoCode, promoPercent, promoNotRecognized := cs.resolvePromo(req.GetPromoCode())`.
2. **Track the item subtotal.** Just before the existing `for _, it := range prep.orderItems {` loop that builds `total`, add `itemsSubtotal := pb.Money{CurrencyCode: req.UserCurrency}`. Inside that loop, after `multPrice := ...`, add `itemsSubtotal = money.Must(money.Sum(itemsSubtotal, multPrice))`. Leave the line that adds `multPrice` to `total` as it is. The pre-discount total is built exactly as today.
3. **Compute the discount.** After the gift-wrap `if req.GetGiftWrap() { ... } else { ... }` block and before `txID, err := cs.chargeCard(...)`:
   ```go
   var discount *pb.Money
   if promoPercent > 0 {
       d := computeDiscount(itemsSubtotal, promoPercent)
       discount = &d
       total = money.Must(money.Sum(total, money.Negate(d)))
   }
   ```
   `total` at this point is shipping + items + gift wrap. The discount is subtracted only from the item part. `chargeCard(ctx, &total, req.CreditCard)` is unchanged and now receives the discounted total (AC-8).
4. **Populate the result.** In the `orderResult := &pb.OrderResult{...}` literal, add `PromoCode: promoCode`, `Discount: discount` and `PromoCodeNotRecognized: promoNotRecognized`.
   - This is the same object passed to `sendOrderConfirmation`, so email gets the fields.
   - When no code is applied, `Discount` is nil and `PromoCode` is `""`.
5. **Log.** Add one `reqLog.Infof` line saying the code was applied with its percent, or not recognized. Do not log card data.

### Clarifications (not new ACs)

- A recognized code always sets `PromoCode` and `Discount`. This holds even when a very small subtotal rounds the discount to 0.00.
- A whitespace-only `promo_code` is treated as no code: no flag and no discount.
- The code is matched on the trimmed, upper-cased value. This is where AC-3 is met.
- An unknown code never returns an error. The order proceeds undiscounted with `promo_code_not_recognized = true` (AC-5).
- Gift wrap is priced by unit count, so it is outside the discounted base and unchanged. Shipping uses `prep.shippingCostLocalized`, also unchanged.
- Charge = (item subtotal − discount) + shipping + gift wrap.

### Callers and backward compatibility (AC-10)

- Callers sending no `promo_code`, including every existing test via `placeOrderRequest`, take the empty-code path. The total, charge and `OrderResult` are byte-for-byte as before, except for the zero-valued new fields.
- `ui` is the only production caller of `PlaceOrder`. An old ui sends no code and renders as today. T3 ships after T1.

## 6. File touch list

| File | Change |
|---|---|
| `protos/demo.proto` | Add `PlaceOrderRequest.promo_code = 8` and `OrderResult.promo_code = 7`, `discount = 8`, `promo_code_not_recognized = 9` (§2) |
| `genproto/demo.pb.go` | Regenerate via `genproto.sh` |
| `genproto/demo_grpc.pb.go` | Regenerate via `genproto.sh` (expected to be unchanged or near-unchanged) |
| `promo.go` (new) | `defaultPromoCodes`, `parsePromoCodes`, `resolvePromo`, `computeDiscount` (§4) |
| `main.go` | `promoCodes` field and startup parsing in `main()`; `PlaceOrder` edits (§5) |
| `main_test.go` | Fixture changes and new tests (below) |
| `README.md` | Optional: document `PROMO_CODES`. Verify whether the README lists env vars. |

No change to `money/money.go`, the Dockerfile, `go.mod` or `go.sum`.

### Tests (AC-11, `main_test.go`)

Fixture work (verify the current shapes in `main_test.go`):
- `newCheckoutFixture` builds the `checkoutService`. Set `promoCodes: defaultPromoCodes()` there, or after construction in the promo tests.
- `countingPayment.Charge` currently ignores the request. Make it record the last `ChargeRequest.Amount` and add an accessor such as `lastAmount()`.
- `countingEmail.SendOrderConfirmation` currently ignores the request. Make it record the last `Order`.
- `countingShipping.GetQuote` currently ignores the request. Make it record the last `Subtotal`.

Unit tests:
- `TestComputeDiscount`, table: the four rows in §4, a zero subtotal, and a non-USD currency code carried through.
- `TestParsePromoCodes`, table: valid, spaces and lower-case keys normalized, missing `=`, non-integer percent, 0, 101, empty entry, duplicate.
- `TestResolvePromo`, table: `WELCOME10`, `welcome10`, ` HolIday25 ` (padded and mixed case), `BOGUS`, `""`, `"   "`, and a nil map.

`PlaceOrder` tests, using the `TestPlaceOrder_*` naming:
- `_PromoCode_Valid`: `WELCOME10` and `HOLIDAY25`.
  - Charged amount = pre-discount total − discount.
  - `OrderResult.PromoCode`, `Discount` and `PromoCodeNotRecognized` are as expected.
  - The email fake received the same `OrderResult`.
- `_PromoCode_LowerCase`: `welcome10` gives the same charge and discount as `WELCOME10`, and `PromoCode == "WELCOME10"`.
- `_PromoCode_Unknown`: the order succeeds, the charge is undiscounted, `Discount` is nil, `PromoCode` is `""`, and the flag is true.
- `_PromoCode_None`: an empty code gives the same charge and `OrderResult` as today, with the flag false. A whitespace-only code behaves the same way.
- `_PromoCode_ShippingNeverDiscounted`: shipping cost on the `OrderResult` is equal with and without a code, and the shipping-quote fake's subtotal is the same in both runs. Run it again with gift wrap on, and assert that gift wrap and shipping are still added in full.
- `_PromoCode_NonUSD`: the discount carries the shopper's currency code. Verify how `countingCurrency.Convert` behaves in `main_test.go` and derive the expected values from it.

Expected amounts are derived from the fixture's prices (verify in `newCheckoutFixture`). Use relative assertions, for example charge = items − discount + shipping (+ gift wrap), rather than hard-coded values the fixture may not give.

## 7. Risks

1. **Proto copies drift.** `ui` and `email` hold their own `protos/demo.proto`. Field names and numbers (7, 8, 9 on `OrderResult`; 8 on `PlaceOrderRequest`) must match exactly in all three. Reviewers should diff the three files. The `email` copy lacks `gift_wrap_fee = 6` today. That is T2's concern, but the numbers above must not be shifted to fill the gap.
2. **Subtotal base.** Computing the discount from the USD subtotal returned by `prepOrderItems` would be wrong, because it is not in the shopper's currency. Use the localized `itemsSubtotal` from §5.
3. **Shipping tied to subtotal.** The free-shipping threshold uses the USD subtotal. Passing a discounted subtotal to `quoteShipping` would let a code change the shipping cost. A test in §6 covers this.
4. **Rollout order.** Deploy checkout first, then email, then ui. An old checkout ignores a typed code silently. Every other old/new combination is safe because the changes are additive.
5. **Bad `PROMO_CODES` config** stops the service at startup. This is intended, but it should be noted in the deployment notes.
6. **Rounding for zero-decimal currencies** (for example JPY): the discount rounds to 0.01 like the existing conversions. No currency-specific minor units are applied.
7. **Generated code churn.** Regenerating with a different protoc version produces large diffs. Keep the versions in the existing headers.

## Spec `specs/T2.md`

# T2 tech stub: Email service shows the discount in the order confirmation email

- Ticket: T2 (parent PER-423, Add promo codes at checkout)
- Repo: `email`
- Covers: AC-9, plus the email slices of AC-10 and AC-11
- Depends on: T1 (checkout). T1 owns the contract, and the field names and numbers below must match T1's `protos/demo.proto`.

## 1. Stack

`repo-context/email.md` gives no stack description and no test or lint commands (both are empty). The stack below comes from `repo-tree` and `repo-outline`:

- Python gRPC service. `email_server.py` holds `EmailService`, `DummyEmailService` and `start(dummy_mode)`.
- Generated protobuf code: `demo_pb2.py` and `demo_pb2_grpc.py`, produced from `protos/demo.proto` by `genproto.sh`.
- Jinja2 templating. `email_server.py` builds an `Environment(loader=FileSystemLoader('templates'), autoescape=select_autoescape(['html','xml']))` and a module-level `template = env.get_template('confirmation.html')`.
- Existing tests: `test_request_id.py`, which uses `grpcurl` and `docker compose logs` against a running container.
- Test runner for new tests: pytest-style functions (`test_*`), as in `test_request_id.py`. Test and lint commands are not configured in `repo-context`, so verify them in `Dockerfile` and `requirements.in`.

## 2. Contract changes

The email message `SendOrderConfirmationRequest` already carries `OrderResult order = 2`. **No new field is added to `SendOrderConfirmationRequest`** (HLD AD-2). The only contract work in this repo is bringing the `OrderResult` copy in `protos/demo.proto` up to match checkout's, so the new fields are not dropped as unknown fields.

### 2.1 Target `OrderResult` in `protos/demo.proto` (email copy)

Current email copy: fields 1–5 only (`order_id`, `shipping_tracking_id`, `shipping_cost`, `shipping_address`, `items`).

```proto
message OrderResult {
    string   order_id = 1;
    string   shipping_tracking_id = 2;
    Money shipping_cost = 3;
    Address  shipping_address = 4;
    repeated OrderItem items = 5;
    Money gift_wrap_fee = 6;  // fee in shopper's currency; zero Money when not requested
    string promo_code = 7;                // canonical upper-case code that was applied; empty when none
    Money discount = 8;                   // amount taken off the item subtotal, shopper's currency; unset when none
    bool promo_code_not_recognized = 9;   // true only when a non-blank code was submitted and not applied
}
```

Notes:

- **Field 6 is a pre-existing drift.** Checkout's `OrderResult` has `gift_wrap_fee = 6` and the email copy lacks it. Add field 6 exactly as in checkout, so the promo fields land on numbers 7, 8 and 9 in every repo. Do not use number 6 for `promo_code`.
- Numbers 7, 8 and 9 assume T1 takes the next unused numbers after `gift_wrap_fee = 6` in checkout's `OrderResult`. **Verify in `checkout/protos/demo.proto` and copy T1's final names, types and numbers.** If they differ, T1 wins.
- The email service only reads `promo_code` and `discount`. `promo_code_not_recognized` is added so the copy stays identical to the other repos. The email does not render it (the ticket asks only that the email shows the discount).
- Other drift between the email copy and checkout's (`PlaceOrderRequest.gift_wrap = 7`, `GetQuoteRequest.subtotal = 3`) does not affect the email service and is left alone. Do not widen this ticket to sync those messages.

### 2.2 Backward compatibility (AC-10, email slice)

- All additions are new proto3 fields. Existing fields and numbers are unchanged.
- A message from an old checkout has no promo fields, so `discount` is unset and `promo_code` is `""`. The template then renders exactly as today.
- An old email service receiving the new `OrderResult` ignores the unknown fields (HLD §2.4).

## 3. Rendering design (`templates/confirmation.html`)

The template receives `order` as a protobuf `OrderResult` (`template.render(order = order)` in `EmailService.SendOrderConfirmation`).

**Presence check.** In Python protobuf, an unset message field such as `order.discount` returns a default empty `Money`, which is truthy in Jinja. Use `order.HasField('discount')` as the condition. Do not use `{% if order.discount %}`. The template environment is not sandboxed, so calling `HasField` from Jinja works. Verify with the new test.

**Added block.** Place it after the items `</table>`, before `</body>`:

```jinja
{%- if order.HasField('discount') %}
    <h3>Discount</h3>
    <p>Discount ({{ order.promo_code }}): -{{ order.discount.units }}.{{ "%02d" | format(order.discount.nanos // 10000000) }} {{ order.discount.currency_code }}</p>
{%- endif %}
```

- The amount uses the same money pattern as the existing item rows (`units`, then `"%02d" | format(nanos // 10000000)`, then `currency_code`). `discount` is a positive amount from checkout, shown with a leading `-` as "taken off".
- Use whitespace-trimming tags (`{%-`) so an order without a discount renders the same as today (no extra blank lines).
- Autoescape is on, so `promo_code` is escaped.
- Shipping, items and the other existing lines are **not edited**. The email shows `shipping_cost` exactly as checkout sent it and does no discount math, so shipping is never discounted here.
- Existing quirks in the template are left as they are (the space in `{{ order.shipping_cost.units }}. {{ ... }}`, and the `street_address_1` / `street_address_2` references that do not exist in the proto). They are out of scope.

## 4. File touch list

From `repo-tree/email`:

| File | Change |
|---|---|
| `protos/demo.proto` | Modify. Add `gift_wrap_fee = 6`, `promo_code = 7`, `discount = 8`, `promo_code_not_recognized = 9` to `OrderResult` (§2.1). |
| `demo_pb2.py` | Regenerate (serialized descriptor and `_serialized_start/_end` offsets change). Do not hand-edit. |
| `demo_pb2_grpc.py` | Regenerate. No service changed, so no functional diff is expected. |
| `templates/confirmation.html` | Modify. Add the discount block (§3). |
| `test_confirmation_discount.py` | New. Template-render tests (§5). |
| `genproto.sh` | Not modified. See the path risk in §6. |

Not touched: `email_server.py`, `email_client.py`, `logger.py`, `Dockerfile`, `requirements.in`, `requirements.txt`, `test_request_id.py`. The existing grpcurl tests must still pass unchanged.

Regeneration command. `genproto.sh` points at `../../protos`, which does not exist in this repo's layout, so run the equivalent against the local proto file (verify the working directory and the grpcio-tools version in `requirements.in`):

```
python -m grpc_tools.protoc -Iprotos --python_out=. --grpc_python_out=. protos/demo.proto
```

## 5. Tests (AC-9, AC-10 and AC-11, email slice)

`DummyEmailService.SendOrderConfirmation` only logs and never renders the template, and `EmailService` (the rendering path) raises in `__init__`. So the existing `grpcurl` and docker-log style cannot verify the email content. The new tests render the template directly.

New file `test_confirmation_discount.py`:

- Import `demo_pb2` and `from email_server import template`. Run pytest from the repo root, because the Jinja loader path `templates` is relative to the working directory.
- Build an `OrderResult` per case and assert on `template.render(order=order)`.

| # | Test | Order data | Assertion |
|---|---|---|---|
| 1 | Valid code | `promo_code="WELCOME10"`, `discount` 10.00 USD, shipping 5.00 USD | Output contains `Discount (WELCOME10)` and `-10.00 USD` |
| 2 | Lower-case code | Result of a `welcome10` submission. Checkout returns the canonical `promo_code="WELCOME10"`. | Output shows `Discount (WELCOME10)`; the email does no case handling of its own |
| 3 | Unknown code | `promo_code=""`, `discount` unset, `promo_code_not_recognized=True` | No `Discount` text in the output |
| 4 | No code | New fields unset | No `Discount` text, and the output matches the pre-change layout for the same order |
| 5 | Shipping never discounted | Valid code with `shipping_cost` 5.00 USD | The shipping amount (`5.00 USD`) renders identically with and without a discount |
| 6 | Backward compatible | Order with only the original fields 1–5 set | Renders without error and has no discount line |

Existing `test_request_id.py` tests: leave `_order_payload()` unchanged. The `grpcurl` payload still works with the extended proto.

## 6. Risks

1. **The email path that renders the template is not live.** `start(dummy_mode=True)` is the only mode, and `DummyEmailService` does not render. AC-9 is therefore met and verified at template level only. Making the non-dummy `EmailService` real is out of scope.
2. **Proto copies can drift.** The email copy is already behind checkout (`gift_wrap_fee`). Mismatched field numbers silently drop or mis-assign promo data. Reviewers should diff the email `OrderResult` against T1's.
3. **Presence check pitfall.** `{% if order.discount %}` is always true for a protobuf message, which would show a bogus discount line on every order. Use `HasField('discount')` (§3), and test 4 guards this.
4. **`genproto.sh` path mismatch.** The script's `../../protos` path does not match the repo tree, so it fails as written. Use the local-path command in §4, and do not "fix" the script in this ticket unless needed (flag it in the PR).
5. **Template whitespace.** An untrimmed `{% if %}` could change the no-discount output. Covered by test 4.
6. **Rollout order.** Deploy checkout, then email, then ui (HLD §7). If checkout ships before email, the email ignores the unknown fields and renders as today, so it is safe.
7. **Currencies and rounding.** The email prints `nanos // 10000000` (two decimals), matching the existing rows. The discount from checkout is already rounded to 0.01 (HLD AD-4), so the printed and charged amounts agree.

## 7. AC mapping

| AC | Where met in this repo |
|---|---|
| AC-9 | `templates/confirmation.html` discount block, tests 1–2 |
| AC-10 (email slice) | Additive proto fields, `HasField`-gated block, tests 4 and 6 |
| AC-11 (email slice) | Tests 1–5: valid code, lower-case code, unknown code, no code, shipping never discounted |

AC-1 to AC-8 are covered by T1 and T3.

## Spec `specs/T3.md`

# T3 tech stub: Frontend promo code field and discount display

- Ticket: T3 (repo `ui`), child of PER-423 "Add promo codes at checkout"
- ACs: AC-1, AC-6, AC-7, AC-10 (ui slice), AC-11 (ui slice)
- Depends on: T1 (checkout owns the contract and the discount calculation). T2 (email) is independent of T3.

## 1. Stack

`repo-context/ui.md` does not describe the stack (it holds only the template text, with an empty Test and Lint command). The stack below is taken from `repo-tree/ui` and `repo-outline/ui`:

- Go module with a gRPC client (`genproto/demo.pb.go`, `genproto/demo_grpc.pb.go`, generated from `protos/demo.proto` by `genproto.sh`).
- HTTP routing with `gorilla/mux` (`main.go`). Server-side rendering with `html/template` from `templates/*.html` (`handlers.go`).
- Form validation in `validator/validator.go` (`PlaceOrderPayload.Validate()`).
- Money helpers in `money/money.go`: `Sum`, `Negate`, `Must`, `AreSameCurrency`, `IsZero`, `IsValid`. Money rendering uses `renderMoney` in `handlers.go`.
- Tests are Go `testing` tests in `handlers_test.go` and `validator/validator_test.go`. They use in-process gRPC stubs such as `cartServiceStub`, `homeCatalogStub` and `newHomeFrontend`.

The ui holds **no** promo code list, percentages, trimming or matching rules. It sends the code as typed and renders what checkout returns (AD-1, AD-3 in the HLD).

## 2. Contract changes (ui copy of `protos/demo.proto`)

The changes are additive only. They must be identical in name, type and field number to the `checkout` copy (T1) and the `email` copy (T2). In the ui and checkout copies, the highest used numbers are `PlaceOrderRequest.gift_wrap = 7` and `OrderResult.gift_wrap_fee = 6`. Do not change or renumber any existing field.

```proto
message OrderResult {
    ...existing fields 1-6 unchanged...
    string promo_code = 7;                // canonical upper-case code that was applied; empty if none
    Money  discount = 8;                  // amount taken off item subtotal, shopper currency; unset if none
    bool   promo_code_not_recognized = 9; // true only when a non-blank code was submitted and not applied
}

message PlaceOrderRequest {
    ...existing fields 1,2,3,5,6,7 unchanged...
    string promo_code = 8;                // code as typed by the shopper; empty/absent = no code
}
```

Notes:
- The `email` copy of the proto lacks `gift_wrap` and `gift_wrap_fee`. That repo is out of sync with the other two. T2 must still use `7/8/9` for the `OrderResult` fields so the wire numbers match across all three copies. Do not use `6`.
- After editing `protos/demo.proto`, regenerate `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go` with `genproto.sh`. Do not hand-edit the generated files.
- The new Go accessors are `GetPromoCode()`, `GetDiscount()` and `GetPromoCodeNotRecognized()` on `OrderResult`, and `GetPromoCode()` on `PlaceOrderRequest`.
- `SendOrderConfirmationRequest` is not changed. It already carries `OrderResult`.

## 3. File touch list

All paths are in the `ui` repo and exist in `repo-tree/ui`. No new files are required, except possibly a new stub type inside `handlers_test.go`.

| File | Change |
|---|---|
| `protos/demo.proto` | Add `PlaceOrderRequest.promo_code = 8` and `OrderResult.promo_code = 7`, `discount = 8`, `promo_code_not_recognized = 9`. |
| `genproto/demo.pb.go`, `genproto/demo_grpc.pb.go` | Regenerated. `demo_grpc.pb.go` should change only if the generator output differs. |
| `templates/cart.html` | Add an optional text input `name="promo_code"` labelled "Promo code" to the checkout form that posts to `/cart/checkout`. No `required` attribute. |
| `validator/validator.go` | Add `PromoCode string` to `PlaceOrderPayload` with **no failing rule**: no format or length constraint, not required. Verify the existing struct tag style in `validator.go` and follow it. |
| `handlers.go` | `placeOrderHandler`: add `promo_code = r.FormValue("promo_code")` to the form `var (...)` block, set `PromoCode` on `validator.PlaceOrderPayload`, and set `PromoCode: payload.PromoCode` on the `pb.PlaceOrderRequest`. On the success path that renders the `order` template, add the discount data described in §4. |
| `templates/order.html` | Add the conditional "Discount (<CODE>)" row and the conditional "Promo code not recognized" message (§4). |
| `validator/validator_test.go` | Add cases showing that an empty code, a valid code, a lower-case code and an unknown code all pass validation. |
| `handlers_test.go` | Add order page and request tests (§5). |

Not touched: `main.go`, `rpc.go` and `money/money.go` (reuse as is). Also untouched: the cart-page rendering and the InvalidArgument and empty-cart error branches in `placeOrderHandler`, other than adding the new field to the request.

## 4. Behaviour to implement

**Form and request (AC-1).**
- The `promo_code` input is optional, and the form submits with it empty.
- The handler passes the raw form value to checkout **unmodified**: no trimming, no case change, no matching. Checkout normalizes it.
- The new validator field never fails validation, so a code can never cause a 422 (AC-5).

**Order page data (AC-6, AC-7).** The success path of `placeOrderHandler` renders the `order` template with `injectCommonTemplateData`. Verify in `handlers.go` and `templates/order.html` how that data is built today, including how the existing total is computed from the `OrderResult` items, shipping cost and gift wrap fee. Then add:
- `discount`: set only when `order.GetOrder().GetDiscount()` is non-nil. It is the discount money value, rendered with `renderMoney`.
- `promo_code`: `order.GetOrder().GetPromoCode()`, shown in the label as `Discount (<CODE>)`.
- `promo_code_not_recognized`: `order.GetOrder().GetPromoCodeNotRecognized()`.

**Total Paid (AC-7).**
- When a discount is set, Total Paid = existing total − discount, computed as `money.Sum(total, money.Negate(*discount))`. The existing total already includes items, shipping and gift wrapping, so only the discount is subtracted.
- The result must equal the amount checkout charged: `(item subtotal − discount) + shipping + gift wrap`.
- When no discount is set, the total is not touched.
- `money.Must` panics if the currencies differ. Do not let a bad value panic after the order is placed. Before subtracting, check `money.AreSameCurrency`. If the check fails, log at error level and render the page without the discount row and without the subtraction.
- The discount is created by checkout in the shopper's currency, which is the same `UserCurrency` the ui sent, so this fallback should be unreachable in practice.

**Template rules in `templates/order.html`.**
- "Discount (<CODE>)" row with the amount: render only when a discount is set. Show the amount as taken off, in the same money format as the other rows.
- "Promo code not recognized": render only when the flag is `true`. It is never shown when no code was entered, because checkout sets the flag only for a non-blank, unapplied code.
- The shipping row and the gift wrap row are rendered exactly as today.
- Neither the row nor the message appears for an order with no code. The page is then identical to today (AC-10).

**Backward compatibility (AC-10).**
- A result from an older checkout has none of the new fields. Getters return the zero value, so there is no discount row, no message and the total is unchanged.
- The ui sends `promo_code` as an empty string when the field is blank. An older checkout ignores the field.

## 5. Tests (AC-11, ui slice)

Run with `go test ./...` in the `ui` repo. The repo-context test command is empty, so verify this.

`handlers_test.go` (reuse the stub-based style of `renderViewCart` and `newHomeFrontend`). A checkout stub implementing `pb.CheckoutServiceServer` is not in the current outline and will need adding. Verify how `frontendServer.checkoutSvcConn` can be pointed at it, the same way the cart and catalog stubs are.

| Case | Assertion |
|---|---|
| Valid code | The stub receives `PlaceOrderRequest.PromoCode == "WELCOME10"`. For a stubbed `OrderResult` with `promo_code` and `discount` set, the page contains "Discount (WELCOME10)", the discount amount, and Total Paid equal to the stubbed total minus the discount. |
| Lower-case code | The form is posted with `welcome10`. The stub receives `"welcome10"` unchanged, since the ui does not normalize. A result with `promo_code = "WELCOME10"` renders `Discount (WELCOME10)`. |
| Unknown code | A result with the flag `true` and no discount renders "Promo code not recognized", with no discount row and an unchanged total. |
| No code | The stub receives an empty `PromoCode`. A result with no new fields renders no discount row, no message and today's Total Paid. |
| Shipping never discounted | The shipping row amount is identical with and without a discount. Total Paid differs only by the discount. |
| Currency mismatch guard | Discount and total in different currencies: no panic, and the page renders without the discount row. |

`validator/validator_test.go`: `PlaceOrderPayload` passes validation with `PromoCode` empty, `"WELCOME10"`, `"welcome10"` and `"BOGUS"`.

## 6. Risks

1. **Proto copies drift across three repos.** Field names and numbers must match `checkout` and `email`. The email copy is already missing fields 6 and 7. A reviewer should diff the three `protos/demo.proto` files for the new fields.
2. **Rollout order.** If ui ships before checkout, a typed code is silently ignored and no message appears. Deploy checkout first, then email, then ui.
3. **Total Paid has to match the charge.** The ui total comes from the result's item costs, shipping and gift wrap, not from the charge. The implementer must verify in `placeOrderHandler` that the existing total is built that way and that subtracting only the discount equals checkout's charged amount, including for gift-wrapped orders and non-USD currencies. The success path of `placeOrderHandler` is not visible in the supplied excerpt of `handlers.go`, so confirm it before coding.
4. **Panic on mismatched money.** `money.Must(money.Sum(...))` panics on a currency mismatch. Use the guard in §4.
5. **No client-side normalization.** Do not trim, upper-case or match codes in the ui. Doing so duplicates checkout's rules (AD-3) and could hide an error. A ui-side whitespace check would also break the "not recognized" flag logic.
6. **`templates/cart.html` and `templates/order.html` were not provided.** Exact form markup, the existing field styling and the current Total Paid markup must be confirmed in those files.
7. **Error branches.** The `InvalidArgument` branch of `placeOrderHandler` re-renders the cart page. The promo field is not pre-filled there. That is not required by the ACs, so do not add it.

## 7. Out of scope for T3

- The code list, percentages, discount calculation, rounding and payment charge (T1).
- The email template (T2).
- Codes per customer, expiry or usage limits, fixed-amount discounts, and any discount on shipping or gift wrapping.

---

# Story summaries

- `01-checkout`: Story 01-checkout: Checkout service accepts a promo code, discounts the item subtotal, charges the discounted total and returns the discount
- `02-email`: Story 02-email: Order confirmation email shows the discount
- `03-ui`: Story 03-ui: Checkout form has a promo code field and the confirmation page shows the discount

---

## Why this order

Follow breakdown.md dependencies; tickets listed above match scrum→Linear story order.
