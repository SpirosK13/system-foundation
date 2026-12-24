# ADR-0028: Gate acceptance policy

| Attribute | Value |
|---|---|
| Status | Accepted |
| Owner decisions | B-25 |
| Decision dependencies | — |
| Design constraint with | — |
| Requirements | REQ-GOV-008, REQ-GOV-011, REQ-GOV-018, REQ-CI-002, REQ-TST-003 |

## Decision

Only evidence-supported PASS satisfies an applicable mandatory requirement; FAIL, BLOCKED and UNVERIFIED block; DEFERRED only through an approved scope decision; NOT APPLICABLE only with documented justification and review; risk acceptance is not evidence; requirements bound to a latest acceptance gate; evidence bound to exact SHA or configuration version; until the applicable CI pipeline is accepted, the CI transition policy of the acceptance policy applies (reproducible local validation and independent review; no simulated CI result; required technical tests are never waived)

## Accepted scope

Strict evidence-based acceptance with statuses, requirement-gate binding and the CI transition policy (B-25). Accepted clarification GATE-1: G05 applies exclusively to work packages whose acceptance gate is G06 and stays mandatory for each of them; governance and preparation work packages with an earlier acceptance gate remain subject to separate explicit authorization; no gate decision grants execution authorization, and the acceptance rules of B-25 stay unchanged. Accepted clarification GATE-4: G05 can be given before G04 only to AF01, through S34 and under its conditions, followed by S35 for the same assignment; every other work package, and AF01 whenever S34 is not used, keeps S26 after S25; no gate decision grants execution authorization.
