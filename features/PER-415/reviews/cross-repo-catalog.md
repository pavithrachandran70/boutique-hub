## ADLC cross-repo check

This PR changes files in **catalog** that provide contracts other services use. If a contract below changes or goes away, check its users before merging.

**Services outside this feature that use them:** checkout, recommendation-service

- `grpc::ProductCatalogService` (grpc), provided at `product_catalog.go:29`
  - used by **checkout** at `main.go:437`
  - used by **recommendation-service** at `recommendation_server.py:136`
  - used by **ui** at `rpc.go:47` (changed in this feature too)
- `grpc::ProductCatalogService::GetProduct` (grpc), provided at `product_catalog.go:47`
  - used by **checkout** at `main.go:445`
  - used by **ui** at `rpc.go:63` (changed in this feature too)
- `grpc::ProductCatalogService::ListProducts` (grpc), provided at `product_catalog.go:41`
  - used by **recommendation-service** at `recommendation_server.py:73`
  - used by **ui** at `rpc.go:47` (changed in this feature too)
- `grpc::ProductCatalogService::SearchProducts` (grpc), provided at `product_catalog.go:60`
  - used by **ui** at `rpc.go:53` (changed in this feature too)

_From the repo graph of the base branch. A warning only: it does not block the merge._
