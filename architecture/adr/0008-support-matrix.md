# ADR-0008: Support matrix

| Attribute | Value |
|---|---|
| Status | Accepted |
| Owner decisions | B-06 |
| Decision dependencies | — |
| Design constraint with | — |
| Requirements | REQ-ARC-007 |

## Decision

Initial mandatory scope: Ubuntu 24.04 LTS and Ubuntu 26.04 LTS on amd64, single-node and multi-node; arm64 deferred; actual VM-based OS integration tests; no Ubuntu Pro dependency in the core; unsupported configurations rejected before mutation; no support claim without validation

## Open items (not accepted)

- Final ansible-core version (decision B-17) — depends on ADR-0009
- VM test infrastructure provider (decision B-07) — depends on ADR-0015
