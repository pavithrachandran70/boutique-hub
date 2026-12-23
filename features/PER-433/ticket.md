---
key: PER-433
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: 'Title: Let shoppers sort the home page products by price or name'
---

The home page lists products in catalog order only. Shoppers looking for

something cheap, or for a product by name, have to scan the whole list. Add a

sort control above the product grid.

This stays inside the frontend: the product catalog already returns every

product with its price, and no other service or API changes. The work touches

several parts of the frontend (reading the chosen sort, sorting the products,

rendering the control and keeping the choice when the page reloads), so it

needs a file-by-file design before coding.

## Acceptance Criteria

* The home page has a "Sort by" control above the product grid with four

  choices: Featured (today's order, the default), Price: low to high, Price:

  high to low, and Name: A to Z.
* Choosing an option reloads the home page with the products in that order.

  The choice is kept in the page URL, so the sorted page can be bookmarked and

  shared.
* Price sorting uses each product's price in US dollars, so the order is the

  same whichever currency the shopper selected; prices still display in the

  selected currency.
* Products with the same price keep their catalog order.
* An unknown or missing sort value shows the Featured order, with no error.
* The control works with a keyboard and has a visible label.
* The control looks right on mobile and on desktop.
* Tests cover each of the four orders, ties, an unknown sort value and the

  default.
* No new routes, no changes to any proto or to other services.
