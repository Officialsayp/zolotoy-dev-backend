# Pending owner review

**English** · [Русский](README.md)

> Translation of the original document; dates and technical contracts are preserved.

These are preserved materials, not a working part of zolotoy.dev. They are not connected to the build, active Bruno collection or GitHub Actions. No automatic deletion.

| Material | Why isolated | Owner decision |
| --- | --- | --- |
| `echo-gorm/crud.go.exmpl` and `go.mod.txt`/`go.sum.txt` | Separate old Echo/GORM CRUD; current server uses net/http. Source and exact dependencies preserved. The example contains local learning DB configuration. | Develop as a separate experiment or delete |
| `bruno/Create order.yml` | Expects 201 without body, but current JSON handler returns 400 | Rewrite as negative test or delete |
| `bruno/Create order with text.yml` | Previous learning stage with text body and no assertions | Develop negative test or delete |
| `bootstrap/` | Empty Compose, unused Docker/linter settings and inactive integration workflow | Restore only with actual infrastructure and tests |

To restore: move needed material in a separate change, adapt to current paths and contracts, add checks. Do not restore all old dependencies.
To delete: review diff and delete the selected directory in a separate commit.
Order/Money/OrderItem domain models remain in active `internal/domain`: they are substantive work, although the HTTP scenario did not yet use them at this historical checkpoint.
