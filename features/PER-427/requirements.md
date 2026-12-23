# Requirements — PER-427: Decide how to store orders for an order history page

## Scope

This is a research-only ticket. It produces an HLD that answers one question: where should orders be stored, and which service should own them? The answer decides how a follow-up "Order history" page is built.

Today the checkout service (`CheckoutService` `PlaceOrder`) places the order, charges the card, ships it and sends the confirmation email. It then returns the result to the frontend, and the order is not kept anywhere. Shoppers have no accounts, only a session ID.

In scope:

- Describe how an order flows today, from "Place Order" to the confirmation page, naming the services involved.
- Compare the three options from the ticket on five dimensions:
  1. Option 1: checkout writes orders to a new database it owns, and gets a new RPC to list a shopper's orders.
  2. Option 2: a new order service owns the order data, checkout calls it after a successful order, and the frontend reads order history from it.
  3. Option 3: orders are kept in the existing Redis instance used by the cart service.
- End with one recommendation, the reasons for it, and the open questions a person must answer before building.
- Propose the follow-up tickets (a title and one line each) needed to build the recommended option.

The five comparison dimensions are:

1. Which services and protos change.
2. New infrastructure needed (database, new service, deployment).
3. What happens when the store is down during checkout (does the order still go through?).
4. How a shopper's orders are found, given that shoppers have only a session ID.
5. Effort, as rough T-shirt sizes (S/M/L).

Delivery is one inline story for the research question. Each acceptance criterion below is a checkable item on that story.

No code changes are made in any repo.

## Acceptance criteria

**AC-1: Current order flow is described**
- Given the HLD is written
- When a reader looks for how an order flows today
- Then it describes the flow from "Place Order" to the confirmation page
- And it names the services involved, as listed in the repo map (the `checkout` service and the services it calls: `cart-service`, `catalog`, `boutique` currency service, `ship`, `payment`, `email`, plus the `ui` frontend)
- And it states that the order is not stored after the result is returned to the frontend.

**AC-2: The three options are compared on all five dimensions**
- Given the three options from the ticket
- When a reader looks at the HLD comparison
- Then each option is assessed on all five dimensions:
  - which services and protos change
  - new infrastructure needed (database, new service, deployment)
  - what happens when the store is down during checkout (does the order still go through?)
  - how a shopper's orders are found, given that shoppers have no accounts, only a session ID
  - effort as a T-shirt size (S, M or L)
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

## Out of scope

- Building the "Order history" page or any part of it. That belongs to the follow-up tickets.
- Implementing the chosen storage, any new service, any new RPC or proto change.
- Adding shopper accounts or login. Shoppers are identified by session ID today. The comparison only has to say how orders are found under that constraint.
- Changing how checkout places the order, charges the card, ships it or sends the confirmation email.
- Options beyond the three listed in the ticket.

## Test plan

This ticket ships no code, so the checks are review checks on the HLD.

| Check | Verifies |
|---|---|
| The HLD has a current-flow section that goes from "Place Order" to the confirmation page and names the services | AC-1 |
| The comparison has a cell filled for each of the three options on each of the five dimensions, including an S/M/L size | AC-2 |
| The HLD ends with one recommended option, reasons, and a list of open questions | AC-3 |
| The HLD lists follow-up tickets, each with a title and a one-line description | AC-4 |
| No pull request or commit from this ticket touches code in any repo | AC-5 |
