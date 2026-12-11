# ADR-0012: Ownership of the managed trust store

| Attribute | Value |
|---|---|
| Status | Accepted |
| Owner decisions | B-16 |
| Decision dependencies | — |
| Design constraint with | — |
| Requirements | REQ-SEC-012 |

## Decision

AF07 is the sole owner of the common managed trust contract and system truststore; AF02 uses independently verified initial trust anchors that exist before the runtime; capabilities declare trust needs through the contract; no silent expansion, TLS bypass, plaintext fallback or trust on first use; additions, rotation and revocation explicitly authorized and traceable; isolated application truststores only under explicit policy

## Accepted scope

AF07 sole owner of the common managed trust contract and system truststore; initial trust anchors independent of AF07 (B-16).
