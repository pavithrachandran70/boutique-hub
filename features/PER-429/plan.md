# Plan — PER-429 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: feature_with_architecture
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

A wishlist feature across cart-service and ui that adds new gRPC methods, a new stored per-session wishlist in Redis and a new contract with the frontend, so it needs an HLD, stories and a cross-document check.

## Steps

1. [ ] **analyst (requirements)** — The ticket's acceptance criteria must become testable Given/When/Then requirements across two repos.
   - focus: Cover the heart button, header count, Wishlist page, Move to cart, the 50-item limit, separation from the cart, persistence across restarts, and the degraded cases (catalog missing a product, cart service down). Keep sharing across devices and notifications out of scope.
2. [ ] **architect (hld)** — New gRPC methods, a new Redis-backed store and a new frontend contract need a design that keeps existing cart callers working.
   - focus: Define the backward-compatible proto additions on CartService, the Redis data model for the wishlist (separate from the cart, newest-first order, 50-item cap, idempotent add), and the frontend-to-cart-service contract. Specify failure behavior when the cart service is down and when the catalog no longer returns a product. Note that checkout and catalog are read-only context, and that EmptyCart and PlaceOrder must not touch the wishlist.
3. [ ] **scrum_master (breakdown)** — The work splits into separately implementable stories for cart-service and ui.
   - focus: Order the stories so the cart-service proto and storage come before the frontend work that uses them.
4. [ ] **designer (lld)** — Each story needs a concrete file plan across the cart-service and frontend code before coding.
   - focus: Plan the changes to the proto, the Redis storage layer and gRPC handlers in cart-service, and the heart button, header link, Wishlist page and Move to cart flow in the ui.
5. [ ] **test_architect (tests)** — The acceptance criteria list specific cases for both repos that should map to tests.
   - focus: Map the cart-service tests (add, remove, list order, 50-item limit, duplicate add) and the frontend tests (heart state, Wishlist page, Move to cart, cart service down) to the acceptance criteria.
6. [ ] **merge_pack (pack)** _(auto)_ — Loop feature_with_architecture: Deterministic merged_plan.md from ordered specs and story summaries.
7. [ ] **critic (consistency_check)** — Requirements, HLD, stories and tests across two repos must agree, especially on the proto contract.
8. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
9. [ ] **dev** _(auto)_ — Loop delivery.
10. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
11. [ ] **open_pr** _(auto)_ — Loop delivery.
12. [ ] **pr_review** _(auto)_ — Loop delivery.
13. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — The ticket states scope, acceptance criteria and out-of-scope items clearly, so no extra product sign-off is needed.
