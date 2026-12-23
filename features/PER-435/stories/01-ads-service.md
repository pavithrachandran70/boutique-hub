# Story — PER-435: Decide how to add product reviews and ratings

## Overview

**Track:** Quick (research-only spike). The deliverable is the HLD for PER-435, not code.

**Question.** Where should product reviews live, and which service should own them?

Product pages show no reviews or ratings today and nothing stores reviews. Shoppers should be able to leave a 1-5 star rating with a short comment, and product pages should show the average rating and the latest reviews.

**Options the HLD must compare:**

1. Extend the product catalog service (`catalog`, `ProductCatalogService`): reviews stored with the product data and returned through new catalog methods.
2. A new reviews service with its own store, called by the frontend (`ui`).
3. Store reviews in the existing Redis instance used by the cart service (`cart-service`, `CartService`).

**No code changes in any repo.** This story produces documentation only. It changes no code, protos, stores or deployments in `boutique`, `shop-assistant-service`, `recommendation-service`, `cart-service`, `ads-service`, `catalog`, `email`, `ship`, `payment`, `checkout` or `ui`. The repos are read for context only.

## Acceptance criteria

The AC IDs follow the order of the ticket's acceptance criteria. Each is a checkable item for the HLD.

**AC-1 — Current product page data flow**
- Given the HLD is written,
- When a reader looks for how a product page gets its data today,
- Then the HLD describes that flow and names the services the frontend calls for it.
- Check: the HLD has a "current data flow" section that names those services. The repo map shows `ui` calling `catalog` (`ProductCatalogService`) and other services. Verify the exact product-page calls in the `ui` repo before writing it.

**AC-2 — Comparison of the three options**
- Given the three options,
- When the reader looks at the comparison,
- Then, for each option, the HLD states each of the following:
  - AC-2a: which services and protos change.
  - AC-2b: what new infrastructure is needed (store, new service, deployment).
  - AC-2c: what a product page does when the review store is down, including whether the page still loads.
  - AC-2d: how a shopper is identified when leaving a review, given there are no accounts today and only a session ID, and how spam and repeat reviews are limited.
  - AC-2e: how the average rating is computed and kept up to date.
  - AC-2f: effort as a rough T-shirt size (S, M or L).
- Check: a comparison table or per-option subsections cover all six dimensions for all three options, with no empty cells.

**AC-3 — Recommendation and open questions**
- Given the comparison is complete,
- When the reader reaches the end of the HLD,
- Then the HLD ends with exactly one recommended option and the reasons for it,
- And it lists the open questions a person must answer before building.
- Check: the final sections of the HLD are the recommendation and the open questions, and the recommendation follows from the comparison.

**AC-4 — Proposed follow-up tickets**
- Given a recommended option,
- When the reader looks at the proposed follow-up work,
- Then the HLD lists the follow-up tickets needed to build that option, each with a title and a one-line description.
- Check: each proposed ticket has a title and one line, and together they cover building the recommended option.

**AC-5 — No code changes**
- Given this ticket is research only,
- When the work is finished,
- Then no repo contains code changes made by this ticket.
- Check: the change set contains no code files in any repo.

## File plan

| Path | Action | Purpose |
|---|---|---|
| `hld.md` | Create (by the architect step) | The ticket's HLD: current data flow, three-option comparison, recommendation, open questions, proposed follow-up tickets. |
| Any file in any repo | No change | AC-5. The repos are read for context only. |

`repo-tree` was not provided. `hld.md` is the spec artifact named by the plan, not a path inside a repo. Verify the artifact location in the ticket's spec folder.

## Implementation notes

- The architect reads `cart-service`, `catalog`, `recommendation-service` and `ui` for context only. The repo map shows `ui` depends on `catalog` (`ProductCatalogService` `GetProduct`, `ListProducts`, `SearchProducts`), `cart-service`, `recommendation-service`, `ads-service`, `boutique` (`CurrencyService`), `ship` and `checkout`. `recommendation-service` depends on `catalog` (`ListProducts`). The HLD must confirm which of these the product page uses.
- `checkout` also depends on `catalog` (`GetProduct`), so a catalog change affects more than the frontend. Note this in the option 1 comparison.
- Repo context for the stack of each repo is not filled in ("Describe this repo's stack…"). Where a stack detail matters to an option, such as which store `catalog` uses, write "verify in the repo" rather than assuming.
- The HLD describes outcomes and trade-offs only. It does not prescribe frameworks or store products beyond the three options already named.
- Session ID is the only shopper identity today. The HLD compares how each option can use it and how it can limit spam and repeat reviews. It does not propose accounts.
- Follow-up build work stays out of scope except as proposed ticket titles with one line each.
- Features beyond the ticket (editing or deleting reviews, moderation, photos) may appear only as open questions.

## API changes

None. This story changes no public function, method, class, CLI command, endpoint or proto. The HLD describes the API changes each option would need (AC-2a) but makes none of them.

## Data model changes

None. This story changes no field, type, default or stored format. The HLD describes where reviews could be stored under each option but creates no store.

## Tests

Each check is a review of the HLD against the criteria. There are 7 checks.

| # | Check | AC |
|---|---|---|
| 1 | The HLD has a section on the current product page data flow, and it names the services the frontend calls. | AC-1 |
| 2 | The comparison covers all three options on every one of the six dimensions, with no gaps. | AC-2 (2a–2e) |
| 3 | Each option has an S, M or L size. | AC-2f |
| 4 | The HLD ends with a single recommendation, its reasons, and a list of open questions. | AC-3 |
| 5 | The recommendation follows from the comparison. | AC-3 |
| 6 | The follow-up tickets each have a title and a one-line description, and together cover building the recommended option. | AC-4 |
| 7 | The change set for this ticket contains no code changes in any repo. | AC-5 |

## Out of scope

- Building any part of reviews: no code, protos, stores, deployments or UI changes in any repo.
- Writing the follow-up tickets in full. Only titles and one-line descriptions appear in the HLD.
- Adding shopper accounts or logins. The HLD only analyzes identification with the session ID that exists today.
- Review features beyond the ticket, such as editing, deleting, moderation tooling or photos. These may appear only as open questions.
- Choosing implementation details (frameworks, languages, store products) beyond what the three options already name.
