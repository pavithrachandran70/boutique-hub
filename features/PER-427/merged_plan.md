# Merged plan — PER-427

Execution order (1 ticket(s)):

1. `01`

Specs (1): `specs/01.md`

---

## Spec `specs/01.md`

# Tech stub: PER-427, where to store orders for an order history page (ticket `01`)

- Type: research only. This ticket ships no code, and no repo is changed.
- Output of the ticket: the HLD document (flow, option comparison, one recommendation, open questions, follow-up tickets).
- Recommended option carried by the HLD: **Option 1**, where `checkout` writes orders to a new database it owns and serves a new list RPC.
- Everything under "Contracts" and "Indicative file map" is a proposal for follow-up tickets. It is not implemented here.

## 1. Stack

Every `repo-context/<repo>.md` is still the placeholder text ("Describe this repo's stack, layout, and constraints") with empty test and lint commands. The stack below is therefore read from `repo-tree` and `repo-outline`, and the ticket does not change it.

| Repo | Language and runtime (from tree and outline) | Role for this ticket |
|---|---|---|
| `checkout` | Go (`main.go`, `go.mod`, `genproto/*.pb.go`, `money/`); gRPC; logrus | Candidate order owner (Option 1). `checkoutService.PlaceOrder` is the write point. |
| `ui` | Go (`handlers.go`, `main.go`, `middleware.go`, `go.mod`), HTML templates in `templates/*.html`, gRPC clients | Order confirmation page today. It would host the order history page. |
| `cart-service` | C# / .NET (`src/*.cs`, `cartservice.csproj`). `ICartStore` has `RedisCartStore`, `AlloyDBCartStore` and `SpannerCartStore`. | Context for Option 3. Redis is one configurable cart store, not the only one. |
| `catalog` | Go; has `loadCatalogFromAlloyDB` | Shows an AlloyDB client already exists in the estate. |
| `ship`, `payment`, `email`, `boutique` | Go, Node.js, Python and Node.js respectively | Called by `checkout`. No change in any option. |

- Service-to-service protocol is gRPC with proto3, package `hipstershop`.
- Each repo holds its own copy of the proto: `protos/demo.proto` in `checkout`, `ui`, `catalog`, `ship` and `email`; `proto/demo.proto` in `boutique` and `payment`; `src/protos/Cart.proto` in `cart-service`.
- The Go repos regenerate stubs with `genproto.sh` (`protoc` with `go` and `go-grpc` plugins into `./genproto`).
- Test and lint commands are not defined in `repo-context`. Follow-up tickets must find them in each repo.

## 2. Current flow (facts to put in HLD §1)

The facts are taken from the repo map, repo contracts, `checkout/protos/demo.proto` and `ui/handlers.go`.

1. A shopper posts the form. `ui` `placeOrderHandler` reads the form fields and validates them with `validator.PlaceOrderPayload`. It generates a `request_id`, sends it as `x-request-id` metadata, and calls `CheckoutService.PlaceOrder`. It passes `UserId: sessionID(r)`, so the user ID is the session ID (verified in `ui/handlers.go`).
2. `checkout` `PlaceOrder` uses these functions: `prepareOrderItemsAndShippingQuoteFromCart`, which calls `getUserCart`, `prepOrderItems` and `quoteShipping`, then `chargeCard`, `shipOrder`, `emptyUserCart` and `sendOrderConfirmation`. The services called are:
   - `cart-service` (`GetCart`, `EmptyCart`)
   - `catalog` (`GetProduct`)
   - the `boutique` currency service (`Convert`)
   - `ship` (`GetQuote`, `ShipOrder`)
   - `payment` (`Charge`)
   - `email` (`SendOrderConfirmation`)
3. `checkout` returns `PlaceOrderResponse{order: OrderResult}`. `ui` renders `templates/order.html` using `.order` and `.total_paid`.
4. After step 3 nothing keeps the order. `checkout` has no database client, and `ui` has no history route.

The exact order of the calls and which failures abort the order must be confirmed in `checkout/main.go` (`PlaceOrder`). The outline lists function names only. The HLD already flags this.

## 3. Contracts

### 3.1 What exists today (read from the proto copies)

```proto
message OrderResult {
    string   order_id = 1;
    string   shipping_tracking_id = 2;
    Money    shipping_cost = 3;
    Address  shipping_address = 4;
    repeated OrderItem items = 5;
    Money    gift_wrap_fee = 6;   // present in checkout and ui copies only
}
message PlaceOrderRequest {
    string user_id = 1;           // = ui sessionID(r)
    string user_currency = 2;
    Address address = 3;
    string email = 5;
    CreditCardInfo credit_card = 6;
    bool gift_wrap = 7;           // present in checkout and ui copies only
}
```

- `OrderResult` has **no total, no timestamp and no currency field**. Per-item `cost` and `shipping_cost` are `Money`, which carries its own currency code.
- The confirmation page's `total_paid` is computed in `ui` and is not in the response. The history page therefore needs one of: a total stored by `checkout`, a field added to the stored record, or a recomputation in `ui`. This goes into the HLD record contents and open question 6. Confirm where `total_paid` is computed in `ui/handlers.go` (`placeOrderHandler`).

### 3.2 Proposed (sketch for Option 1, not final)

```proto
// on CheckoutService
rpc ListOrders(ListOrdersRequest) returns (ListOrdersResponse) {}

message ListOrdersRequest  { string user_id = 1; }              // session ID
message StoredOrder        { OrderResult order = 1;
                             /* placement time, currency code, optional total: names/numbers decided in follow-up */ }
message ListOrdersResponse { repeated StoredOrder orders = 1; } // newest first
```

- An unknown or empty session returns an empty list, not an error.
- Field numbers and paging are decided in the follow-up ticket.

### 3.3 Proposed stored record (one per order, keyed by `order_id`)

- Fields: `order_id`, session ID (indexed), placement time, currency code, shipping address, tracking ID, shipping cost, line items with cost, gift wrap fee, and optionally a total.
- Card data is never stored.
- Whether the email address is stored is open.
- Retention is open.
- Writing by `order_id` is an upsert, so retries do not create duplicates.

### 3.4 Failure rule (ADR-2 in the HLD)

The write happens after payment and shipment succeed, with a short timeout. A failure is logged and counted, and never changes the `PlaceOrder` result.

## 4. File touch list

### 4.1 This ticket

| Path | Action |
|---|---|
| ADLC artifact folder: `hld.md` (output path from the ADLC artifact folder, outside any code repo) | Written by the architect step |
| `specs/01.md` | This stub |
| Any file in `boutique`, `shop-assistant-service`, `recommendation-service`, `cart-service`, `ads-service`, `catalog`, `email`, `ship`, `payment`, `checkout`, `ui` | **No change (AC-5)** |

### 4.2 Indicative map for the follow-up tickets (Option 1, not part of this ticket)

Paths come from `repo-tree`. New file names are left to the follow-up tickets.

| Repo | Existing files likely touched | New files |
|---|---|---|
| `checkout` | `protos/demo.proto`, `genproto/demo.pb.go`, `genproto/demo_grpc.pb.go` (regenerated), `main.go` (`PlaceOrder`, `checkoutService`, `main`, env mapping with `mustMapEnv`), `main_test.go` | order store interface and implementation, store tests, deployment config (location not in repo tree) |
| `ui` | `protos/demo.proto`, `genproto/*` (regenerated), `handlers.go`, `main.go` (route registration; verify), `templates/header.html` (link), `handlers_test.go` | `templates/order_history.html` (name proposed), possibly styles in `static/styles/` |
| Other repos | none. Their proto copies are not edited, because they do not call `ListOrders`. | none |

## 5. Risks

| Risk | Why it matters | Handling |
|---|---|---|
| Write fails after the card is charged | The order is missing from history and the shopper sees no error | Best-effort write, short timeout, logs and metrics. Retry or outbox is open question 3. |
| Session ID lifetime and logout | History is lost when the cookie goes. `ui` has a `logoutHandler` and `ensureSessionID` middleware whose behaviour is not visible in the outlines. | Open question 1. Verify in `ui/middleware.go` and `ui/handlers.go`. |
| Proto copies already differ between repos | `ui` and `catalog` have `SearchProductsRequest.category`. `checkout`, `ship` and `ui` have `GetQuoteRequest.subtotal`. `checkout` and `ui` have `gift_wrap` and `gift_wrap_fee`. `boutique`, `email` and `payment` have none of these. A careless sync could drop fields. | Edit only the `checkout` and `ui` copies, regenerate both, and add the new messages only. Release the two together. |
| `OrderResult` lacks a total, a timestamp and a currency field | The history page cannot show "total paid" from the stored data alone | Decide in the record-design ticket (open question 6). |
| Unauthenticated list RPC | Anyone with a session ID, or any internal caller, can list that session's orders | `ui` passes only its own session ID. Open question 5. |
| Personal data in the store | Address and possibly email are stored, so retention and deletion duties apply | Open question 4. No card data. |
| `checkout` becomes stateful | New dependency, backups, config | Database availability must not block starting `checkout` or placing orders. |
| Cart store unknown (Redis, AlloyDB or Spanner) | Only matters if Option 3 is revisited | Open question 7. Verify in `cart-service/src/Startup.cs` and `appsettings.json`. |
| Duplicate orders on retry | Two history entries for one purchase | Key by `order_id`. Open question 8. |

## 6. HLD structure and acceptance-criteria checks

The HLD sections stay as already written. There are 5 review checks, one per AC, matching `requirements.md` and the story.

| # | Check | AC |
|---|---|---|
| 1 | The HLD's flow section runs from "Place Order" to the confirmation page, names `ui`, `checkout`, `cart-service`, `catalog`, `boutique` currency, `ship`, `payment` and `email`, and states that the order is not kept | AC-1 |
| 2 | The comparison has a filled cell for each of the 3 options on each of the 5 dimensions, with an S, M or L size (Option 1 = M, Option 2 = L, Option 3 = S, rising to M via `cart-service`) | AC-2 |
| 3 | The HLD ends with exactly one recommendation (Option 1), its reasons, and the open questions | AC-3 |
| 4 | The HLD lists 6 follow-up tickets, each with a title and one line | AC-4 |
| 5 | No commit or pull request from this ticket touches a code repo | AC-5 |

## 7. Follow-up tickets proposed in the HLD (titles)

1. Decide order store engine, retention and data-protection rules.
2. Provision the order database and wire its config into `checkout`.
3. `checkout`: persist the order after a successful `PlaceOrder`.
4. `checkout`: add a `ListOrders` RPC to `CheckoutService`.
5. `ui`: add the Order history page.
6. Add tests and observability for order storage.

## 8. Out of scope

- Building the Order history page, the storage, the new RPC or any proto change.
- Shopper accounts or login.
- Changes to how `checkout` places, charges, ships or emails an order.
- Options beyond the three in the ticket.

---

# Story summaries

- `01-ads-service`: Story: Decide where orders are stored and which service owns them (PER-427)

---

_Single-ticket pack: order is trivial (no multi-split)._
