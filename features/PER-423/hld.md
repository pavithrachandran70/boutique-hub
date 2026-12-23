# HLD: Add promo codes at checkout (PER-423)

## 1. Overview

Shoppers can enter an optional promo code at checkout and get a percentage off their **item subtotal**. The checkout service owns the code list and the discount calculation. The browser only sends the typed code and displays what checkout returns.

| Repo | Stack | Role in this change |
|---|---|---|
| `checkout` | Go, gRPC, protobuf (`main.go`, `money/`, `genproto/`, `protos/demo.proto`) | Owns the code list, validates the code, calculates the discount, charges the discounted total, returns discount info, passes it to email |
| `ui` | Go, gRPC client, `html/template` (`handlers.go`, `templates/*.html`, `validator/`) | Adds the form field, sends the code, renders the discount row, the "not recognized" message and Total Paid |
| `email` | Python, gRPC (`email_server.py`, `templates/confirmation.html`) | Shows the discount in the confirmation email |
| `payment` | unchanged | Receives a smaller amount through the existing `Charge` call. No contract change. |

Child tickets covered: **T1** (checkout), **T2** (email), **T3** (ui). Acceptance criteria are AC-1 to AC-11 from `requirements.md`.

## 2. Contract changes (additive only)

`protos/demo.proto` exists as a separate copy in `checkout`, `ui` and `email`, each with generated code: `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go` in the two Go repos, `demo_pb2.py` and `demo_pb2_grpc.py` in `email`. The same additions go into all three copies, with identical field names, types and field numbers. Use the next unused field number in each message; verify the numbers in `protos/demo.proto` and use the same numbers in every copy. Regenerate with each repo's `genproto.sh`.

Gift-wrap and request-ID support already exist in the proto. Do not reuse or renumber those fields; verify their names and numbers in `protos/demo.proto`.

### 2.1 `PlaceOrderRequest` (ui → checkout)

| New field | Type | Meaning |
|---|---|---|
| `promo_code` | `string` | The code as typed by the shopper. Empty or absent means no code. |

### 2.2 `OrderResult` (checkout → ui, and checkout → email)

| New field | Type | Meaning |
|---|---|---|
| `promo_code` | `string` | The canonical (upper-case) code that was **applied**. Empty when no discount was applied. |
| `discount` | `Money` | Amount taken off the item subtotal, in the shopper's currency. Unset when no discount was applied. |
| `promo_code_not_recognized` | `bool` | `true` only when a non-blank code was submitted and not applied. |

Checkout decides whether a code was recognized, so the frontend does not repeat trimming or matching rules.

### 2.3 `SendOrderConfirmationRequest` (checkout → email)

`SendOrderConfirmationRequest` already carries the whole `OrderResult` (`checkout.sendOrderConfirmation(ctx, email, order *pb.OrderResult)`). The new `OrderResult` fields therefore reach the email service **without any new field on the email message**. The email repo only needs its proto copy and generated Python updated so the fields are not dropped, plus its template change. Verify that `SendOrderConfirmationRequest.order` is of type `OrderResult` in `protos/demo.proto`.

### 2.4 Backward compatibility (AC-10)

- All additions are new proto3 fields with new field numbers. Existing fields are not changed or renumbered.
- An old ui calling a new checkout sends no `promo_code`. Checkout treats it as empty, so the result has no discount and the flag is `false`. Everything behaves as today.
- A new ui calling an old checkout gets a result without the new fields. The ui sees no discount and no flag, so it renders as today. An old checkout would ignore the typed code, so the **rollout order is checkout first** (see §7).
- An old email service receiving the new `OrderResult` ignores unknown fields and renders as today.
- Rendering rule everywhere: no `discount` set means no discount row or line, and no change to any total.

## 3. Component design

### 3.1 checkout (T1)

**Configuration of valid codes (AC-2).**
- New field on `checkoutService` in `main.go`: `promoCodes`, a map from upper-case code to integer percent.
- Source: optional env var `PROMO_CODES`, formatted `CODE=PERCENT` pairs separated by commas, for example `WELCOME10=10,HOLIDAY25=25`.
- When the env var is unset, the built-in default is exactly `WELCOME10=10` and `HOLIDAY25=25`. The release needs no deployment change.
- Parsing happens once in `main()`, alongside the existing env handling (`mustMapEnv`).
- A malformed value (not `CODE=INT`, or percent outside 1–100) stops the service at startup, so a bad config never silently disables discounts.
- Keys are normalized to upper-case at parse time.
- No code list or percentage exists in `ui` or `email`.

**New file `promo.go` in the checkout repo root (new, `package main`).**
- `parsePromoCodes(raw string) (map[string]int32, error)`
- `defaultPromoCodes() map[string]int32`
- `(cs *checkoutService) resolvePromo(raw string) (code string, percent int32, notRecognized bool)`
  - Trim whitespace and upper-case.
  - Empty after trim returns `("", 0, false)`.
  - Found in the map returns `(CODE, pct, false)`.
  - Otherwise returns `("", 0, true)`.
- `computeDiscount(subtotal pb.Money, percent int32) pb.Money`. Rules are in §4.

**Changes to `PlaceOrder` in `main.go`.**
- `PlaceOrder` calls `prepareOrderItemsAndShippingQuoteFromCart`, which calls `prepOrderItems` (returns the item subtotal) and `quoteShipping`. After the `orderPrep` is available, call `resolvePromo(req.GetPromoCode())`. If a percent was found, compute the discount from the item subtotal held in `orderPrep`. Verify in `main.go` that the field holding the subtotal in `orderPrep` is the converted, per-line-times-quantity item subtotal.
- Where the code builds the total passed to `chargeCard`, replace the amount with `total − discount`, using `money.Sum(total, money.Negate(discount))`. `money` functions take `pb.Money` values, so dereference pointers. Shipping and gift wrapping stay in the total unchanged.
- Populate `OrderResult.promo_code`, `discount` and `promo_code_not_recognized` on the result built in `PlaceOrder`.
- This `OrderResult` is the same object passed to `sendOrderConfirmation`, so email receives the fields automatically.
- When no code is applied, `discount` stays unset and the total is not touched. Callers that send no code (for example the existing tests using `placeOrderRequest`) hit the empty-code path and are unchanged.

**Shipping quote stays on the undiscounted subtotal.** `quoteShipping` takes the subtotal. It must keep receiving the **undiscounted** item subtotal. Otherwise a promo code could change the shipping cost (for example the free-shipping threshold in the ui), which would break "shipping is never discounted". The discount is applied only at the final charge and result.

**Gift wrapping.** Gift wrap is priced by unit count, not by price, so it is unaffected by the discount. Verify the gift-wrap computation in `PlaceOrder` and keep it outside the discounted base.

### 3.2 email (T2)

- `protos/demo.proto`, `demo_pb2.py`, `demo_pb2_grpc.py`: regenerate with `genproto.sh` for the §2.2 fields.
- `templates/confirmation.html`: when `order.discount` is set, render a "Discount (<CODE>)" line with the amount, as a negative or "taken off" amount, in the same money format the template uses for other amounts. When it is not set, the template renders as today. Verify how `email_server.py` (`EmailService.SendOrderConfirmation`) passes `order` to the template and how money is formatted in `templates/confirmation.html`.
- `email_client.py` (`send_confirmation_email`) is a client helper and needs no behavior change. Verify.
- The email shows the shipping amount exactly as sent by checkout. It does no discount math.

### 3.3 ui (T3)

- `protos/demo.proto` and `genproto/*`: regenerate for the §2.1 and §2.2 fields.
- **Checkout form.** The checkout form, which posts to the place-order route, is in `templates/cart.html`. Add an optional text input named `promo_code`, labeled "Promo code". It is not `required`.
- **Validator.** `validator/validator.go` has `PlaceOrderPayload` with `Validate()`. Add `PromoCode string` bound from the form field with **no failing rule** (optional, no format or length constraint). A code must never make checkout fail (AC-5). Verify the struct tag style used by existing fields.
- **Handler.** In `placeOrderHandler` in `handlers.go`, read the validated `promo_code` into the payload and set it on the `pb.PlaceOrderRequest`.
- **Result rendering.** Add to the template data for `templates/order.html`:
  - the applied code and discount, converted with `renderMoney`, only when `discount` is set;
  - a flag from `promo_code_not_recognized`.
- **Total Paid.** Take the total the handler already computes for the order page and subtract the discount: `money.Sum(total, money.Negate(discount))`. This runs only when `discount` is set. Verify in `placeOrderHandler` how the total is built from `OrderResult` items, shipping and gift wrap, and subtract only the discount.
- **`templates/order.html`.**
  - Show a "Discount (<CODE>)" row with the amount taken off, only when a discount was applied.
  - Show "Promo code not recognized" only when the flag is `true`.
  - Otherwise render as today.
- The ui holds no code list or percentages.

## 4. Discount rules (AC-2, AC-3, AC-4)

- **Base.** Discount = percent of the **item subtotal** only, meaning the sum of unit price × quantity over the order's items. The ticket's "item subtotal" is a money amount, not a count of distinct products.
- **Currency.** The item subtotal is already in the shopper's currency (`prepOrderItems` converts to `userCurrency`; verify in `main.go`). The discount takes the same `CurrencyCode`. No extra currency conversion is done.
- **Arithmetic.** Integer only, no floats.
  - Convert the subtotal to total nanos: `units × 1e9 + nanos`.
  - Multiply by percent and divide by 100.
  - Round **half up to the nearest 0.01** of the currency (a multiple of 10,000,000 nanos), so the displayed discount equals the amount actually deducted.
  - Convert back to `units` and `nanos` with matching signs, so the result passes `money.IsValid`.
- **Examples** (same input gives same output in code, tests and email):
  - subtotal 100.00 USD, `WELCOME10` gives discount 10.00.
  - subtotal 100.00 USD, `HOLIDAY25` gives discount 25.00.
  - subtotal 19.99 USD, `WELCOME10` gives 1.999, rounded to 2.00.
- **Never discounted.** Shipping cost and gift wrapping are added to the charge after the discount and keep their pre-promo values.
- **Charge.** Charge = (item subtotal − discount) + shipping + gift wrapping. This is what `chargeCard` receives (AC-8).
- **Matching.** Trim and compare case-insensitively against the configured codes (AC-3). The `promo_code` returned is the canonical upper-case code, shown as `Discount (WELCOME10)`.

## 5. Flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant UI as ui
    participant CO as checkout
    participant PAY as payment
    participant EM as email
    B->>UI: POST place order (form + promo_code)
    UI->>CO: PlaceOrder(promo_code)
    CO->>CO: item subtotal, shipping quote (undiscounted subtotal)
    CO->>CO: resolve code, compute discount (item subtotal only)
    CO->>PAY: Charge(subtotal - discount + shipping + gift wrap)
    CO->>EM: SendOrderConfirmation(OrderResult with promo_code, discount)
    CO-->>UI: OrderResult(promo_code, discount, promo_code_not_recognized)
    UI-->>B: Confirmation page (Discount row, message, Total Paid)
```

## 6. Acceptance criteria coverage

| AC | Where it is met |
|---|---|
| AC-1 | ui: `promo_code` input in `templates/cart.html`, no failing validation rule |
| AC-2 | checkout: `promoCodes` config in `main.go` / `promo.go`, with the discount applied in `PlaceOrder` |
| AC-3 | checkout: trim and case-insensitive match in `resolvePromo` |
| AC-4 | checkout: §4 rules. Shipping quote on the undiscounted subtotal and gift wrap outside the discounted base. |
| AC-5 | checkout: unknown or blank code produces no discount and no error. ui: no failing validator rule. |
| AC-6 | checkout sets `promo_code_not_recognized`; ui renders the message from it |
| AC-7 | ui: `templates/order.html` row and Total Paid after the discount |
| AC-8 | checkout: discounted total passed to `chargeCard` |
| AC-9 | email: `templates/confirmation.html` renders the discount from `OrderResult` |
| AC-10 | §2.4: additive fields and unset-means-unchanged rendering in all three repos |
| AC-11 | Tests per repo, below |

**Tests per repo** (each must cover valid code, lower-case code, unknown code, no code, shipping never discounted; verify test file locations):
- **checkout** `main_test.go`: extend `checkoutFixture` / `newCheckoutFixture` so the fixture's `checkoutService` sets `promoCodes: defaultPromoCodes()`. Assert the amount seen by `countingPayment` and the `OrderResult` fields, and that the shipping amount is the same with and without a code. Add table tests for `computeDiscount`, `parsePromoCodes` and `resolvePromo`. An order with no code behaves as today.
- **ui** `handlers_test.go` and `validator/validator_test.go`: render the order page from a stubbed `OrderResult` and assert the discount row, the "Promo code not recognized" message and Total Paid. Assert the shipping row is unchanged and that `PlaceOrderPayload` accepts an empty or any code. Assert the request sent to a checkout stub carries `promo_code`.
- **email** `test_request_id.py` or a new test file next to it: extend `_order_payload()` and assert the rendered email shows the discount line for a discounted order, shows none otherwise, and shows the shipping amount as given.

## 7. Risks and decisions

**Risks**
1. **Proto copies can drift** across three repos. Mitigation: identical names and field numbers listed in §2. Reviewers diff the three `protos/demo.proto` files.
2. **Rollout order.** If ui ships before checkout, a typed code is ignored with no message. Deploy order is **checkout, then email, then ui**. All old/new combinations remain safe (§2.4).
3. **Shipping tied to subtotal.** Free-shipping logic uses the subtotal, so the shipping quote must use the undiscounted subtotal (§3.1).
4. **Total Paid in the ui** depends on how `placeOrderHandler` builds the total. T3 must verify that subtracting the discount equals the amount checkout charged.
5. **Fractional currencies.** Existing conversion already yields non-integer amounts for zero-decimal currencies. The discount is rounded to 0.01 for consistency with the rest of the code and is not given currency-specific minor units.

**ADRs**
- **AD-1: Discount calculated only in checkout.** The browser sends only the typed code. This keeps the price tamper-proof.
- **AD-2: Reuse `OrderResult` for email.** There is no new field on `SendOrderConfirmationRequest`, which avoids two sources of truth for the discount.
- **AD-3: Checkout returns `promo_code_not_recognized`.** The ui has no matching or trimming logic.
- **AD-4: Integer nanos arithmetic, half-up to 0.01.** Displayed and charged amounts agree.
- **AD-5: Shipping quote uses the undiscounted subtotal.** Shipping cost never depends on the promo code.
- **AD-6: Code list from env var `PROMO_CODES`, with the two codes as built-in default.** Bad configuration fails at startup.

## 8. Out of scope (unchanged from requirements)

Codes per customer, expiry dates or usage limits, fixed-amount discounts, any codes other than `WELCOME10` and `HOLIDAY25`, and any discount on shipping or gift wrapping.
