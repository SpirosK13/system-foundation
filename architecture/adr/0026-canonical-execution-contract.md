# ADR-0026: Canonical execution contract

| Attribute | Value |
|---|---|
| Status | Accepted |
| Owner decisions | B-01 |
| Decision dependencies | ADR-0001 |
| Design constraint with | — |
| Requirements | — |

## Decision

docs/governance/execution-contract.md is the single authoritative source of execution rules; assignments reference an approved contract version or SHA; changes only through PR, independent review and owner acceptance; the contract grants no authorization

## Accepted scope

docs/governance/execution-contract.md is the single authoritative execution contract with its own change control (B-01).

## Proposed implementation choices (not accepted)

| Item | Reference | Note |
|---|---|---|
| ADR format and process | 0001 | The contract's change control is defined in the contract itself (PR, independent review, owner acceptance), not by the ADR format |
