# ROADMAP.md

**English** · [Русский](ROADMAP.md)

> Translation of the original document; dates and technical contracts are preserved.

Learning stages.

- [x] net/http
- [x] GET handlers
- [x] POST handlers
- [x] JSON
- [x] Basic request/response DTO and JSON serialization
- [x] Transport validation and distinction from business validation
- [ ] Service Layer
  - [x] Error contract and safe HTTP response mapping
  - [x] `ProductAvailability` interface near consumer
  - [x] Constructor injection via `NewOrderService`
  - [x] Memory `AvailabilityChecker` and wiring in `main`
  - [x] Manual Bruno verification
  - [x] Unit tests `OrderService`: available, unavailable, technical error
  - [x] DTO vs Domain
  - [x] Request DTO `createOrderV1Request` and mapper → `CreateOrderInput`
  - [x] `ProductAvailability.IsAvailable(productID, quantity)`
  - [x] Domain mapping `CreateOrderInput` → `Money` → `OrderItem`
  - [x] `OrderItem`: `ProductID`, `ProductNameSnapshot`, `Quantity`, `UnitPrice`, `TotalPrice`
  - [x] `PaymentMethod`: `prepaid` / `pay_on_receipt_online` and `ParsePaymentMethod`
  - [x] Server-generated UUID; `CreateOrder` creates and returns `domain.Order`
  - [x] `Order` getters and mapper → `createOrderResponse`
  - [x] Bruno: `201`, UUID, initial states, `created_at`, `items[0].total_price=998000`
- [ ] Repository — next stage
  - [ ] `OrderRepository` interface near consumer
  - [ ] Memory repository and wiring in `OrderService`
  - [ ] `POST /orders` persists order via `Save`
  - [ ] `GET /orders/{id}` returns stored order by UUID
- [ ] PostgreSQL — after working memory repository scenario
- [ ] Middleware
- [ ] Context
- [ ] Logging
- [ ] Swagger
- [ ] Testing — further domain, handler, repository and integration tests; basic `OrderService` unit tests are already covered
- [ ] Docker
- [ ] Redis
- [ ] Kafka
- [ ] gRPC

Current boundary: order creation works, no persistence; GET remains a learning endpoint.
Three service unit tests cover error outcomes, not fields of created order.
Service Layer and Testing are not complete; current point: [SESSION_STATE](SESSION_STATE.md).

Proceed only after successful completion of the previous stage.
Add tests alongside the behavior they verify, not deferred to a separate Testing stage.
