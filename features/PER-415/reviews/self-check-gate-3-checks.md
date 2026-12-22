## Checks

- C1 (story test count vs. breakdown): `stories/02-ui.md` `## Tests` opens with "6 tests, matching breakdown.md Story 2 Verification Approach" and lists six new tests in the breakdown's order. The three `TestHomeHandler*` tests are named as regression guards, not new tests. The counts agree, so the item is dropped. The fixer's dispute holds and the gate decision stands.
- `changed-since-last-review.md` shows no changes, so there are no new items inside changed sections.
- Fixture arithmetic: `usd(12, 990000000)` gives $12.99, which matches the Test 1 assertion for P1 under a USD stub that returns the price unchanged. The doc flags this stub behavior under "Assumptions to verify".
- Test 4 filter: the categories derived from the fixture are accessories, clothing and kitchen, and the Test 4 assertions list exactly those three.
- Test 3: `/search` with no `q` gives an empty trimmed query and a redirect, consistent with the handler algorithm.
- Contract: the `ui` proto already has `category = 2`, which agrees with the proto and generated code in the repo. Story 1 and Story 2 both treat the `catalog` proto as authoritative.
