# Requirements — PER-433: Let shoppers sort the home page products by price or name

## Scope

A frontend-only change to the home page. A "Sort by" control is added above the product grid so shoppers can order the listed products. The sort choice is kept in the page URL, so the sorted page can be bookmarked and shared.

In scope:
- A "Sort by" control above the product grid with four choices: Featured (today's catalog order, the default), Price: low to high, Price: high to low, and Name: A to Z.
- Reloading the home page with the products in the chosen order, with the choice carried in the page URL.
- Price sorting that uses each product's price in US dollars, so the order is the same whichever currency the shopper selected. Prices still display in the selected currency.
- Products with the same price keep their catalog order.
- An unknown or missing sort value shows the Featured order, with no error.
- A control that works with a keyboard, has a visible label, and looks right on mobile and on desktop.

The product catalog already returns every product with its price. No other service, API or contract changes.

## Acceptance criteria

AC IDs follow the order of the ticket's acceptance criteria.

**AC-1: Sort control with four choices**
- Given a shopper opens the home page
- When the page renders
- Then a "Sort by" control appears above the product grid
- And it offers exactly four choices: Featured, Price: low to high, Price: high to low, and Name: A to Z
- And Featured is the default choice, showing the products in today's catalog order.

**AC-2: Choice reloads the page and is kept in the URL**
- Given a shopper is on the home page
- When they choose a sort option
- Then the home page reloads with the products in that order
- And the choice is kept in the page URL
- And opening that URL later, or sharing it, shows the same sorted order.

**AC-3: Price sorting uses USD, display uses the selected currency**
- Given a shopper has selected a display currency other than US dollars
- When they sort by Price: low to high or Price: high to low
- Then the order is based on each product's price in US dollars
- And the order is the same as it would be in any other selected currency
- And each price is still displayed in the selected currency.

**AC-4: Ties keep catalog order**
- Given two or more products have the same price
- When the shopper sorts by Price: low to high or Price: high to low
- Then those products appear in their original catalog order relative to each other.

**AC-5: Unknown or missing sort value falls back to Featured**
- Given the page URL has a sort value that is not one of the four choices, or has no sort value
- When the home page loads
- Then the products are shown in Featured (catalog) order
- And no error is shown to the shopper
- And the control shows Featured as the current choice.

**AC-6: Keyboard use and visible label**
- Given a shopper uses only a keyboard
- When they move to the sort control, change the choice and confirm it
- Then the sort is applied as in AC-2
- And the control has a visible label ("Sort by").

**AC-7: Mobile and desktop appearance**
- Given a shopper views the home page on a mobile-size or a desktop-size screen
- When the page renders
- Then the sort control is fully visible, readable and usable above the product grid at both sizes, without breaking the layout.

**AC-8: Test coverage**
- Given the change is complete
- When the tests run
- Then there are tests for each of the four orders (Featured, Price: low to high, Price: high to low, Name: A to Z), for ties keeping catalog order, for an unknown sort value, and for the default (no sort value).

**AC-9: No new routes, no contract changes**
- Given the change is complete
- When the application's routes, proto definitions and other services are compared with before
- Then no new routes exist
- And no proto definition has changed
- And no other service has changed.

## Out of scope

- Any change to the product catalog service, its API, or any other service.
- New routes or proto changes.
- Sorting or filtering on any other page (for example search results, category pages, or recommendations).
- Sort options beyond the four listed (for example Name: Z to A, rating, or newest).
- Filtering products, or searching by name.
- Changing how prices are converted or displayed in the selected currency.
- Remembering the sort choice beyond the page URL (for example per-shopper storage across visits without the URL value).

## Test plan

| Check | Verifies |
|---|---|
| Home page shows the "Sort by" control above the grid with the four choices, Featured selected by default | AC-1 |
| Choosing each option reloads the page with the choice in the URL; opening that URL shows the same order | AC-2 |
| Featured order equals catalog order | AC-1, AC-8 |
| Price: low to high orders by USD price | AC-3, AC-8 |
| Price: high to low orders by USD price | AC-3, AC-8 |
| Price order is identical when a non-USD currency is selected, and prices display in that currency | AC-3 |
| Name: A to Z orders by product name | AC-8 |
| Products with equal prices keep catalog order in both price sorts | AC-4, AC-8 |
| Unknown sort value shows Featured order with no error | AC-5, AC-8 |
| Missing sort value (default) shows Featured order | AC-5, AC-8 |
| Control can be reached and changed with the keyboard and has a visible label | AC-6 |
| Control renders correctly at mobile and desktop sizes | AC-7 |
| No new routes, no proto changes, no changes outside the frontend | AC-9 |
