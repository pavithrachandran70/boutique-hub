# HLD — PER-427: Where to store orders for an order history page

- Type: research only. This ticket ships no code and no repo is changed. Every RPC, record and table below is a proposal in a document.
- Question: where should orders be stored, and which service should own them?
- Sources read for context only: repo map, repo contracts, repo trees and outlines for `checkout`, `ui`, `cart-service`, `catalog`, `ship`, `payment`, `email` and `boutique`.
- Items marked **verify in `<path>`** are not visible in the outlines. A person must confirm them before building.

## 1. Current order flow (AC-1)

### 1.1 Services involved

| Service (repo) | Role in "Place Order" | RPC used |
|---|---|---|
| `ui` (frontend) | Receives the form post, takes the session ID from the request, calls checkout, renders the confirmation page | `CheckoutService.PlaceOrder` (from `placeOrderHandler`) |
| `checkout` | Orchestrates the whole order | serves `PlaceOrder` |
| `cart-service` | Holds the cart keyed by user ID, which is the session ID | `GetCart`, `EmptyCart` |
| `catalog` | Product details and prices | `GetProduct` |
| `boutique` (currency service) | Converts money to the shopper's currency | `Convert` |
| `ship` | Shipping quote and shipment | `GetQuote`, `ShipOrder` |
| `payment` | Charges the card | `Charge` |
| `email` | Order confirmation email | `SendOrderConfirmation` |

### 1.2 Sequence

The step order below comes from the function names in `checkout/main.go`: `PlaceOrder`, `prepareOrderItemsAndShippingQuoteFromCart`, `getUserCart`, `prepOrderItems`, `convertCurrency`, `quoteShipping`, `chargeCard`, `shipOrder`, `emptyUserCart` and `sendOrderConfirmation`. **Verify the exact order, and which failures abort the order, in `checkout/main.go` (`PlaceOrder`).**

```mermaid
sequenceDiagram
    participant UI as ui (placeOrderHandler)
    participant CO as checkout (PlaceOrder)
    participant CA as cart-service
    participant CT as catalog
    participant CU as currency (boutique)
    participant SH as ship
    participant PA as payment
    participant EM as email
    UI->>CO: PlaceOrder(user_id = session ID, currency, address, email, card)
    CO->>CA: GetCart(user_id)
    CO->>CT: GetProduct (per cart item)
    CO->>CU: Convert (per item price)
    CO->>SH: GetQuote
    CO->>CU: Convert (shipping cost)
    CO->>PA: Charge(total, card)
    CO->>SH: ShipOrder
    CO->>CA: EmptyCart(user_id)
    CO->>EM: SendOrderConfirmation(email, OrderResult)
    CO-->>UI: PlaceOrderResponse(OrderResult)
    UI-->>UI: render order confirmation page (templates/order.html)
```

### 1.3 Facts that matter for storage

- `checkout` returns a `PlaceOrderResponse` carrying an `OrderResult` to `ui`. `sendOrderConfirmation` takes the same `OrderResult`, so it is the natural record to keep. Its fields (order ID, tracking ID, shipping cost, address, items) and whether it carries a total are to be **verified in `checkout/protos/demo.proto`**.
- **The order is not kept after the response.** The only things left are a shipment at `ship`, a charge at `payment` and an email. `ui` renders the confirmation page from the response and forgets it. `ui` has no order history page or route today.
- `checkout` is stateless. It has no database client and no database address in its configuration. It reaches its dependencies through gRPC addresses in environment variables (`mustMapEnv`, `mustConnGRPC`).
- The shopper identity is the session ID. The `ensureSessionID` middleware in `ui` creates it, and the `sessionID(r)` helper in `handlers.go` reads it. It is passed as the `user_id` of cart calls. Whether it is also the `user_id` of `PlaceOrderRequest` is to be **verified in `ui/handlers.go` (`placeOrderHandler`)**. There are no accounts.
- `ui` also has a `logoutHandler`. What it does to the session cookie, and the cookie's lifetime, are to be **verified in `ui/middleware.go` and `ui/handlers.go`**. They decide how long a shopper's history stays reachable.
- `cart-service` supports three cart stores: `RedisCartStore`, `AlloyDBCartStore` and `SpannerCartStore`, all behind `ICartStore`. Redis is therefore one configurable backend, not a certainty. Which one the deployment uses, and whether the Redis instance persists data, are to be **verified in `cart-service/src/Startup.cs`, `cart-service/src/appsettings.json` and the deployment config**.
- The estate already has a database client: `catalog` has `loadCatalogFromAlloyDB`. Whether an AlloyDB or Spanner instance can be reused is an open question.
- Each repo carries its own copy of the proto (`protos/demo.proto` in `checkout`, `ui`, `catalog`, `ship` and `email`; `proto/demo.proto` in `boutique` and `payment`; `src/protos/Cart.proto` in `cart-service`). Any new RPC means editing the owning repo's proto and the copy in each consumer, then regenerating (`genproto.sh`).

## 2. Option comparison (AC-2)

Common assumptions for all options:

- A stored order is the `OrderResult` plus the session ID, a placement timestamp and the currency the shopper paid in.
- Card data is never stored. Only the data in `OrderResult` and the session ID are kept. Whether the email address is kept is an open question.
- By the time storage is attempted, the card is already charged and the shipment created. A storage failure must therefore not turn a paid order into an error for the shopper. This is ADR-2.

### 2.1 Summary table

| Dimension | Option 1: `checkout` owns a new DB, new list RPC | Option 2: new order service owns the data | Option 3: orders in the cart-service Redis |
|---|---|---|---|
| **1. Services and protos that change** | `checkout` (write path, store code, new `ListOrders` RPC on `CheckoutService`, edit `checkout/protos/demo.proto`, regenerate `genproto`). `ui` (new gRPC client calls on the existing `checkout` connection, handler, template, copy of the proto). No other service changes. | New repo and service with its own proto (`OrderService` with store and list RPCs). `checkout` (client, new address env var, call after success, proto copy). `ui` (new connection and address env var, handler, template, proto copy). `CheckoutService` proto unchanged. | `checkout` (a Redis client, key schema, write path). `ui` has no way to read orders from Redis, so it needs a read RPC. Either `checkout` gets a `ListOrders` RPC (as in Option 1), or `cart-service` gets order RPCs and a change to `Cart.proto` and to every `ICartStore` backend. |
| **2. New infrastructure** | One database owned by `checkout`: new instance or schema, credentials, connection config and deployment manifest changes. No new service. | A new database, plus a new service to build, containerise, deploy, configure and monitor, with its addresses wired into `checkout` and `ui`. | None in the best case. It reuses the existing Redis, which is not an order store and may be ephemeral. Possible capacity and persistence changes. `checkout` needs the Redis address and credentials. |
| **3. Store down during checkout** | Order still goes through, provided the write is made after payment and is best-effort (ADR-2). The shopper sees a normal confirmation, but that order is missing from history unless retried. If the write came before payment, checkout would fail. | Same rule: the call to the order service comes after success, with a short timeout, and its failure is logged only. The failure domain is wider (service or database down, network). Missing orders are possible as in Option 1. | If Redis is the cart store, a Redis outage already stops checkout at `GetCart`, so there is no new failure mode. The real risk is silent loss: with no persistence, a Redis restart wipes order history, and the shopper sees no error. If the cart store is AlloyDB or Spanner, this option relies on a Redis that no longer serves carts. |
| **4. How a shopper's orders are found (session ID only)** | `ListOrders(session_id)` reads orders where the stored session ID equals the key. Index on session ID. `ui` passes its own session ID. | Same lookup in the order service. `ui` reads it directly. | Key per session, for example a list or sorted set per session ID plus one value per order. The lookup is cheap but must be maintained by hand. |
| **5. Effort** | **M**: a schema, a store behind an interface, the write path, one RPC, one page, and database provisioning. | **L**: everything in Option 1, plus a new repo, service skeleton, deployment, two new client integrations and two new addresses. | **S** as direct Redis from `checkout` plus a list RPC. It grows to M if it goes through `cart-service`, because three store backends exist. The small size hides the durability and ownership risks above. |

Common to all three options: lookup is by session ID only (the ticket's constraint). History therefore means "orders placed from this browser session". It is not "my orders", and it cannot survive an expired cookie or a logout. This is listed under open questions.

### 2.2 Notes per option

**Option 1: `checkout` writes to its own database**
- Reuses the existing client of `ui` to `checkout` (`CheckoutService` is already a dependency of `ui`). There is no new service-to-service edge.
- `checkout` becomes stateful. The service can still scale horizontally, but the database must now be provisioned, backed up and kept in step with deployments.
- A store interface inside `checkout` (for example "save order" and "list orders by session") keeps the database engine replaceable. It is also the seam for a later extraction into Option 2.
- Order ID is generated by `checkout`. Writing by order ID makes retries idempotent.

**Option 2: new order service**
- Cleanest ownership: orders have an owner whose only job is order data. It would be the natural home for status, cancellations or accounts later. None of that is in scope now.
- Pays for the database that Option 1 needs, and also for a service. The cost is highest and the benefit is speculative today.
- Adds a dependency in the build order and two new addresses for deployment configuration.

**Option 3: Redis used by cart-service**
- Cheapest start, but the weakest fit. `cart-service` owns that Redis for transient carts and offers it as one of three interchangeable stores. Order history is durable user data with a different lifetime.
- Writing from `checkout` straight into another service's data store breaks the rule that only the owning service touches its data. Going through `cart-service` instead means order concepts in a cart service.
- Eviction, memory limits and restarts are tuned for carts. Order history is likely to disappear without any error.

## 3. Recommendation (AC-3)

**Recommend Option 1: `checkout` writes each order to a new database it owns and serves a new `ListOrders` RPC.**

Reasons:

1. **Right owner today.** `checkout` is where an order is created and the only place that holds the full `OrderResult`. It is also the only writer. Making it the owner needs no new service-to-service edge, because `ui` already depends on `checkout`.
2. **Cheaper than Option 2 without losing much.** Both need a durable database. Option 2 adds a service, a repo, a deployment and two integrations for a single writer and a single reader. Keep the store behind an interface in `checkout` so it can be extracted into Option 2 later if more consumers appear.
3. **Safer than Option 3.** Redis is a cart cache by design and may not persist. Order history must be durable, and its loss must not be silent. Option 3 also puts order data in another service's store, or order concepts into `cart-service`.
4. **Checkout stays safe.** With the write after success and best-effort (ADR-2), the new database cannot block or fail a paid order.

Trade-offs accepted: `checkout` becomes stateful, history can be missing for orders whose write failed, and history is limited by the session ID's lifetime.

### Open questions a person must answer before building

1. **Session lifetime and logout.** How long does the session cookie live, and what does `logoutHandler` do to it? If the cookie is dropped, the shopper loses access to old orders. Is "orders from this browser session" an acceptable meaning of order history? Verify in `ui/middleware.go` and `ui/handlers.go`.
2. **Which database?** Can an existing AlloyDB or Spanner instance already used by `catalog` or `cart-service` be reused, or is a new instance needed? Who provisions and backs it up?
3. **Missed writes.** Is a silently missing order acceptable, or is a retry or outbox needed? If the write fails, should it only be logged, or retried in the background?
4. **Personal data and retention.** Orders hold name, address and possibly email. Is storing them allowed, for how long, and is deletion needed? Is the email address kept at all?
5. **Security of the lookup.** gRPC services here have no caller authentication, so any internal caller can list any session's orders. Is that acceptable, given that the session ID acts as a bearer secret?
6. **Record contents.** Does `OrderResult` carry a total, or must `checkout` add one for the history page? What currency is shown? Verify the fields in `checkout/protos/demo.proto`.
7. **Cart store in use.** Which cart store do the deployments run (Redis, AlloyDB or Spanner), and does that Redis persist? This is only needed if Option 3 is revisited. Verify in `cart-service/src/Startup.cs` and the deployment config.
8. **Retry safety.** Can `PlaceOrder` be retried by the frontend? If so, order IDs must be stable per attempt so the write is idempotent. Verify in `checkout/main.go`.

## 4. Components and contracts for the recommended option

All items below are **proposals**. Nothing here is implemented by this ticket.

### 4.1 Components

```mermaid
flowchart LR
    UI[ui] -->|PlaceOrder| CO[checkout]
    UI -->|ListOrders session_id| CO
    CO --> OS[(Order database - new)]
    CO --> CA[cart-service]
    CO --> CT[catalog]
    CO --> CU[currency]
    CO --> SH[ship]
    CO --> PA[payment]
    CO --> EM[email]
```

| Component | Change |
|---|---|
| `checkout` | New order store behind an interface. Save after the order succeeds, and never fail the order on a save error. New `ListOrders` handler. |
| Order database | New. Engine and hosting are an open question. |
| `ui` | New order history route, handler and template, plus a link from the header. Calls `ListOrders` with `sessionID(r)`. |
| Proto copies | `checkout/protos/demo.proto` gets the new RPC and messages. `ui/protos/demo.proto` gets the same copy, and each repo regenerates `genproto`. Other repos' copies are left alone, as they do not call it. |

### 4.2 Proposed contract (sketch, not final)

- RPC on `CheckoutService`: `ListOrders(ListOrdersRequest) returns (ListOrdersResponse)`.
- `ListOrdersRequest` has `user_id` (the session ID, consistent with the other `user_id` fields in the proto).
- `ListOrdersResponse` has a repeated list of stored orders, newest first. Each stored order holds the `OrderResult`, the placement time and the currency code.
- An unknown or empty session returns an empty list, not an error.
- Field names, numbers and paging are decided in the follow-up ticket.

### 4.3 Proposed data record

One record per order, keyed by order ID. Contents: order ID, session ID (indexed), placement time, currency code, shipping address, tracking ID, shipping cost, line items with cost, and optionally the total. No card data. Ordering: newest first by placement time. Retention is an open question.

## 5. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Write fails after the card is charged | Order missing from history, no shopper-facing error | Best-effort write with a short timeout, error logging and metrics. Decide on retry or outbox (open question 3). |
| Session ID lost or expired | Shopper cannot see old orders | Accept for now and state it on the page. Accounts are out of scope. |
| Anyone with a session ID can list its orders | Privacy exposure | `ui` passes only its own session ID. Open question 5. |
| Personal data stored | Compliance and retention duties | Open question 4. Keep no card data. |
| `checkout` becomes stateful | Operational burden, new dependency at startup | Do not make database availability a startup or health requirement for placing orders. Operate it as a separate step. |
| Proto copies drift between repos | Mismatched generated code | Change only `checkout` and `ui` copies, regenerate both, and release together. |
| Duplicate orders from retries | Two history entries for one purchase | Key by order ID and upsert. |

## 6. Architecture decision records

**ADR-1: `checkout` owns order storage (Option 1).**
- Status: proposed.
- Decision: store orders in a new database owned by `checkout`, behind a store interface, with the list RPC on `CheckoutService`.
- Alternatives: a new order service (Option 2, larger, speculative benefit). The cart-service Redis (Option 3, wrong owner, durability unknown).
- Consequence: `checkout` becomes stateful. Extraction to a separate service stays possible through the interface.

**ADR-2: The order write is best-effort and comes after payment succeeds.**
- Status: proposed.
- Decision: a failed write is logged and never changes the shopper's result.
- Consequence: history can lack an order. Decision on retry or outbox is open question 3.

**ADR-3: Orders are found by session ID only.**
- Status: proposed.
- Decision: the lookup key is the session ID, passed as `user_id`. No accounts or login are introduced.
- Consequence: history lasts as long as the session cookie. Lifetime is open question 1.

**ADR-4: No card data is stored.**
- Status: proposed.
- Decision: the record is built from the order result, never from `CreditCardInfo`.
- Consequence: the history page cannot show card details.

## 7. Proposed follow-up tickets (AC-4)

For the recommended Option 1:

1. **Decide order store engine, retention and data-protection rules** — answer open questions 2, 4 and 5 and record the choice.
2. **Provision the order database and wire its config into `checkout`** — create the instance or schema, credentials, environment variables and deployment changes.
3. **checkout: persist the order after a successful PlaceOrder** — define the order record, a store interface and an implementation, save by order ID, and treat failure as non-fatal.
4. **checkout: add a `ListOrders` RPC to `CheckoutService`** — edit `checkout/protos/demo.proto`, regenerate `genproto`, and return a session's orders, newest first.
5. **ui: add the Order history page** — sync the proto copy and regenerate, add the route, handler and template, and call `ListOrders` with the session ID.
6. **Add tests and observability for order storage** — cover save success, save failure that still returns a successful order, empty history, and metrics and logs for failed writes.

## 8. Acceptance criteria coverage

| AC | Where covered |
|---|---|
| AC-1 | Section 1 (services, flow, and that the order is not stored after the response) |
| AC-2 | Section 2 (all five dimensions for all three options, with S/M/L) |
| AC-3 | Section 3 (one recommendation, reasons, open questions) |
| AC-4 | Section 7 (six follow-up tickets with a title and one line each) |
| AC-5 | No repo is changed by this ticket. This document is the only output. |
