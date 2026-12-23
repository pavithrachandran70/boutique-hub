# Story: Decide where orders are stored and which service owns them (PER-427)

## Overview

This is a research-only story (Quick track). It produces one HLD that answers: **where should orders be stored, and which service should own them?** The answer decides how the follow-up "Order history" page is built.

Today `CheckoutService` `PlaceOrder` (repo `checkout`) places the order, charges the card, ships it, sends the confirmation email and returns the result to the frontend. After that the order is not stored anywhere. Shoppers have no accounts, only a session ID.

Options to compare (from the ticket):

1. `checkout` writes each order to a new database it owns, and gets a new RPC to list a shopper's orders.
2. A new order service owns the order data. `checkout` calls it after a successful order, and the frontend reads order history from it.
3. Orders are kept in the existing Redis instance used by `cart-service`.

**No code changes are made in any repo.** The only output is the HLD document.

## Acceptance criteria

Each criterion is a checkable item on this story. The IDs match the ticket and `requirements.md`.

**AC-1: Current order flow is described**
- Given the HLD is written
- When a reader looks for how an order flows today
- Then it describes the flow from "Place Order" to the confirmation page
- And it names the services involved, as listed in the repo map:
  - `ui`, the frontend, which calls `CheckoutService` `PlaceOrder`
  - `checkout`
  - `cart-service` (`GetCart`, `EmptyCart`)
  - `catalog` (`GetProduct`)
  - `boutique` currency service (`Convert`)
  - `ship` (`GetQuote`, `ShipOrder`)
  - `payment` (`Charge`)
  - `email` (`SendOrderConfirmation`)
- And it states that the order is not stored after the result is returned to the frontend.

**AC-2: The three options are compared on all five dimensions**
- Given the three options above
- When a reader looks at the HLD comparison
- Then each option is assessed on all five dimensions:
  1. which services and protos change
  2. new infrastructure needed (database, new service, deployment)
  3. what happens when the store is down during checkout (does the order still go through?)
  4. how a shopper's orders are found, given that shoppers have no accounts, only a session ID
  5. effort, as a T-shirt size (S, M or L)
- And no option has a dimension left blank.

**AC-3: One recommendation with reasons and open questions**
- Given the comparison is complete
- When a reader reaches the end of the HLD
- Then it gives exactly one recommended option
- And it states the reasons for that choice
- And it lists the open questions a person must answer before building.

**AC-4: Follow-up tickets are proposed**
- Given an option is recommended
- When a reader looks for next steps
- Then the HLD lists the follow-up tickets needed to build the recommended option
- And each has a title and a one-line description.

**AC-5: No code changes**
- Given this ticket is research only
- When its work is complete
- Then no repo contains a code change from this ticket.

## Implementation notes

The HLD author must follow these rules:

- Read the repos for context only. Do not edit any file in them.
- The call sequence inside `PlaceOrder` (the order of the cart, catalog, currency, shipping, payment, email and `EmptyCart` calls) must be confirmed against the `checkout` repo. Verify in the `checkout` service's `PlaceOrder` implementation. The repo map gives only which RPCs `checkout` uses, not their order.
- State which store `cart-service` uses and how it keys data by session ID. Verify in the `cart-service` repo. The ticket says it uses Redis, and the repo map does not show this.
- Option 2 introduces a new service. The repo map has no order service, so the HLD describes it as new. It does not invent an existing repo for it.
- For dimension 3 (store down during checkout), state for each option whether the order still goes through. Also state what the shopper sees and whether the order is lost from history.
- For dimension 4 (finding a shopper's orders), the lookup key is the session ID. Do not propose accounts or login, which are out of scope. Where the session ID's lifetime or scope limits history, record it as an open question and do not decide it.
- Give each option exactly one of S, M or L for effort, with a one-line reason.
- Recommend one option only. Do not add options beyond the three.
- Follow-up ticket titles should cover the work the recommendation implies (for example, the store, the write path from `checkout`, the read path, the `ui` page). The list may differ from this example, since it depends on the recommended option.

### HLD location

The HLD is the ADLC HLD artifact for PER-427. The exact output path comes from the repo tree and ADLC artifact folder. Verify before writing and do not place the file inside any code repo.

## API changes

None. This story ships no code and changes no proto or RPC. The HLD may *describe* RPCs that the options would add, such as a "list orders for a session" RPC on `checkout` or on a new order service. These are proposals in a document and are not implemented.

## Data model changes

None — this story changes no stored data. The HLD may describe a possible order record and its session-ID key for each option, as part of the comparison. Nothing is created or migrated.

## Tests

This story ships no code, so the checks are review checks on the HLD. There are 5 checks, one per AC, matching the Test plan in `requirements.md`.

| # | Check | Verifies |
|---|---|---|
| 1 | The HLD has a current-flow section that goes from "Place Order" to the confirmation page, names the services and states the order is not kept | AC-1 |
| 2 | The comparison has a filled cell for each of the three options on each of the five dimensions, including an S/M/L size | AC-2 |
| 3 | The HLD ends with exactly one recommended option, reasons, and a list of open questions | AC-3 |
| 4 | The HLD lists follow-up tickets, each with a title and a one-line description | AC-4 |
| 5 | No pull request or commit from this ticket touches code in any repo | AC-5 |

## Out of scope

- Building the "Order history" page or any part of it, which belongs to the follow-up tickets.
- Implementing the chosen storage, any new service, any new RPC or any proto change.
- Adding shopper accounts or login. Shoppers are identified by session ID only.
- Changing how `checkout` places the order, charges the card, ships it or sends the confirmation email.
- Options beyond the three listed in the ticket.
