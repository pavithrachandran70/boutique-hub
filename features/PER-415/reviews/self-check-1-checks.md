## Checks

- **Contract:** `repo-file/ui/protos/demo.proto` and `genproto/demo.pb.go` already have `query = 1` and `category = 2`. Story 02-ui's "verify only, regenerate only if different" plan matches this. The HLD's "ui proto has only query" is a stale premise that the specs flag themselves.
- **Existing callers:** `searchProducts(ctx, category)` in `rpc.go` sends only `Category`. The new `searchCatalog` is a separate helper, so no signature changes and no caller needs updating.
- **Catalog story:** its fixture and four tests give the expected sets. "mug" matches P1, P2 and P4. With category `kitchen` the result is {P1, P2}. With an empty category it is {P1, P2, P4}. "MUG" and "mug" give the same set.
- **Counts:** the breakdown, spec PER-415-2 and story 02-ui all plan 6 tests, and the catalog side plans 4. The AC wording and count match across them (9 ACs in the ui story, 5 in the catalog story).
- **Test stub:** `searchCatalogStub` embeds `UnimplementedProductCatalogServiceServer`, so it satisfies `pb.ProductCatalogServiceServer` for `newHomeFrontend`. It uses `stringinSlice(slice, val)` and `usd(units, nanos)`, which both exist in the outline. It does not touch `homeCatalogStub`, so the `TestHomeHandler*` tests stay unchanged.
- **Test 1:** the fixture query "mug" matches P1, P2 and P3 but not P4, which is what the test asserts. The "$12.99" assertion depends on the unseen `renderMoney` output and the currency stub in `newHomeFrontend`. The story lists this as a verify item.
- **Test 3:** the redirect test assumes an empty base URL (`Location` is `/`). The story states this as an assumption.
- **Test 4:** `url.Values.Encode()` output inside an `href` still contains `category=accessories`, and the All link `/search?q=mug` has no `category` parameter. Both assertions hold.
- **Test 5:** the error text is passed through `errorMessage`, so `html/template` escapes the apostrophe in "couldn't". The assertion `"We couldn't complete your search"` as written would fail. The story's own note says to assert on `"complete your search"` in that case. The note settles it, so it is not blocking.
- **Handler flow:** the algorithm prose writes `all, err := fe.getProducts` inside an `if err == nil` block. Written literally, that shadows `err` and the failure check would miss it. A developer would write it with the error check inside the branch.
- **HLD vs story:**
  - The 3s deadline, HTTP 200 in the error state, `renderHTTPError` only for currency failure, the 302 redirect before any catalog call, and the sorted categories with "All" first are the same in both.
  - The HLD says the filter stays visible in the no-results state, and the story builds `filters` in that state.
  - The story leaves `filters` empty in the error state, which is consistent with the HLD's error state.
- **Shared card template:** moving the card loop with `$` into one named template invoked with the full page data is sensible. `home.html` is not shown, so this is unverified.
