# Development roadmap

**English** · [Русский](roadmap.md)

> Translation of the original document; dates and technical contracts are preserved.

Reorganization does not mean the Service Layer is complete. Product milestones align with the learning cycle: do not solve exercises in advance.

1. **Order HTTP/service.** DTO vs Domain, request DTO → `CreateOrderInput` → `Money` / `OrderItem` → `domain.Order` → response DTO, payment methods and server-generated UUID have been covered. Bruno confirmed `201`, initial states, `created_at` and item total `499000 × 2 = 998000`. Three service unit tests cover error outcomes only; further handler, service and domain tests are needed. Creating an order does not imply persistence.
2. **Persistent Order — next stage.** `OrderRepository` interface → memory repository → POST Save → GET by ID. Memory-stage gate: GET using the POST UUID returns the same order within the process. GET is currently a learning endpoint with no storage. Then PostgreSQL, migrations and integration create/read after restart. Compose alongside the DB; agree on OpenAPI/DTO before live integration.
3. **Lifecycle.** Order/payment matrix, cancellation/refund, versions, idempotency, history. Gate: tests of repeated and concurrent requests.
4. **Auth and live frontend.** Credentials, sessions, rotation/reuse detection, RBAC; cookies/CORS/CSRF. Verify actual login/refresh/logout and order access.
5. **Order events → Notification.** Outbox/event contract, durable inbox/jobs, worker/retry/recovery. Verify duplicates, crash windows and provider failures.
6. **Independent Shortener.** DB/redirect → Redis/fallback → singleflight and measurements → limited analytics. Verify invalidation/expiry and cache unavailability.
7. **Demo and operations.** Runbook, metrics/logs, backup/restore, integration CI, actual browser checks. Publish measurements with methodology, not promised SLA.

The exact learning point and session order are in [SESSION_STATE](../services/order-service/.ai/SESSION_STATE.md).

Introduce new packages and dependencies together with behavior. Switching the entire site from mock to real is a separate task after contract agreement.
