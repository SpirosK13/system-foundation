# ADR-0022: Project and issue model

| Attribute | Value |
|---|---|
| Status | Proposed |
| Owner decisions | — |
| Decision dependencies | ADR-0003 |
| Design constraint with | ADR-0016 |
| Requirements | REQ-GOV-008, REQ-GOV-009, REQ-GOV-015 |

## Decision

Native GitHub relations and fields as defined by the planning manifest; no duplicate fields; no fictitious dates ([Project](../06-verification-and-acceptance.md#project))

## Accepted principles (the ADR itself remains Proposed)

- GitHub Project is private (earlier owner decision)
- FA01 is a standalone Task without parent Epic; no seventh Epic (B-03)
- Native issue types Epic, Task, Bug and Feature; native sub-issues and dependencies; no substitution by labels (B-09)
- One private Project `Engineering Roadmap` per project context, identified by its native ID (B-10)
- One Priority field with P0 to P3 and default P2; no priority labels (B-11)
- 69 native dependencies and native blocking views; no Blocked status or label (B-12)
- Only adding open issues and setting the initial Backlog status is automated; six status values; Done only after acceptance (B-13)
- Issues are closed only on accepted evidence; no closing keywords or closing links (B-14)
- Capability milestones `M-<CAPABILITY-ID>` only after authorized capability planning (B-15)
- No dates, iterations or scheduler; dependencies determine the order (B-19)

## Proposed implementation choices (not accepted)

| Item | Reference | Note |
|---|---|---|
| Layout, grouping and sorting of the Project views | 0022 | The accepted decisions require the views; their configuration is reviewed with the planning manifest and confirmed in the actual Project |
| Initial priority of each work package | 0022 | B-11 decides the scale; the assignment per work package is reviewed with the planning manifest |
| Additional Project fields Area and Work Type | 0022 | Not covered by an owner decision and not part of the initial materialization; the work package register keeps the values |

## Design constraints

- Joint design constraint with ADR-0016 (no decision order)

## Status note

This ADR is Proposed. Only the accepted principles listed above are binding (through the cited owner decisions); the remaining content is not accepted and does not bind implementation until an explicit owner decision.
