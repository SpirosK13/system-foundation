# ADR-0022: Project and issue model

| Attribute | Value |
|---|---|
| Status | Accepted |
| Owner decisions | B-03, B-09, B-10, B-11, B-12, B-13, B-14, B-15, B-19 |
| Decision dependencies | ADR-0003 |
| Design constraint with | ADR-0016 |
| Requirements | REQ-GOV-008, REQ-GOV-009, REQ-GOV-015 |

## Decision

Native GitHub relations and fields as defined by the planning manifest; no duplicate fields; no fictitious dates ([Project](../06-verification-and-acceptance.md#project))

## Accepted scope

One private GitHub Project per project context, named `Engineering Roadmap` and identified by its native ID (B-10). Native issue types Epic, Task, Bug and Feature, native sub-issues and dependencies (B-09). FA01 is a standalone Task; there is no seventh Epic (B-03). Priorities P0 to P3 with default P2; initially P1 for RG01, RG04 and CR05, and P2 for the other 32 work packages (B-11). Native dependencies show what is blocked; there is no Blocked status or label (B-12). Exactly five initial views: Backlog, Board, Blocked, Blocking and Sequence. Status and Priority are the only configured fields; Area and Work Type are not Project fields. Only adding open issues and setting the initial Backlog status are automated (B-13). Issues, Epics and milestones close only on accepted evidence and with explicit authorization; this also applies to work accepted before materialization (B-14). Capability milestones are created on demand (B-15). There are no dates, iterations or scheduler (B-19).

## Proposed implementation choices (not accepted)

| Item | Reference | Note |
|---|---|---|
| Layout, filter, grouping and sorting of the five views | RG04 | The owner approved the views and their purpose. The configuration is proposed in the planning manifest and verified in the actual Project by RG04; a different configuration does not change the accepted model |

## Design constraints

- Joint design constraint with ADR-0016 (no decision order)
