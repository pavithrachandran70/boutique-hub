# Repo selection for PER-427

From the repo graph, providers first.

## Changes

(none: no code changes)

## Read for context

1. **boutique**: Provides CurrencyService, which checkout uses to convert prices in PlaceOrder. Needed to describe the flow and the currency in which order totals would be stored.
2. **cart-service**: Uses the Redis instance and keys carts by session ID. This must be read to judge Option 3 (orders in the cart Redis) and how orders could be found by session ID.
3. **catalog**: Checkout calls GetProduct to price order items. Relevant to what product data an order record would need to snapshot.
4. **email**: Called by checkout during PlaceOrder (SendOrderConfirmation). Needed to describe the current order flow accurately.
5. **payment**: Called by checkout during PlaceOrder (Charge). Needed to describe the current order flow and where a store failure would sit relative to the charge.
6. **ship**: Called by checkout during PlaceOrder (GetQuote, ShipOrder). Needed to describe the current order flow.
7. **checkout**: Owns PlaceOrder, which charges, ships, emails and returns the result. The HLD must document today's order flow here and evaluate Option 1 (checkout owns the order store and a new list RPC) and its failure behaviour.
8. **ui**: Calls PlaceOrder, shows the confirmation page and manages the session ID. This must be read to document the flow, to see how the order history page would fetch orders in Options 1 and 2, and to see how shoppers are identified.

Not involved: shop-assistant-service, recommendation-service, ads-service
