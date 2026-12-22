# Requirements — PER-415: Add product search bar to the storefront

## Scope

Shoppers can currently find products only by scrolling the home page. This change adds keyword product search to the storefront, with an optional category filter.

In scope:

- A search box in the header of every storefront page. Submitting it opens `/search?q=<query>`.
- A results page that shows matching products using the same card layout as the home page, with prices in the shopper's selected currency.
- A category filter on the results page, offering the categories from the catalog plus "All". Picking a category adds `&category=<name>` to the URL and narrows the results.
- Case-insensitive matching. The product catalog service's `SearchProducts` already matches the query case-insensitively against product name and description; the storefront does not call it yet.
- A "No products found" message with a link back to the home page when nothing matches.
- Redirecting an empty or whitespace-only query to the home page without calling the catalog service.
- An error message on the results page when the catalog service fails or times out.
- One shared `SearchProductsRequest` definition for the frontend and the product catalog service, including `category`. The `catalog` repo's proto already has `category` (exact match, empty means no filter). The proto in `microservices-demo/protos/demo.proto` used by the frontend has only `query`. The change must be backward compatible.
- Unit tests for the new frontend handler.

## Acceptance criteria

Acceptance criteria keep the ticket's order. The ticket does not number them, so IDs are assigned here in that order.

**AC-1 — Header search box**
- Given a shopper is on any storefront page
- When they look at the header
- Then a search box is present
- And when they submit a query, the browser opens `/search?q=<query>`.

**AC-2 — Results page shows matching products**
- Given a shopper opens `/search?q=<query>` and at least one product matches the query
- When the results page loads
- Then the matching products are shown with the same card layout as the home page
- And each card shows its price in the shopper's selected currency.

**AC-3 — Category filter**
- Given a shopper is on the results page
- When they look at the category filter
- Then it lists the categories from the catalog plus "All"
- And when they pick a category, the URL gains `&category=<name>` and the results are narrowed to products in that category
- And when they pick "All", no category filter is applied.

**AC-4 — Case-insensitive search**
- Given the catalog contains products that match "mug" in name or description
- When a shopper searches for "MUG" and then for "mug"
- Then both searches return the same products.

**AC-5 — No matches**
- Given a shopper searches for a query that matches no products
- When the results page loads
- Then the page shows "No products found for '<query>'"
- And it shows a link back to the home page.

**AC-6 — Empty or whitespace-only query**
- Given a shopper submits an empty or whitespace-only query
- When the request reaches the search page
- Then the shopper is redirected to the home page
- And the catalog service is not called.

**AC-7 — Shared proto contract**
- Given the frontend and the product catalog service each have a `SearchProductsRequest` definition
- When this change is complete
- Then both use the same `SearchProductsRequest` definition, including `category`
- And `category` is an exact match, where empty means no filter
- And existing callers that send only `query` still work with unchanged behavior.

**AC-8 — Catalog failure or timeout**
- Given the catalog service fails or times out during a search
- When the results page is rendered
- Then the page shows an error message
- And the shopper does not get a 500 page.

**AC-9 — Frontend handler unit tests**
- Given the new frontend handler for the search page
- When the unit tests run
- Then they cover these cases: results, no results, empty query, category filter and catalog error.

## Out of scope

- Autocomplete or suggestions while typing.
- Search ranking, typo tolerance or search over reviews.
- Any change to how the catalog service matches the query (name and description, case-insensitive). It already does this and is reused as is.
- Search filters other than the single category filter.

## Test plan

| Check | Verifies |
|---|---|
| Header renders a search box on a page, and submitting it targets `/search?q=<query>` | AC-1 |
| Handler returns matching products with price in the selected currency, using the home page card layout | AC-2 |
| Handler with `category` set passes it to the catalog call and narrows results; the category list includes "All"; "All" sends no category | AC-3 |
| Handler returns the same products for "MUG" and "mug" | AC-4 |
| Handler with a query that has no matches shows the "No products found for '<query>'" message and a home page link | AC-5 |
| Handler with an empty or whitespace-only query redirects to the home page and makes no catalog call | AC-6 |
| Frontend and catalog protos contain an identical `SearchProductsRequest` including `category`; a request with only `query` still returns the same results as before | AC-7 |
| Handler with a failing or timed-out catalog call shows an error message and not a 500 | AC-8 |
| The handler unit tests exist for results, no results, empty query, category filter and catalog error, and pass | AC-9 |

## Notes and clarifications

- The ticket does not say how the category filter gets its list of categories. The ticket requires "the categories from the catalog". The design (HLD) decides how the frontend obtains them.
- The ticket does not say whether "All" adds a `category` parameter to the URL. This document reads the ticket as "All" meaning no filter, so no `category` filter is applied. This clarifies AC-3.
