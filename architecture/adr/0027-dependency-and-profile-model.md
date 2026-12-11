# ADR-0027: Dependency and profile model

| Attribute | Value |
|---|---|
| Status | Accepted |
| Owner decisions | B-24, B-29 |
| Decision dependencies | — |
| Design constraint with | — |
| Requirements | REQ-ARC-004, REQ-ARC-011, REQ-ARC-012, REQ-ARC-013, REQ-ARC-014, REQ-INI-002, REQ-DAT-002 |

## Decision

Build, runtime, conditional and acceptance dependencies; ten-attribute profile with derived networked attribute; selection rules SEL-01 to SEL-07 (public exposure requires SYS regardless of production); eligibility only from validated combinations of capability, provider, OS, architecture, topology, release, configuration and capability set; selection grants no installation authorization

## Accepted scope

Typed dependency model, ten-attribute profile, SEL-01 to SEL-07, combination-based eligibility, empty validation matrix (B-24, B-29).

## Proposed implementation choices (not accepted)

| Item | Reference | Note |
|---|---|---|
| Content of the configuration dimension and interoperability verification | EA05 | The accepted rule requires an exact configuration match; how configurations are identified is designed by EA05 |
