# Requirements — PER-422: Show a "Recently viewed" row on the home page

## Scope

Shoppers who open a few product pages and return to the home page currently have to find those products again by scrolling. This change adds a "Recently viewed" row at the top of the home page, above the product grid.

In scope (all inside the `ui` repo, frontend only):

- Recording a product as recently viewed when its product page opens.
- Keeping the list per shopper, in the shopper's browser session, for 30 days. Nothing is stored in a backend service.
- Showing up to 4 recently viewed products on the home page, most recent first.
- Showing each product's picture, name and price in the shopper's selected currency, with a link to its product page.
- Leaving out of the row any product the catalog no longer returns, without breaking the home page.
- A layout that works on mobile (products scroll sideways) and on desktop.
- Tests for the behaviours listed in the test plan.

The product catalog already returns everything needed. No other service or API changes, no new routes, and no proto changes.

Code names for existing things (to be verified by the designer in `repo-outline/ui`): this requirements document names no existing code identifiers, because none were provided in the repo context available when it was written. The design step is responsible for naming the real home page, product page and catalog calls.

## Acceptance criteria

- **AC-1** — Opening a product page adds the product to the recently viewed list.
  - Given a shopper who has not viewed product A,
  - When the shopper opens the product page for A,
  - Then A is in the shopper's recently viewed list.

- **AC-2** — The home page shows a "Recently viewed" row with up to 4 products, most recent first.
  - Given a shopper who has viewed products A, then B, then C,
  - When the shopper opens the home page,
  - Then a "Recently viewed" row appears above the product grid,
  - And it shows C, B, A in that order.
  - Given a shopper who has viewed 5 or more distinct products,
  - When the shopper opens the home page,
  - Then the row shows only the 4 most recently viewed products.

- **AC-3** — A product viewed again moves to the front and never appears twice.
  - Given a shopper whose list is B, A (B most recent),
  - When the shopper opens the product page for A again,
  - Then the list is A, B,
  - And A appears only once.

- **AC-4** — Each product in the row shows its picture, name and price in the selected currency, and links to its product page.
  - Given a product in the "Recently viewed" row and a selected currency X,
  - When the home page is shown,
  - Then the product's picture, name and price in currency X are visible,
  - And selecting the product goes to that product's page.

- **AC-5** — A shopper who has viewed nothing does not see the row.
  - Given a shopper with an empty recently viewed list,
  - When the shopper opens the home page,
  - Then no "Recently viewed" row (and no empty heading or placeholder) is shown.

- **AC-6** — The list belongs to the shopper's browser session and is kept for 30 days; nothing is stored in a backend service.
  - Given a shopper who viewed a product,
  - When the shopper returns to the home page within 30 days in the same browser,
  - Then the product is still in the row.
  - Given a view recorded more than 30 days ago,
  - When the shopper opens the home page,
  - Then that product is not shown.
  - And no recently viewed data is sent to or stored in any backend service.

- **AC-7** — A product the catalog no longer returns is left out, and the home page still loads.
  - Given a list that includes a product the catalog no longer returns,
  - When the shopper opens the home page,
  - Then that product is not in the row,
  - And the rest of the home page, and the other products in the row, load normally.

- **AC-8** — The row looks right on mobile and desktop.
  - Given a mobile-sized screen,
  - When the row is shown,
  - Then the products scroll sideways.
  - Given a desktop-sized screen,
  - When the row is shown,
  - Then the products are laid out correctly in the row without breaking the page layout.

- **AC-9** — Tests cover the behaviours listed in the test plan (adding a view, order and limit of 4, the duplicate case, the empty case, and a product missing from the catalog).

- **AC-10** — No new routes, and no changes to any proto or to other services.
  - Given the finished change,
  - Then the set of routes is unchanged,
  - And no proto file is modified,
  - And no service other than the `ui` frontend is modified.

### Clarifications (not new ACs)

- "Up to 4" means fewer than 4 products are shown when fewer have been viewed (or when some are missing from the catalog). Products left out under AC-7 are not replaced.
- Under AC-7, a missing product's slot is not filled by an older viewed product. Whether a missing product is also removed from the stored list is a design decision, as long as AC-7 holds.
- "The shopper's selected currency" is the currency the shopper has already chosen for the rest of the site.

## Out of scope

- Any backend, API, proto, or other-service change, including storing the list on a server or syncing it across browsers or devices.
- New routes or pages.
- Showing the row on any page other than the home page.
- A "clear history" control, personalization, or recommendations based on viewed products.
- Changing the existing product grid, product page content, or currency selection behaviour.

## Test plan

| Check | Verifies |
|---|---|
| Opening a product page adds the product to the list | AC-1, AC-9 |
| Order is most recent first, and the list is capped at 4 | AC-2, AC-9 |
| Viewing an already-listed product moves it to the front without a duplicate | AC-3, AC-9 |
| Empty list: the home page shows no "Recently viewed" row | AC-5, AC-9 |
| A product missing from the catalog is left out and the home page still loads | AC-7, AC-9 |

Checks for AC-4, AC-6, AC-8 and AC-10 (row content and links, 30-day retention and no backend storage, mobile/desktop layout, no new routes or proto changes) are confirmed in review of the design and the code. The 30-day expiry may also be covered by a test if the design makes the time check testable.
