# ADR-0024: Remote execution, host identity and privilege management

| Attribute | Value |
|---|---|
| Status | Proposed |
| Owner decisions | — |
| Decision dependencies | ADR-0012 |
| Design constraint with | ADR-0013 |
| Requirements | REQ-SEC-007, REQ-SEC-010, REQ-AUT-005, REQ-SEC-013, REQ-IDT-001 |

## Decision

Trusted initial provisioning of machine and automation identity (AV-01/AV-02); no TOFU; automation account root-equivalent ([Remote privilege management](../03-security-and-privacy.md#remote-privilege-management))

## Accepted principles (the ADR itself remains Proposed)

- AF02 initial trust anchors and identity provisioning conditions AV-01/AV-02 preserved (B-16)

## Proposed implementation choices (not accepted)

| Item | Reference | Note |
|---|---|---|
| Concrete SSH and privilege configuration | 0024 | Implementation choice for AF04 |

## Design constraints

- Joint design constraint with ADR-0013 (no decision order)

## Status note

This ADR is Proposed. Only the accepted principles listed above are binding (through the cited owner decisions); the remaining content is not accepted and does not bind implementation until an explicit owner decision.
