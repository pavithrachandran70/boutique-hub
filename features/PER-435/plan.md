# Plan — PER-435 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: complex
- loop: spike
- delivery: none (ticket ends at the pre-Dev gate)
- PR fixes run automatically: none (other PR comments go to a person)

Research-only ticket that compares three ways to store and own product reviews and ends in a recommendation, so the spike loop fits: the story states the question, the HLD records the findings, and the ticket ends at the gate.

## Steps

1. [ ] **analyst (inline_story)** — Turns the ticket's question and acceptance criteria into one story that states what the HLD must answer.
   - focus: State the question (where reviews live and which service owns them) and the three options. Turn each acceptance-criteria bullet into a checkable item for the HLD. Say explicitly that no code changes in any repo. Keep the follow-up build work out of scope except as proposed ticket titles.
2. [ ] **architect (hld)** — Writes the findings: how a product page gets its data today, the three-option comparison, the recommendation and the follow-up tickets.
   - focus: Read cart-service, catalog, recommendation-service and ui for context only. Describe how a product page gets its data today and name the services the frontend calls. Compare the three options on: services and protos that change, new infrastructure, what the product page does when the review store is down, how a shopper is identified (session ID only, no accounts) with spam and repeat-review limits, how the average rating is computed and kept current, and S/M/L effort. End with one recommendation and its reasons, the open questions a person must answer before building, and follow-up ticket titles with one line each.
3. [ ] **merge_pack (pack)** _(auto)_ — Loop spike: Deterministic merged_plan.md from ordered specs and story summaries.
4. [ ] **critic (consistency_check)** — The ticket has a long list of acceptance criteria, and the story and HLD must agree on them. The critic checks that the HLD covers every criterion.
   - focus: Check that the HLD covers every acceptance-criteria bullet, that the comparison treats all three options on every dimension, and that the recommendation follows from the comparison. Flag any proposed code change.
5. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.

## Skipped roles

- **tpm_gate** — The loop has no product sign-off step, and the ticket's question and acceptance criteria are already clear.
- **scrum_master** — Nothing is built in this ticket, so there are no stories to split; the follow-up tickets are proposed inside the HLD.
- **designer** — No code is written, so no file-level design is needed.
- **test_architect** — No code ships, so there are no tests to plan.
