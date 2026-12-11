# Architecture

This directory contains the architecture of the engineering template. The architecture was accepted by the owner at gate G01. This publication (gate G02) is pending acceptance.

| Document | Work package |
|---|---|
| [Scope and context](01-scope-and-context.md) | EA01 |
| [Design principles and engineering standards](02-design-principles.md) | EA02 |
| [Security and privacy](03-security-and-privacy.md) | EA03 |
| [Requirements, ADRs and decisions](04-requirements-and-decisions.md) | EA04 |
| [Contracts and capabilities](05-contracts-and-capabilities.md) | EA05 |
| [Verification and acceptance](06-verification-and-acceptance.md) | EA06 |
| [ADRs](adr/) | EA04 |
| [Machine-readable registers](registers/) | EA04, EA05 |

Governance: [execution contract](../docs/governance/execution-contract.md) and [acceptance policy](../docs/governance/acceptance-policy.md).

## Baseline

| Object | Count |
|---|---|
| Architecture layers | 6 |
| Design principles | 53 |
| Requirements | 113 |
| Verification specifications | 113 |
| ADRs | 30 (14 Accepted, 16 Proposed) |
| Capability groups | 12 |
| Core Epics | 6 |
| Core work packages | 35 |
| Core work package dependencies | 69 |
| Core milestones | 7 |
| Proposed GitHub Projects | 1 (private; not created) |

Accepted owner decisions: B-01, B-02, B-03, B-04, B-06, B-09, B-10, B-11, B-12, B-13, B-14, B-15, B-16, B-19, B-21, B-24, B-25, B-26, B-27, B-28, B-29, B-30. Superseded: B-08 (by B-27). Open decisions: B-05, B-07, B-17, B-18, B-20, B-22, B-23. Accepted gate decisions, separate from these: GATE-1, GATE-2, GATE-3. Accepted operational decisions, separate from both: OD-01 to OD-11; OD-04 is accepted as a design direction only.

## Conventions

- Stable identifiers (P-, REQ-, VT-, ADR, B-, WP keys, gates) are never reused or renumbered.
- **[A]** in a text marks an earlier owner decision; **[B-nn]** refers to the owner decision register.
- Repository-specific IDs and execution evidence are never stored here; evidence is referenced by stable evidence keys (`EVD-…`).
