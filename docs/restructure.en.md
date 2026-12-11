# Review and reorganization — 2026-09-14

**English** · [Русский](restructure.md)

> Translation of the original document; dates and technical contracts are preserved.

There is no need to rewrite the project from scratch. The main problems are outdated descriptions, experimental dependencies, empty packages and an incorrect learning continuation point.

| Before | After / reason |
| --- | --- |
| stockflow | zolotoy-dev-backend: backend of the technical console |
| order-service/ | services/order-service/: module of the first service |
| handlers/go.go | cmd/order-service/main.go: actual main |
| service/order-service.go | internal/service/order_service.go |
| domain/ | internal/domain/: all substantive models preserved |
| Bruno/Stockflow local | api/bruno/order-service-local |
| github.com/MaximZolotoy/stockflow/... | github.com/Officialsayp/zolotoy-dev-backend/... |
| Echo/GORM dependencies | Removed from active module; snapshot alongside experiment |
| repository/{memory,postgres,redis}, domain/errors.go | Only unimplemented package stubs removed |
| CRUD, two old Bruno requests, bootstrap config | pending-review/: deletion decision belongs to owner |
| README, SESSION_STATE, empty PROJECT.md | Current purpose and learning context |

CI and check.sh now use the new path. Git history and LESSONS are preserved; old names in the archive and historical journal were intentionally not replaced.

## Separate follow-up work

The following list reflects 2026-09-14. Creating `domain.Order` from POST was connected in the next learning stage; see [SESSION_STATE](../services/order-service/.ai/SESSION_STATE.md) for current results and limitations.

- Domain is not connected to HTTP and lacks automated tests. These are useful drafts, not garbage. For example, Cancel requires refunded even for an unpaid order: agree on the cancellation matrix and test it.
- POST does not persist data; repository and agreed contract are needed.
- Split main/handlers alongside transport development and tests.
- Server :8080 lacks production lifecycle/timeouts; configure http.Server, graceful shutdown and failure checks before external launch.
- Security uses gosec@latest and -no-fail: version is not reproducible, findings do not block CI. Review findings separately and agree on a blocking gate. Housekeeping does not weaken the existing check or present it as a security guarantee.

## Preservation and continuation

See [pending review](../pending-review/README.en.md). Verify moves using `git diff --find-renames`; original files also remain in Git history.
Restore selected material in a separate commit, not the whole old scaffold.
After the GitHub rename, update origin and open the new directory in the IDE. Preserve the old branch, continue on main after fast-forward. This reorganization changes neither the website nor deployment.
