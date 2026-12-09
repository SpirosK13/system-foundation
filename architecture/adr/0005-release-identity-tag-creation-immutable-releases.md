# ADR-0005: Release identity, tag creation, immutable releases

| Attribute | Value |
|---|---|
| Status | Proposed |
| Owner decisions | — |
| Decision dependencies | ADR-0006, ADR-0018 |
| Design constraint with | — |
| Requirements | REQ-GOV-003, REQ-REL-001 |

## Decision

Tag creation by policy only by the owner from an accepted main SHA, not technically enforced (R-01); immutable releases from the first real release onward [B-23]

## Accepted principles (the ADR itself remains Proposed)

- Release tags v* protected against update and deletion (assignment 01 governance, ADR-0004)

## Proposed implementation choices (not accepted)

| Item | Reference | Note |
|---|---|---|
| Tag creation policy and immutable releases | B-23 | Open owner decision |

## Status note

This ADR is Proposed. Only the accepted principles listed above are binding (through the cited owner decisions); the remaining content is not accepted and does not bind implementation until an explicit owner decision.
