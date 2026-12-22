# Proposed tickets

## PER-415-1
- title: Align the catalog `SearchProductsRequest` with the shared contract and confirm query-only callers are unchanged (do first)
- repo: catalog
- ac: AC-7 (catalog side only). The catalog definition, with `category` as an exact match where empty means no filter, is the reference both services share. Calls that send only `query` must behave exactly as before. AC-4 is already met by the existing `SearchProducts` matching and is only verified here, with no change to matching.

## PER-415-2
- title: Add storefront product search: header search box, `/search` results page with category filter, empty-query redirect and catalog error handling, using the shared proto
- repo: ui
- ac: AC-1 (header search box on every page, submit opens `/search?q=<query>`); AC-2 (results with home-page card layout and price in the selected currency); AC-3 (category filter listing catalog categories plus "All", adds `&category=<name>`); AC-4 (same results for "MUG" and "mug" via the catalog call); AC-5 (the "No products found for '<query>'" message and a link home); AC-6 (an empty or whitespace-only query redirects home with no catalog call); AC-7 (frontend side: the proto used by the frontend gets the same `SearchProductsRequest` including `category`, backward compatible); AC-8 (an error message instead of a 500 on catalog failure or timeout); AC-9 (unit tests for the new handler: results, no results, empty query, category filter, catalog error). Depends on PER-415-1 for the agreed contract.
