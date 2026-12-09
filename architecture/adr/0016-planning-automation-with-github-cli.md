# ADR-0016: Planning automation with GitHub CLI

| Attribute | Value |
|---|---|
| Status | Accepted |
| Owner decisions | B-27 |
| Decision dependencies | ADR-0010, ADR-0030 |
| Design constraint with | ADR-0022 |
| Requirements | REQ-GOV-013, REQ-GOV-014, REQ-GOV-016, REQ-GOV-017, REQ-TPL-002 |

## Decision

gh CLI with separate plan, apply and verify; manifest SHA and repository/Project identity binding; plan integrity; current-state fingerprints; stale-plan and conflict detection; safe resumption; protection against concurrent conflicting runs; idempotence without duplicates; no deletes; operator-owned fields not overwritten without authorization; no database, scheduler or external state

## Open items (not accepted)

- Serialization format of planning manifests and plan files — depends on ADR-0010
