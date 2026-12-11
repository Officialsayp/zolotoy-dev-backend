# Order Service

**English** · [Русский](README.md)

> Translation of the original document; dates and technical contracts are preserved.

Learning implementation of zolotoy.dev's first backend service. Creation of `domain.Order` from request DTO has been covered in the Service Layer; the next stage is `OrderRepository`.

## Currently working

- `GET /health` → 204 without body.
- `GET /orders/{id}?details=true` → learning text response for a positive numeric ID.
- `POST /orders` → request DTO → `CreateOrderInput` → `Money` / `OrderItem` → `domain.Order` → response DTO with `201 Created`.
- UUID generated in service; initial statuses and creation time set by `domain.NewOrder`.
- Payment method validated via `ParsePaymentMethod`: `prepaid` / `pay_on_receipt_online`.
- Invalid JSON, invalid required fields, `ErrInvalidOrder` and unavailable item with `product_id=unavailable` → 400; technical error → safe 500.

Orders are **not persisted**: after the request there is no store from which to retrieve an order.
`201` confirms domain object creation and response mapping, not a DB write.
GET does not read a repository and currently returns `400` for the POST UUID.

## Current POST and lesson result

```json
{
  "buyer_id": "buyer-123",
  "payment_method": "prepaid",
  "items": [
    {
      "product_id": "keyboard-001",
      "name": "Keyboard",
      "quantity": 2,
      "unit_price": 499000,
      "currency": "RUB"
    }
  ],
  "delivery_address": "Krasnodar",
  "buyer_comment": "Call before delivery"
}
```

The user's manual Bruno verification passed: `201 Created`, server-generated `id` (UUID), `status=created`, `payment_status=awaiting_payment`, `payment_method=prepaid`, `items[0].total_price=998000` (`499000 × 2`) and `created_at`. Buyer, address and comment are carried to the response. `total_price` is the item total within `items`; name and price currently come from the request, and the server calculates price times quantity.

`ProductAvailability.IsAvailable(productID, quantity)` is called for every item, but the memory checker currently ignores quantity and does not reserve stock.

## Running

From this directory, with Go no older than the version in go.mod:

```bash
go run ./cmd/order-service
```

The server listens on `:8080`; this is a local learning launch, not production configuration.
Bruno: open `api/bruno/order-service-local`, set `baseUrl=http://localhost:8080`.
Current positive request: [Post-request.yml](api/bruno/order-service-local/Post-request.yml), without automated assertions yet. Old requests containing `{product}` belong to a previous lesson and need updating; their results do not prove the new DTO works.

## Structure

- `cmd/order-service/main.go` — application wiring and current HTTP handlers.
- `cmd/order-service/create_order_dto.go` — request/response DTO and mapper.
- `internal/service` — order creation input, domain mapping, availability, UUID and error contract.
- `internal/domain` — order creation, money, items and state transitions; further tests needed.
- `internal/availability/memory` — learning availability checker, not an order repository.
- `.ai` — learning rules, journal and continuation point.

Split HTTP handlers and main along with the next meaningful transport step.
Empty repository packages were removed; a real repository will appear with implementation.

## Verification and further learning

From repository root: `bash scripts/check.sh` and `git diff --check`.
The script checks formatting, then runs `go vet`, `go build` and `go test`.
Three service unit tests cover available / unavailable / technical error, but not fields of the created order; DTO mapper, UUID, totals and `ErrInvalidOrder` checks are not added yet.

Next topic: `OrderRepository` interface → memory repository → POST Save → GET by ID.
Gate: GET using the POST UUID returns the same saved order within the process.
Then PostgreSQL and read after restart. Learning cycle and exact continuation point: [SESSION_STATE](.ai/SESSION_STATE.md) and [ROADMAP](.ai/ROADMAP.en.md).

## Goal

Order lifecycle, independent payment and order states, PostgreSQL, idempotency, optimistic concurrency, history and transactional outbox.
First agree on the API according to [architecture](../../docs/architecture.en.md).
The current `/orders` is not compatible with target `/api/v1/orders` and frontend DTO.
Inventory and API Gateway are not required services in the current plan.
