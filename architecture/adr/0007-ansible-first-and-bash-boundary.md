# ADR-0007: Ansible-first and Bash boundary

| Attribute | Value |
|---|---|
| Status | Proposed |
| Owner decisions | — |
| Decision dependencies | — |
| Design constraint with | — |
| Requirements | REQ-AUT-001, REQ-AUT-002 |

## Decision

Principle Accepted; elaboration: Bash only for init/preflight/delegation

## Accepted principles (the ADR itself remains Proposed)

- Ansible-first for infrastructure (earlier owner decision)
- Minimal Bash only for trusted initialization and entrypoints (B-27)

## Proposed implementation choices (not accepted)

| Item | Reference | Note |
|---|---|---|
| Detailed Bash boundary | 0007 | Elaboration not decided |

## Status note

This ADR is Proposed. Only the accepted principles listed above are binding (through the cited owner decisions); the remaining content is not accepted and does not bind implementation until an explicit owner decision.
