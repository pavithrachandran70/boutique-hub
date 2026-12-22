# Child tickets

- `01-catalog` → `PER-416`
- `02-ui` → `PER-417`

## Sub-issues

| Sub-issue | Area | Repository | Title | Depends on | Order |
| --- | --- | --- | --- | --- | --- |
| PER-416 | app | `catalog` | The catalog `SearchProductsRequest` is the documented, tested reference contract (`query` plus exact-match `category`) | None | 1st |
| PER-417 | app | `ui` | Shoppers can search from the header, see results on `/search`, filter by category, and see an error message when the catalog fails | PER-416 | 2nd |
