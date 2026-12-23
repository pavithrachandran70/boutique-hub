# Requirements — PER-435: Decide how to add product reviews and ratings

## Scope

This is a research-only ticket. It ships no code. Its output is an HLD that decides how product reviews are built in a follow-up ticket.

**Background.** Product pages show no reviews or ratings, and nothing stores reviews today. Shoppers should be able to leave a 1-5 star rating with a short comment. Product pages should show the average rating and the latest reviews.

**Question to answer.** Where should reviews live, and which service should own them?

**Options to compare:**

1. Extend the product catalog service (`catalog`, `ProductCatalogService`): reviews stored with the product data and returned through new catalog methods.
2. A new reviews service with its own store, called by the frontend (`ui`).
3. Store reviews in the existing Redis instance used by the cart service (`cart-service`, `CartService`).

**In scope:**

- Describing how a product page gets its data today, and naming the services the frontend calls for it.
- Comparing the three options on the dimensions listed in the acceptance criteria.
- One recommendation with reasons, the open questions a person must answer before building, and the proposed follow-up tickets (title plus one line each).

**No code changes in any repo.** The HLD is documentation only.

## Acceptance criteria

The AC IDs below follow the order of the ticket's acceptance criteria. The comparison criterion (AC-2) lists six dimensions, and each must be addressed for all three options.

**AC-1 — Current product page data flow**
- Given the HLD is written,
- When a reader looks for how a product page gets its data today,
- Then the HLD describes that flow and names the services the frontend calls for it.

**AC-2 — Comparison of the three options**
- Given the three options (extend the catalog service, a new reviews service, Redis used by the cart service),
- When the reader looks at the comparison,
- Then, for each option, the HLD states each of the following:
  - AC-2a: which services and protos change.
  - AC-2b: what new infrastructure is needed (store, new service, deployment).
  - AC-2c: what a product page does when the review store is down, including whether the page still loads.
  - AC-2d: how a shopper is identified when leaving a review, given there are no accounts today and only a session ID, and how spam and repeat reviews are limited.
  - AC-2e: how the average rating is computed and kept up to date.
  - AC-2f: effort as a rough T-shirt size (S, M or L).

**AC-3 — Recommendation and open questions**
- Given the comparison is complete,
- When the reader reaches the end of the HLD,
- Then the HLD ends with exactly one recommended option and the reasons for it,
- And it lists the open questions a person must answer before building.

**AC-4 — Proposed follow-up tickets**
- Given a recommended option,
- When the reader looks at the proposed follow-up work,
- Then the HLD lists the follow-up tickets needed to build that option, each with a title and a one-line description.

**AC-5 — No code changes**
- Given this ticket is research only,
- When the work is finished,
- Then no repo contains code changes made by this ticket.

## Out of scope

- Building any part of reviews: no code, protos, stores, deployments or UI changes in any repo.
- Writing the follow-up tickets in full. Only titles and one-line descriptions appear in the HLD.
- Adding shopper accounts or logins. The HLD only analyzes how a shopper can be identified given the session ID that exists today.
- Review features beyond those in the ticket, such as editing or deleting reviews, moderation tooling, or review photos. These may appear only as open questions.
- Choosing implementation details (frameworks, languages, store products) beyond what the three options already name.

## Test plan

This ticket produces a document, so each check is a review of the HLD against the criteria.

| Check | Verifies |
|---|---|
| The HLD has a section on the current product page data flow, and it names the services the frontend calls. | AC-1 |
| The comparison covers all three options on every one of the six dimensions, with no gaps. | AC-2 (2a–2f) |
| Each option has an S, M or L size. | AC-2f |
| The HLD ends with a single recommendation, its reasons, and a list of open questions. | AC-3 |
| The recommendation follows from the comparison. | AC-3 |
| The follow-up tickets each have a title and a one-line description, and together cover building the recommended option. | AC-4 |
| The change set for this ticket contains no code changes in any repo. | AC-5 |
