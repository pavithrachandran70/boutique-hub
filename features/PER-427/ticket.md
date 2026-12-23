---
key: PER-427
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: 'Title: Decide how to store orders for an order history page'
---

Research only: this ticket ships no code. Its answer decides how we build an

"Order history" page in a follow-up ticket.

Today orders are not stored anywhere. The checkout service places the order,

charges the card, ships it, sends the confirmation email and returns the

result to the frontend, and then the order is gone. To show shoppers their

past orders, something has to keep them.

Question: where should orders be stored, and which service should own them?

Options to compare:

1. The checkout service writes each order to a new database it owns, and gets a

   new RPC to list a shopper's orders.
2. A new order service owns the order data. Checkout calls it after a

   successful order, and the frontend reads order history from it.
3. Orders are kept in the existing Redis instance used by the cart service.

## Acceptance Criteria

* The HLD describes how an order flows today, from "Place Order" to the

  confirmation page, naming the services involved.
* The HLD compares the three options on:
  * which services and protos change
  * new infrastructure needed (database, new service, deployment)
  * what happens when the store is down during checkout (does the order still

    go through?)
  * how a shopper's orders are found, given that shoppers have no accounts

    today, only a session ID
  * effort, as rough T-shirt sizes (S/M/L)
* The HLD ends with one recommendation and the reasons for it, and lists the

  open questions a person must answer before building.
* The HLD proposes the follow-up tickets (titles and one line each) needed to

  build the recommended option.
* No code changes in any repo.
