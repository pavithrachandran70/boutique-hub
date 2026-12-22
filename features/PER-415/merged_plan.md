# Merged plan — PER-415

Execution order (2 ticket(s)):

1. `PER-415-1`
2. `PER-415-2`

Specs (2): `specs/PER-415-1.md`, `specs/PER-415-2.md`

---

## Spec `specs/PER-415-1.md`

# PER-415-1: Align the catalog `SearchProductsRequest` with the shared contract and confirm query-only callers are unchanged

- Parent: PER-415, Add product search bar to the storefront
- Repo: `catalog`
- Order: first. `ui` (PER-415-2) takes the contract from this ticket.
- ACs: AC-7 (catalog side). AC-4 is verified only, with no change to matching.

## 1. Stack

The `catalog` repo context (`repo-context/catalog.md`) and its file tree were not provided. The repo map only says "Describe this repo's stack, layout, and constraints." The stack is therefore unconfirmed.

- Language, framework, proto codegen tool and test runner: **verify in the `catalog` repo**.
- The service is a gRPC server implementing `hipstershop.ProductCatalogService` with `ListProducts`, `GetProduct` and `SearchProducts`.
- Consumers of this service:
  - `ui` calls `SearchProducts`, `ListProducts` and `GetProduct`.
  - `checkout` calls `GetProduct`.
  - `recommendation-service` calls `ListProducts`.
  - Only `ui` is affected by this ticket.

## 2. Contract: `SearchProductsRequest`

The catalog definition is the reference. The `ui` repo's copy (`protos/demo.proto` and the generated `genproto/demo.pb.go`) already contains the same shape:

```proto
message SearchProductsRequest {
    string query = 1;

    // Exact, case-sensitive category match. Empty means no category filter.
    // A product matches when this value is one of its categories.
    string category = 2;
}
```

The expected state is `query = 1` and `category = 2`, both strings. The `catalog` proto itself was not provided, so confirm in it:
- the field name is `category`
- the number is `2`
- the type is `string`

If the `catalog` proto differs, **the `catalog` proto wins**. In that case raise it on PER-415-2, because `ui` copies the field number from here.

Rules:
- The change is additive and wire-compatible. No field is renamed, renumbered, removed or retyped.
- `SearchProductsResponse` (`repeated Product results = 1`) and the `SearchProducts` RPC signature are unchanged.
- "Same definition" means the `SearchProductsRequest` message blocks match in field names, types and numbers. Comments and the rest of the file may differ.

**Server semantics to confirm** (change only what is not already true):

| Request | Expected behavior |
|---|---|
| `query` only (`category == ""`) | Identical to today. Case-insensitive match on name and description. |
| `query` + `category` | Products that match the query and have a category exactly equal to `category`. |
| `category == ""` | No category filter. |
| `category` only (empty `query`) | Verify what the server does today and leave it unchanged. The existing `ui` helper `searchProducts(ctx, category)` in `rpc.go` sends exactly this request, and the home page's category path depends on it. |

Matching on name and description is out of scope. Do not change it.

## 3. Discrepancy to resolve

The HLD says the `ui` proto has only `query`. The `ui` files provided show `category = 2` already present in `protos/demo.proto` and `genproto/demo.pb.go`, with `GetCategory()`. The existing `searchProducts` in `ui/rpc.go` already sets `Category`.

- This ticket does not touch `ui`. It only fixes the reference.
- PER-415-2 should treat the `ui` proto change as "confirm identical to `catalog`, regenerate only if they differ".
- The ticket mentions `microservices-demo/protos/demo.proto`. Check whether that is a separate copy that still lacks `category`.

## 4. File touch list

The `catalog` repo tree was not provided, so no paths are listed here. Locate these in the repo (**verify**):

| What | Change |
|---|---|
| The proto file defining `SearchProductsRequest` | Confirm the block in section 2. Edit only if it differs. |
| Generated proto code, if committed | Regenerate only if the proto changed. |
| The `SearchProducts` server implementation | Confirm exact category match and "empty means no filter". Fix only if wrong. |
| The `SearchProducts` tests | Add or confirm the cases in section 5. |

No files in `ui` change in this ticket.

## 5. Verification

These are the same cases as HLD 8.1:

1. Query only returns the same products as before (AC-7, backward compatibility).
2. Query plus `category` returns only products that also have that category (AC-7).
3. Empty `category` applies no filter (AC-7).
4. "MUG" and "mug" return the same products (AC-4, existing behavior verified).

Also confirm that the sameness check between the `catalog` and `ui` `SearchProductsRequest` blocks passes. This is part of AC-7, verified in the cross-document check and in PER-415-2.

## 6. Risks

| Risk | Mitigation |
|---|---|
| The `catalog` field number or name differs from `ui` | Compare before PER-415-2 starts. The `catalog` proto is authoritative. |
| The deployed `catalog` ignores `category`, so the search filter does nothing | Confirm that the deployed version honors it before PER-415-2 ships. |
| The current empty-query behavior is changed by accident, breaking the home page category path | Do not touch it. Add a test that locks the current behavior. |
| The category comparison is case-sensitive while the ticket only says "exact" | Keep the current server behavior. The `ui` comment documents it as case-sensitive. The filter passes names exactly as `ListProducts` returns them. |
| The stack is unknown from the provided context | Read the repo before estimating. |

## Spec `specs/PER-415-2.md`

# Tech stub: PER-415-2, storefront product search (`ui`)

## 1. Scope

This ticket covers the `ui` repo only. It adds the header search box, the `GET /search` results page, the category filter, the empty-query redirect, and an in-page error state. It covers AC-1 to AC-9 as listed in `proposed_tickets.md`. The catalog-side contract work is PER-415-1 and lands first.

## 2. Stack (from the repo tree and outline; `repo-context/ui.md` states no stack)

- Go service. Evidence: `go.mod`, `main.go`, `handlers.go`, `rpc.go`. Verify the module path and Go version in `go.mod`.
- gRPC clients are generated into `genproto/` (`demo.pb.go`, `demo_grpc.pb.go`, package alias `pb`). They are regenerated with `genproto.sh`.
- Server-side HTML templates are in `templates/*.html`. Styles are in `static/styles/styles.css`.
- Tests use the Go `testing` package in `handlers_test.go`.
- `repo-context/ui.md` leaves the Test and Lint commands empty. Use `go test ./...` and `go vet ./...` unless the repo's CI says otherwise (verify).

## 3. Contract: `SearchProductsRequest`

**Finding for implementers: the `ui` proto already contains the field.**

- `protos/demo.proto` in this repo already defines `string query = 1;` and `string category = 2;` on `SearchProductsRequest`.
- `genproto/demo.pb.go` already has `Category` and `GetCategory()`.
- The ticket and HLD describe the `ui` proto as query-only. That does not match the `main` branch of this repo.

Required actions:

1. Compare the `SearchProductsRequest` block in `ui/protos/demo.proto` with the `catalog` repo proto. Check field names, types and numbers. `category` must be number 2 in both.
2. If the two blocks match, make **no proto or `genproto` change** in this ticket. Only add the contract test in section 8.
3. If the `catalog` number or type differs, stop and raise it on PER-415-1 before coding. Do not renumber on the `ui` side alone.
4. The `ui` proto comment says "Exact, case-sensitive category match". Align the comment wording with the `catalog` proto if they differ. A comment-only change needs `genproto.sh` regenerated, because the comment is copied into `demo.pb.go`.

Semantics (unchanged):

- `query`: matched case-insensitively by the catalog against name and description. The `ui` passes it through trimmed but otherwise unaltered.
- `category`: exact match. Empty means no filter.
- Backward compatibility: a caller that sets only `query` leaves `category` as `""`, so behavior is unchanged.

The existing `rpc.go` `searchProducts(ctx, category string)` builds `&pb.SearchProductsRequest{Category: category}` with an empty `query`. Its callers are the home page path, which `TestHomeHandlerWithCategory` and its siblings exercise. It stays as is.

## 4. HTTP contract

| Item | Contract |
|---|---|
| Route | `GET /search`, registered in `main.go` in the same style and with the same base-URL prefix as the other routes (verify in `main.go`) |
| `q` | Trimmed with `strings.TrimSpace`. Otherwise passed through unaltered |
| `category` | Optional. An exact category name. Absent or empty means "All" |
| Empty trimmed `q` | `http.StatusFound` redirect to the home page, using the same redirect conventions as other handlers. No catalog call |
| Header form | `<form method="get">` with a text input named `q`, targeting `/search` with the header's existing base-URL mechanism (verify in `templates/header.html`). Submit control uses `static/icons/Hipster_SearchIcon.svg` |
| Filter URLs | "All" is `/search?q=<q>`. A category is `/search?q=<q>&category=<name>`. Build them with `net/url` `url.Values.Encode()`, not by concatenation |
| Success or no-results status | 200 |
| Catalog failure status | 200 with an in-page error message (AC-8) |

## 5. Frontend design

### 5.1 `rpc.go`

Add one helper and leave `searchProducts` untouched:

```go
func (fe *frontendServer) searchCatalog(ctx context.Context, query, category string) ([]*pb.Product, error)
```

It calls `pb.NewProductCatalogServiceClient(fe.productCatalogSvcConn).SearchProducts` with `&pb.SearchProductsRequest{Query: query, Category: category}`. It returns `resp.GetResults()` and the error, in the same shape as `searchProducts`.

### 5.2 `handlers.go`

Add a constant and a handler:

```go
const searchTimeout = 3 * time.Second   // check the imports in handlers.go for "time"
func (fe *frontendServer) searchHandler(w http.ResponseWriter, r *http.Request)
```

Add a small view type for the filter list, for example `type categoryFilter struct { Name, URL string; Active bool }`.

Flow in `searchHandler`:

1. Read `q` and `category` from `r.URL.Query()`. Set `q = strings.TrimSpace(q)`.
2. If `q == ""`, redirect to home and return before any catalog call.
3. `ctx, cancel := context.WithTimeout(r.Context(), searchTimeout)` and `defer cancel()`.
4. `products, err := fe.searchCatalog(ctx, q, category)`.
5. `all, err2 := fe.getProducts(ctx)`. Derive the distinct names from each `Product.GetCategories()`, sorted. Build `filters` as "All" first, then each category, with `Active` set for the current one.
6. If either call returns an error:
   - Log it with the request-scoped logger, with the error attached. Check how other handlers obtain it from `r.Context()`.
   - Render `search.html` with `errorMessage` set to the fixed text "We couldn't complete your search. Please try again."
   - Do not call `renderHTTPError` for this path.
   - The raw error is never shown.
   - Do not show "No products found" in this state.
7. For each result, call `fe.convertCurrency(ctx, p.GetPriceUsd(), currentCurrency(r))` and build a `productView` with `renderMoney`, the same way `homeHandler` does. Verify in `handlers.go` the exact `productView` fields, and whether the home page converts inside a loop. A currency failure goes to `renderHTTPError(..., http.StatusInternalServerError)`, as on the home page. It is not part of AC-8.
8. Render with `injectCommonTemplateData(r, map[string]interface{}{...})`. The keys are `query`, `category`, `filters`, `products`, `errorMessage`. Follow the template data and execution style that `homeHandler` uses (verify).

### 5.3 Templates and styles

- **New `templates/product_card.html`.** It holds the product card markup extracted verbatim from `templates/home.html`, defined as a named template. `home.html` and `search.html` both use it, so the layout is the same by construction. The home page output must not change.
- **New `templates/search.html`.** It has the following parts:
  - the shared header and footer, included the way `home.html` includes them (verify)
  - the category filter
  - the results grid
  - the "No products found for '<query>'" message with a home link
  - the error banner
  - Escaping comes from the template engine.
- **`templates/header.html`.** Add the search form (section 4).
- **`static/styles/styles.css`.** Styles for the search box, filter, and empty/error messages.
- **`main.go`.** Register `/search` and make sure `search.html` and `product_card.html` are picked up by the template parsing there (verify whether it uses a glob or a file list).

## 6. Files touched

| File | Action |
|---|---|
| `rpc.go` | Edit: add `searchCatalog` |
| `handlers.go` | Edit: add `searchTimeout`, `categoryFilter`, `searchHandler` |
| `main.go` | Edit: register `GET /search`; template loading if it uses a file list |
| `templates/header.html` | Edit: search form |
| `templates/home.html` | Edit: use the shared card template |
| `templates/product_card.html` | New |
| `templates/search.html` | New |
| `static/styles/styles.css` | Edit |
| `handlers_test.go` | Edit: new tests, stub extensions |
| `protos/demo.proto` | Verify only (comment alignment if needed, see section 3) |
| `genproto/demo.pb.go`, `genproto/demo_grpc.pb.go` | No change expected. Regenerate with `genproto.sh` only if the proto changes |

## 7. Risks

| Risk | Mitigation |
|---|---|
| The HLD assumed `ui` has no `category`, but the repo already has it at number 2. The field number may differ from `catalog`. | Do the comparison in section 3 first. A mismatch is escalated, not fixed locally. |
| The deployed `catalog` does not filter by category yet, so the filter appears to do nothing. | PER-415-1 lands first. Confirm the deployed behavior. |
| Extracting the card changes the home page. | Keep the markup byte-for-byte. The existing `TestHomeHandler*` tests must still pass. |
| `ListProducts` for the category list adds a call per page view and can fail. | It shares the 3-second deadline and the same error state. |
| Category names with special characters break filter links. | Build URLs with `url.Values`. |
| `q` or `category` is rendered unescaped. | Use only template-engine output. No `template.HTML` conversions. |
| Import path in `rpc.go` (`.../src/frontend/genproto`) differs from the proto `go_package` (`.../hipstershop`). | Do not touch it. Verify `go.mod` and the `genproto.sh` output path if regenerating. |

## 8. Tests (`handlers_test.go`)

Reuse `homeCatalogStub`, `homeAdStub`, `newHomeFrontend` and `homeRequest`. The stub needs two additions: record the last `SearchProductsRequest` and a call count, and optionally return an error or block. Verify the current stub fields in `handlers_test.go`.

| Test | Covers |
|---|---|
| `TestSearchHandlerResults` | AC-1 (the rendered header form targets `/search` with a `q` input), AC-2, AC-4 (the stub receives "MUG" and "mug" unaltered and the same product set renders) |
| `TestSearchHandlerNoResults` | AC-5: body contains "No products found for 'xyz'" and a home link |
| `TestSearchHandlerEmptyQuery` | AC-6: `q=` and `q=%20%20` give 302 to home, with zero catalog calls |
| `TestSearchHandlerCategoryFilter` | AC-3: `category=kitchen` reaches the stub request, filters contain "All" plus the derived categories, and "All" sends an empty category |
| `TestSearchHandlerCatalogError` | AC-8, with two subcases: an error return and a deadline-exceeded (blocking) stub. The status is not 500, the body shows the error message, and it does not show "No products found" |
| `TestSearchProductsRequestHasCategory` | AC-7 (frontend side): `category` is field number 2 and type string in `pb.SearchProductsRequest`. A request with only `Query` has an empty `GetCategory()` |

The first five tests are the AC-9 cases. The sixth is the contract check from the HLD's verification table (AC-7). The existing `TestHomeHandler*` tests are the regression guard for the card extraction.

## 9. Open items to verify in code

- `main.go`: route registration style, base-URL prefix variable, template parsing.
- `handlers.go`: `homeHandler` flow (it may already derive categories), `productView` fields, redirect and logger conventions.
- `templates/header.html` and `home.html`: link prefix mechanism, card markup, how templates are included.
- `handlers_test.go`: `homeCatalogStub` fields and how `newHomeFrontend` wires the template set.
- The `catalog` repo proto, to confirm the `category` number and comment.

---

# Story summaries

- `01-catalog`: Story 01-catalog: The catalog `SearchProductsRequest` is the documented, tested reference contract (`query` plus exact-match `category`)
- `02-ui`: Story 02-ui: Shoppers can search from the header, see results on `/search`, filter by category, and see an error message when the catalog fails

---

## Why this order

Follow breakdown.md dependencies; tickets listed above match scrum→Linear story order.
