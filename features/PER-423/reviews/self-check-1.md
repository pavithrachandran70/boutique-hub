## Notes for the gate

- `specs/T2.md` shows a different discount markup from `stories/02-email.md`. The stub has `<h3>Discount</h3>` plus `<p>Discount (CODE): -…</p>`, while the story has `<h3>Discount (CODE)</h3>` plus `<p>-…</p>`. The email tests pass with either, so Dev should follow the story.
- `specs/T1.md` gives the int64 overflow bound as about 3.7e8 units. The story's 9.2e7 (at 100%) is the safer figure.
- The ui success path of `placeOrderHandler`, `templates/order.html` and `templates/cart.html` were not provided. These all rest on "verify" instructions:
  - how Total Paid is built and whether it includes the gift-wrap fee;
  - the label text the ui tests search for, especially `"Shipping"`, which may first match a heading such as "Shipping Address";
  - the cart form markup.
- A passing email test run needs `grpcio-tools` and `pytest` in the dev environment. Neither is in `requirements.in`, and the story says so.

VERDICT: PASS
