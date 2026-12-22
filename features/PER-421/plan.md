# Plan — PER-421 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: quick_fix
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

Pricing refactor inside one existing component of the ship repo (rates into a table in quote.go, a new large-order rate) with the gRPC interface unchanged, so quick_fix fits.

## Steps

1. [x] **analyst (inline_story)** — The ticket already gives exact rules and acceptance criteria, so one inline story is enough for Dev to code from.
   - focus: Keep the story to the ticket's rule order (empty cart, then free at $75 or more, then more than 10 items at $14.99, then $8.99). State that a missing or non-USD subtotal counts as below the free threshold. Carry over the named constants, the new function in quote.go called from GetQuote, and the listed unit test cases. Make clear that GetQuoteRequest, GetQuoteResponse and the gRPC interface do not change.
2. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
3. [ ] **dev** _(auto)_ — Loop delivery.
4. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
5. [ ] **open_pr** _(auto)_ — Loop delivery.
6. [ ] **pr_review** _(auto)_ — Loop delivery.
7. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — Scope and acceptance criteria are stated precisely and nothing in the ticket is ambiguous or needs product sign-off.
- **architect** — No API, schema or cross-repo contract changes, so no HLD is needed.
- **scrum_master** — It is one story in one repo, so there is nothing to break down.
- **designer** — The ticket already names the files and functions to change (quote.go, main.go, shippingservice_test.go), so no separate file plan is needed.
- **test_architect** — The ticket already lists the exact test cases to cover.
- **critic** — Only one spec document is produced, so there is nothing to cross-check.
