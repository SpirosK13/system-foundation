# Architecture

This directory contains the architecture of the engineering template. The architecture was accepted by the owner at gate G01. Acceptance of a publication of this directory at gate G02 is repository-specific; see [Acceptance status](#acceptance-status).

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

## Acceptance status

Design status and the acceptance of a publication are recorded separately.

| Aspect | Meaning | Record |
|---|---|---|
| Architecture design status | Status of each principle, requirement, ADR and decision as stated in this directory. The architecture was accepted at G01 | Documents and registers in this directory |
| Historical source-repository acceptance | The owner accepted the G02 publication of this directory in the source repository in which this template is maintained. That acceptance covers the publication that was reviewed; a later change is covered only by its own evidence and owner acceptance | Evidence records of the source repository under the stable evidence key `EVD-G02`; execution status in [ADR-0002](adr/0002-license-apache-20.md#execution-status-in-the-source-repository-not-inherited) |
| Repository-specific publication and evidence | Publication, evidence and acceptance are established only by records of the repository concerned (B-28) | GitHub-native records of that repository; this directory holds only the evidence keys ([evidence management](../docs/governance/acceptance-policy.md#evidence-management-and-retention)) |
| Derived repository | A derived repository does not inherit the G02 acceptance of the source repository. There, G02 starts as Not executed and is accepted only on the basis of that repository's own evidence records and an explicit owner decision | Its own evidence records under `EVD-G02` |

The [execution contract](../docs/governance/execution-contract.md) keeps its original text, including its status line, under its accepted version identity. Its acceptance is recorded separately, in the G02 acceptance record of the repository concerned (`EVD-G02`), not in the file.

## Baseline

| Object | Count |
|---|---|
| Architecture layers | 6 |
| Design principles | 53 |
| Requirements | 113 |
| Verification specifications | 113 |
| ADRs | 30 (15 Accepted, 15 Proposed) |
| Capability groups | 12 |
| Core Epics | 6 |
| Core work packages | 35 |
| Core work package dependencies | 69 |
| Core milestones | 7 |
| Proposed GitHub Projects | 1 (private; not created) |

Accepted owner decisions: B-01, B-02, B-03, B-04, B-06, B-09, B-10, B-11, B-12, B-13, B-14, B-15, B-16, B-17, B-19, B-21, B-24, B-25, B-26, B-27, B-28, B-29, B-30. Superseded: B-08 (by B-27). Open decisions: B-05, B-07, B-18, B-20, B-22, B-23. Accepted gate decisions, separate from these: GATE-1, GATE-2, GATE-3, GATE-4 (AF01 only), GATE-5 (CR01, CR02, CR03, CR05, AF02 and AF03). Accepted operational decisions, separate from both: OD-01 to OD-11; OD-04 is accepted as a design direction only.

## Conventions

- Stable identifiers (P-, REQ-, VT-, ADR, B-, WP keys, gates) are never reused or renumbered.
- **[A]** in a text marks an earlier owner decision; **[B-nn]** refers to the owner decision register.
- Repository-specific IDs and execution evidence are never stored here; evidence is referenced by stable evidence keys (`EVD-…`).
