# HLD — PER-428: Decide how the currency service should get up-to-date exchange rates

- Type: spike (research only). No code changes in any repo.
- Stack context: the currency service lives in the `boutique` repo (Node.js, gRPC via `@grpc/grpc-js`, `pino` logging). The callers are `checkout` and `ui`, both Go gRPC services. All three are **read-only context** for this ticket.
- Deliverable: this document. It covers AC-1 to AC-5 and ends with one recommendation, open questions and proposed follow-up tickets.

## 1. Current conversion flow (AC-1)

### 1.1 Where the rates come from

- The currency service is the `boutique` repo. `server.js` registers `CurrencyService` with two methods, `GetSupportedCurrencies` and `Convert`, plus the gRPC health check (`check`).
- The rates are a fixed table in `data/currency_conversion.json`. It is read by `_getCurrencyData` in `server.js`, which does `require('./data/currency_conversion.json')`.
- Nothing updates the table at runtime. It changes only when someone edits the file and ships a release. This is the cause of the drift for EUR, GBP and JPY.
- Node caches `require`d JSON for the life of the process, so the table is effectively loaded once per process. This matters for options 1 and 2, which need rates that change while the process runs.
- `convert` takes a `Money` and a target currency code. It first converts the amount to euros using the `from` currency's entry, then converts the euros to the target currency using that currency's entry. It uses `_carry` to normalise units and nanos (nanos = 10⁻⁹ units).
- The table therefore appears to be a set of rates relative to one base currency (EUR). **Verify the exact format and base in `data/currency_conversion.json` and `convert` in `server.js`.**
- `GetSupportedCurrencies` returns the currency codes found in the same table.

### 1.2 Who calls the currency service, and how often

| Caller | Call | Where (by name) | Frequency (verify at call sites) |
|---|---|---|---|
| `ui` | `Convert` | `convertCurrency` in `rpc.go`, used by the page handlers in `handlers.go` (`homeHandler`, `searchHandler`, `productHandler`/`renderProductPage`, `viewCartHandler`, `placeOrderHandler`) | One call per price rendered. A list page converts each product on the page. The cart page converts each cart line, and probably the shipping quote and recommendations. Each page view therefore makes several `Convert` calls. |
| `ui` | `GetSupportedCurrencies` | `getCurrencies` in `rpc.go`, feeding the currency selector via `injectCommonTemplateData` | Probably once per page render, because the selector is in the common header. |
| `checkout` | `Convert` | `convertCurrency` in `main.go`, called from `prepOrderItems` (item prices) and from the shipping-quote path (`prepareOrderItemsAndShippingQuoteFromCart` / `quoteShipping`) | One call per cart line plus the shipping quote, once per `PlaceOrder`. |

- The `ui` repo imports `CurrencyService` for `Convert` and `GetSupportedCurrencies`. The `checkout` repo imports it for `Convert` only. This follows the repo map and contracts.
- The exact count per page and per order must be confirmed by reading those call sites. This HLD does not assume more than the list above.
- Both callers convert **independently**. `ui` converts when the cart page is rendered. `checkout` converts again, from the cart contents, when `PlaceOrder` runs. The totals are summed with the `money` package (`Sum`) in `checkout`. The amount charged is built from the numbers `checkout` computes, not from what the shopper saw.
- Today both conversions use the same static table, so they always agree. This is the property that options 1 and 2 put at risk.

```mermaid
flowchart LR
  UI[ui: page handlers] -- "Convert xN per page, GetSupportedCurrencies" --> CS[boutique: CurrencyService]
  CO[checkout: PlaceOrder] -- "Convert per cart line + shipping quote" --> CS
  CS --> T[(data/currency_conversion.json<br/>loaded once per process)]
```

## 2. Options compared (AC-2)

Assumptions behind the estimates. Timings are rough and unmeasured.

- Round trip to an external rate API: about 100–500 ms.
- Intra-cluster gRPC call: a few ms.
- Several currency-service replicas may run.
- Rate providers publish new rates at most hourly (free tiers often daily).

| Criterion | Option 1: external API per conversion + TTL cache | Option 2: daily scheduled job + store, no outside calls on conversion | Option 3: fixed table, manual update per release |
|---|---|---|---|
| **Freshness** | As fresh as the cache TTL and the provider's update rate, typically minutes to an hour. | Up to about 24 h old, plus job delay. Can be made more frequent by changing the schedule. | As old as the last release, weeks or months. Does not fix the drift, only resets it. |
| **Rate source down** | A cache hit still works. After expiry, or on a cold start or new replica, a conversion fails unless there is a fallback. Without one, the product page and the checkout both break, so the third party sits in the checkout path. Needs stale-if-error plus the bundled table as a last resort. | Not affected. Conversions read only the local store. If the job fails, the last stored rates keep serving and only get older. Needs an alert on rate age. | Not applicable: there is no rate source. Prices and checkout always work. |
| **Added latency, product page** | Adds one outside call on the request that finds the cache expired, and every cold replica pays it. A page with N prices could trigger N concurrent misses without single-flight. Otherwise the cache hit adds about nothing. | None. Memory reads. | None. |
| **Added latency, checkout** | Same as the product page. A cache miss adds about 100–500 ms, and checkout makes one `Convert` per cart line plus one for shipping, so it can multiply without single-flight. | None. | None. |
| **New infrastructure / secrets** | API key (secret) for the provider. Outbound internet egress from the currency service. No scheduler or storage. | A scheduler (for example a CronJob), a storage place the service reads (object, volume, config store or cache), and an API key held only by the job. The currency service needs read access to the store. | None. |
| **Cart price vs checkout charge can differ?** | Yes, and more often than the others. The cache can expire between cart view and `PlaceOrder`. With several replicas, each has its own cache, so two calls seconds apart can hit different rates. Prevent this with one shared snapshot with a version/as-of stamp, and a rate set that is only replaced at fixed times. | Yes, but only across the daily switch-over. All replicas read one store, and the value changes once a day. Prevent this by switching at a quiet time, by keeping the previous rate set valid for a grace window, and optionally by carrying a rate-set version from cart to checkout (see 4.3). | No. Both always use the same table. A rolling deploy can briefly serve two versions, but that is a rare, short window. |
| **Effort** | **M.** Provider client, TTL cache with single-flight and stale-if-error, fallback, secret handling and tests. Cart/checkout consistency work comes on top (M–L). | **M.** New job, store, loader with reload in the service, fallback and alerting. Mostly infra and wiring. | **S** per release, but a recurring manual chore that is easy to forget. |

## 3. Recommendation (AC-3)

**Recommended: Option 2.** A scheduled job fetches rates once a day and stores them. The currency service reads them from that store, and its bundled `data/currency_conversion.json` stays as the last-known-good fallback.

Reasons:

1. **Checkout never depends on a third party at runtime.** Option 1 puts an external API in the path of every product page and every order. Option 2 keeps conversions as in-process reads, so no latency is added and an outage only makes rates older.
2. **It limits cart/checkout divergence to one known moment.** The rates change once a day at a time we choose, instead of any time a cache expires on any replica. That makes the cart vs charge problem solvable with a small grace window.
3. **It actually fixes the ticket's problem.** Option 3 leaves drift in place and relies on a manual chore.
4. **The change stays inside the currency service, and its contract does not have to change.** `Convert` and `GetSupportedCurrencies` keep their signatures. Only where `server.js` gets its data changes.
5. **The cost is bounded.** One scheduler, one small store and one secret. The secret lives only in the job.

Trade-off accepted: rates can be up to about a day old. The schedule can be made more frequent without redesign if the business needs it.

### 3.1 Proposed target design (for follow-up tickets; nothing built here)

```mermaid
flowchart LR
  P[(Rate provider)] --> J[Scheduled job<br/>new, daily]
  J -- "validate, then atomic write" --> S[(Rate store)]
  S -- "periodic reload" --> CS[boutique: CurrencyService<br/>in-memory snapshot]
  B[(bundled data/currency_conversion.json<br/>fallback)] -.-> CS
  UI[ui] --> CS
  CO[checkout] --> CS
```

- **Rate document (proposed, new).** One JSON document with the base currency, an as-of timestamp, a source name and a map of currency code to rate. It keeps the existing table's shape where possible so the loader change stays small. Add the as-of timestamp and the source name.
- **Loader behaviour (outcome, not syntax).**
  - Replace the one-time `require` in `_getCurrencyData` with a snapshot held in memory and refreshed on a schedule.
  - If the store is unreadable or the document is invalid, keep the current snapshot.
  - If there is no snapshot at startup, use the bundled table.
- **Job behaviour.**
  - Reject a fetch if currencies are missing, a rate is zero or negative, or a rate moved more than a threshold from the previous set (the threshold is an open question).
  - Write atomically so the service never reads a half-written file.
- **Observability.** Log or expose the rate set's as-of age and the source in use (store vs bundled). Alert when the age exceeds the acceptable staleness.

## 4. Contracts, risks and decisions

### 4.1 Contracts

| Contract | Change |
|---|---|
| `CurrencyService.Convert` / `GetSupportedCurrencies` (proto copies in `boutique`, `checkout`, `ui`) | **None required** for the recommended core. Optional change in 4.3 (rate-set version) only if the open question on cart/charge consistency calls for it. |
| Rate store document | **New.** Proposed shape in 3.1. Storage technology is an open question. |
| Job → provider | **New.** Depends on the chosen provider. |

### 4.2 Risks

| Risk | Mitigation |
|---|---|
| Job fails silently, so rates go stale again (the original problem) | Alert on rate age. Log the source in use. |
| Bad data from the provider (zero, missing or wildly off rates) | Validate before writing. Keep the previous rate set when validation fails. |
| Cart price and charge differ across the daily switch | Fixed switch time, grace window, optional version (4.3). |
| Replicas reload at different moments, so brief disagreement | Reload on a short interval and switch at a quiet time. A version stamp makes it detectable. |
| `require` caching means a naive change never reloads | The loader must read the file or store itself instead of using `require` (see follow-up ticket 1). |
| Provider limits or licence terms (free-tier quota, attribution, commercial use) | Decide the provider before building (open questions). One call per day is far below normal quotas. |
| Rounding differences between `ui` and `checkout` (they sum converted lines the same way) | Not changed by this work, as long as both use the same rate set. |

### 4.3 Decisions (ADRs)

- **ADR-1: Use a daily scheduled job and a store (option 2).** Reasons are in section 3. Rejected: option 1, because it brings an external dependency into checkout and enlarges the cart/charge divergence. Rejected: option 3, because it keeps the drift.
- **ADR-2: Keep the bundled table as the last-known-good fallback.** A fresh start with an empty or unreachable store must still serve conversions. Consequence: the file stays in the repo and gets only occasional refreshes.
- **ADR-3: Handle cart vs checkout consistency with a fixed switch time and a grace window first.** Consistency across the switch is handled by operations: switch at a quiet hour and keep the previous rate set available for a grace period. A rate-set version carried from the cart to `PlaceOrder` (a proto change in three repos) is only added if the business requires an exact guarantee. This is open question 4. Consequence: the first release needs no contract change.

## 5. Open questions a person must answer before building (AC-3)

1. **Which rate provider?** Options include the ECB reference feed, which is free and updates once a day on working days, or a commercial API. Needs a decision on licence, cost, quota and the supported currency list, including whether it covers every currency in the current table.
2. **How stale may a rate be?** This sets the schedule (daily or more often) and the alert threshold. Also decide whether weekends and holidays, when daily providers do not update, count as stale.
3. **Where is the rate store, and where does the job run?** The `boutique` repo contains only a `Dockerfile`, with no deployment manifests, so the infrastructure owner must say which scheduler, storage and secret store exist (verify where deployments are defined).
4. **How exact must "cart price equals charge" be?** Is a small change at the daily switch acceptable with a grace window, or must the cart price be guaranteed through checkout (which needs the rate-set version in the contract)? Also decide whether the shopper must be shown a notice if the total changes.
5. **What sanity threshold rejects a fetch?** The maximum allowed change versus the previous rates.
6. **Should the bundled table be refreshed periodically?** For example, on each release, so the fallback is never badly out of date.

## 6. Proposed follow-up tickets (AC-4)

| # | Title | One line |
|---|---|---|
| 1 | Currency service: load rates from a refreshable snapshot with bundled fallback | In `boutique` replace the one-time `require` in `_getCurrencyData` with an in-memory snapshot reloaded periodically from the rate store, falling back to `data/currency_conversion.json` when the store is empty or invalid. |
| 2 | Add a scheduled job that fetches and validates daily exchange rates | New job (location to be decided) that fetches the chosen provider's rates, validates them and writes the rate document atomically to the store. |
| 3 | Provision scheduler, rate storage and provider secret | Set up the scheduler, the rate store with read access for the currency service, and the provider API key available to the job only. |
| 4 | Keep cart price and checkout charge consistent across rate switches | Implement the fixed switch time and grace window; add a rate-set version to `Convert` and carry it through `ui` and `checkout` only if open question 4 requires it. |
| 5 | Monitor rate age and job health | Expose rate as-of age and source in use, and alert when the job fails or the rate is older than the accepted staleness. |
| 6 | Document the rate update runbook and refresh the bundled fallback | Describe how to run the job manually, what to do when the provider is down, and when to refresh the fallback table. |

Schema/API notes: ticket 1 introduces the rate document (section 3.1) as its input. Tickets 2 and 3 produce and host it. Ticket 4 is the only one that may touch the proto contract, in all three repos. Tickets 5 and 6 have no data or API impact.

## 7. Traceability

| AC | Covered in |
|---|---|
| AC-1 Current flow | Section 1 |
| AC-2 Comparison on six criteria | Section 2 (all 18 cells filled) |
| AC-3 One recommendation, open questions | Sections 3 and 5 |
| AC-4 Follow-up tickets | Section 6 |
| AC-5 No code changes | This ticket's only output is this document. `boutique`, `checkout` and `ui` are unchanged. The new files and components above are proposals for the follow-up tickets. |

The five story checks (one per AC) are document reviews against the table above.
