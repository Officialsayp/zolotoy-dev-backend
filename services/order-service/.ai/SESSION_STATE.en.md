# SESSION_STATE.md

**English** · [Русский](SESSION_STATE.md)

> Translation of the original learning state, not a new task or a replacement for the authoritative Russian source.

## Current stage

Service Layer: DTO vs Domain and creation of `domain.Order` from an HTTP request have been covered.
`POST /orders` returns the created order with a server-generated UUID but does not persist it.
Next topic: `OrderRepository`: interface → memory repository → POST Save → GET by ID.
PostgreSQL comes only after a working in-memory save/read scenario.

## Studied

- Starting an HTTP server with `http.ListenAndServe`;
- routing via `http.ServeMux` and method pattern;
- handler signature `func(http.ResponseWriter, *http.Request)`;
- path parameter via `r.PathValue`;
- query parameter via `r.URL.Query().Get`;
- converting strings with `strconv.Atoi` and `strconv.ParseBool`;
- `200 OK`, `204 No Content`, `400 Bad Request`, `405 Method Not Allowed`;
- writing a response and `Content-Type` header;
- `GET /health` and `204 No Content` without body;
- difference between `mux.HandleFunc` and `mux.Handle` with `http.HandlerFunc`;
- `POST /orders` and `201 Created`;
- manual endpoint verification and assertions in Bruno;
- sending a text request body from Bruno;
- reading text body via `r.Body` and `io.ReadAll`;
- JSON request body, `json.Decoder` and request DTO;
- JSON response via response DTO and `json.Encoder`;
- transport validation on former DTO with `product`: empty string and whitespace → `400 Bad Request`;
- Bruno assertions for former `product` and invalid JSON; examples with `{product}` are now historical;
- transport versus business validation;
- initial `main -> handler -> OrderService` wiring by passing the dependency to `createOrderHandler`;
- error contract: `ErrProductUnavailable`, `errors.Is` and safe `400`/`500` responses;
- `ProductAvailability` interface near consumer in package `service`;
- constructor injection via `NewOrderService(productAvailability)`;
- learning memory `AvailabilityChecker`: `unavailable` is unavailable, other products available;
- wiring in `main`: `memory.AvailabilityChecker -> NewOrderService -> createOrderHandler`;
- manual available/unavailable product verification via Bruno;
- `OrderService` unit tests with `fakeProductAvailability`: available, unavailable, technical error;
- propagating technical dependency errors to caller and checking with `errors.Is`;
- DTO vs Domain: HTTP format, service input and business model serve different purposes;
- request DTO `createOrderV1Request` and `createOrderItemRequest` replacing `{product}`;
- mapper `createOrderV1Request.toServiceInput()` → `service.CreateOrderInput`;
- contract `ProductAvailability.IsAvailable(productID string, quantity int64) (bool, error)`;
- domain mapping `CreateOrderInput.toDomainItems()` → `domain.NewMoney` → `domain.NewOrderItem`;
- `OrderItem`: `ProductID`, `ProductNameSnapshot`, `Quantity`, `UnitPrice`, `TotalPrice`;
- `PaymentMethod`: `prepaid` / `pay_on_receipt_online`, validation via `ParsePaymentMethod`;
- server-generated UUID in service via `uuid.NewString()`;
- `OrderService.CreateOrder(input CreateOrderInput) (domain.Order, error)` creates and returns an order;
- `Order` getters and mapper `newCreateOrderResponse(order domain.Order)` → `createOrderResponse`;
- `ErrInvalidOrder` and safe HTTP `400` for domain order construction errors;
- successful manual Bruno verification of new `POST /orders` at lesson end.

## Code state on 2026-09-28

Working branch: `feature/service-error-contract`.

- `cmd/order-service/create_order_dto.go` — request/response DTO and both transport mappers.
- `cmd/order-service/main.go` — wiring, transport validation and HTTP handlers.
- `internal/service/order_service.go` — `CreateOrderInput`, `ProductAvailability`, availability check per item, payment parsing, UUID and creation of `domain.Order`.
- `internal/service/create_order.go` — mapping input items into `Money` and `OrderItem`.
- `internal/domain/order_item.go` — product name snapshot and calculation `TotalPrice = UnitPrice × Quantity`.
- `internal/domain/payments.go` — two permitted payment methods and `ParsePaymentMethod`; separate `PaymentTiming` is no longer used.
- `internal/domain/order.go` — `NewOrder` sets `created`, `awaiting_payment` and `created_at`; getters `ID`, `BuyerID`, `Status`, `PaymentStatus`, `PaymentMethod`, `Items`, `DeliveryAddress`, `BuyerComment`, `CreatedAt` enable response mapping; `Items()` returns a copy of the slice.
- `internal/availability/memory/checker.go` — learning check: `product_id=unavailable` unavailable, all others available; `quantity` unused for now.
- `internal/service/order_service_test.go` — three tests adapted to `CreateOrderInput` and `(domain.Order, error)`; test error outcomes only, not order fields.

Current data path:

```text
JSON → createOrderV1Request → toServiceInput() → CreateOrderInput
     → toDomainItems() → Money → OrderItem
     → ParsePaymentMethod → ProductAvailability(productID, quantity)
     → серверный UUID → domain.NewOrder → domain.Order
     → getters → newCreateOrderResponse → createOrderResponse → 201 JSON
```

Handler validates required fields and positive quantity. `ErrInvalidOrder` and `ErrProductUnavailable` map to safe `400`, technical errors to `500`.
Product name and price currently come from the request; server calculates item total, but does not obtain price from a catalog or reserve stock.

## Manual Bruno verification

According to the lesson result recorded by the user, request
`api/bruno/order-service-local/Post-request.yml` successfully returned:

- `201 Created` and `Content-Type: application/json`;
- `id` — server-generated UUID;
- `status=created`, `payment_status=awaiting_payment`, `payment_method=prepaid`;
- `items[0].total_price=998000` for `unit_price=499000` and `quantity=2`;
- `buyer_id=buyer-123`, `delivery_address=Krasnodar`, `buyer_comment=Call before delivery`;
- server-generated `created_at`.

`total_price` is the item total within `items`, not a separate whole-order total.
`Post-request.yml` has no automated assertions yet; old Bruno requests with `{product}` need updating and do not prove the new contract.

## Result boundary

The order is **not persisted**: `CreateOrder` creates an object and handler sends it in the response, but the order does not remain in storage after the request and cannot be retrieved again.
`OrderRepository`, memory repository and PostgreSQL are not implemented.
`memory.AvailabilityChecker` checks availability; it does not store orders.

`GET /orders/{id}` is still a learning endpoint: accepts a positive numeric ID, returns text and does not access a repository. The POST UUID currently yields `400 Bad Request`.
Creation of `domain.Order` does not mean all domain rules, Service Layer, Testing or live zolotoy.dev integration are complete. No automated checks of the new response fields, DTO mapper, UUID, item total or `ErrInvalidOrder` yet.

## Current learning task

Discuss the repository pattern using the already created `domain.Order`: explanation and a small example first, then one independent exercise on the `OrderRepository` contract near the consumer in package `service`. Do not implement future lessons in advance.

Further sequence:

1. `OrderRepository` interface for saving and retrieving orders.
2. Memory repository and dependency injection into `OrderService`.
3. `POST /orders` → `CreateOrder` → `Save`.
4. `GET /orders/{id}` → retrieval by UUID → stored `domain.Order` → JSON.
5. After working POST → Save → GET, PostgreSQL, migrations and read-after-restart verification.

Memory-stage gate: POST creates and stores an order; GET by returned UUID returns the same order within the running process. Data loss on restart of memory storage is expected; persistence belongs to the next PostgreSQL stage.

## Layout migration

- Repository: zolotoy-dev-backend (formerly stockflow).
- Module: services/order-service; launch: go run ./cmd/order-service.
- Handler/main: cmd/order-service/main.go; service: internal/service/order_service.go.
- Domain drafts: internal/domain; Bruno: api/bruno/order-service-local.
- Old experiments: ../../pending-review relative to module.
- LESSONS.md history is preserved; old paths and PRs refer to earlier lessons.
