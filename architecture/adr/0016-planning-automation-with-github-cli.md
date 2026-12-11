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

Behavioral contract of GitHub automation: plan/apply/verify, identity and manifest binding, fingerprints, stale-plan and conflict detection, concurrency protection, resumption, no deletes, operator-owned fields (B-27). The contract applies in full to both stages: the external RG04 tool for the development repository and the reusable TC04 automation for derived repositories (GATE-2). RG04 is verified in two phases: before operational use and on the actual materialization (GATE-3).

## Unresolved prerequisites (not accepted)

| Item | Depends on | Blocks | Why the accepted scope does not depend on it |
|---|---|---|---|
| Serialization format of plan files | ADR-0010 | RG04 implementation | The accepted behavior holds for any serialization format. The planning manifest uses JSON and JSON Schema like the existing registers, by owner decision limited to planning registers; this does not decide ADR-0010. The plan file format must be decided before RG04 implements plan and apply |

## Design constraints

- Joint design constraint with ADR-0022 (no decision order)
