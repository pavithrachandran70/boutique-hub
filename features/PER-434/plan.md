# Plan — PER-434 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: feature_with_architecture
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

A cross-repo change (catalog and ui) that adds a stock field to the Product gRPC contract and stored stock state, so it needs the architect-led feature loop.

## Steps

1. [x] **analyst (requirements)** — Turn the ticket's behavior and acceptance criteria into Given/When/Then requirements covering both repos.
   - focus: Cover each stock case (1-5 'Only N left', 0 'Sold out' with the button disabled, above 5 no badge, missing stock value) and the refused add with 'This product is sold out'. Keep stock decrement on order and restocking or admin pages out of scope.
2. [x] **architect (hld)** — The Product message gains a stock field, and the catalog now stores stock, so the contract and data need a design.
   - focus: Specify the backward-compatible stock field on the Product message, where the catalog keeps stock and its seed values (20, Mug 3, Salt & Pepper Shakers 0), and how the frontend treats an absent stock value. Note the impact on recommendation-service and checkout, which only read the catalog (no code changes).
3. [x] **scrum_master (breakdown)** — The work splits into a catalog story and a frontend story that developers pick up separately.
   - focus: Order the catalog contract and stock story before the frontend badge, disabled button and refused-add story.
4. [x] **designer (lld)** — Each story needs a file plan before coding in two existing codebases.
   - focus: Name the files for the proto change, the catalog stock data and its reading, and the frontend templates and cart handler.
5. [x] **test_architect (tests)** — The acceptance criteria list edge cases (each badge, missing stock, refused add) that should map 1:1 to tests in both repos.
   - focus: Map each badge case, the disabled button, the refused add and the missing stock value to a frontend test, and stock reading and returning to a catalog test.
6. [x] **merge_pack (pack)** _(auto)_ — Loop feature_with_architecture: Deterministic merged_plan.md from ordered specs and story summaries.
7. [x] **critic (consistency_check)** — The requirements, HLD, breakdown and stories span two repos and a shared contract, so they must agree.
   - focus: Check that the stock field name and type, the thresholds (0 and 1-5) and the backward-compatibility behavior match across all documents.
8. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
9. [ ] **dev** _(auto)_ — Loop delivery.
10. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
11. [ ] **open_pr** _(auto)_ — Loop delivery.
12. [ ] **pr_review** _(auto)_ — Loop delivery.
13. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — The ticket states scope, acceptance criteria and out-of-scope items clearly, so no product sign-off is needed.
