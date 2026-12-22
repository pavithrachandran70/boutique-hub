## Notes for the gate

- The `ui` repo on `main` already has `category = 2` in `protos/demo.proto`, which contradicts the ticket's claim. The breakdown's open questions record this, and no spec change is needed.
- The `catalog` repo paths and stack are unknown, so Story 1 uses "verify in the `catalog` repo" throughout.
- Test 1 assumes `newHomeFrontend` wires a USD-passthrough currency stub. The story already marks this as an assumption to verify.


## What would go wrong

### C2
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
