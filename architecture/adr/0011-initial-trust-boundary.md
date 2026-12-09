# ADR-0011: Initial trust boundary

| Attribute | Value |
|---|---|
| Status | Proposed |
| Owner decisions | — |
| Decision dependencies | ADR-0009, ADR-0012 |
| Design constraint with | — |
| Requirements | REQ-SEC-011, REQ-SEC-012, REQ-BOOT-003, REQ-NET-005 |

## Decision

TB-0 through TB-5 ([Initial trust boundary](../03-security-and-privacy.md#initial-trust-boundary)); runtime depends on TB-0 anchors only

## Accepted principles (the ADR itself remains Proposed)

- Trust boundary TB-0 to TB-5 preserved as binding condition (B-16)
- Initial trust never depends on the runtime or on AF07-managed trust (B-16)

## Unresolved prerequisites (not accepted)

| Item | Depends on | Blocks | Why the accepted scope does not depend on it |
|---|---|---|---|
| Runtime distribution | ADR-0009 | AF02 implementation | Open owner decision B-17 |

## Status note

This ADR is Proposed. Only the accepted principles listed above are binding (through the cited owner decisions); the remaining content is not accepted and does not bind implementation until an explicit owner decision.
