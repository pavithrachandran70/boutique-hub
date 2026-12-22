# Plan — PER-415 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: feature_with_architecture
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

Adding storefront search is a cross-service feature: the SearchProductsRequest proto gains a `category` field shared by the ui and catalog services, so it needs an HLD, a story breakdown and a cross-document check.

## Steps

1. [x] **analyst (requirements)** — The ticket has many acceptance criteria that must become clear Given/When/Then requirements.
   - focus: Cover the header search box, results page, category filter, case-insensitive matching, no-results, empty query, catalog error handling and the shared proto contract. Keep autocomplete, ranking and typo tolerance out of scope.
2. [x] **architect (hld)** — The shared SearchProductsRequest contract (adding `category`) spans the ui and catalog repos and must be backward compatible.
   - focus: Settle one SearchProductsRequest definition for both services. Make the `category` field additive so callers that send only `query` still work. Cover how the frontend gets the category list, the error and timeout handling, and the route and URL contract (/search?q=&category=).
3. [x] **scrum_master (breakdown)** — The work splits into separately implementable stories: the proto contract change and the frontend search UI and handler.
   - focus: Split by repo slice and order the stories so the proto change comes before the frontend work that uses it.
4. [x] **designer (lld)** — The frontend stories need a file-by-file plan (handler, route, template, header change, proto client) before coding.
   - focus: Give a file plan for the ui repo: the new handler, the template, the header search box and the use of the updated proto.
5. [x] **test_architect (tests)** — The acceptance criteria list explicit edge cases (results, no results, empty query, category filter, catalog error) that map directly to tests.
   - focus: Map each unit test case in the acceptance criteria to the frontend handler, and add contract-compatibility cases for the proto change.
6. [x] **merge_pack (pack)** _(auto)_ — Loop feature_with_architecture: Deterministic merged_plan.md from ordered specs and story summaries.
7. [x] **critic (consistency_check)** — Requirements, HLD, breakdown and stories must agree on the shared proto contract across both repos.
8. [x] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
9. [ ] **dev** _(auto)_ — Loop delivery.
10. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
11. [ ] **open_pr** _(auto)_ — Loop delivery.
12. [ ] **pr_review** _(auto)_ — Loop delivery.
13. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — Scope and acceptance criteria are stated clearly in the ticket, with explicit out-of-scope items, so no product sign-off is needed.
