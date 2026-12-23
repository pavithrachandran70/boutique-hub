# Plan — PER-432 (v2)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: quick
- loop: quick_fix
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

A one-template display tweak in the ui repo that shows "Free" for a zero shipping cost, so it fits quick_fix.

## Steps

1. [ ] **analyst (inline_story)** — The ticket names the file, the expression and the acceptance criteria, so one inline story is enough for Dev to code from.
   - focus: Write one inline story limited to the Shipping row in templates/cart.html. Show "Free" when both units and nanos of shipping_cost are 0, and keep the existing amount display otherwise. State that .shipping_message, the cart total, all handlers, protos and other services stay unchanged.
2. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
3. [ ] **dev** _(auto)_ — Loop delivery.
4. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
5. [ ] **open_pr** _(auto)_ — Loop delivery.
6. [ ] **pr_review** _(auto)_ — Loop delivery.
7. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — Scope and acceptance criteria are stated clearly in the ticket, so no product sign-off is needed.
- **architect** — No interface, schema, config or cross-component design changes; this is a display-only template change.
- **scrum_master** — The work is a single story in a single repo, so there is nothing to split.
- **designer** — The ticket names the file and the exact expression to change, so no file-by-file plan is needed.
- **test_architect** — The acceptance criteria are simple and already map directly to cases; there are no edge cases to pin down beyond them.
- **critic** — There is only one spec document, so there is nothing to cross-check.
