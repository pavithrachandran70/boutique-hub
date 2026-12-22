# HLD: PER-415, Add product search bar to the storefront

## 1. Overview

Shoppers can only find products by scrolling the home page. This change adds keyword search to the storefront (`ui` repo, Go). It uses the existing catalog RPC `ProductCatalogService.SearchProducts`, which already matches the query case-insensitively against product name and description.

The change has two parts:

1. **A shared contract.** `SearchProductsRequest` gets one definition (`query` plus `category`) used by both `ui` and `catalog`. The change is additive and backward compatible.
2. **A storefront feature.**
   - A header search box on every page.
   - A `GET /search` results page with a category filter.
   - An empty-query redirect.
   - An error state when the catalog fails.

Child ticket coverage:

| Ticket | Repo | HLD sections |
|---|---|---|
| PER-415-1 | `catalog` | 4 (contract), 8.1 |
| PER-415-2 | `ui` | 3 and 5 to 7, 8.2 |

Out of scope (from the ticket): autocomplete, ranking, typo tolerance, search over reviews, and any change to how the catalog matches queries.

## 2. Context and current state

- `ui` depends on `catalog` over gRPC and already lists `ProductCatalogService SearchProducts` among its dependencies. The generated client in `genproto/demo_grpc.pb.go` already has `SearchProducts` and `ListProducts`.
- The `ui` proto `protos/demo.proto` (the "frontend proto" in the ticket) defines `SearchProductsRequest` with only `query`. The generated `genproto/demo.pb.go` therefore has no `Category` or `GetCategory`.
- The `catalog` repo's proto has `category` on `SearchProductsRequest`: exact match, empty means no filter. It is the reference definition.
- `ui/rpc.go` has `searchProducts(ctx, category string)`. Its callers are the home page path (`homeHandler`, `chooseAd` and their tests, using `homeCatalogStub`). **Verify in `rpc.go` and `handlers.go`** how it builds the request today.
- `ui/handlers.go` has the building blocks to reuse:
  - `productView`
  - `injectCommonTemplateData`
  - `renderHTTPError`
  - `currentCurrency`
  - `renderMoney`
  - `fe.convertCurrency`
  - `fe.getProducts`
- `ui/handlers_test.go` has the home-handler test scaffolding: `homeCatalogStub` (implements `SearchProducts` and `ListProducts`), `homeAdStub`, `newHomeFrontend`, `homeRequest`, `usd`.
- Other repos that use `ProductCatalogService` (`checkout`, `recommendation-service`) call only `GetProduct` and `ListProducts`. They are unaffected and need no change.

## 3. Architecture

```mermaid
sequenceDiagram
    participant B as Browser
    participant FE as ui: searchHandler
    participant C as catalog: ProductCatalogService
    participant CU as currency service
    B->>FE: GET /search?q=mug&category=kitchen
    alt q empty or whitespace
        FE-->>B: 302 to home page (no catalog call)
    else
        FE->>C: ListProducts (derive category list)
        FE->>C: SearchProducts{query, category}
        FE->>CU: Convert price per result to selected currency
        FE-->>B: 200 search.html (results, filter, or "No products found", or error banner)
    end
```

Components changed or added:

| Component | Repo / path | Change |
|---|---|---|
| Proto | `ui`: `protos/demo.proto`, regenerated `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go` (via `genproto.sh`) | Add `category` to `SearchProductsRequest` |
| Proto (reference) | `catalog` repo proto | Source of truth for the definition; no field change expected (see 8.1) |
| RPC helper | `ui/rpc.go` | New `searchCatalog(ctx, query, category)`; existing `searchProducts` untouched |
| Handler | `ui/handlers.go` | New `searchHandler`, plus small view types for the filter |
| Route | `ui/main.go` | Register `GET /search` next to the other routes, with the same base-URL prefix handling (verify in `main.go`) |
| Header | `ui/templates/header.html` | Search form using the existing `static/icons/Hipster_SearchIcon.svg` |
| Results page | `ui/templates/search.html` (**new**) | Results, filter, empty state, error state |
| Card layout | `ui/templates/home.html` and a shared card template (**new**: `ui/templates/product_card.html`) | Extract the product card markup so both pages render the same card (AD-5) |
| Styles | `ui/static/styles/styles.css` | Styles for the search box, filter and empty/error messages |
| Tests | `ui/handlers_test.go` | New handler tests (section 9) |

## 4. Contract: `SearchProductsRequest` (PER-415-1 and PER-415-2)

**Definition (identical in both repos).** The message has two string fields:

- `query`: unchanged name and field number.
- `category`: new in `ui`. Use the name **and field number exactly as in the `catalog` repo proto**. Do not pick a number independently; verify it in the `catalog` proto.

Semantics:

- `query`: matched case-insensitively against name and description. Unchanged and owned by the catalog.
- `category`: exact match against the product's categories. An empty string means no filter.

**Backward compatibility.**

- Adding a proto3 scalar field is wire-compatible.
- A caller that sends only `query` leaves `category` as `""`, which means no filter, so behavior is identical to today.
- An older server that doesn't know the field ignores it.
- The `catalog` repo already defines the field, so this is not a new server behavior.

**Rules.**

- No field is renamed, renumbered, removed, or retyped.
- `SearchProductsResponse` and the `SearchProducts` RPC signature are unchanged.

**Sameness check.** "Same definition" means the `SearchProductsRequest` message blocks (field names, types, numbers) are textually equivalent in both repos. Other messages may differ. Verification is in section 9.

**Effect on the existing `ui` caller.** The existing `searchProducts(ctx, category string)` in `rpc.go` and its callers keep their signatures and behavior. After regeneration, the request struct gains a field that those callers leave empty, so nothing changes for them. Verify in `rpc.go` that it doesn't copy the request by position.

## 5. Frontend behavior (PER-415-2)

### 5.1 Route and URL contract

| Item | Contract |
|---|---|
| Method and path | `GET /search` (honoring the existing base-URL prefix the other routes use) |
| `q` | Search text. The handler trims leading and trailing whitespace. |
| `category` | Optional. An exact category name as listed by the catalog. Absent or empty means "All". |
| Header form | A GET form with a text input named `q`. Submitting opens `/search?q=<query>` (AC-1). |
| Filter links | Server-built URLs: "All" is `/search?q=<q>`. A category is `/search?q=<q>&category=<name>`. Values are URL-encoded with the standard query encoder (AC-3). |

"All" adds no `category` parameter. This is the clarification already recorded in requirements.

### 5.2 `searchHandler` flow

1. Read `q` and `category` from the URL. Trim `q`.
2. **If the trimmed `q` is empty, redirect to the home page and return.** This happens before any catalog call (AC-6). The redirect uses the same status and base-URL conventions as the other redirects in `handlers.go`. Use `http.StatusFound`.
3. Create a bounded context from `r.Context()` for the catalog calls (section 6).
4. Call `searchCatalog(ctx, q, category)` for the results (`SearchProducts` with `query` set to the trimmed `q` and `category` as given). The query is **not** lowercased or otherwise altered, so case-insensitivity stays entirely the catalog's job (AC-4).
5. Call `getProducts` (`ListProducts`) and derive the filter list (5.3).
6. For each result, convert the price with `convertCurrency` to `currentCurrency(r)` and build a `productView` with `renderMoney`, exactly as the home page does (AC-2). A currency failure is handled like the home page does (`renderHTTPError`). It is not part of AC-8.
7. Render `search.html` with the common template data from `injectCommonTemplateData` plus:
   - `query`
   - the active `category`
   - `filters`: a list of name, URL and active flag, including "All"
   - `products`
   - `errorMessage`

### 5.3 Category list source

The filter lists "the categories from the catalog".

- **Decision:** derive the distinct category names from the `categories` of the products returned by the existing `ListProducts` call (`getProducts`). Keep first-seen order stable, then sort for deterministic output. Use the names exactly as the catalog returns them, so a click produces an exact-match `category` the catalog will accept.
- **Not added:** a new catalog RPC. That would force proto changes beyond the ticket and a change in `catalog`.
- **Cost:** one extra `ListProducts` per search page view. The catalog is small, and the home page already makes this call.
- Verify in `genproto/demo.pb.go` that `Product` has a repeated `categories` string field.

### 5.4 Page states

| State | Condition | Rendering |
|---|---|---|
| Results | At least one product | Product cards in the home-page layout with converted prices; filter with the active option marked |
| No results | Catalog returns zero products | "No products found for '<query>'" (query HTML-escaped by the template engine) and a link to the home page (AC-5). The filter stays visible so the shopper can switch category. |
| Empty query | Trimmed `q` is empty | Redirect to home (AC-6) |
| Error | Catalog call fails or times out (section 6) | Error message in the page body; no results |

### 5.5 Header

`header.html` gains a search form (text input named `q`, submit control using the existing search icon asset). Every page template that already includes the header, including `error.html`, gets it with no per-page code. The form's action targets `/search` with the same base-URL prefix mechanism the header's other links use (verify in `header.html`).

## 6. Error and timeout handling (AC-8)

- Wrap the catalog calls for the search in a context with a deadline of **3 seconds**, held in a new named constant in `ui/handlers.go` (suggested name `searchTimeout`; adjust if `rpc.go` already defines a convention for call timeouts).
- Any error from `SearchProducts` or `ListProducts` (including gRPC `DeadlineExceeded` and `Unavailable`) is handled identically:
  - Log it with the request-scoped logger, with the error attached.
  - Render `search.html` in its error state with a fixed shopper-facing message, e.g. "We couldn't complete your search. Please try again."
  - Do not call `renderHTTPError` for these errors, because that produces the 500 page.
- **HTTP status of the error state: 200.** The page is a valid page that reports the failure in-body, and AC-8 only requires "an error message instead of a 500 page". The header and the search box are still shown, so the shopper can retry.
- The raw error text is never shown to the shopper.
- The error state shows no "No products found" message. A failure is not "no matches".

## 7. Security and robustness

- `q` and `category` are untrusted. They are rendered only through the template engine's escaping, and the filter URLs are built with standard query encoding, never by string concatenation.
- The query is passed to the catalog as a plain string. There is no length cap in the ticket, and none is added.
- The search is read-only and unauthenticated like the home page, so no new auth surface is added.
- A `category` value not in the list is allowed. It goes to the catalog, which exact-matches it, usually returning no results.

## 8. Per-ticket notes

### 8.1 PER-415-1 (`catalog`)

- The reference definition already contains `category`. The work is to confirm and lock that contract, not to change matching.
- **Verify in the `catalog` repo** (code not shown here):
  - the proto field name and number for `category`
  - that the `SearchProducts` server code filters by exact match on category and treats empty as no filter
  - that a request with only `query` returns exactly the previous results
- If any of those is not already true, fixing it is part of this ticket. If it is true, add or confirm a test showing the behavior (matching `AC-7` and `AC-4`). Tests cover: query only; query plus category; empty category; "MUG" versus "mug".
- Publish the `SearchProductsRequest` block as the one reference for `ui` to copy. Do not change `SearchProducts` matching on name and description.
- This ticket lands first (breakdown order), because `ui` copies its field number.

### 8.2 PER-415-2 (`ui`)

- Contract: section 4 (add `category` to `protos/demo.proto`, regenerate `genproto/*`).
- API: the `GET /search` contract in 5.1.
- No data storage or schema is involved.
- Files are listed in section 3. The LLD fixes the detailed per-file plan.
- Because `ui` is the only repo here that calls `SearchProducts`, no other consumer needs a proto update.

## 9. Verification mapping

| AC | Verified by |
|---|---|
| AC-1 | Template-level check that the header renders a form with a `q` input targeting `/search`. Rendered-page checks use the existing template test style in `handlers_test.go`. |
| AC-2 | Handler test: the stub returns products; the body shows each product with the price converted to the selected currency, in the shared card markup |
| AC-3 | Handler test: `category=<name>` reaches the catalog stub's request; the filter contains "All" plus the categories from `ListProducts`; "All" sends an empty category |
| AC-4 | Handler test with a case-aware stub (or the contract check): "MUG" and "mug" reach the catalog unchanged, and the same product set is rendered when the stub returns the same set. The matching itself is covered in `catalog` (PER-415-1). |
| AC-5 | Handler test: the stub returns no products, and the body contains "No products found for '<query>'" and the home link |
| AC-6 | Handler test: `q=` and `q=%20%20` give a redirect to home, and the stub records zero calls |
| AC-7 | Contract check comparing the two `SearchProductsRequest` blocks, plus a `catalog` test for a query-only request |
| AC-8 | Handler test: the stub returns an error (and one that blocks past the deadline), with the response status not 500 and the error message in the body |
| AC-9 | The five handler tests in `handlers_test.go`: results, no results, empty query, category filter, catalog error. They reuse `homeCatalogStub`, `newHomeFrontend` and `homeRequest` where possible (the stubs may need a field to record the last request and to return an error; verify in `handlers_test.go`). |

## 10. Risks

| Risk | Mitigation |
|---|---|
| `ui` ships before the deployed `catalog` filters by category, so the filter appears to do nothing | Ship PER-415-1 first. The `catalog` repo's proto already has the field, so confirm the deployed version honors it. |
| The `category` field number in `ui` diverges from `catalog`, causing silent filter loss | Copy the number from the `catalog` proto, and add the sameness check in section 9 |
| `ListProducts` category derivation is slow or fails | It shares the 3-second bound and the same error state. It is a small catalog, as on the home page. |
| Extracting the product card changes the home page | Keep the markup identical. Existing home-handler tests must still pass. |
| A category name containing special characters breaks the filter URL | Build URLs with the query encoder (5.1) |

## 11. ADRs

**AD-1: `category` is an additive field on `SearchProductsRequest`, number and name taken from the `catalog` proto.**
- Alternatives:
  - A new RPC such as `SearchProductsByCategory`.
  - A combined query string.
- Chosen because it is wire-compatible, uses what `catalog` already has, and keeps query-only callers unchanged.

**AD-2: The category list comes from the existing `ListProducts`, not a new RPC.**
- This avoids a cross-repo API addition beyond the ticket.
- It costs one extra call per search page.

**AD-3: Search failures render an in-page error, with HTTP 200, within a 3-second deadline.**
- This meets "error message instead of a 500 page".
- The raw error is never shown.
- Other handlers' failures keep using `renderHTTPError`.

**AD-4: The query is trimmed once in the handler and otherwise passed through untouched.**
- This keeps case-insensitivity solely the catalog's responsibility (AC-4).
- It makes empty and whitespace-only checks consistent (AC-6).

**AD-5: The product card markup is extracted into a shared template.**
- Both the home page and the search page render it, so "same card layout" holds by construction.
- Alternative: copy the markup, which risks drift.

**AD-6: A new `searchCatalog(ctx, query, category)` helper is added; the existing `searchProducts(ctx, category)` is left alone.**
- No existing caller changes signature or behavior.

## 12. Items to verify in code before implementation

- `ui/rpc.go`: how `searchProducts` builds `SearchProductsRequest` and its timeout conventions.
- `ui/main.go`: route registration style, base-URL prefix, and how templates are parsed (to include the shared card template).
- `ui/templates/header.html` and `home.html`: link prefix mechanism and the existing card markup.
- `ui/genproto/demo.pb.go`: the `Product` categories field name.
- `catalog` repo: the `category` field number and the filter implementation.
