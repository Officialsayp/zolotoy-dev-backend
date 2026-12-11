# REVIEW.md

**English** · [Русский](REVIEW.md)

> Translation of the original document; dates and technical contracts are preserved.

During code review check:

## Handler

No business logic, SQL or transactions.

Context is propagated.

HTTP status codes are used correctly.

DTO and error handling are present.

Internal errors are not leaked to clients.

## Service

No HTTP or transport dependency.

## Repository

Works only with the database.

## General checks

- naming
- readability
- Go idioms
- SOLID
- DDD
- Clean Architecture
- testability

After each review, always explain the reasons for findings.
