# Plan — PER-433 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: story_with_design
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

A frontend-only sort control on the home page of the ui repo, one story that needs a file-by-file design and changes no interface other code relies on, so story_with_design fits.

## Steps

1. [ ] **analyst (inline_story)** — Turns the ticket into one implementable story with acceptance criteria and tech notes.
   - focus: Keep the scope inside the ui repo. Treat catalog as read-only context: it already returns every product with its USD price. Keep the acceptance criteria on the four sort orders, USD-based price sorting regardless of the selected currency, stable ordering for ties, the Featured fallback for an unknown or missing value, keyboard access with a visible label, and mobile and desktop layout. Do not add routes, proto changes or changes to other services.
2. [ ] **designer (lld)** — The ticket asks for a file-by-file design because the work spans reading the sort value, sorting, rendering the control and keeping the choice across reloads.
   - focus: Name the exact ui files and functions that change: where the sort value is read from the URL, where products are sorted, which template or partial renders the control, and how the selected option is preserved. Specify that price sorting uses the USD price before currency conversion and that the sort is stable so ties keep catalog order. Include the fallback to Featured for unknown or missing values.
3. [ ] **test_architect (tests)** — The acceptance criteria list specific cases that should map to tests.
   - focus: Map tests to each of the four orders, ties keeping catalog order, an unknown sort value, a missing sort value (the default), and price ordering that stays the same across selected currencies.
4. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
5. [ ] **dev** _(auto)_ — Loop delivery.
6. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
7. [ ] **open_pr** _(auto)_ — Loop delivery.
8. [ ] **pr_review** _(auto)_ — Loop delivery.
9. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — The ticket states the scope and acceptance criteria clearly, so no product-scope sign-off is needed.
- **architect** — No new component, API, schema or cross-repo contract is involved, so no HLD is needed.
- **scrum_master** — It is a single story in a single repo, so there is nothing to split.
- **critic** — Only one spec document is produced, so there is nothing to cross-check.
