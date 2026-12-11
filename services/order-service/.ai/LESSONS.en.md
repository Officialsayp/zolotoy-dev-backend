# LESSONS

**English** · [Русский](LESSONS.md)

> Translation of the original chronological learning journal. Historical next-step statements remain historical.

## 2026-08-21

### Topic

GET handlers using standard `net/http`.

### Covered

- Starting server, `ServeMux`, registering route `GET /orders/{id}`;
- extracting `id` via `r.PathValue`, numeric conversion and transport validation;
- response with correct HTTP status codes;
- path parameter (`/orders/42`) vs query parameter (`?details=true`);
- processing optional `details` as `true` or `false`.

### Important conclusions

- `fmt.Printf` writes to server terminal, not client; response needs `http.ResponseWriter`.
- Do not use `log.Fatal` in a handler for a single request error: it stops the entire server.
- URL values are strings initially; convert and validate explicitly.
- Missing optional query parameter is normal, not necessarily an error.
- One Go package cannot have two `main` functions; independent applications belong in different directories.

### Next lesson

Finish `GET /health` with `204 No Content`, then study `http.Handler` and `http.HandlerFunc`.

## 2026-08-22

### Completed

- `GET /health` with `204 No Content` and no body;
- handler registration using `mux.Handle` and `http.HandlerFunc`.

### Important conclusion

`mux.HandleFunc` accepts a regular function; `mux.Handle` expects an `http.Handler`. `http.HandlerFunc` converts a function into a handler.

### Next lesson

Basic `POST /orders`: method pattern and `201 Created` before request body and JSON.

## 2026-08-22 — POST and Bruno

### Completed

- Basic `POST /orders` with `201 Created`;
- correct method check via `405 Method Not Allowed`;
- Bruno collection with two requests and assertions for `201` and `405`.

### Important conclusion

One Bruno request should verify one expected scenario: cannot expect both `201` and `405` from one response.

### Next lesson

Study `r.Body` on a simple text POST request, then JSON and DTO.

## 2026-08-22 — Text request body

### Completed

- Sending text body from Bruno;
- reading `r.Body` via `io.ReadAll`;
- converting request body bytes to string and responding `received: keyboard`.

### Important conclusion

`r.Body` contains incoming request data. `io.ReadAll` is useful in a learning example, but in production the body size must be limited so the client cannot send an excessive payload.

### Next lesson

JSON request body and DTO for `POST /orders`.

## 2026-08-22 — JSON request DTO

### Completed

- DTO `createOrderRequest` for field `product`;
- decoding JSON from `r.Body` via `json.Decoder`;
- `400 Bad Request` on JSON parsing error;
- verifying JSON request via Bruno.

### Important conclusion

Decode JSON into a Go struct first. Handler then uses understandable field `req.Product`, not raw JSON text.

### Next lesson

JSON response: response DTO, `Content-Type: application/json` and `json.Encoder`.

## 2026-08-22 — JSON response

### Completed

- Response DTO `createOrderResponse`;
- header `Content-Type: application/json`;
- serialization using `json.NewEncoder`;
- `201 Created` and JSON response in Bruno.

### Important conclusion

For JSON response, set `Content-Type` before `WriteHeader`. Then `json.Encoder` writes body to `http.ResponseWriter`.

### Next lesson

Transport validation: JSON can be syntactically valid but required `product` may be empty.

## 2026-08-22 — Transport validation and start of Service Layer

### Completed

- `POST /orders` returns `400 Bad Request` for empty or whitespace-only `product`;
- `strings.TrimSpace` removes leading/trailing whitespace when checking required field;
- Bruno requests and assertions for `400`: empty product, whitespace product, invalid JSON;
- transport validation separated from business validation;
- package `service` and `OrderService` created;
- `OrderService` injected from `main` into `createOrderHandler`;
- temporary business rule: product `unavailable` cannot be ordered.

### Important conclusions

- Handler owns HTTP: JSON reading, status codes, response.
- Service owns application rules, e.g. whether a product may be ordered.
- Invalid JSON and empty `product` are input-form errors; stock unavailability is a business rule.
- Rerunning failed GitHub Actions checks the same old commit. A fix after merge needs a new PR with a new commit.

### Stopping point

- PR #10 starting Service Layer merged, but lint failed due to formatting of `service/order_service.go`.
- Formatting fixed in separate commit `6fdab38` (`minimal changes`), still needed a separate PR at that time.
- After green lint restore safe external error text `product cannot be ordered` instead of `err.Error()` and fix Bruno assertion `Create unavailable order`.

### Next lesson

Create formatting PR, verify green lint and complete first business validation scenario in Service Layer.

## 2026-09-27 — ProductAvailability and OrderService unit tests

### Completed

- `OrderService` error contract: unavailable product and technical dependency failure;
- `ProductAvailability` interface in package `service` near consumer;
- constructor injection via `NewOrderService(productAvailability)`;
- learning `memory.AvailabilityChecker` with rule for `unavailable`;
- wiring in `main`: create checker, pass to service, pass service to handler;
- manual available/unavailable product verification in Bruno at lesson end;
- three `OrderService` unit tests with fake dependency: available → `nil`, unavailable → `ErrProductUnavailable`, technical error → dependency error.

### Important conclusions

- Service depends on interface behavior; `main` chooses concrete implementation.
- Constructor explicitly accepts dependency; tests can inject fake instead of memory checker.
- `false, nil` means unavailable; non-nil error means the check itself failed.
- Technical error is not disguised as business error; handler owns safe HTTP response.
- Service unit tests verify logic without HTTP server or DB.

### Boundary at this checkpoint

`CreateOrder` did not yet create `domain.Order` or persist orders. Memory checker checks product availability; future memory repository stores orders. Domain models already existed, but integration into current HTTP/service flow was ahead. Service Layer and Testing were not declared complete.

### Next lesson

DTO vs Domain using current request/response DTOs and `domain.Order`.
Then actual `CreateOrder -> domain.Order -> OrderRepository -> memory -> PostgreSQL`; complete save/retrieve using memory storage.

## 2026-09-28 — DTO vs Domain and creation of domain.Order

### Completed

- Separated HTTP DTO, service input and domain model;
- request DTO `createOrderV1Request` / `createOrderItemRequest` and mapper `toServiceInput()` → `service.CreateOrderInput`;
- `ProductAvailability.IsAvailable(productID string, quantity int64) (bool, error)`;
- domain mapping `CreateOrderInput.toDomainItems()` → `NewMoney` → `NewOrderItem`;
- `OrderItem` updated to `ProductID`, `ProductNameSnapshot`, `Quantity`, `UnitPrice`, `TotalPrice`;
- `PaymentMethod` updated to `prepaid` / `pay_on_receipt_online`, added `ParsePaymentMethod`;
- UUID generated in service via `uuid.NewString()`;
- `OrderService.CreateOrder(input CreateOrderInput) (domain.Order, error)` creates and returns order;
- `Order` getters, slice copy in `Items()`, mapper `newCreateOrderResponse`;
- handler sends `createOrderResponse` with `201 Created`; `ErrInvalidOrder` gives safe `400`;
- three former service unit tests adapted to new input and return value.

### Bruno verification

According to manual verification by the user, `Post-request.yml` returned `201 Created`, server UUID, `status=created`, `payment_status=awaiting_payment`, `payment_method=prepaid`, `created_at` and `items[0].total_price=998000` for `499000 × 2`. Response also preserved `buyer_id=buyer-123`, `delivery_address=Krasnodar` and `buyer_comment=Call before delivery`.

This verifies the positive HTTP scenario. Three service unit tests verify error outcomes, not order fields; new Bruno request has no automated assertions. Old Bruno examples with `{product}` belong to previous contract.

### Important conclusions

- DTO describes JSON; service input is independent of HTTP; `domain.Order` holds business state.
- Client does not set UUID, initial statuses or creation time: server does.
- `total_price` is the total of one item; domain calculates it, but name and price currently come from request.
- Availability checker accepts quantity but learning implementation ignores it for now.
- Creating an object and sending JSON do not imply persistence.

### Stopping point and next lesson

Order is **not persisted** and cannot be retrieved after request.
GET remains a learning response by numeric ID; POST UUID now gives `400`.
Repository and DB absent; entire Service Layer and Testing not declared complete.

Next: `OrderRepository` interface → memory repository → POST Save → GET by ID → PostgreSQL.
Start with explanation of repository pattern, small example and one interface exercise; do not implement future stages in advance. Memory scenario returns the same order by UUID within the process; read after restart is checked at PostgreSQL stage.
