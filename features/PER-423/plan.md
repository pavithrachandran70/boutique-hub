# Plan — PER-423 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: feature_with_architecture
- delivery: delivery
- PR fixes run automatically: pr_fix_minor, pr_fix_moderate (other PR comments go to a person)

Promo codes at checkout change the order request and result contract across ui, checkout and email, and the work splits into several stories, so the full architecture loop fits.

## Steps

1. [x] **analyst (requirements)** — The ticket needs to become Given/When/Then requirements covering the code, discount, display and email behavior across three repos.
   - focus: Cover the valid codes WELCOME10 and HOLIDAY25 (case-insensitive), the discount on item subtotal only (not shipping or gift wrapping), the shopper's currency, the unknown or empty code path that does not fail checkout, the 'Promo code not recognized' message, the discount row on confirmation and in the email, the discounted charge to payment, and backward compatibility. Keep codes per customer, expiry, usage limits and fixed-amount discounts out of scope.
2. [x] **architect (hld)** — The order request and result gain new fields, which is a contract change between ui and checkout. The email contract also changes, and the discount rules are configured in checkout.
   - focus: Define the additive changes to the PlaceOrder request and result and to the SendOrderConfirmation message. Define how the promo code list is configured in checkout, the rounding and currency rules for the discount, how the discounted total reaches the payment charge, and how backward compatibility is kept for orders with no code.
3. [x] **scrum_master (breakdown)** — The work splits into separate stories per repo (checkout, ui, email) that developers pick up separately, in dependency order.
   - focus: Order the stories so the checkout contract and discount logic come first, then the email and ui changes that consume them.
4. [x] **designer (lld)** — Each story touches several files across contract, calculation and display code and needs a file-level plan before coding.
   - focus: Give each story a file plan, interface changes and the discount calculation steps. Show how the discount is kept off shipping and gift wrapping.
5. [x] **test_architect (tests)** — The ticket lists explicit cases that should map to tests in each service.
   - focus: Map tests to the acceptance criteria: valid code, lower-case code, unknown code, no code, and shipping never discounted. Add a backward-compatibility case for orders without a code, in each service.
6. [x] **merge_pack (pack)** _(auto)_ — Loop feature_with_architecture: Deterministic merged_plan.md from ordered specs and story summaries.
7. [x] **critic (consistency_check)** — The requirements, HLD, breakdown, stories and tests span three repos and must agree on the contract changes, so they need a cross-check.
   - focus: Check that the request, result and email field names and the discount rules match across the HLD, stories and tests. Check that the discount never touches shipping or gift wrapping and that backward compatibility for orders without a code is covered in every service.
8. [ ] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
9. [ ] **dev** _(auto)_ — Loop delivery.
10. [ ] **pre_pr_qa** _(auto)_ — Loop delivery.
11. [ ] **open_pr** _(auto)_ — Loop delivery.
12. [ ] **pr_review** _(auto)_ — Loop delivery.
13. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — Scope, valid codes and acceptance criteria are stated clearly in the ticket and marketing's needs are explicit, so no extra product sign-off is needed before technical work.

## Planner notes

- attempt 1: loop feature_with_architecture requires ['critic']; only optional steps may be dropped
