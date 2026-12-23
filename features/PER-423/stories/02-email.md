# Story 02-email: Order confirmation email shows the discount

**Repo:** `email` (Python gRPC service, Jinja2 templates, generated protobuf code)

## Overview

Checkout already passes the whole `OrderResult` to the email service inside `SendOrderConfirmationRequest.order`. Story 01-checkout adds three fields to `OrderResult`: `promo_code = 7`, `discount = 8` and `promo_code_not_recognized = 9`. The email service needs two changes:

1. Bring its copy of `protos/demo.proto` and the generated Python up to date, so the new fields are parsed and not dropped as unknown fields.
2. Change `templates/confirmation.html` so the email shows a "Discount (<CODE>)" line when checkout applied a discount.

The email service does no discount math, no code matching and no case handling. It prints what checkout sends. Checkout returns `shipping_cost` and `gift_wrap_fee` undiscounted. The template never touches `shipping_cost`, so the email shows shipping exactly as sent.

This story consumes the contract defined in Story 01-checkout. If a name, type or number differs from `checkout/protos/demo.proto`, Story 01 wins.

## Acceptance criteria

1. Given an order placed with a valid code, when the order confirmation email is rendered, then the email shows the discount. (AC-9)
2. Given an order with no discount, or an order message from an older checkout without the new fields, then the email renders exactly as today. (AC-10, email slice)
3. Given an order with a valid code and a shipping cost, then the shipping amount in the email is shown as sent and is not discounted. (AC-4 as it applies to the email data)
4. The email tests cover a valid code, a lower-case code, an unknown code, no code, and that shipping is never discounted. (AC-11, email slice)

**Clarifications** (they explain the ACs above and are not new ACs):

- For a lower-case entry such as `welcome10`, checkout returns the canonical `promo_code = "WELCOME10"`. The email shows that value and does no case handling.
- For an unknown code, checkout returns no discount and `promo_code_not_recognized = true`. The email shows no discount text. The "Promo code not recognized" message is a confirmation-page item (Story 03-ui) and is not added to the email.

## File plan

All paths exist in `repo-tree/email` except `test_confirmation_discount.py`, which is new.

### `protos/demo.proto`

#### Function: `OrderResult` (message, not a function)

The email copy of `OrderResult` has fields 1 to 5 only: `order_id`, `shipping_tracking_id`, `shipping_cost`, `shipping_address`, `items`. After the line `repeated OrderItem items = 5;` add:

```proto
    Money gift_wrap_fee = 6;  // fee in shopper's currency; zero Money when not requested
    string promo_code = 7;                // canonical upper-case code that was applied; empty when none
    Money discount = 8;                   // taken off the item subtotal, shopper's currency; unset when none applied
    bool promo_code_not_recognized = 9;   // true only when a non-blank code was submitted and not applied
```

- Field 6 is existing drift: checkout has `gift_wrap_fee = 6` and this copy does not. Add it exactly as checkout has it, so the promo fields land on 7, 8 and 9 in every repo. Never use 6 for a promo field.
- Verify names, types and numbers against `checkout/protos/demo.proto` before editing, and copy checkout's final text.
- Do not add any field to `SendOrderConfirmationRequest`. It already has `OrderResult order = 2`.
- Do not sync any other drifted message, for example `PlaceOrderRequest.gift_wrap` or `GetQuoteRequest.subtotal`. They do not affect the email service.

### `demo_pb2.py` and `demo_pb2_grpc.py`

Regenerate. Do not hand-edit.

- `genproto.sh` runs `protoc -I../../protos ... ../../protos/demo.proto`, and that directory does not exist in this repo. Run the equivalent against the local file from the repo root:
  ```
  python -m grpc_tools.protoc -Iprotos --python_out=. --grpc_python_out=. protos/demo.proto
  ```
- `grpcio-tools` is not listed in `requirements.in`. Install a `grpcio-tools` release that matches the pinned `grpcio==1.76.0` and `protobuf==6.33.5` in a development environment, and do not add it to the runtime requirements. Verify the versions in `requirements.in` and `requirements.txt`.
- Expected diff in `demo_pb2.py`: the serialized descriptor in `DESCRIPTOR = _descriptor_pool.Default().AddSerializedFile(...)` and the `_serialized_start` / `_serialized_end` offsets after `_ORDERRESULT` change. A newer generator may also add version-check boilerplate.
- Expected diff in `demo_pb2_grpc.py`: no functional change, because no service changed. Boilerplate differences from a newer generator are acceptable.
- `genproto.sh` itself is not edited in this story.

### `templates/confirmation.html`

#### Function: discount block (Jinja template block, not a function)

The template has no functions. The one change is a new conditional block, inserted after the closing `</table>` of the items table and before `</body>`:

```jinja
    {%- if order.HasField('discount') %}
    <h3>Discount ({{ order.promo_code }})</h3>
    <p>-{{ order.discount.units }}.{{ "%02d" | format(order.discount.nanos // 10000000) }} {{ order.discount.currency_code }}</p>
    {%- endif %}
```

- Use `order.HasField('discount')` and not `{% if order.discount %}`. In Python protobuf an unset message field returns an empty `Money`, which is truthy in Jinja, so the second form would print a bogus discount line on every order. The Jinja environment in `email_server.py` is a plain `Environment`, not a sandbox, so calling `HasField` works.
- The amount uses the same money pattern as the item rows: `units`, a dot, `"%02d" | format(nanos // 10000000)`, a space, `currency_code`. A leading `-` marks it as taken off. Checkout sends the discount as a positive amount already rounded to 0.01.
- The `{%-` tags strip the whitespace before them. When there is no discount, the output between `</table>` and `</body>` is the same `\n  ` as today.
- Autoescape is on, because the template is `confirmation.html`, so `promo_code` is escaped.
- Do not edit the shipping lines, the address line, the items table or any other existing line. Leave the existing quirks as they are: the space in `{{ order.shipping_cost.units }}. {{ ... }}`, and the `street_address_1` / `street_address_2` references that do not exist in the proto (they render empty).
- `promo_code_not_recognized` and `gift_wrap_fee` are not rendered.

### `test_confirmation_discount.py` (new)

Template-render tests, written once under `## Tests`. They cover the following, one test each:

- valid code
- lower-case code (canonical code from checkout)
- unknown code
- no code
- shipping never discounted
- backward compatible (old message without the new fields)

They run with pytest from the repo root, because the Jinja loader path `templates` in `email_server.py` is relative to the working directory.

### Files read but not changed

- `email_server.py`:
  - The module-level `template = env.get_template('confirmation.html')` is imported by the new tests.
  - `EmailService.SendOrderConfirmation` calls `template.render(order = order)` with `order = request.order`. That is its only render call, and it already passes the whole `OrderResult`.
  - Callers of the template today: `EmailService.SendOrderConfirmation` is the only one. `EmailService.__init__` raises, and `start(dummy_mode)` always uses `DummyEmailService`, which only logs and never renders. So the discount is verified at template level only.
  - What a caller passes today: an `OrderResult` from checkout, with no promo fields set. With the new proto, `HasField('discount')` is false for those, so the output is unchanged.
- `email_client.py` (`send_confirmation_email(email, order)`): builds a `SendOrderConfirmationRequest` from the given order and needs no change.
- `test_request_id.py` and its `_order_payload()`: unchanged. The `grpcurl` JSON payload still parses against the extended proto, and the tests must still pass.
- `genproto.sh`, `Dockerfile`, `requirements.in`, `requirements.txt`, `logger.py`: unchanged.

## API changes

No new or changed public function, method, class, CLI command or endpoint in this repo. `email_server.py` is not modified.

Inbound gRPC message (additive, proto3), `hipstershop.OrderResult`, as received in `SendOrderConfirmationRequest.order`:

| Field | Type | Number | Used by the email |
|---|---|---|---|
| `gift_wrap_fee` | `Money` | 6 | Parsed, not rendered. Added only so numbering matches checkout. |
| `promo_code` | `string` | 7 | Rendered in the "Discount (<CODE>)" heading. |
| `discount` | `Money` | 8 | Rendered as the amount. Its presence is checked with `HasField`. |
| `promo_code_not_recognized` | `bool` | 9 | Parsed, not rendered. |

`SendOrderConfirmationRequest` and `EmailService.SendOrderConfirmation` keep their signatures. No new error is raised. A message from an old checkout, with none of the new fields, is accepted and renders as today.

## Data model changes

- The proto fields above. No existing field is changed or renumbered.
- Nothing is stored or persisted by this service.
- Template context: the existing `order` variable only. No new template variable is introduced.

## Algorithm

Rendering decision, per email:

1. The template renders everything as today: order id, tracking id, shipping amount, address, items table.
2. After the items table:
   - If `order.HasField('discount')` is false (no code, unknown code, or a message from an old checkout), nothing more is output. The result is byte-for-byte the same as before this story.
   - If it is true, output `<h3>Discount (<promo_code>)</h3>` and `<p>-<units>.<cents> <currency></p>`, where `cents = nanos // 10000000` formatted as two digits.

How the discount stays off shipping and gift wrapping:

- Checkout calculates the discount on the item subtotal only and returns `shipping_cost` and `gift_wrap_fee` at their full values (Story 01).
- The email does no arithmetic. The shipping lines read `order.shipping_cost` and nothing else, and the discount block reads only `order.promo_code` and `order.discount`.
- Gift wrapping is not rendered in the email today, and this story does not add it.

Worked example. Items 2 × 50.00 USD, shipping 5.00 USD, gift wrap 3.00 USD, code `welcome10` entered. Checkout returns `promo_code = "WELCOME10"` and `discount = 10.00 USD` (10% of the 100.00 item subtotal). The email shows:

- Shipping paragraph: `5. 00 USD`. The space after the dot is the existing template quirk, and it is unchanged.
- Items row: `50.00 USD`.
- New heading and line: `Discount (WELCOME10)` and `-10.00 USD`.

## Tests

Six tests in `test_confirmation_discount.py`, matching the six in the breakdown Verification Approach. Run with `python -m pytest test_confirmation_discount.py` from the repo root. Test and lint commands are not set in `repo-context/email.md`, so verify them. `pytest` is not listed in `requirements.in`, so install it in the development environment. `test_request_id.py` is unchanged and must still pass when its container is running.

Mapping of tests to acceptance criteria:

| # | Test | Story AC | Requirements AC |
|---|---|---|---|
| 1 | `test_valid_code_shows_discount` | 1 (discount shown), 4 (valid code) | AC-9, AC-11 |
| 2 | `test_lower_case_code_shows_canonical_code` | 1 (discount shown for a lower-case entry), 4 (lower-case code) | AC-9, AC-11 |
| 3 | `test_unknown_code_shows_no_discount` | 2 (no discount text), 4 (unknown code) | AC-10, AC-11 |
| 4 | `test_no_code_shows_no_discount_and_old_layout` | 2 (renders as today), 4 (no code) | AC-10, AC-11 |
| 5 | `test_shipping_never_discounted` | 3 (shipping shown as sent), 4 (shipping never discounted) | AC-4 (email data), AC-11 |
| 6 | `test_message_without_new_fields_renders_without_discount` | 2 (backward compatibility with an older checkout) | AC-10 |

Story AC 4 (test coverage) is met by tests 1 to 5, which are the five cases named in the AC. Test 6 is the backward-compatibility case the planner requires in each service.

```python
import re

import demo_pb2
from email_server import template


def _money(units, nanos=0, currency="USD"):
    return demo_pb2.Money(currency_code=currency, units=units, nanos=nanos)


def _order(**extra):
    """An order with the original fields 1-5, plus any extra fields."""
    return demo_pb2.OrderResult(
        order_id="test-order-123",
        shipping_tracking_id="track-456",
        shipping_cost=_money(5),
        shipping_address=demo_pb2.Address(
            street_address="123 Main St",
            city="Springfield",
            state="IL",
            country="USA",
            zip_code=12345,
        ),
        items=[
            demo_pb2.OrderItem(
                item=demo_pb2.CartItem(product_id="OLJCESPC7Z", quantity=2),
                cost=_money(50),
            )
        ],
        **extra,
    )


def _shipping_section(html):
    return html.split("<h3>Shipping</h3>")[1].split("<h3>Items</h3>")[0]


# AC-9, AC-11: valid code
def test_valid_code_shows_discount():
    order = _order(promo_code="WELCOME10", discount=_money(10))
    html = template.render(order=order)
    assert "Discount (WELCOME10)" in html
    assert "-10.00 USD" in html


# AC-9, AC-11: lower-case entry; checkout returns the canonical code
def test_lower_case_code_shows_canonical_code():
    # The shopper typed "welcome10"; checkout returns "WELCOME10".
    order = _order(promo_code="WELCOME10", discount=_money(10))
    html = template.render(order=order)
    assert "Discount (WELCOME10)" in html
    assert "welcome10" not in html


# AC-10, AC-11: unknown code -> no discount text
def test_unknown_code_shows_no_discount():
    order = _order(promo_code="", promo_code_not_recognized=True)
    html = template.render(order=order)
    assert "Discount" not in html
    assert "not recognized" not in html


# AC-10, AC-11: no code -> same layout as before this change
def test_no_code_shows_no_discount_and_old_layout():
    order = _order(gift_wrap_fee=_money(0), promo_code="")
    html = template.render(order=order)
    assert "Discount" not in html
    assert "</table>\n  </body>" in html


# AC-4 (email data), AC-11: shipping is shown as sent, with or without a discount
def test_shipping_never_discounted():
    without = template.render(order=_order())
    with_discount = template.render(
        order=_order(promo_code="WELCOME10", discount=_money(10))
    )
    section = _shipping_section(with_discount)
    assert section == _shipping_section(without)
    assert re.search(r"<p>5\.\s*00 USD</p>", section)


# AC-10: a message from an older checkout (fields 1-5 only) renders as today
def test_message_without_new_fields_renders_without_discount():
    wire = _order().SerializeToString()
    received = demo_pb2.OrderResult.FromString(wire)
    assert not received.HasField("discount")
    html = template.render(order=received)
    assert "#test-order-123" in html
    assert "Discount" not in html
```

Notes for the implementer:

- Expected values are fixed strings from the template format described in the discount block (two decimals, currency code). They do not depend on any other repo.
- Test 4 pins the no-discount layout with the `</table>\n  </body>` substring, which matches the current end of `confirmation.html`. This guards against `{%-` / `-%}` whitespace mistakes.
- Test 5 compares the shipping section between two renders and also checks that the shipping amount is the original `5.00 USD`. The regex accepts the existing `5. 00` spacing quirk.

## Out of scope

- Discount calculation, code matching, trimming and case handling. Story 01-checkout does these, and the email shows what checkout sends.
- Rendering `promo_code_not_recognized` or `gift_wrap_fee` in the email.
- Making the non-dummy `EmailService` path live, and fixing the `genproto.sh` path.
- Syncing other drifted proto messages in the email copy.
- The checkout form field and the confirmation page (Story 03-ui).
- Codes per customer, expiry dates, usage limits and fixed-amount discounts, as listed in `requirements.md`.
