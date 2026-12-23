## ADLC cross-repo check

This PR changes files in **cart-service** that provide contracts other services use. If a contract below changes or goes away, check its users before merging.

**Services outside this feature that use them:** checkout

- `grpc::CartService` (grpc), provided at `src/services/CartService.cs:24`
  - used by **checkout** at `main.go:419`
  - used by **ui** at `rpc.go:82` (changed in this feature too)
- `grpc::CartService::AddItem` (grpc), provided at `src/services/CartService.cs:34`
  - used by **ui** at `rpc.go:92` (changed in this feature too)
- `grpc::CartService::EmptyCart` (grpc), provided at `src/services/CartService.cs:45`
  - used by **checkout** at `main.go:429`
  - used by **ui** at `rpc.go:87` (changed in this feature too)
- `grpc::CartService::GetCart` (grpc), provided at `src/services/CartService.cs:40`
  - used by **checkout** at `main.go:419`
  - used by **ui** at `rpc.go:82` (changed in this feature too)

_From the repo graph of the base branch. A warning only: it does not block the merge._
