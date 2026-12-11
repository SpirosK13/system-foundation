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

Behavioral contract of GitHub automation: plan/apply/verify, identity and manifest binding, fingerprints, stale-plan and conflict detection, concurrency protection, resumption, no deletes, operator-owned fields (B-27). The contract applies in full to both stages: the external RG04 tool for the development repository and the reusable TC04 automation for derived repositories (GATE-2). RG04 is verified in two phases: before operational use and on the actual materialization (GATE-3). For both stages, the plan file uses strict deterministic JSON (OD-02) and the operational tool rules apply (OD-11). For the RG04 tool, isolated GitHub verification uses two successive environments (OD-07).

## Unresolved prerequisites (not accepted)

| Item | Depends on | Blocks | Why the accepted scope does not depend on it |
|---|---|---|---|
| General configuration language of infrastructure configuration | ADR-0010 | Nothing within the scope of this ADR | The plan file format is decided for both RG04 and TC04 (OD-02). The dependency remains only because ADR-0010 is Proposed; within this scope nothing waits for it |

## Proposed implementation choices (not accepted)

| Item | Reference | Note |
|---|---|---|
| Repository-native coordination record between hosts, based on a GitHub lock reference | RG04 | Accepted as a design direction only (OD-04). The mechanism is not technically accepted; it must satisfy REQ-GOV-014 and REQ-GOV-016 in full, and `apply` stays blocked until that is shown |

## Design constraints

- Joint design constraint with ADR-0022 (no decision order)
