## Checks

- AC wording and count (AC-1..AC-5) match across requirements, spec stub and story. 5 checks in the story match 5 in the spec stub's Tests and in requirements.
- HLD section 2 table: 6 criteria (latency split into product page and checkout rows) × 3 options. All cells filled, "not applicable" in option 3 is justified.
- Recommendation (option 2) follows from the comparison: no third party in checkout path, no added latency, bounded divergence, and it fixes the drift.
- HLD names exactly one recommendation, open questions (provider, staleness, plus 4 more), and 6 follow-up tickets with title and one line.
- Rate source facts: `_getCurrencyData` uses `require('./data/currency_conversion.json')`, the table is string-valued with EUR base, and `getSupportedCurrencies` returns `Object.keys(data)`. All match the code. The `require` caching claim is correct.
- Callers: `convertCurrency` in `ui/rpc.go` and `checkout/main.go`; `getCurrencies` in `rpc.go`. Match the outline. The gift-wrap conversion in `PlaceOrder` is in the spec stub (2.2). The HLD's checkout row omits it but marks counts "verify at call sites", so this is a note.
- HLD 1.2 says "probably" for the shipping quote and recommendations in `ui`; the spec stub confirms the shipping quote and the free-shipping remaining amount. It is hedged and consistent enough.
- HLD says `checkout` sums with `money.Sum`, and "the amount charged is built from numbers checkout computes". Matches `PlaceOrder` (total built from `prep.orderItems`, shipping and gift wrap).
- HLD 4.2 risk "Rounding differences between ui and checkout (they sum converted lines the same way)". Both use `MultiplySlow` on the converted unit price, consistent with the code.
- Spec stub says `convert` yields `undefined`/`NaN` for an unknown code without throwing. Consistent with the code (no check on the data lookup).
- Boutique is Node.js, ui/checkout are Go. No stack mix-ups in file paths.
- Story file is named `01-ads-service.md` but its content is about PER-428. Naming only, and `merged_plan.md` is not a fix target.
- Spec stub (specs/01.md) touch list is "none" for all repos, consistent with AC-5 and the story's File plan.
- No call-signature or planned-test problems: there is no code and the tests are document reviews.
