---
key: PER-428
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: 'Title: Decide how the currency service should get up-to-date exchange rates'
---

Research only: this ticket ships no code. Its answer decides how we replace the

fixed exchange rates in a follow-up ticket.

The currency service converts every price the shopper sees, and the checkout

total, using a fixed table of exchange rates kept in the service. The rates are

never updated, so prices in EUR, GBP or JPY drift away from real rates over time.

Question: how should the currency service get current exchange rates?

Options to compare:

1. Call an external exchange-rate API on each conversion, with an in-memory

   cache that expires after a set time.
2. A scheduled job fetches the rates once a day and stores them where the

   currency service reads them; conversions never call outside.
3. Keep the fixed table, and update it by hand with each release.

## Acceptance Criteria

* The HLD describes how a conversion works today: where the rates come from,

  which services call the currency service (frontend and checkout), and how

  often.
* The HLD compares the three options on:
  * how fresh the rates are
  * what happens when the rate source is down (do prices and checkout still

    work?)
  * added latency on a product page and at checkout
  * new infrastructure or secrets needed (API key, scheduler, storage)
  * whether the price on the cart page and the amount charged at checkout can

    differ, and how to prevent it
  * effort, as rough T-shirt sizes (S/M/L)
* The HLD ends with one recommendation and the reasons for it, and lists the

  open questions a person must answer before building (for example, which rate

  provider and how stale a rate may be).
* The HLD proposes the follow-up tickets (titles and one line each) needed to

  build the recommended option.
* No code changes in any repo.
