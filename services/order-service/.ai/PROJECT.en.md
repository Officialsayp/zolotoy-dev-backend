# Project

**English** · [Русский](PROJECT.md)

> Translation of the original document; dates and technical contracts are preserved.

Order Service is the first Go backend in zolotoy-dev-backend for the zolotoy.dev technical console. See [README](../README.en.md) and [architecture](../../../docs/architecture.en.md).
The Service Layer has covered DTO vs Domain, request DTO → `CreateOrderInput` → domain items and `domain.Order` creation. `POST /orders` returns a response DTO with server-generated UUID, initial statuses, item total and creation time.
The order is not persisted yet; GET remains a learning endpoint. Next stage: `OrderRepository` interface → memory repository → POST Save → GET by ID → then PostgreSQL.
Exact continuation point and verification boundaries: [SESSION_STATE](SESSION_STATE.md).
Creating an order does not establish that all business rules or live frontend integration are ready.
