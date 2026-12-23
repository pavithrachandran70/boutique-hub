---
key: PER-435
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: 'Title: Decide how to add product reviews and ratings'
---

Research only: this ticket ships no code. Its answer decides how we build

product reviews in a follow-up ticket.

Product pages show no reviews or ratings. We want shoppers to leave a 1-5 star

rating with a short comment, and product pages to show the average rating and

the latest reviews. Nothing stores reviews today.

Question: where should reviews live, and which service should own them?

Options to compare:

1. Extend the product catalog service: reviews stored with the product data

   and returned through new catalog methods.
2. A new reviews service with its own store, called by the frontend.
3. Store reviews in the existing Redis instance used by the cart service.

## Acceptance Criteria

* The HLD describes how a product page gets its data today, naming the

  services the frontend calls for it.
* The HLD compares the three options on:
  * which services and protos change
  * new infrastructure needed (store, new service, deployment)
  * what a product page does when the review store is down (does the page

    still load?)
  * how a shopper is identified when leaving a review, given that there are no

    accounts today, only a session ID, and how to limit spam or repeat reviews
  * how the average rating is computed and kept up to date
  * effort, as rough T-shirt sizes (S/M/L)
* The HLD ends with one recommendation and the reasons for it, and lists the

  open questions a person must answer before building.
* The HLD proposes the follow-up tickets (titles and one line each) needed to

  build the recommended option.
* No code changes in any repo.
