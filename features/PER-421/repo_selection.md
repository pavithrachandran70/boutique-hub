# Repo selection for PER-421

From the repo graph, providers first:

1. **ship**: Add the rate table constants and a new quote function in quote.go, make GetQuote in main.go call it, and add unit tests in shippingservice_test.go. The gRPC interface is unchanged, so no other repo changes.

Not changed: boutique, shop-assistant-service, recommendation-service, cart-service, ads-service, catalog, email, payment, checkout, ui
