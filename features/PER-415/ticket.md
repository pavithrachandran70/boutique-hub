---
key: PER-415
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: 'Title: Add product search bar to the storefront'
---

Shoppers can only find products by scrolling the home page. Add a search bar to

the storefront header so they can find products by keyword, with an optional

category filter.

The product catalog service already exposes `SearchProducts`, which matches the

query case-insensitively against product name and description. The frontend

does not call it yet. The `catalog` repo's proto has a `category` field on

`SearchProductsRequest` (exact match, empty means no filter), but the proto in

`microservices-demo/protos/demo.proto` used by the frontend has only `query`.

The design must settle one contract for both services.

## Acceptance Criteria

* Every page has a search box in the header. Submitting it opens

  `/search?q=<query>`.
* The results page shows matching products with the same card layout as the

  home page, including the price in the shopper's selected currency.
* The results page has a category filter (the categories from the catalog,

  plus "All"). Picking one adds `&category=<name>` to the URL and narrows the

  results.
* Search is case-insensitive: "MUG" and "mug" return the same products.
* When nothing matches, the page shows "No products found for '<query>'" and a

  link back to the home page.
* An empty or whitespace-only query redirects to the home page and does not

  call the catalog service.
* The frontend and the product catalog service use the same

  `SearchProductsRequest` definition, including `category`. The proto change

  is backward compatible: existing callers that send only `query` still work.
* If the catalog service fails or times out, the results page shows an error

  message instead of a 500 page.
* Unit tests cover the new frontend handler: results, no results, empty query,

  category filter and catalog error.

## Out of scope

* Autocomplete or suggestions while typing.
* Search ranking, typo tolerance or search over reviews.
