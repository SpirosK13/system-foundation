# ADR-0013: Locking and status storage

| Attribute | Value |
|---|---|
| Status | Proposed |
| Owner decisions | — |
| Decision dependencies | ADR-0010, ADR-0023 |
| Design constraint with | ADR-0024 |
| Requirements | REQ-AUT-006, REQ-AUT-007, REQ-AUT-012, REQ-AUT-013 |

## Decision

Host and shared-resource lock with lock record; unknown execution status blocks; authorized recovery ([Locking and connection loss](../05-contracts-and-capabilities.md#locking-and-connection-loss))

## Accepted principles (the ADR itself remains Proposed)

- AF05 is an explicit build dependency of BF02 and the sole owner of common host and shared-resource locking; BF02 reuses the AF05 locking contract without a separate bootstrap lock (B-30)
- No mutating bootstrap phase without a valid applicable lock; unknown execution state blocks conflicting execution; connection loss alone does not establish that a previous execution has stopped (B-30)
- No automatic unsafe lock removal or forced recovery; recovery keeps the existing authorization requirements (B-30)

## Proposed implementation choices (not accepted)

| Item | Reference | Note |
|---|---|---|
| Lock and status storage design, lock record format and execution identity | 0013 | Not decided by B-30; must remain consistent with the accepted principles |

## Design constraints

- Joint design constraint with ADR-0024 (no decision order)

## Status note

This ADR is Proposed. Only the accepted principles listed above are binding (through the cited owner decisions); the remaining content is not accepted and does not bind implementation until an explicit owner decision.
