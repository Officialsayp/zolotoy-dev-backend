# zolotoy.dev architecture

**English** · [Русский](architecture.md)

> Translation of the original document; dates and technical contracts are preserved.

## Basis

Verified on 2026-09-14: the public console shows four services and `MOCK production` / Simulated. It is an MSW demo, not proof of running Go APIs. Backend main was inspected at `95c8285` (PR #17).

Plans were read in frontend at commit `df234de827f48f12a20db9654f42d517fddd466b`:

- [Master plan](https://github.com/Officialsayp/zolotoy-dev-frontend/blob/df234de827f48f12a20db9654f42d517fddd466b/docs/frontend/MASTER_FRONTEND_PLAN.md)
- [Order](https://github.com/Officialsayp/zolotoy-dev-frontend/blob/df234de827f48f12a20db9654f42d517fddd466b/docs/backend-specs/01_order_service.md)
- [Auth](https://github.com/Officialsayp/zolotoy-dev-frontend/blob/df234de827f48f12a20db9654f42d517fddd466b/docs/backend-specs/02_auth_service.md)
- [Notification](https://github.com/Officialsayp/zolotoy-dev-frontend/blob/df234de827f48f12a20db9654f42d517fddd466b/docs/backend-specs/03_notification_service.md)
- [Shortener](https://github.com/Officialsayp/zolotoy-dev-frontend/blob/df234de827f48f12a20db9654f42d517fddd466b/docs/backend-specs/04_url_shortener.md)

Compare with current versions before implementing. Do not copy large plans and create divergent sources of truth. The Markdown files describe the target; no canonical OpenAPI exists here yet. A mock DTO is not an agreed live contract.

## Repository layout decision

Preserve stockflow history in `zolotoy-dev-backend`; frontend stays separate.
The original service Markdown proposed separate repositories: only the code placement changes deliberately here. For a solo developer a monorepo simplifies navigation and coordinated changes. The cost is shared CI and the need for module-specific verification.
Four separate backend repositories would add maintenance without completed services; they can be split later while preserving history.

Each implemented service has its own go.mod and internal. No direct queries to another service's database or imports of its private packages. Introduce Go workspace and shared libraries only when needed. Do not create empty service directories.

| Service | Target responsibility | Do not expand into |
| --- | --- | --- |
| order-service | Order/payment state machines, history, versions, idempotency, outbox | Store, catalog, payment processing |
| auth-service | Identity, sessions, refresh rotation, RBAC | Enterprise IAM and social login |
| notification-service | Durable inbox/jobs, workers, retries, recovery | Marketing platform |
| url-shortener | Links, redirect, DB, cache-aside, analytics | Sharding and separate analytics services |

Inventory/API Gateway from the old README are not needed to begin this plan.
PostgreSQL/Kafka/Redis are introduced with specific scenarios and tests. Kubernetes and a complete observability stack are not prerequisites for the first working service.

## Open contract register

| Area | Resolve before live integration |
| --- | --- |
| Shared | Cookie/CORS/CSRF, error envelope, Auth user/admin and Order roles, health DTO |
| Order | /api/v1 DTO, list/history, fulfillment actions, cancel/refund, 400/409, trust in buyer_id |
| Auth | Cookie/body login/refresh/logout, sessions DTO, registration with session or separate login |
| Notification | Pagination/filter, jobs/attempts DTO, manual retry states/history; Kafka DLQ separate from dead jobs |
| Shortener | Ownership, anonymous create, update/status/analytics DTO, 404/410; hostname from short_url |

Order: decision in backend Markdown → OpenAPI/contract tests → frontend adapter → real scenario. The current learning `POST /orders` already creates `domain.Order` via `createOrderV1Request`, but the DTO name does not imply a `/api/v1/orders` route.
Persistence and the live contract are not implemented yet; see [SESSION_STATE](../services/order-service/.ai/SESSION_STATE.md) for precise progress.
