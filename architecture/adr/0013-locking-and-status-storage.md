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

## Design constraints

- Joint design constraint with ADR-0024 (no decision order)

## Status note

This ADR is Proposed. It is not accepted and does not bind implementation until an explicit owner decision.
