# Plan — PER-422 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: story_with_design
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

A frontend-only 'Recently viewed' row on the home page: one repo, one story across several files, with no change to any API, proto or backend. story_with_design fits because the developer needs a file-by-file plan first.

## Steps

1. [x] **analyst (inline_story)** — Turns the ticket into one implementable story with acceptance criteria.
   - focus: Keep the story inside the ui repo. Keep the list in the shopper's browser for 30 days, with nothing stored in a backend service. Keep the 'no new routes, no proto changes' constraint in the AC.
2. [x] **designer (lld)** — The work touches several frontend parts (recording a view, per-shopper list, loading products, rendering, styling), so the developer needs a file plan.
   - focus: Name the files for recording a view on the product page, keeping the list in the browser for 30 days, loading products for the home page, rendering the row and mobile/desktop styling. Cover the catalog-missing-product case, where the product is left out and the home page still loads. Use only the existing catalog calls and add no routes.
3. [x] **test_architect (tests)** — The AC list specific edge cases that should be pinned as tests.
   - focus: Map tests 1:1 to the AC: adding a view, order and the limit of 4, the duplicate moving to the front, the empty case with no row, and a product missing from the catalog.
4. [x] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
5. [ ] **dev** _(auto)_ — Loop delivery.
6. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
7. [ ] **open_pr** _(auto)_ — Loop delivery.
8. [ ] **pr_review** _(auto)_ — Loop delivery.
9. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — Scope and acceptance criteria are stated clearly, so no product sign-off is needed.
- **architect** — No new component, API, proto or backend state is involved, so no HLD is needed.
- **scrum_master** — It is one story in one repo, so there is nothing to break down.
- **critic** — Only one spec document is produced, so there is nothing to cross-check.
