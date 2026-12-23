# Requirements — PER-428: Decide how the currency service should get up-to-date exchange rates

## Scope

This is a research ticket. It ships no code, and no repo is changed. Its only deliverable is the HLD, which answers one question and so decides how a follow-up ticket replaces the fixed exchange rates.

**Research question:** how should the currency service get current exchange rates?

**Background (from the ticket):** the currency service converts every price the shopper sees, and the checkout total, using a fixed table of exchange rates kept in the service. The rates are never updated, so prices in EUR, GBP or JPY drift away from real rates over time.

**Options to compare (as given in the ticket):**

1. Call an external exchange-rate API on each conversion, with an in-memory cache that expires after a set time.
2. A scheduled job fetches the rates once a day and stores them where the currency service reads them; conversions never call outside.
3. Keep the fixed table, and update it by hand with each release.

**Findings the HLD must cover:**

- How a conversion works today: where the rates come from, which services call the currency service (frontend and checkout), and how often.
- A comparison of the three options on the criteria listed in AC-2.
- One recommendation with reasons, and the open questions a person must answer before building.
- Proposed follow-up tickets needed to build the recommended option.

**Repos in context (read-only):** the currency service is offered by the `boutique` repo (`CurrencyService`, with `Convert` and `GetSupportedCurrencies`). It is used by `checkout` (`Convert`) and `ui` (`Convert`, `GetSupportedCurrencies`). These repos are read-only context for this ticket.

## Acceptance criteria

- **AC-1 — Current conversion flow is described.**
  - Given the HLD,
  - When a reader looks for how a conversion works today,
  - Then the HLD states where the rates come from, which services call the currency service (frontend and checkout), and how often.

- **AC-2 — The three options are compared on the required criteria.**
  - Given the HLD and the three options listed in Scope,
  - When a reader looks at the comparison,
  - Then each option is assessed on all of the following:
    - how fresh the rates are
    - what happens when the rate source is down (do prices and checkout still work?)
    - added latency on a product page and at checkout
    - new infrastructure or secrets needed (API key, scheduler, storage)
    - whether the price on the cart page and the amount charged at checkout can differ, and how to prevent it
    - effort, as rough T-shirt sizes (S/M/L)

- **AC-3 — One recommendation and open questions are given.**
  - Given the comparison in AC-2,
  - When a reader reaches the end of the HLD,
  - Then it contains exactly one recommended option with the reasons for it,
  - And it lists the open questions a person must answer before building (for example, which rate provider and how stale a rate may be).

- **AC-4 — Follow-up tickets are proposed.**
  - Given the recommended option,
  - When a reader looks for the next work,
  - Then the HLD lists the follow-up tickets needed to build the recommended option, each with a title and one line.

- **AC-5 — No code changes in any repo.**
  - Given this ticket is complete,
  - When the changes across all repos are inspected,
  - Then no code has been changed in any repo; the only output is the HLD and the other spec documents.

## Out of scope

- Implementing any of the three options, or replacing the fixed exchange rates. That is done in follow-up tickets.
- Choosing the rate provider or the acceptable staleness. The HLD lists these as open questions for a person to answer.
- Changing the currency service, `checkout`, `ui` or any other repo.
- Changing which currencies are supported, or how prices are displayed.

## Test plan

This is a documentation-only deliverable, so each check is a review of the HLD against one AC.

| Check | Verifies |
|---|---|
| Review that the HLD describes the current conversion: rate source, callers (frontend and checkout) and call frequency | AC-1 |
| Review that all three options are assessed on all six criteria, with no cell left empty | AC-2 |
| Review that the HLD ends with exactly one recommendation, its reasons, and the open questions | AC-3 |
| Review that each proposed follow-up ticket has a title and one line, and that together they cover building the recommended option | AC-4 |
| Check that the diff in every repo contains no code changes | AC-5 |
