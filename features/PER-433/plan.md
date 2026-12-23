# Plan — PER-433 (v2)

- made from: review feedback (plan_review)
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: story_with_design
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

A frontend-only change to the home page: a sort control, sorting, and a sort choice kept in the URL. It stays in one existing component with no contract changes, so story_with_design fits.

## What changed

No change to the plan. The only review feedback is missing because the PR comments could not be fetched, and nothing in the ticket calls for a different plan. All steps are still pending, so nothing needs a rerun.


## Unresolved feedback (needs a person)

- The review comments on hub PR 18 could not be retrieved (connection error to api.github.com). What changes did the reviewer ask for? Please retry the fetch or paste the comments so the plan can be revised.

## Feedback that could not be retrieved

- could not fetch review comments from hub PR 18: gh api --paginate repos/pavithrachandran70/boutique-hub/issues/18/comments failed: error connecting to api.github.com
check your internet connection or https://githubstatus.com


## Steps

1. [ ] **analyst (inline_story)** _(rerun)_ — Turns the ticket into one implementable story with acceptance criteria and tech notes.
   - focus: Keep all nine acceptance criteria. Make explicit that price sorting uses the USD price, ties keep catalog order, and an unknown or missing sort value falls back to Featured with no error.
2. [ ] **designer (lld)** _(rerun)_ — The work spans reading the sort value, sorting, rendering the control and keeping the choice in the URL, so the developer needs a file-by-file plan.
   - focus: Cover where the sort value is read, where sorting happens, the template for the labelled and keyboard-accessible control, and the mobile and desktop styling. Keep the design to the ui repo, with no new routes and no proto changes.
3. [ ] **test_architect (tests)** _(rerun)_ — The acceptance criteria name specific cases (four orders, ties, unknown value, default) that should map 1:1 to tests.
   - focus: Map a test case to each of the four orders, ties keeping catalog order, an unknown sort value, and the default.
4. [ ] **architect_gate (review)** _(auto)_ _(rerun)_ — Human approval of specs and this plan before Dev.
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
