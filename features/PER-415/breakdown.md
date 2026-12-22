# Breakdown: PER-415, Add product search bar to the storefront

## Execution order

1. Story 1: `catalog` repo. Lock the `SearchProductsRequest` contract and the server behavior behind it (provider).
2. Story 2: `ui` repo. Header search box, `/search` page, category filter, empty-query redirect and error state (consumer).

Story 1 comes first because Story 2 takes the `category` field number and semantics from it.

### Story 1: The catalog `SearchProductsRequest` is the documented, tested reference contract (`query` plus exact-match `category`)

**Repo:** `catalog`

#### Context
The storefront search needs one `SearchProductsRequest` definition shared by the frontend and the product catalog service. The `catalog` proto is the reference. This story confirms its `category` field, aligns the documenting comment, and makes sure the `SearchProducts` server honors it without changing behavior for query-only callers.

#### Scope
- The proto file that defines `SearchProductsRequest` in the `catalog` repo (exact path: verify in the `catalog` repo). Edit only the comment on `category`, and any field detail that differs from the contract below.
- Generated proto code, if it is committed in the repo (verify). Regenerate only if the proto file changed.
- The `SearchProducts` server implementation (path: verify). Change it only if it does not already filter by exact category match with an empty category meaning no filter.
- The `SearchProducts` test file (path: verify). Add or confirm the four tests listed under Verification Approach.

#### Implementation Pointers
- `SearchProductsRequest` message in the `catalog` proto. It must contain `string query = 1;` and `string category = 2;`. The comment on `category` states: exact match, and empty means no filter.
  - If the field number or type differs from `category = 2` as a string, the `catalog` proto stays authoritative. Report the value on PER-415-2 (Story 2) before it starts. Do not renumber anything.
- `SearchProducts` handler in the `catalog` server. Confirm these behaviors, and fix only what is not already true:
  - Matching on name and description stays case-insensitive and is not changed.
  - A non-empty `category` keeps only products that have a category exactly equal to it.
  - An empty `category` applies no filter.
  - The behavior for an empty `query` with a `category` stays as it is today. The home page category path in `ui` depends on it.
- `SearchProductsResponse` and the `SearchProducts` RPC signature are not changed.

#### Acceptance Criteria
1. Given the catalog `SearchProductsRequest`, when it is inspected, then it has `query` and `category`, `category` is an exact match, and empty means no filter. (AC-7, catalog side)
2. Given a caller that sends only `query`, when `SearchProducts` is called, then it returns the same products as before the change. (AC-7)
3. Given a request with `query` and a non-empty `category`, when `SearchProducts` is called, then only matching products that have exactly that category are returned. (AC-7)
4. Given a request with an empty `category`, when `SearchProducts` is called, then no category filter is applied. (AC-7)
5. Given a catalog with products matching "mug" in name or description, when `SearchProducts` is called with "MUG" and then with "mug", then both calls return the same products. (AC-4, verified only, matching is not changed)

#### Dependencies
None

#### Out of Scope
- Any change to how the catalog matches `query` against name and description.
- Any change in the `ui` repo, including the `ui` copy of the proto and its generated code. Story 2 owns those.
- Any new RPC or new field beyond `category`.

#### Verification Approach
4 tests in the `catalog` `SearchProducts` test suite:
1. Query only returns the same products as before (AC-7).
2. Query plus `category` returns only products that also have that category (AC-7).
3. Empty `category` applies no filter (AC-7).
4. "MUG" and "mug" return the same products (AC-4).

### Story 2: Shoppers can search from the header, see results on `/search`, filter by category, and see an error message when the catalog fails

**Repo:** `ui`

#### Context
Shoppers can currently find products only by scrolling the home page. This story adds the search box to every page and a `GET /search` results page that calls the existing catalog `SearchProducts` through the shared contract from Story 1. The page reuses the home page product card.

#### Scope
- `rpc.go`: edit.
- `handlers.go`: edit.
- `main.go`: edit (route registration, and template loading if it uses a file list).
- `templates/header.html`: edit.
- `templates/home.html`: edit (use the shared card).
- `templates/product_card.html`: new.
- `templates/search.html`: new.
- `static/styles/styles.css`: edit.
- `handlers_test.go`: edit (new tests and stub extensions).
- `protos/demo.proto`: verify only. Edit the comment on `category` only if it differs from the `catalog` wording.
- `genproto/demo.pb.go` and `genproto/demo_grpc.pb.go`: no change expected. Regenerate with `genproto.sh` only if `protos/demo.proto` changes.

#### Implementation Pointers
- `protos/demo.proto`, message `SearchProductsRequest`:
  - Compare it with the `catalog` block from Story 1. It must be `query = 1` and `category = 2`, both strings.
  - If it matches, make no proto change. In `genproto/demo.pb.go` the request struct already has `Category` and `GetCategory()`.
  - If only the comment differs, align it and regenerate with `genproto.sh`. If the number or type differs, stop and escalate on Story 1. Do not renumber on the `ui` side.
- `rpc.go`:
  - Add `func (fe *frontendServer) searchCatalog(ctx context.Context, query, category string) ([]*pb.Product, error)`.
  - It calls the `SearchProducts` client on `fe.productCatalogSvcConn` with `&pb.SearchProductsRequest{Query: query, Category: category}`.
  - It returns `resp.GetResults()` and the error, like `searchProducts`.
  - The existing `searchProducts(ctx, category)` and its callers (the home page path) stay as they are.
- `handlers.go`:
  - Add the constant `searchTimeout = 3 * time.Second`.
  - Add the view type `categoryFilter` with `Name`, `URL` and `Active`.
  - Add `func (fe *frontendServer) searchHandler(w http.ResponseWriter, r *http.Request)`. Its flow:
    1. Read `q` and `category` from the URL. Apply `strings.TrimSpace` to `q`.
    2. If the trimmed `q` is empty, redirect to the home page with `http.StatusFound` before any catalog call, and return.
    3. Create a context with `searchTimeout` from `r.Context()`.
    4. Call `fe.searchCatalog(ctx, q, category)`. The query is not lowercased or otherwise altered.
    5. Call `fe.getProducts(ctx)` and derive the distinct, sorted category names from each product's `GetCategories()`. Build the `filters` list with "All" first.
    6. On any error from these two calls, log it with the request-scoped logger and render `search.html` with HTTP 200 and `errorMessage` set to "We couldn't complete your search. Please try again.". Do not call `renderHTTPError` and do not show "No products found".
    7. For each result, call `fe.convertCurrency(ctx, p.GetPriceUsd(), currentCurrency(r))` and build a `productView` with `renderMoney`, as `homeHandler` does. A currency failure goes to `renderHTTPError`, as on the home page.
    8. Render `search.html` using `injectCommonTemplateData` with `query`, `category`, `filters`, `products` and `errorMessage`.
  - Filter URLs are built with `url.Values.Encode()`. "All" is `/search?q=<q>` with no `category`. A category is `/search?q=<q>&category=<name>`.
  - Existing handlers are not otherwise changed. `homeHandler` is not touched.
- `main.go`: register `GET /search` for `searchHandler` in the same style and with the same base-URL prefix as the other routes. Make sure `search.html` and `product_card.html` are loaded by the template parsing.
- `templates/product_card.html` (new): holds the product card markup moved out of `templates/home.html` as a named template, with identical output.
- `templates/home.html`: replace the inline card markup with the shared card template. The rendered home page must not change.
- `templates/search.html` (new): includes the header and footer the way `home.html` does and renders:
  - the filter
  - the card grid using the shared card
  - the "No products found for '<query>'" message with a link to the home page
  - the error banner
- `templates/header.html`: add a GET form with a text input named `q`, targeting `/search` with the header's existing base-URL mechanism, and a submit control using `static/icons/Hipster_SearchIcon.svg`.
- `static/styles/styles.css`: add styles for the search box, filter, and the empty and error messages.
- `handlers_test.go`: extend `homeCatalogStub` to record the last `SearchProductsRequest` and the call count, and to return an error or block when asked. Add the tests listed below, reusing `homeAdStub`, `newHomeFrontend` and `homeRequest`.

#### Acceptance Criteria
1. Given a shopper is on any storefront page, when they look at the header, then a search box is present, and submitting a query opens `/search?q=<query>`. (AC-1)
2. Given a shopper opens `/search?q=<query>` and at least one product matches, when the results page loads, then the matching products are shown with the same card layout as the home page and each card shows its price in the shopper's selected currency. (AC-2)
3. Given a shopper is on the results page, when they look at the category filter, then it lists the categories from the catalog plus "All". Picking a category adds `&category=<name>` to the URL and narrows the results. Picking "All" applies no category filter. (AC-3)
4. Given the catalog matches case-insensitively, when a shopper searches for "MUG" and then "mug", then the query is passed to the catalog unaltered and both searches show the same products. (AC-4)
5. Given a shopper searches for a query that matches no products, when the results page loads, then the page shows "No products found for '<query>'" and a link back to the home page. (AC-5)
6. Given a shopper submits an empty or whitespace-only query, when the request reaches the search page, then the shopper is redirected to the home page and the catalog service is not called. (AC-6)
7. Given the `ui` proto and the `catalog` proto, when this story is complete, then the `SearchProductsRequest` in `ui` has the same `query` and `category` definition as the `catalog` one. A request that sets only `query` leaves `category` empty, which means no filter. (AC-7, frontend side)
8. Given the catalog service fails or times out during a search, when the results page is rendered, then the page shows an error message and the shopper does not get a 500 page. (AC-8)
9. Given the new search handler, when the unit tests run, then they cover results, no results, empty query, category filter and catalog error. (AC-9)

#### Dependencies
- Story 1: provides the reference `SearchProductsRequest` (the `category` field number and its exact-match, empty-means-no-filter semantics) and the category-filtering behavior that the `/search` page relies on.

#### Out of Scope
- Any change in the `catalog` repo, including its proto and `SearchProducts` server behavior (Story 1).
- Autocomplete or suggestions while typing.
- Search ranking, typo tolerance or search over reviews.
- A new catalog RPC for listing categories. The list is derived from the existing `ListProducts` call.
- Changes to `searchProducts(ctx, category)` or to the home page handler.

#### Verification Approach
6 tests in `handlers_test.go`:
1. `TestSearchHandlerResults`: the rendered header form targets `/search` with a `q` input, results show cards with converted prices, and "MUG" and "mug" reach the stub unaltered and render the same product set (AC-1, AC-2, AC-4).
2. `TestSearchHandlerNoResults`: the body contains "No products found for 'xyz'" and a link to the home page (AC-5).
3. `TestSearchHandlerEmptyQuery`: `q=` and `q=%20%20` give a 302 to the home page with zero catalog calls (AC-6).
4. `TestSearchHandlerCategoryFilter`: `category=kitchen` reaches the stub request, the filters contain "All" plus the derived categories, and "All" sends an empty category (AC-3).
5. `TestSearchHandlerCatalogError`: two subcases, an error return and a deadline-exceeded stub. The status is not 500, the body shows the error message, and it does not show "No products found" (AC-8).
6. `TestSearchProductsRequestHasCategory`: `category` is field number 2 and a string in `pb.SearchProductsRequest`, and a request with only `Query` has an empty `GetCategory()` (AC-7).

Tests 1 to 5 are the AC-9 cases. The existing `TestHomeHandler*` tests are the regression guard for the shared card extraction and must still pass.

## Cross-story dependencies

- Story 2 depends on Story 1 for the `category` field number, type and semantics. Story 1 lands first.
- The two stories touch different repos, so no function or file is changed by both. Story 1 owns the `catalog` proto and server. Story 2 owns the `ui` proto check, the `ui` code and the `ui` tests.

## Risks

- The deployed `catalog` may not honor `category` yet, so the filter would appear to do nothing. Confirm the deployed behavior as part of Story 1 before Story 2 ships.
- The `catalog` field number or type may differ from the `ui` copy. The `catalog` proto is authoritative, so Story 2 escalates instead of renumbering.
- Extracting the product card could change the home page. The markup must stay identical, and the existing home handler tests must still pass.
- Category derivation adds one `ListProducts` call per search page view. It shares the 3-second deadline and the same error state.
- The `catalog` stack and tree were not provided, so Story 1's file paths and effort are unconfirmed until the repo is read.

## Open questions

- The ticket says the frontend proto has only `query`. The `ui` files on `main` already show `category = 2` in `protos/demo.proto` and `genproto/demo.pb.go`. Is `microservices-demo/protos/demo.proto` a separate copy that still lacks `category`? If it is, who owns updating it?
- If the `catalog` repo already fully satisfies Story 1, its remaining code change is the contract comment alignment. Confirm in the repo whether more is needed.
- `repo-context/ui.md` leaves the Test and Lint commands empty. `go test ./...` and `go vet ./...` are assumed until the repo's CI says otherwise.
