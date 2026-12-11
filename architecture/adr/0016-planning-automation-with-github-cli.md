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

## Accepted scope

Behavioral contract of GitHub automation: plan/apply/verify, identity and manifest binding, fingerprints, stale-plan and conflict detection, concurrency protection, resumption, no deletes, operator-owned fields (B-27).

## Unresolved prerequisites (not accepted)

| Item | Depends on | Blocks | Why the accepted scope does not depend on it |
|---|---|---|---|
| Serialization format of planning manifests and plan files | ADR-0010 | RG04 implementation | The accepted behavior holds for any serialization format; the format must be decided before RG04 writes the manifest |

## Design constraints

- Joint design constraint with ADR-0022 (no decision order)
