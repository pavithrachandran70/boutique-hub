# Merged plan — PER-428

Execution order (1 ticket(s)):

1. `01`

Specs (1): `specs/01.md`

---

## Spec `specs/01.md`

# Tech stub — 01: Decide how the currency service should get up-to-date exchange rates

- Type: spike (research only). No code changes in any repo.
- Deliverable: the HLD for this ticket (`hld.md`). This stub only fixes the stack facts, contracts, file touch list and risks the HLD relies on.
- Acceptance criteria: AC-1 to AC-5, with the same wording and count as `requirements.md`.

## 1. Stack

`repo-context/*` for `boutique`, `checkout` and `ui` gives only base branch and remote. Its stack, test and lint fields are empty. The facts below come from `repo-tree` and `repo-outline`. Where the real files must be read to confirm a point, the text says "verify in `<path>`".

| Repo | Role in this ticket | Stack (derived) | Access |
|---|---|---|---|
| `boutique` | Hosts `CurrencyService` (`Convert`, `GetSupportedCurrencies`) | Node.js. `package.json`, `server.js` and `client.js`. gRPC via `@grpc/grpc-js` and `@grpc/proto-loader`. `pino` logging. OpenTelemetry. Container image from `Dockerfile` (`EXPOSE 7000`, `node server.js`). Contract in `proto/demo.proto`. No deployment manifests in the tree. | Read-only |
| `checkout` | Caller of `Convert` | Go gRPC service (`main.go`, `go.mod`, `genproto/`, `money/`). | Read-only |
| `ui` | Caller of `Convert` and `GetSupportedCurrencies` | Go HTTP frontend (`handlers.go`, `rpc.go`, `main.go`, `templates/`, `money/`). | Read-only |

## 2. What the current code does (basis for HLD section 1, AC-1)

### 2.1 Rate source

- `data/currency_conversion.json` holds the rates as a map of currency code to a **string** value, for example `"EUR": "1.0"` and `"JPY": "126.40"`. EUR is the base, with `"1.0"`.
- `_getCurrencyData` in `server.js` reads the file with `require('./data/currency_conversion.json')`. Node caches `require`d modules, so the table is effectively loaded once per process.
- `getSupportedCurrencies` returns `Object.keys(data)`, so the supported list is the table's key set.
- `convert` runs in two steps:
  - It divides `from.units` and `from.nanos` by `data[from.currency_code]` to get euros, and rounds the nanos.
  - It multiplies the euros by `data[request.to_code]`, floors the units and nanos, and sets `currency_code` to the target.
  - Both steps use `_carry` for unit/nano carry.
- `convert` wraps its work in `try/catch`, but an unknown currency code only yields `undefined` and `NaN` and does not throw. Any loader change must validate the table itself.
- `Dockerfile` does `COPY . .`, so the table ships inside the image. This is why rates change only with a release.

### 2.2 Callers and call frequency (verify each count at the call site)

| Caller | Where | Calls |
|---|---|---|
| `ui` | `convertCurrency` in `rpc.go` | `Convert` per price: each product in `homeHandler`, each result in `searchHandler`, the product price in `renderProductPage`, each cart line, the shipping quote and the "remaining for free shipping" amount (when below the threshold) in `viewCartHandler`, and the same cart-line and shipping conversions again in the `InvalidArgument` re-render inside `placeOrderHandler`. `getShippingQuote` in `rpc.go` converts the shipping cost. |
| `ui` | `getCurrencies` in `rpc.go` | `GetSupportedCurrencies` on the pages that render the currency selector (`homeHandler`, `renderProductPage`, `viewCartHandler`, and `placeOrderHandler` in its error paths). |
| `checkout` | `convertCurrency` in `main.go` | `Convert` inside `PlaceOrder`, as follows: one per cart line in `prepOrderItems`, one for the shipping cost in `prepareOrderItemsAndShippingQuoteFromCart`, and one for the gift-wrap fee when `GiftWrap` is set. |

- `ui` has a constant `avoidNoopCurrencyConversionRPC = false`, so even USD→USD prices go to the service.
- Neither caller keeps its own rate cache. Both convert independently, with `ui` at cart-render time and `checkout` again at `PlaceOrder`.
- The amount charged is computed in `checkout` (`PlaceOrder`, then `chargeCard`), not taken from the cart page.
- Timeouts that matter for the latency comparison:
  - `searchHandler` wraps its calls in a 3 s timeout (`searchTimeout`).
  - Other `Convert` calls inherit the request context with no extra timeout. Verify in `rpc.go` and `main.go`.

## 3. Schema / API contracts

### 3.1 Existing contracts (unchanged by this ticket, AC-5)

| Contract | Provider | Consumers | Change |
|---|---|---|---|
| `grpc::CurrencyService::Convert` (`CurrencyConversionRequest{from, to_code}` → `Money`) | `boutique` (`server.js`, `convert`) | `checkout` (`main.go`), `ui` (`rpc.go`) | None |
| `grpc::CurrencyService::GetSupportedCurrencies` (`Empty` → `GetSupportedCurrenciesResponse{currency_codes}`) | `boutique` (`server.js`, `getSupportedCurrencies`) | `ui` (`rpc.go`) | None |
| Rate table `data/currency_conversion.json` (code → string rate, EUR base) | `boutique` | `boutique` only | None |
| gRPC health check (`check`) | `boutique` | platform | None |

### 3.2 Contracts the HLD may propose (follow-up tickets only; nothing built here)

| Proposed item | Shape (outcome, not syntax) | Owner ticket |
|---|---|---|
| Rate document | One JSON document with base currency, as-of timestamp, source name and a code → rate map. It stays close to the existing table so the loader change is small. | Follow-up 1 (reader), 2 (writer) |
| Rate-set version on `Convert` | Optional field carried from the cart page to `PlaceOrder`. This is a proto change in `boutique`, `checkout` and `ui`, and is made only if open question 4 requires an exact guarantee. | Follow-up 4 |

## 4. File touch list (from repo-tree)

This ticket changes no repo file (AC-5).

| Path | Change |
|---|---|
| `boutique/*` (including `server.js`, `data/currency_conversion.json`, `Dockerfile`, `proto/demo.proto`) | None. Read-only context. |
| `checkout/*` (including `main.go`, `protos/demo.proto`) | None. Read-only context. |
| `ui/*` (including `rpc.go`, `handlers.go`, `main.go`, `protos/demo.proto`) | None. Read-only context. |
| `specs/01.md` (this file) and the HLD in the ADLC spec workspace | Written. These are the only outputs (AC-1 to AC-4). |

For information only, the later build tickets would touch these existing paths (not part of this ticket):

- `boutique/server.js`, `boutique/data/currency_conversion.json`, `boutique/package.json` and `boutique/Dockerfile`.
- Only if a rate-set version is needed: `boutique/proto/demo.proto`, `checkout/protos/demo.proto` with `checkout/genproto/*`, and `ui/protos/demo.proto` with `ui/genproto/*`.
- The job, the store and the secrets have no home in the current trees. The repos show no deployment manifests, so their location is an open question.

## 5. HLD content the stub commits to

The HLD covers, in this order:

1. Current flow (AC-1), from section 2 above.
2. A comparison of options 1, 2 and 3 on the six criteria, with all 18 cells filled (AC-2). The criteria are freshness, rate source down, latency on the product page and at checkout, new infrastructure or secrets, cart price vs charge, and effort as S/M/L.
3. Exactly one recommendation with reasons (AC-3). The current HLD recommends option 2, the daily scheduled job and store, with the bundled table kept as the fallback.
4. Open questions (AC-3): at least the rate provider and the acceptable staleness. The current HLD also lists the store and job location, how exact cart/charge consistency must be, the sanity threshold, and refreshing the bundled table.
5. Follow-up tickets, each with a title and one line (AC-4). The current HLD proposes six.

## 6. Tests (5 checks, same as the story)

| # | Check | Verifies |
|---|---|---|
| 1 | The HLD describes the current conversion: rate source, callers (frontend and checkout) and call frequency | AC-1 |
| 2 | All three options are assessed on all six criteria, with no cell left empty | AC-2 |
| 3 | The HLD ends with exactly one recommendation, its reasons, and the open questions | AC-3 |
| 4 | Each proposed follow-up ticket has a title and one line, and together they cover building the recommended option | AC-4 |
| 5 | The diff in every repo contains no code changes | AC-5 |

## 7. Risks

| Risk | Effect | Mitigation |
|---|---|---|
| The HLD states call frequencies without reading the call sites | The latency and cache-miss analysis is wrong. | Count calls per page and per order from the call sites listed in 2.2. Mark any figure that is not confirmed as "verify". |
| `ui` and `checkout` convert at different moments | The cart page and the charge can differ once rates change at runtime. | The HLD must answer this per option. Options 1 and 2 introduce the risk. Option 3 keeps it only in a short rolling-deploy window. |
| The `require` cache means a rate file edited at runtime is never reloaded | A naive "update the file" design looks fresh but is not. | State it in the HLD. The follow-up loader ticket replaces the one-time `require`. |
| Option 1 puts a third party in the checkout path (several `Convert` calls per `PlaceOrder`, plus gift wrap) | Provider downtime or slowness breaks product pages and orders. | The latency and rate-source-down cells must reflect per-line conversion counts. A fallback and single-flight are required if option 1 were chosen. |
| `convert` yields `NaN` for an unknown code instead of an error | A bad rate document silently yields wrong prices. | Follow-up tickets must validate the rate document before use. |
| Rate provider and staleness are not decided here | Build tickets start on assumptions. | List both as open questions for a person (AC-3). |
| No deployment manifests in the repo trees | Scheduler, store and secret location cannot be named. | Record it as an open question and as a dependency of the infrastructure follow-up ticket. |
| Reviewer mistakes the proposed files and components for changes made | AC-5 appears violated. | State that the only outputs are the spec documents. All new components are proposals for follow-up tickets. |
| Stack facts in `repo-context` are empty | The HLD might invent a stack. | Take the stack only from `repo-tree` and `repo-outline`, as in section 1. Write "verify in `<path>`" where unsure. |

## 8. Out of scope

- Implementing any of the three options, or replacing the fixed exchange rates.
- Choosing the rate provider or the acceptable staleness.
- Changing the currency service, `checkout`, `ui` or any other repo.
- Changing which currencies are supported (`whitelistedCurrencies` in `ui/main.go` and the table keys), or how prices are displayed.

---

# Story summaries

- `01-ads-service`: Story: PER-428 — Decide how the currency service should get up-to-date exchange rates

---

_Single-ticket pack: order is trivial (no multi-split)._
