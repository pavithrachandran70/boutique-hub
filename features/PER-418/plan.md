# Plan — PER-418 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: feature_with_architecture
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

A two-repo feature that adds two fields to the shipping service's GetQuote contract and shows them in the UI, so it needs an HLD and a story breakdown (feature_with_architecture).

## Steps

1. [ ] **analyst (requirements)** — The ticket must become Given/When/Then requirements covering the shipping calculation and the two UI surfaces.
   - focus: Cover the business-day rules (weekends skipped, order date in UTC, +2 business days for more than 10 items), the cart and confirmation displays, the empty-cart case, and the fallback when the shipping service returns no dates or fails. Keep holidays, delivery speeds and per-country estimates out of scope.
2. [ ] **architect (hld)** — GetQuoteResponse gains fields 2 and 3, a contract shared by ship, ui and checkout, so the HLD must pin it down.
   - focus: Specify the proto change (delivery_earliest = 2, delivery_latest = 3, YYYY-MM-DD in UTC) and backward compatibility for callers that read only cost_usd. Decide where the window is computed, which is ship, and how the confirmation page gets the window. Check whether checkout's PlaceOrder path needs to carry it. Describe the rollout when ship and ui are deployed in different orders.
3. [ ] **scrum_master (breakdown)** — The work splits into a ship story and a ui story that developers pick up separately, with ship first.
   - focus: Order the stories so the ship contract and calculation land before the ui consumes them. Keep one story per repo slice.
4. [ ] **designer (lld)** — Each story needs a file plan: the business-day calculation in ship, and the cart and confirmation templates and handlers in ui.
   - focus: In ship, plan the date calculation and the proto regeneration. In ui, plan the date formatting ('Mon, Dec 28'), the empty-cart case and the graceful fallback to no delivery line.
5. [ ] **test_architect (tests)** — The acceptance criteria name specific edge cases (Friday, Saturday, more than 10 items, empty cart, missing dates) that should map to tests.
   - focus: Map the listed unit-test cases in ship and ui 1:1 to acceptance criteria. Include the boundary of exactly 10 versus 11 items.
6. [ ] **merge_pack (pack)** _(auto)_ — Loop feature_with_architecture: Deterministic merged_plan.md from ordered specs and story summaries.
7. [ ] **critic (consistency_check)** — Requirements, HLD, breakdown and stories across two repos must agree on field names, numbers and date formats.
8. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
9. [ ] **dev** _(auto)_ — Loop delivery.
10. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
11. [ ] **open_pr** _(auto)_ — Loop delivery.
12. [ ] **pr_review** _(auto)_ — Loop delivery.
13. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — The ticket states scope, acceptance criteria and out-of-scope items clearly, so no product sign-off is needed before technical work.
