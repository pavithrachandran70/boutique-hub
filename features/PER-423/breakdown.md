# Breakdown: Add promo codes at checkout (PER-423)

## Execution order

1. **Story 1** (`checkout`): promo code contract, discount calculation and discounted charge. Provider of the contract.
2. **Story 2** (`email`): show the discount in the order confirmation email. Consumes Story 1's contract.
3. **Story 3** (`ui`): promo code field and discount display on the checkout form and confirmation page. Consumes Story 1's contract.

Stories 2 and 3 do not depend on each other. The order above also matches the rollout order: checkout, then email, then ui.

---

### Story 1: Checkout service accepts a promo code, discounts the item subtotal, charges the discounted total and returns the discount

**Repo:** `checkout`

#### Context
Checkout owns the valid code list and the discount calculation, so the shopper cannot change the price from the browser. This story defines the additive contract changes (order request carries the code, order result returns the discount) that the `email` and `ui` stories consume.

#### Scope
- `protos/demo.proto`
- `genproto/demo.pb.go` (regenerated with `genproto.sh`, not hand-edited)
- `genproto/demo_grpc.pb.go` (regenerated with `genproto.sh`, expected to be unchanged or near-unchanged)
- `promo.go` (new)
- `main.go`
- `main_test.go`

#### Implementation Pointers
- `protos/demo.proto`:
  - `PlaceOrderRequest`: add `string promo_code = 8`.
  - `OrderResult`: add `string promo_code = 7`, `Money discount = 8` and `bool promo_code_not_recognized = 9`.
  - `SendOrderConfirmationRequest` is unchanged. It already carries `OrderResult`.
  - These names, types and numbers are the contract that the `email` and `ui` copies must match.
- `promo.go` (new, `package main`):
  - `defaultPromoCodes()` returns exactly `WELCOME10`=10 and `HOLIDAY25`=25.
  - `parsePromoCodes(raw string) (map[string]int32, error)` parses `CODE=PERCENT` pairs separated by commas.
    - It upper-cases codes.
    - It rejects an empty entry, a missing `=`, an empty code, a non-integer percent, a percent outside 1–100, and a duplicate code.
  - `(cs *checkoutService) resolvePromo(raw string) (code string, percent int32, notRecognized bool)`:
    - It trims and upper-cases the input.
    - An empty result gives `("", 0, false)`.
    - A match gives `(CODE, pct, false)`.
    - Anything else gives `("", 0, true)`.
  - `computeDiscount(subtotal pb.Money, percent int32) pb.Money` uses integer nanos arithmetic, rounds half-up to 0.01, and keeps the subtotal's `CurrencyCode`.
- `main.go`:
  - Add the field `promoCodes map[string]int32` to `checkoutService`.
  - In `main()`, after the `mustMapEnv` / `mustConnGRPC` block and before `log.Infof("service config: %+v", svc)`:
    - Set `svc.promoCodes = defaultPromoCodes()`.
    - If env `PROMO_CODES` is non-empty, replace the map with `parsePromoCodes` output. Panic on error, in the style of `mustMapEnv`.
  - In `PlaceOrder`, after the cart-item quantity check that returns `InvalidArgument`, add `promoCode, promoPercent, promoNotRecognized := cs.resolvePromo(req.GetPromoCode())`.
  - In `PlaceOrder`, before the `for _, it := range prep.orderItems` loop, add `itemsSubtotal := pb.Money{CurrencyCode: req.UserCurrency}`.
    - Inside the loop, after `multPrice := ...`, add `itemsSubtotal = money.Must(money.Sum(itemsSubtotal, multPrice))`. Keep the existing line that adds `multPrice` to `total`.
    - This counts units (price × quantity), not distinct items.
  - In `PlaceOrder`, after the gift-wrap `if req.GetGiftWrap() { ... } else { ... }` block and before `txID, err := cs.chargeCard(...)`:
    - When `promoPercent > 0`, compute `computeDiscount(itemsSubtotal, promoPercent)` and keep it as `discount *pb.Money`.
    - Replace `total` with `money.Must(money.Sum(total, money.Negate(d)))`, so `chargeCard` receives the discounted total.
  - In the `orderResult := &pb.OrderResult{...}` literal, add `PromoCode: promoCode`, `Discount: discount` and `PromoCodeNotRecognized: promoNotRecognized`.
    - This is the same object passed to `sendOrderConfirmation`.
  - Add one `reqLog.Infof` line for "applied" or "not recognized". Do not log card data.
  - Do not change `prepOrderItems`, `prepareOrderItemsAndShippingQuoteFromCart` or `quoteShipping`. The shipping quote must keep receiving the undiscounted USD subtotal.
- `main_test.go`:
  - In `newCheckoutFixture`, set `promoCodes: defaultPromoCodes()` on the fixture's `checkoutService`.
  - Make `countingPayment.Charge` record the last `ChargeRequest.Amount`, with an accessor such as `lastAmount()`.
  - Make `countingEmail.SendOrderConfirmation` record the last `Order`.
  - Make `countingShipping.GetQuote` record the last `Subtotal`.
  - Add the tests listed under Verification Approach.
  - Verify the current fixture shapes in `main_test.go` before editing.

#### Acceptance Criteria
1. Given the checkout service is configured with `WELCOME10` (10% off) and `HOLIDAY25` (25% off), when an order is placed with one of them, then that percentage is taken off the item subtotal. The code list and percentages are held in the checkout service. (AC-2)
2. Given an order is placed with a valid code in lower case, for example `welcome10`, then the code is accepted and the same discount applies as for `WELCOME10`. (AC-3)
3. Given an order with a valid code, shipping cost and gift wrapping, then the discount is the code's percentage of the item subtotal only, calculated in the shopper's currency. Shipping and gift wrapping are not discounted. (AC-4)
4. Given an order with an unknown code or no code, then the order is placed successfully with no discount, and the checkout does not fail because of the code. When a code was entered but not applied, the order result says so, so the confirmation page can show the message. (AC-5, contract part of AC-6)
5. Given an order placed with a valid code, then the amount charged to the payment service is the discounted total. (AC-8)
6. Given the order request now carries the promo code and the order result returns the discount applied (with the applied code), then an order request without a promo code behaves exactly as today: no discount, and the same total charged. (AC-10, checkout slice)
7. The checkout tests cover a valid code, a lower-case code, an unknown code, no code, and that shipping is never discounted. (AC-11, checkout slice)

#### Dependencies
`None`

#### Out of Scope
- The confirmation email template. Story 2 does this.
- The checkout form field and the confirmation page. Story 3 does this.
- Per-customer codes, expiry dates, usage limits and fixed-amount discounts.
- Any change to the `payment` service.

#### Verification Approach
9 tests in `main_test.go`, run with `go test ./...`:
1. `TestComputeDiscount` (table): 100.00 USD with `WELCOME10` gives 10.00, 100.00 USD with `HOLIDAY25` gives 25.00, 19.99 USD with `WELCOME10` gives 2.00, 0.05 USD with `WELCOME10` gives 0.01, a zero subtotal, and a non-USD currency code carried through.
2. `TestParsePromoCodes` (table): valid input, spaces and lower-case keys normalized, missing `=`, non-integer percent, percent 0, percent 101, empty entry, duplicate code.
3. `TestResolvePromo` (table): `WELCOME10`, `welcome10`, ` HolIday25 `, `BOGUS`, `""`, `"   "`, and a nil map.
4. `TestPlaceOrder_PromoCode_Valid`: `WELCOME10` and `HOLIDAY25`.
   - The charged amount equals the pre-discount total minus the discount.
   - The `OrderResult` fields are as expected.
   - The email fake received the same `OrderResult`.
5. `TestPlaceOrder_PromoCode_LowerCase`: `welcome10` gives the same charge and discount as `WELCOME10`, and `PromoCode == "WELCOME10"`.
6. `TestPlaceOrder_PromoCode_Unknown`: the order succeeds, the charge is undiscounted, `Discount` is nil, `PromoCode` is `""`, and the flag is true.
7. `TestPlaceOrder_PromoCode_None`: an empty code, and a whitespace-only code, give today's charge and `OrderResult` with the flag false.
8. `TestPlaceOrder_PromoCode_ShippingNeverDiscounted`: the shipping cost and the subtotal passed to the shipping-quote fake are equal with and without a code. It is run again with gift wrap on, and gift wrap and shipping are still added in full.
9. `TestPlaceOrder_PromoCode_NonUSD`: the discount carries the shopper's currency code. Derive expected values from `countingCurrency.Convert` in `main_test.go`.

---

### Story 2: Order confirmation email shows the discount

**Repo:** `email`

#### Context
Checkout passes the whole `OrderResult` to the email service, so the email only needs its proto copy brought up to date and a template change to show the discount. This story consumes the contract from Story 1.

#### Scope
- `protos/demo.proto`
- `demo_pb2.py` (regenerated, not hand-edited)
- `demo_pb2_grpc.py` (regenerated, no functional diff expected)
- `templates/confirmation.html`
- `test_confirmation_discount.py` (new)

#### Implementation Pointers
- `protos/demo.proto`, message `OrderResult`:
  - The email copy has fields 1–5 only. Add `Money gift_wrap_fee = 6` (existing drift, so numbers line up), `string promo_code = 7`, `Money discount = 8` and `bool promo_code_not_recognized = 9`.
  - Names, types and numbers must match the `OrderResult` in Story 1's `checkout/protos/demo.proto`. Story 1 wins if they differ.
  - Do not add any field to `SendOrderConfirmationRequest`, and do not sync other drifted messages.
- `demo_pb2.py`, `demo_pb2_grpc.py`: regenerate with `python -m grpc_tools.protoc -Iprotos --python_out=. --grpc_python_out=. protos/demo.proto`, because `genproto.sh` points at `../../protos`, which does not exist here. Verify the grpcio-tools version in `requirements.in`.
- `templates/confirmation.html`: after the items `</table>` and before `</body>`, add a block gated by `{%- if order.HasField('discount') %}`.
  - Do not use `{% if order.discount %}`, because an unset protobuf message is truthy in Jinja.
  - The block shows `Discount ({{ order.promo_code }})` and the amount as `-<units>.<nanos // 10000000 as %02d> <currency_code>`, the same money pattern as the item rows.
  - Use whitespace-trimming tags so an order without a discount renders as today.
  - Do not edit the shipping, items or address lines.
- `email_server.py` (`EmailService.SendOrderConfirmation`, module-level `template`) is used as is and not changed. `test_request_id.py` is not changed.
- `test_confirmation_discount.py` (new): `from email_server import template`, build `demo_pb2.OrderResult` values and assert on `template.render(order=order)`. Run pytest from the repo root, because the Jinja loader path `templates` is relative to the working directory.

#### Acceptance Criteria
1. Given an order placed with a valid code, when the order confirmation email is rendered, then the email shows the discount. (AC-9)
2. Given an order with no discount, or an order message from an older checkout without the new fields, then the email renders exactly as today. (AC-10, email slice)
3. Given an order with a valid code and a shipping cost, then the shipping amount in the email is shown as sent, and is not discounted. (AC-4 as it applies to the email data)
4. The email tests cover a valid code, a lower-case code, an unknown code, no code, and that shipping is never discounted. (AC-11, email slice)

#### Dependencies
- Story 1 — the `OrderResult` field names and numbers (`promo_code = 7`, `discount = 8`, `promo_code_not_recognized = 9`) are defined there, and checkout supplies the canonical code and discount.

#### Out of Scope
- Discount calculation, code matching and case handling. Story 1 does these, and the email shows what checkout sends.
- Making the non-dummy `EmailService` path live, and fixing `genproto.sh`.
- The checkout form field and the confirmation page. Story 3 does these.

#### Verification Approach
6 tests in `test_confirmation_discount.py`, run with pytest from the repo root. The existing `test_request_id.py` is unchanged and must still pass.
1. Valid code: `promo_code="WELCOME10"`, a 10.00 USD discount and 5.00 USD shipping. The output contains `Discount (WELCOME10)` and `-10.00 USD`.
2. Lower-case code: the order carries the canonical `promo_code="WELCOME10"` that checkout returns for `welcome10`. The output shows `Discount (WELCOME10)`, and the email does no case handling.
3. Unknown code: `promo_code=""`, `discount` unset and `promo_code_not_recognized=True`. The output has no `Discount` text.
4. No code: the new fields are unset. The output has no `Discount` text and matches the pre-change layout for the same order.
5. Shipping never discounted: with a valid code and shipping of 5.00 USD, the shipping amount renders identically with and without a discount.
6. Backward compatible: an order with only the original fields 1–5 set renders without error and has no discount line.

---

### Story 3: Checkout form has a promo code field and the confirmation page shows the discount

**Repo:** `ui`

#### Context
The shopper types the code in the checkout form, and the confirmation page displays what checkout returns: the discount row, the "not recognized" message and the discounted Total Paid. The ui holds no code list, percentages or matching rules. This story consumes the contract from Story 1.

#### Scope
- `protos/demo.proto`
- `genproto/demo.pb.go` (regenerated with `genproto.sh`, not hand-edited)
- `genproto/demo_grpc.pb.go` (regenerated, expected to be unchanged or near-unchanged)
- `templates/cart.html`
- `templates/order.html`
- `validator/validator.go`
- `handlers.go`
- `validator/validator_test.go`
- `handlers_test.go`

#### Implementation Pointers
- `protos/demo.proto`: add `PlaceOrderRequest.promo_code = 8` and `OrderResult.promo_code = 7`, `discount = 8`, `promo_code_not_recognized = 9`, identical to Story 1's names, types and numbers. Do not renumber existing fields. Then regenerate `genproto/*` with `genproto.sh`.
- `templates/cart.html`: in the checkout form that posts to `/cart/checkout`, add an optional text input `name="promo_code"` labelled "Promo code", with no `required` attribute. Confirm the markup and styling in the file.
- `validator/validator.go`: add `PromoCode string` to `PlaceOrderPayload` with no failing rule, so a code can never cause a validation failure. Follow the struct tag style of the existing fields.
- `handlers.go`, `placeOrderHandler`:
  - Add `promo_code = r.FormValue("promo_code")` to the form `var (...)` block.
  - Set `PromoCode` on `validator.PlaceOrderPayload`.
  - Set `PromoCode: payload.PromoCode` on the `pb.PlaceOrderRequest`, passed unmodified with no trimming or case change.
  - On the success path that renders the `order` template, add to the template data:
    - the discount, rendered with `renderMoney`, only when `order.GetOrder().GetDiscount()` is non-nil;
    - `promo_code` from `GetPromoCode()`;
    - `promo_code_not_recognized` from `GetPromoCodeNotRecognized()`.
  - When a discount is set, Total Paid is the existing total minus the discount: `money.Sum(total, money.Negate(*discount))`. When no discount is set, the total is untouched.
  - Before subtracting, check `money.AreSameCurrency`. On a mismatch, log at error level and render the page without the discount row and without the subtraction, so a bad value never panics after the order is placed.
  - Verify in `placeOrderHandler` how the existing total is built from the `OrderResult` items, shipping cost and gift wrap fee. Subtract only the discount.
- `templates/order.html`:
  - Add a "Discount (<CODE>)" row with the amount taken off, only when a discount is set.
  - Add the text "Promo code not recognized", only when `promo_code_not_recognized` is true.
  - Leave the shipping and gift-wrap rows as they are.
- `handlers_test.go`:
  - Add a stub implementing `pb.CheckoutServiceServer` that records the `PlaceOrderRequest` and returns a configured `OrderResult`.
  - Verify how `frontendServer.checkoutSvcConn` is pointed at it, in the style of `newHomeFrontend` and the cart and catalog stubs.
- `validator/validator_test.go`: add a case that `PlaceOrderPayload` passes validation.

#### Acceptance Criteria
1. Given a shopper is on the checkout page, then the form has an optional "Promo code" field, and the shopper can submit the form with it left empty. (AC-1)
2. Given a shopper enters any code, valid or not, or leaves the field empty, then the code does not cause the checkout form to fail. (AC-5, ui slice)
3. Given a shopper entered a code that was not applied, when the order confirmation page is shown, then it says "Promo code not recognized". Given no code was entered, the message is not shown. (AC-6)
4. Given an order placed with a valid code, when the confirmation page is shown, then it shows a "Discount (<CODE>)" row with the amount taken off, and Total Paid includes the discount. (AC-7)
5. Given an order placed without a promo code, or a result from a checkout without the new fields, then the confirmation page looks and behaves exactly as today. (AC-10, ui slice)
6. The ui tests cover a valid code, a lower-case code, an unknown code, no code, and that shipping is never discounted. (AC-11, ui slice)

#### Dependencies
- Story 1 — checkout defines the `PlaceOrderRequest.promo_code` and `OrderResult` fields, matches the code, calculates the discount and sets the not-recognized flag.

#### Out of Scope
- The code list, percentages, matching, rounding and discount calculation. Story 1 does these, and the ui does no trimming or case handling.
- The confirmation email. Story 2 does this.
- Pre-filling the promo field when the cart page is re-rendered after a validation error.
- Per-customer codes, expiry dates, usage limits and fixed-amount discounts.

#### Verification Approach
7 tests, run with `go test ./...` in the `ui` repo.

In `handlers_test.go` (6):
1. Valid code: the checkout stub receives `PromoCode == "WELCOME10"`. For a stubbed result with `promo_code` and `discount` set, the page contains "Discount (WELCOME10)" and the discount amount, and Total Paid equals the stubbed total minus the discount.
2. Lower-case code: the form is posted with `welcome10` and the stub receives `"welcome10"` unchanged. A result with `promo_code = "WELCOME10"` renders `Discount (WELCOME10)`.
3. Unknown code: a result with the flag `true` and no discount renders "Promo code not recognized", with no discount row and an unchanged total.
4. No code: the stub receives an empty `PromoCode`. A result with no new fields renders no discount row, no message and today's Total Paid.
5. Shipping never discounted: the shipping row amount is identical with and without a discount, and Total Paid differs only by the discount.
6. Currency mismatch guard (clarification of AC-7, not a new AC): a discount and total in different currencies cause no panic, and the page renders without the discount row.

In `validator/validator_test.go` (1):
7. `PlaceOrderPayload` passes validation with `PromoCode` empty, `"WELCOME10"`, `"welcome10"` and `"BOGUS"` (one table-driven test).

---

## Cross-story dependencies

- Story 1 is the only provider. It owns the field names, types and numbers (`PlaceOrderRequest.promo_code = 8`; `OrderResult.promo_code = 7`, `discount = 8`, `promo_code_not_recognized = 9`).
- Stories 2 and 3 each keep their own copy of `protos/demo.proto` and must match Story 1 exactly.
- Stories 2 and 3 are independent of each other and can be built in parallel once Story 1's proto is agreed.
- The `payment` repo is unchanged. It receives the discounted amount through the existing `Charge` call.

## AC coverage

| AC | Story |
|---|---|
| AC-1 | Story 3 |
| AC-2, AC-3 | Story 1 |
| AC-4 | Story 1 (calculation), Story 2 (shipping shown as sent) |
| AC-5 | Story 1 (checkout never fails), Story 3 (form never fails validation) |
| AC-6 | Story 1 (flag in result), Story 3 (message) |
| AC-7 | Story 3 |
| AC-8 | Story 1 |
| AC-9 | Story 2 |
| AC-10 | Stories 1, 2 and 3 (each slice) |
| AC-11 | Stories 1, 2 and 3 (each slice) |

## Risks

1. **Proto copies can drift.** Three repos hold their own `protos/demo.proto`. The `email` copy is already behind checkout (it lacks `gift_wrap_fee = 6`), so Story 2 must add field 6 and keep promo fields at 7, 8 and 9. Reviewers should diff the three files.
2. **Rollout order.** Deploy checkout, then email, then ui. If ui ships before checkout, a typed code is silently ignored. All other old/new combinations are safe because the changes are additive.
3. **Shipping tied to the subtotal.** The shipping quote must keep using the undiscounted USD subtotal, or a code could change the shipping cost. Story 1's shipping test covers this.
4. **Discount base.** The discount must be computed from the shopper-currency subtotal built in `PlaceOrder`, not from the USD subtotal returned by `prepOrderItems`.
5. **Total Paid must match the charge.** Story 3 must verify in `placeOrderHandler` that the existing total is built from items, shipping and gift wrap, so that subtracting only the discount equals checkout's charged amount.
6. **Email rendering path is not live.** The non-dummy `EmailService` raises in `__init__`, so Story 2 verifies the rendering at template level only.
7. **Bad `PROMO_CODES` config stops checkout at startup.** This is intended and should be noted in deployment notes.
8. **Test commands are not set in the repo-context files.** `go test ./...` and pytest are assumed and should be verified in each repo.

## Open questions

None that affect an acceptance criterion. Items marked "verify" in the stories (fixture shapes in `main_test.go`, the Total Paid construction in `placeOrderHandler`, the markup in `templates/cart.html` and `templates/order.html`) are checked in the repos during implementation.
