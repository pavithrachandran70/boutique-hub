# Plan — PER-428 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: complex
- loop: spike
- delivery: none (ticket ends at the pre-Dev gate)
- PR fixes run automatically: none (other PR comments go to a person)

PER-428 is a research ticket that ships no code and whose answer is a recommendation recorded in the HLD, so the spike loop fits and the ticket ends at the architect gate.

## Steps

1. [x] **analyst (inline_story)** — Turns the research question and the acceptance criteria into one story that states what the HLD must answer.
   - focus: State the research question and keep the three options as given. Carry the acceptance criteria over as the findings the HLD must cover: how a conversion works today, the comparison criteria, one recommendation, open questions and proposed follow-up tickets. State clearly that no code changes are made in any repo.
2. [x] **architect (hld)** — Records the findings in the HLD: current flow, option comparison, recommendation, open questions and follow-up tickets.
   - focus: Describe how a conversion works today: where the rates come from, how often the frontend (ui) and checkout call the currency service (boutique repo), and with which calls. Compare the three options on freshness, behaviour when the rate source is down, added latency on a product page and at checkout, new infrastructure or secrets, whether the cart price and the checkout charge can differ and how to prevent it, and effort as S/M/L. End with one recommendation and its reasons, the open questions a person must answer (rate provider, acceptable staleness) and the proposed follow-up tickets with a title and one line each. Treat boutique, checkout and ui as read-only context.
3. [x] **merge_pack (pack)** _(auto)_ — Loop spike: Deterministic merged_plan.md from ordered specs and story summaries.
4. [x] **critic (consistency_check)** — Checks that the story and the HLD agree and that every acceptance criterion is covered, since the HLD is the only deliverable.
   - focus: Check that the HLD covers every comparison criterion for all three options and that the recommendation follows from the comparison.
5. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.

## Skipped roles

- **tpm_gate** — The ticket states the scope and acceptance criteria clearly, and the research needs no separate product sign-off before the HLD.
- **scrum_master** — A spike ships no code, so there are no implementable stories to break down; the follow-up tickets are proposed in the HLD.
- **designer** — No code is written, so no file-level design is needed.
- **test_architect** — A spike has no code to test.
