# ADR-0009: Ansible runtime distribution

| Attribute | Value |
|---|---|
| Status | Accepted |
| Owner decisions | B-17 |
| Decision dependencies | ADR-0008 |
| Design constraint with | — |
| Requirements | REQ-SEC-006, REQ-SUP-001, REQ-AUT-003 |

## Decision

ansible-core as the only base runtime, in an isolated venv created with the supported distribution Python; one reproducible runtime from a hash-pinned runtime lock, installed only from a controlled offline wheelhouse; version line ansible-core 2.21.x on Ubuntu 24.04 LTS (Python 3.12) and Ubuntu 26.04 LTS (Python 3.14), amd64 [B-17]

## Accepted scope

Distribution: ansible-core is the base runtime, in an isolated Python venv created with the supported distribution Python; one reproducible runtime with explicitly pinned dependencies and an integrity check; the community `ansible` package, pipx, an alternative Python distribution and a container runtime are not the default; non-builtin collections only when an existing work package demonstrably requires them (B-17). Version line: ansible-core 2.21.x for Ubuntu 24.04 LTS amd64 (Python 3.12) and Ubuntu 26.04 LTS amd64 (Python 3.14), within ADR-0008 and OD-01; the newest suitable stable patch that is actively security-supported at implementation time, with exact versions and integrity identities recorded; no dynamic latest version at deployment and no pre-release; re-evaluation by May 2027 at the latest and a migration decision prepared before the expected end of support in November 2027, or earlier if upstream support changes; acceptance of the line does not replace real compatibility tests on both Ubuntu releases. Runtime lock: one lock under `automation/runtime/`, separate from any validation-tooling lock, with the exact version and SHA-256 of every direct and transitive dependency; one common lock for both Ubuntu releases where feasible, with several allowed hashes per package for platform or ABI variants, and separate platform locks only where technically necessary; no arbitrary limit on the number of dependencies, no source builds and no dynamic resolution at deployment. Installation: one common route from a controlled offline wheelhouse with `--no-index --require-hashes --only-binary=:all: --no-deps`, followed by a full dependency-consistency check (`pip check`), into a temporary isolated venv with atomic activation; a failure leaves the existing active runtime intact. Offline installation and read-only: offline installation from the trusted wheelhouse is an installation, allowed only within an authorized installation and without network access; read-only and dry-run modes install nothing and change nothing (no venv, file or runtime state is created or changed, and no network action takes place); VT-AUT-003 verifies both. Bootstrap and trust: TB-0 to TB-4 (ADR-0011) are unchanged; `python3-venv` only from the trusted Ubuntu archive, and in isolated environments only from a trusted local source verified with the archive keyring; creating the venv with the standard-library `venv` module of the distribution Python and `--without-pip`, then running the pip wheel from the same runtime lock after its SHA-256 has been verified by a tool outside that wheel, adds no trust anchor and is an equivalent route; no additional trust anchors, PPAs or external Python distributions; no TLS bypass, plaintext fallback or `--trusted-host`; a missing trust anchor, a wrong hash or an implausible system time stops the run safely. Provenance: a locally hashed wheelhouse is not automatically an attested release; the TB-2 condition of an offline wheelhouse from an attested release stays in force, and release attestation belongs to CR04.

## Proposed implementation choices (not accepted)

| Item | Reference | Note |
|---|---|---|
| Exact patch versions and dependency hashes | AF02 | Selected at implementation time under OD-01 and recorded in the runtime lock |
| Release attestation of the wheelhouse | CR04 | Required for the attested-release provenance of TB-2; not provided by a locally hashed wheelhouse |
