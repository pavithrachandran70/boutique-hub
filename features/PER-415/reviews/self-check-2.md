## Notes for the gate

- Test 1 asserts the price string "$12.99". Whether `renderMoney` produces exactly that, and whether `newHomeFrontend`'s currency stub returns USD unchanged, depends on bodies not shown in the outline. The story already flags both as assumptions for Dev to verify.
- The `catalog` repo tree and code were not provided, so every Story 01 path is "verify". The ticket says the frontend proto lacks `category`, but the `ui` repo already has it. Whether `microservices-demo/protos/demo.proto` is a separate copy is still an open question in the breakdown.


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
