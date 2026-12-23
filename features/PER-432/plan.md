# Plan — PER-432 (v3)

- made from: review feedback (plan_review)
- source: LLM planner
- needs plan review: yes
- track hint: quick
- loop: quick_fix
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

A display-only template tweak in one existing component, where the ticket names the file and expression to change, so quick_fix fits.

## What changed

No changes to the plan. The review feedback is empty and the review comments could not be fetched, so there is nothing to act on. The loop, steps and delivery stay as in v2.


## Unresolved feedback (needs a person)

- The review comments on hub PR 17 could not be retrieved (connection error to api.github.com), so the reviewer's requested changes are unknown. Please retry or restate the feedback so the plan can be revised.

## Feedback that could not be retrieved

- could not fetch review comments from hub PR 17: gh api --paginate repos/pavithrachandran70/boutique-hub/issues/17/comments failed: error connecting to api.github.com
check your internet connection or https://githubstatus.com


## Steps

1. [ ] **analyst (inline_story)** _(rerun)_ — The ticket names the file, the expression and the acceptance criteria, so one inline story is enough for Dev to code from.
   - focus: Write one story for the Shipping row in templates/cart.html: show "Free" when shipping cost units and nanos are both 0, otherwise render the amount as today. Keep .shipping_message and the cart total unchanged, and make no handler, proto or other-service changes.
2. [ ] **architect_gate (review)** _(auto)_ _(rerun)_ — Human approval of specs and this plan before Dev.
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
