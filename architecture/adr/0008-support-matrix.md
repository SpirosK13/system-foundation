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

## Accepted scope

Ubuntu 24.04 LTS and 26.04 LTS on amd64, single-node and multi-node, required; arm64 deferred; VM-based validation; no Ubuntu Pro dependency.

## Proposed implementation choices (not accepted)

| Item | Reference | Note |
|---|---|---|
| Final ansible-core version | B-17 | Downstream choice (ADR-0009 depends on this ADR); it must fit the accepted scope, not the reverse |
| VM test infrastructure provider | B-07 | Downstream choice (ADR-0015 depends on this ADR); it must provide the accepted scope |
