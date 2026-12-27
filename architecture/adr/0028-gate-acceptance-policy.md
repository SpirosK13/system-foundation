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

Strict evidence-based acceptance with statuses, requirement-gate binding and the CI transition policy (B-25). Accepted clarification GATE-1: G05 applies exclusively to work packages whose acceptance gate is G06 and stays mandatory for each of them; governance and preparation work packages with an earlier acceptance gate remain subject to separate explicit authorization; no gate decision grants execution authorization, and the acceptance rules of B-25 stay unchanged. Accepted clarification GATE-4: G05 can be given before G04 only to AF01, through S34 and under its conditions, followed by S35 for the same assignment; every other work package, and AF01 whenever S34 is not used, keeps S26 after S25; no gate decision grants execution authorization. Accepted clarification GATE-5: G05 can be given before G04, separately per work package, only to CR01, CR02, CR03, CR05, AF02 and AF03, one work package per step, through S38, S40, S42, S48, S44 and S46 and under their conditions, on the partial results PART-RG03-CI and PART-RG04-STATIC, followed by S39, S41, S43, S49, S45 and S47 for the same assignment; for these packages only, GATE-5 takes precedence over the GATE-4 sentences that require S26 after S25; a partial result never accepts RG03, RG04, G03 or G04; every other work package, and these six whenever their early step is not used, keeps S26 after S25; no gate decision grants execution authorization.
