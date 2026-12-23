# Story: PER-428 — Decide how the currency service should get up-to-date exchange rates

- Track: Quick
- Type: spike (research only)
- Repos in context (read-only): `boutique` (offers `CurrencyService` with `Convert` and `GetSupportedCurrencies`), `checkout` (calls `Convert`), `ui` (calls `Convert` and `GetSupportedCurrencies`)

## Overview

**Research question:** how should the currency service get current exchange rates?

The currency service converts every price the shopper sees, and the checkout total, using a fixed table of exchange rates kept in the service. The rates are never updated, so prices in EUR, GBP and JPY drift away from real rates over time.

**Options to compare (as given in the ticket):**

1. Call an external exchange-rate API on each conversion, with an in-memory cache that expires after a set time.
2. A scheduled job fetches the rates once a day and stores them where the currency service reads them; conversions never call outside.
3. Keep the fixed table, and update it by hand with each release.

**No code changes are made in any repo.** This story ships no code. Its only deliverable is the HLD (written by the architect step), which decides how a follow-up ticket replaces the fixed exchange rates.

## Acceptance criteria

- **AC-1 — Current conversion flow is described.**
  - Given the HLD,
  - When a reader looks for how a conversion works today,
  - Then the HLD states where the rates come from, which services call the currency service (frontend and checkout), and how often.

- **AC-2 — The three options are compared on the required criteria.**
  - Given the HLD and the three options listed in Overview,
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

## Technical spec (inline)

### What the HLD must contain

The architect step writes the HLD with these parts, in this order. Each part maps to an AC.

1. **Current conversion flow (AC-1).**
   - Where the rates come from: the fixed table kept in the currency service in the `boutique` repo. Verify the table's location and format in the `boutique` repo.
   - Callers of `CurrencyService`: `ui` (`Convert`, `GetSupportedCurrencies`) and `checkout` (`Convert`), per the repo map.
   - How often each caller invokes `Convert`: for example, per price shown on a page, and per total at checkout. Read the call sites in `ui` and `checkout` and verify the actual frequency there. Do not guess.
2. **Option comparison (AC-2).** One table or section per option, covering all six criteria. No cell is left empty. "Not applicable" needs a reason.
   - freshness of rates
   - behaviour when the rate source is down (prices and checkout)
   - added latency on a product page and at checkout
   - new infrastructure or secrets (API key, scheduler, storage)
   - whether the cart-page price and the checkout charge can differ, and how to prevent it
   - effort as S/M/L
3. **Recommendation (AC-3).** Exactly one option, with reasons that follow from the comparison.
4. **Open questions (AC-3).** What a person must answer before building, at least the rate provider and the acceptable staleness of a rate.
5. **Proposed follow-up tickets (AC-4).** Each has a title and one line, and together they cover building the recommended option.

### Boundaries

- `boutique`, `checkout` and `ui` are read-only context. Nothing is edited, added or deleted in them (AC-5).
- The provider and the acceptable staleness are not decided here. They are listed as open questions (AC-3).

## File plan

| Path | Change |
|---|---|
| Any file in `boutique`, `checkout`, `ui` or any other repo | None (AC-5) |
| The HLD artifact of this ticket in the ADLC spec workspace | Written by the architect step. This is the only deliverable (AC-1 to AC-4) |

## API changes

None. No public function, method, class, CLI command or endpoint is added or changed. `CurrencyService` `Convert` and `GetSupportedCurrencies` stay as they are.

## Data model changes

None — research only. The fixed exchange-rate table and every stored or file format stay unchanged.

## Tests

This is a documentation-only deliverable, so each check is a review of the HLD against one AC. There are 5 checks.

| # | Check | Verifies |
|---|---|---|
| 1 | Review that the HLD describes the current conversion: rate source, callers (frontend and checkout) and call frequency | AC-1 |
| 2 | Review that all three options are assessed on all six criteria, with no cell left empty | AC-2 |
| 3 | Review that the HLD ends with exactly one recommendation, its reasons, and the open questions | AC-3 |
| 4 | Review that each proposed follow-up ticket has a title and one line, and that together they cover building the recommended option | AC-4 |
| 5 | Check that the diff in every repo contains no code changes | AC-5 |

## Out of scope

- Implementing any of the three options, or replacing the fixed exchange rates. That is done in follow-up tickets.
- Choosing the rate provider or the acceptable staleness. The HLD lists these as open questions for a person to answer.
- Changing the currency service, `checkout`, `ui` or any other repo.
- Changing which currencies are supported, or how prices are displayed.
