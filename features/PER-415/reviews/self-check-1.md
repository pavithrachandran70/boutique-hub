## Notes for the gate

- **Test 2:** the `href="/"` check may already be satisfied by the header logo link, so it does not clearly prove the no-results home link. Asserting on text near the "No products found" message would be stronger.
- **Test 5 assertion:** change the apostrophe-bearing assertion to `"complete your search"` up front. The story's note already says to do this when the text comes from `errorMessage`, which is the planned design.
- **Template loading:** confirm that `newHomeFrontend` parses templates by glob, so `search.html` and `product_card.html` are loaded in tests. If it uses an explicit file list, the new tests fail until the list is updated. Neither the story nor the breakdown plans that change.
- **Open question from the breakdown:** `microservices-demo/protos/demo.proto` may be a separate copy that still lacks `category`. Someone at the gate should decide who owns it.
- **`catalog` repo:** its paths and stack are unknown, so Story 01-catalog is a "verify and lock" plan.


## What would go wrong

### C1
- file: stories/02-ui.md
- section: ## Tests
- quote: (missing)
- match: breakdown.md › ## Execution order › ### Story 2: Shoppers can search from the header, see results on `/search`, filter by category, and see an error message when the catalog fails › #### Verification Approach
- severity: blocking
- found by: code check
- blocks because: The test count is agreed in the breakdown and the story must match it: Dev writes the story's tests, so tests are missing or extra against what was agreed.
- problem: The breakdown's Verification Approach for Story 2 says “6 tests”, but this story's ## Tests plans 9.
- change: Make ## Tests plan exactly the tests the breakdown's Verification Approach lists for Story 2: remove each test it does not list with `REMOVE <id>: <that test's section>`. When the breakdown is the one that is wrong, say so with CANNOT_FIX for the gate.

VERDICT: FAIL
