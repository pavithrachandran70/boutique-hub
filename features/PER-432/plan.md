# Plan — PER-432 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: quick
- loop: quick_fix
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

A one-repo template tweak that shows "Free" instead of $0.00 for zero shipping in the cart, so quick_fix fits.

## Steps

1. [ ] **analyst (inline_story)** — Turns the ticket into one inline story that Dev can code from directly.
   - focus: Keep the story to the Shipping row in templates/cart.html. Show "Free" when shipping cost units and nanos are both 0, and render the amount as today otherwise. Keep .shipping_message and the cart total unchanged, and make no handler, proto or other service changes.
2. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
3. [ ] **dev** _(auto)_ — Loop delivery.
4. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
5. [ ] **open_pr** _(auto)_ — Loop delivery.
6. [ ] **pr_review** _(auto)_ — Loop delivery.
7. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — Not part of the quick_fix loop, and the scope and acceptance criteria are already stated clearly.
- **critic** — There is only one short story, so there are no documents to cross-check.
- **architect** — No interface, schema or config changes; this is a template-only display change.
- **scrum_master** — The work is a single story and does not need a breakdown.
- **designer** — The ticket names the file and the line to change, so no file plan is needed.
- **test_architect** — Not part of the quick_fix loop, and the acceptance criteria are simple enough to be tested as written.
