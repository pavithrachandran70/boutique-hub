# Story 01-catalog: The catalog `SearchProductsRequest` is the documented, tested reference contract (`query` plus exact-match `category`)

**Repo:** `catalog`

## Overview

The storefront search needs one `SearchProductsRequest` definition shared by the frontend (`ui`) and the product catalog service (`catalog`). The `catalog` proto is the reference. This story does four things:

- confirms the `category` field in the `catalog` proto
- aligns its documenting comment
- confirms the `SearchProducts` server honors `category` (exact match, empty means no filter)
- locks that behavior with 4 tests

Query-only callers must behave exactly as before. Matching on name and description is not changed (HLD sections 4 and 8.1). This story lands first, because Story 02-ui takes the `category` field number and semantics from it.

**Paths.** No `repo-tree`, `repo-context` or `repo-outline` was provided for `catalog`, so its stack, layout and test runner are unknown. Every `catalog` path below is therefore "verify in the `catalog` repo". The implementer resolves each one before editing. No path, language, framework or test runner is invented. Only the `ui` tree is known, and no `ui` file changes in this story.

**Clarifications (no new AC).**

- The `ui` repo's `protos/demo.proto` and `genproto/demo.pb.go` already contain `string query = 1;` and `string category = 2;` on `SearchProductsRequest`, with `GetCategory()`. The ticket describes the frontend proto as query-only. That does not match the `ui` `main` branch. `microservices-demo/protos/demo.proto` may be a separate copy that still lacks `category`. This stays an open question in breakdown.md and is not decided here.
- Story 02-ui owns the whole `ui` file plan:
  - the proto check against this story's block (regenerate with `genproto.sh` only if it differs)
  - `searchCatalog` in `rpc.go`
  - `searchHandler` in `handlers.go`
  - the `/search` route in `main.go`. It is **added** next to the existing route registrations. The existing `r.HandleFunc(baseUrl+"/product/{id}", svc.productHandler)` registration (and every other existing route) must stay in place. Replacing it would make every product card link return 404, on the home page and on the results page (AC-2). Direct handler unit tests do not catch this, so Story 02-ui must check the registrations in `main.go` after the edit.
  - `templates/search.html`, `templates/product_card.html` and the header search form in `templates/header.html`
  - the tests in `handlers_test.go`, including the frontend handler cases (results, no results, empty query, category filter, catalog error) and the contract-compatibility test `TestSearchProductsRequestHasCategory`
- This story only supplies the contract that Story 02-ui copies. Its own 4 tests are the catalog-side contract-compatibility cases.

## Acceptance criteria

Taken from requirements.md (AC-4, AC-7) and breakdown.md Story 1, with the same wording and count:

1. Given the catalog `SearchProductsRequest`, when it is inspected, then it has `query` and `category`, `category` is an exact match, and empty means no filter. (AC-7, catalog side)
2. Given a caller that sends only `query`, when `SearchProducts` is called, then it returns the same products as before the change. (AC-7)
3. Given a request with `query` and a non-empty `category`, when `SearchProducts` is called, then only matching products that have exactly that category are returned. (AC-7)
4. Given a request with an empty `category`, when `SearchProducts` is called, then no category filter is applied. (AC-7)
5. Given a catalog with products matching "mug" in name or description, when `SearchProducts` is called with "MUG" and then with "mug", then both calls return the same products. (AC-4, verified only, matching is not changed)

## API changes

Expected: no change to the public gRPC interface. The work confirms what is already there.

- `rpc SearchProducts(SearchProductsRequest) returns (SearchProductsResponse)` on `hipstershop.ProductCatalogService` is unchanged.
- `SearchProductsResponse` (`repeated Product results = 1`) is unchanged.
- `SearchProductsRequest` must have this shape. Only the comment wording may be aligned. The field name, number and type are not edited:

```proto
message SearchProductsRequest {
    string query = 1;

    // Exact, case-sensitive category match. Empty means no category filter.
    // A product matches when this value is one of its categories.
    string category = 2;
}
```

- If the `catalog` proto has a different number or type for `category`, the `catalog` proto stays authoritative. Do not renumber or retype anything. Report the real value on PER-415-2 (Story 02-ui) before it starts, because `ui` copies the number from here.
- "Same definition" (AC-7) means the `SearchProductsRequest` message blocks match in field names, types and numbers. Comments and the rest of the file may differ.
- No new RPC and no new field.
- Errors: none new. `SearchProducts` keeps its current error behavior.

**Consumer view (for reference, no change here).**

- `ui` generated client (`genproto/demo_grpc.pb.go`): `ProductCatalogServiceClient.SearchProducts(ctx, *SearchProductsRequest, ...grpc.CallOption) (*SearchProductsResponse, error)`.
- `ui` generated request type (`genproto/demo.pb.go`): `SearchProductsRequest` with fields `Query` and `Category` and getters `GetQuery()` and `GetCategory()`.
- A caller that sets only `Query` sends `Category == ""`, which means no filter.

## Data model changes

None. At most the comment on `category` is aligned, plus tests. Stored data and the wire format do not change. A proto3 scalar `category` is wire-compatible, and a caller that omits it sends `""`, which means no filter.

## File plan

All `catalog` paths are placeholders to resolve in the repo (see Overview). No `ui` file is in this plan.

### File: the `catalog` proto file that defines `SearchProductsRequest` (path: verify in the `catalog` repo)

Find the message `SearchProductsRequest`. It is a message, not a function, so it has no function heading.

- Compare it with the block under "API changes".
- If only the comment above `category` differs, replace it with the comment from that block.
- If the field name, number or type differs, stop. Follow the rule under "API changes" and do not edit the field.

### File: generated proto code in the `catalog` repo, only if it is committed (path: verify in the `catalog` repo)

Regenerate it with the repo's own codegen command only if the proto file changed above. A comment-only change usually still changes generated code, because comments are copied into it. Do not hand-edit generated code. If the proto is unchanged, leave this file alone.

### File: the `catalog` server file that implements `SearchProducts` (path: verify in the `catalog` repo)

#### Function: SearchProducts

Find the `SearchProducts` method of the `ProductCatalogService` implementation. It takes a `SearchProductsRequest` and returns a `SearchProductsResponse`. Check these four behaviors against the real code. Change only what is not already true, and keep the existing names and structure.

1. The query match is case-insensitive against name and description. Leave it as it is.
2. A non-empty `category` keeps only products where at least one entry of the product's `categories` equals `category` exactly (case-sensitive, no trimming).
3. An empty `category` applies no filter.
4. An empty `query` with a non-empty `category` keeps its current behavior. Do not change it.

Algorithm notes (apply only if item 2 or 3 is not already true):

- Keep the existing query matching and its order of operations. Do not rewrite or reorder it.
- Add the category rule as a separate filter on the products that already matched the query. Insert it directly after the existing name and description match (find the exact line in the `catalog` source; the repo code was not provided). When the request's category is `""`, skip the filter.
- Result order and the response shape stay as today.
- What each caller passes today, and what the rule does:
  - `ui` home page: `searchProducts(ctx, category)` in `ui/rpc.go` builds `&pb.SearchProductsRequest{Category: category}`. It sends only `category`, with `query` empty. This falls under item 4, so behavior is unchanged. The caller is on the home page path in `ui/handlers.go` (`homeHandler`, verify there).
  - `ui` search page (Story 02-ui, new `searchCatalog` in `ui/rpc.go`): sends `query` and `category`. The category filter applies when `category` is non-empty.
  - Any query-only caller: `category` is `""`, so no filter applies and results are identical to before.
  - `checkout` calls only `GetProduct`, and `recommendation-service` calls only `ListProducts`. Neither calls `SearchProducts`.

If items 2 and 3 already hold, there is no code change in this file. Record that in the PR description.

### File: the `catalog` test file for `SearchProducts` (path: verify in the `catalog` repo)

Covers the 4 tests defined under `## Tests`, in the repo's existing test style. If an equivalent test already exists, keep it and note in the PR which existing test covers which case, instead of adding a duplicate. Reuse the repo's existing fixture and server setup if it has them. Use the fixture under `## Tests` only when none exists. The test code is written once, under `## Tests`.

No other file changes.

## Tests

4 tests, matching the breakdown.md Verification Approach for this story. The `catalog` language and test runner are not shown in the provided context, so the cases are stack-neutral (setup, call, assert). Write them in the repo's own language and framework, using the real request type `SearchProductsRequest` with its `query` and `category` fields. These are the catalog-side contract-compatibility cases. The frontend handler cases and the `ui` proto check live in Story 02-ui.

**Shared fixture** (use the repo's existing catalog fixture if it has equivalent data; otherwise create this one in the tests):

| id | name | description | categories |
|---|---|---|---|
| P1 | Mug | A ceramic mug | kitchen |
| P2 | Salt shakers | Kitchen set, pairs with a mug | kitchen |
| P3 | Sunglasses | UV protection | accessories |
| P4 | Mug cozy | Knitted sleeve | clothing |

Matching "mug" case-insensitively on name or description gives P1, P2 and P4.

**Test 1: query only returns the same products as before (AC-7, backward compatibility)**
- Call `SearchProducts` with `query = "mug"` and `category` unset.
- Assert the result IDs are exactly {P1, P2, P4}. This is the pre-change behavior for a caller that sends only `query`.

**Test 2: query plus category returns only products that also have that category (AC-7)**
- Call `SearchProducts` with `query = "mug"` and `category = "kitchen"`.
- Assert the result IDs are exactly {P1, P2}. P4 matches the query but is excluded because its category is `clothing`.

**Test 3: empty category applies no filter (AC-7)**
- Call `SearchProducts` with `query = "mug"` and `category = ""` (set explicitly).
- Assert the result IDs are exactly {P1, P2, P4}, the same set as Test 1.

**Test 4: "MUG" and "mug" return the same products (AC-4)**
- Call `SearchProducts` with `query = "MUG"`, then with `query = "mug"`, both with an empty `category`.
- Assert both calls return the same set of IDs, {P1, P2, P4}.

**Mapping of this story's acceptance criteria to tests**

| Story AC | Covered by |
|---|---|
| 1 (contract inspection) | The proto confirmation in the file plan. It is not a separate test, so the count stays at 4. |
| 2 | Test 1 |
| 3 | Test 2 |
| 4 | Test 3 |
| 5 | Test 4 |

The sameness check between the `catalog` and `ui` `SearchProductsRequest` blocks is verified on the `ui` side. See `TestSearchProductsRequestHasCategory` in Story 02-ui.

## Out of scope

- Any change to how the catalog matches `query` against name and description.
- Any change in the `ui` repo, including its copy of the proto, its generated code, the search handler, templates, header search box and route registration. Story 02-ui owns them. That story must add the `/search` route without removing or replacing the existing `/product/{id}` route or any other existing route.
- Any new RPC or new field beyond `category`.
- Changing the current behavior of an empty `query` with a non-empty `category`. It stays as it is today.
- Making the category comparison case-insensitive. The contract is exact and case-sensitive.
- Autocomplete or suggestions while typing, search ranking, typo tolerance, and search over reviews (ticket).
