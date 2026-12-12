# ADR-0002: License Apache-2.0

| Attribute | Value |
|---|---|
| Status | Accepted |
| Owner decisions | B-04 |
| Decision dependencies | — |
| Design constraint with | — |
| Requirements | REQ-GOV-004 |

## Decision

Owner decision; LICENSE via separate PR (RG02)

## Accepted scope

Apache-2.0 is the license of the template (earlier owner decision); the unmodified license text is published as LICENSE together with SECURITY.md in one separate repository governance pull request (RG02), independent of the architecture publication (B-04).

## Decision status (template policy)

| Item | Status |
|---|---|
| Apache-2.0 license selection | Accepted (earlier owner decision) |
| Publication strategy (one separate RG02 pull request) | Accepted (B-04) |

These decisions are part of the template and apply to every repository derived from it.

## Execution status in the source repository (not inherited)

| Item | Status | Evidence key |
|---|---|---|
| RG02 draft pull request publication | Completed (B-04) | `EVD-RG02` |
| Repository publication of LICENSE and SECURITY.md | Published (B-04) | `EVD-RG02` |
| RG02 work package acceptance | Accepted (explicit owner acceptance) | `EVD-RG02` |
| Evidence record EVD-RG02 | Accepted (explicit owner acceptance) | `EVD-RG02` |
| G02 architecture publication | Accepted (explicit owner acceptance) | `EVD-G02` |

Scope: this table records the execution in the source repository in which this template is maintained. It is supported only by the evidence records of that repository under the stated keys, held in its GitHub-native records (B-28); this file contains no execution evidence. A repository derived from this template does not inherit this execution status: there, every execution item starts as Not executed and is accepted only on the basis of that repository's own evidence records and an explicit owner decision. Authorization of a pull request is not publication; files are published only when the pull request is merged.
