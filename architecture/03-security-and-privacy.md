# Security and Privacy Architecture

| Attribute | Value |
|---|---|
| Work package | EA03 |
| Document version | 1.0.0 |
| Status | Architecture accepted at G01; this publication is pending G02 acceptance |
| Purpose | Threat model, template supply chain, initial trust boundary, identity provisioning, privilege model, public information handling and risk register |

## Threat model overview (STRIDE)

| Asset | S | T | R | I | D | E | Key measures |
|---|---|---|---|---|---|---|---|
| Template source (`main`, tags) | Stolen session | Malicious PR, tag overwrite | Untraced change | Secret in history | Actions abuse | Token escalation | Rulesets without bypass, push protection, SHA pinning, read-only tokens, fork approval |
| CI/Actions | Forged action | Compromised dependency | — | Secret in logs | Runner abuse | `pull_request_target` | GitHub-owned only, SHA pins, no secrets for fork code |
| Initial trust boundary | Forged runtime source | Manipulated download, wrong clock | — | — | No time source | Trust extension by the runtime itself | TB-0 anchors, hash integrity, time plausibility, no silent extension ([Initial trust boundary](#initial-trust-boundary)) |
| Remote privilege | Stolen automation key | — | No sudo audit | — | Lockout | Root-equivalent account | [Remote privilege management](#remote-privilege-management) |
| Derived repos | Template imitation | Unrequested update | — | Instance data in template | — | Template workflows with privileges | No auto-sync, separation of evidence ([Public information handling and evidence separation](#public-information-handling-and-evidence-separation)) |
| Planning | — | Materialization bypassing the manifest | — | Sensitive info in public issues | — | `project` scope over all Projects | Manifest SHA binding, Project ID binding ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract)) |
| Planning manifest and executable plan | Outdated plan used as current | Manifest or plan changed after approval | Apply without record of its plan | Operational identifiers in the reusable tree | Conflicting or repeated apply | Apply without authorization | Exact commit, plan hash, authorization of exactly one plan, separation of evidence ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract), [Public information handling and evidence separation](#public-information-handling-and-evidence-separation)) |
| RG04 planning tool and GitHub session | Wrong repository or Project | Changed tool | Change without readback | Credential in plan, log or evidence | Uncertain outcome after connection loss | Change at account level | Identity binding, tool version and checksum, readback, separate authorization ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract)) |
| RG04 test environment | Test evidence presented as operational | Fixtures changed during a test | Evidence lost at deletion | Operational data used as test data | Deletion of the wrong object | Creation or deletion without authorization | Isolation, synthetic data, evidence stored outside the environment, separate authorization ([Test layers](06-verification-and-acceptance.md#test-layers)) |

### Planning automation

This part covers the external RG04 tool and its staged verification (decisions GATE-2 and GATE-3). None of it has been built or created. The reusable automation of TC04 meets the same contract and needs its own assessment before it is built.

**Actors:** the owner authorizes; the operator runs the tool with a GitHub session; the independent reviewer assesses evidence. A second run, another tool or a manual change can act at the same time. External contributors have no role in planning execution.

**Assets:** approved manifest; executable plan; GitHub session; temporary private test repository and test Project; synthetic test data; development repository and its Project; evidence.

| Trust boundary | Data flow | Condition to cross |
|---|---|---|
| PB-1 Git to tool | Planning manifest | Operational use only of the merged manifest at an exact commit with its SHA-256 |
| PB-2 Plan to apply | Executable plan | Plan hash and all recorded identities match; exactly this plan is authorized |
| PB-3 Tool to GitHub | Session, reads and changes | Native identity of repository and Project equals the authorized identity |
| PB-4 Isolated test to operation | Result of phase 1 | Gives only eligibility to request authorization. Operation needs a fresh plan; test plans, identifiers and objects are not reused |
| PB-5 Execution to evidence | Readbacks, reports, checksums | Stored outside the reusable tree and outside the test environment, with the repository and gate it belongs to |

| Threat | STRIDE | Boundary | Accepted safeguard | RG04 control, to be built | Technical proof, still needed | Residual risk |
|---|---|---|---|---|---|---|
| PT-01 Wrong repository or Project | S, T | PB-3 | Identity binding (ADR-0016, REQ-GOV-013) | Compare native identities before the first change; refuse a mismatch | Refusal shown locally and in isolation; identity check in operation | The session can reach other Projects (R-19) |
| PT-02 Execution without authorization | E | PB-2 | Authorization of exactly one plan; no status, acceptance or gate decision authorizes (GATE-1, GATE-3) | `apply` takes only an explicitly named plan with its hash | Refusal of a changed plan | A tool cannot establish that the owner authorized; this stays a procedural control |
| PT-03 Manifest, plan or tool changed | T | PB-1, PB-2 | Merged manifest, plan hash, tool identified by version (REQ-GOV-013, REQ-GOV-014, GATE-2) | Recalculate hashes before `apply`; record the tool checksum | Refusal of a changed manifest and plan; independent review of the tool | A fault that the review does not find |
| PT-04 Test evidence presented as operational evidence | S, R | PB-4, PB-5 | Phase 1 accepts no requirement; evidence is resolved in the correct repository and gate context (GATE-3, B-28) | Every record states environment, native identity and tool version | Phase 2 readback from the development repository | Depends on careful review (R-25) |
| PT-05 Credential disclosure | I | PB-3, PB-5 | No secrets in repository, issues, Project, logs or artifacts (REQ-GOV-007, REQ-SEC-008) | Never write the session to plan, log, report or fixture | Scan of all output | A compromised workstation exposes the session (R-17) |
| PT-06 Operational data used as test data | I | PB-4 | Synthetic data only, in a private environment (GATE-3) | Fixtures with generated values only | Scan and review of fixtures before use | Human error (R-08) |
| PT-07 Duplicate or conflicting changes | T, D | PB-3 | Conflicting runs are refused; a marker search alone is not sufficient (B-27, REQ-GOV-016) | Protection against runs in other processes and on other hosts; the mechanism is not chosen | Concurrent apply, locally and in isolation | Another tool or a person can change an object between check and change |
| PT-08 Unsafe recovery after an uncertain outcome | T, R | PB-3 | Read back first; never repeat a create blindly; resume only through a new plan (REQ-GOV-016, GATE-2) | Stop until the actual state is established | Simulated connection loss; partial execution in isolation | A readback can be incomplete; then execution stays blocked |
| PT-09 Change at account level without authorization | E | PB-3 | Separate authorization, named per change (GATE-3) | Report the missing prerequisite; do not change it | Comparison of settings before and after | The session may have more permission than the task needs (R-19) |
| PT-10 Deletion of the test environment without authorization | D, E | PB-4 | The tool deletes nothing; deletion is authorized per object (GATE-2, GATE-3) | No delete function | Review of the tool; identity check before a manual deletion | Deletion cannot be undone; the wrong object can be chosen by hand |
| PT-11 Evidence changed or lost | T, R | PB-5 | Verifiable integrity and provenance; stored before anything is deleted (B-28, GATE-3) | Checksums for every record | Evidence complete and readable before deletion | Long-term retention depends on EA06 |
| PT-12 Operational plan or identifier published in the tree | I | PB-5 | Separation of generic and repository-specific content (REQ-GOV-012, B-28) | Write plans and evidence outside the tree only | Local validator; review of every pull request | Unusual identifiers that a pattern does not find |

An accepted safeguard is a rule, not a working control. The columns *to be built* and *still needed* are open until RG04 has been verified. Residual risks are described here, not accepted. The [risk register](#risk-register) and earlier risk acceptances are unchanged. The protection between hosts is an open RG04 design point ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract)).

## Initial trust boundary

Goal: the Ansible runtime must never depend on trust provisions that are only installed by that same runtime. Every step fails closed.

| Step | Name | Content | Source of trust | Failure behavior |
|---|---|---|---|---|
| TB-0 | Initial trust anchors | (a) Ubuntu installation medium, verified out-of-band by the operator; (b) APT archive keyring from the image; (c) system CA bundle from the image; (d) repository at an exact commit SHA or release approved by the owner (verification of release attestation on a trusted workstation); (e) hash-pinned lockfile in that commit; (f) pre-registered SSH host keys of targets (multi-node), created according to AV-01 ([Remote privilege management](#remote-privilege-management)) | Image + owner approval | Missing anchor → stop before any network action |
| TB-1 | Reliable system time | Plausibility check: lower bound = commit/release time of TB-0(d); upper bound = lower bound + configured maximum. Outside bounds → stop; correction only by operator via console/out-of-band. Status records the **time trust level**: `bounded` (plausible only) or `authenticated` (only after NTS from CAP-NET) | Bounds from TB-0 | Fail closed; no automatic time correction via unsecured source |
| TB-2 | Authenticated runtime acquisition | `python3-venv` exclusively from the APT archive (signature via TB-0(b)); Python packages via HTTPS with TB-0(c) and **without** `--trusted-host`/HTTP index; alternative: offline wheelhouse from an attested release. For `isolated` profiles the offline path (wheelhouse, local APT mirror with archive keyring) is mandatory | TB-0(b), TB-0(c) | No fallback to another source or plaintext |
| TB-3 | Integrity check | `--require-hashes` against lockfile TB-0(e); installation in temporary venv | TB-0(e) — independent of TLS | Hash mismatch → remove venv, stop |
| TB-4 | Runtime activation | Atomic switchover (rename/symlink) to the verified venv; runtime identity (version + lock hash) in status | TB-3 | No partially active runtime |
| TB-5 | Managed trust extension | Only via AF07 (sole truststore owner): every new CA, host key, NTS source or trust anchor is declared in config, appears in plan output, requires confirmation and is logged. CAP-NET (NTS/DoT) and CAP-IDT (PKI) extend here | Declared config + confirmation | Undeclared extension refused (REQ-SEC-012) |

Properties: TB-2 through TB-4 use only TB-0 anchors (REQ-SEC-011). No TLS bypass, no plaintext fallback, no TOFU. Mutations that require authenticated time (e.g. certificate issuance) remain blocked as long as the time trust level is `bounded`.

Residual limitation: `bounded` time does not protect against a small, malicious clock shift within the bounds (R-24).

### Central trust ownership (decision B-16)

- AF07 is the sole owner of the common managed trust contract and the managed system truststore (ADR-0012).
- AF02 uses independently verified initial trust anchors (TB-0) that exist before the Ansible runtime is acquired or activated. Initial trust never depends on the runtime being installed.
- Network, Identity & Trust and every other capability declare their trust requirements through the common trust contract. No capability overwrites the common truststore.
- Trust additions, rotation and revocation require explicit authorization and are traceable (REQ-SEC-012). There is no silent trust expansion, no TLS verification bypass, no plaintext fallback and no trust on first use.
- Application-specific isolated truststores are permitted only under an explicit policy.

### Trust lifecycle stages

| Stage | Steps | Owner | Trust source | Depends on AF07? |
|---|---|---|---|---|
| Initial trust anchors | TB-0 | AF02 (verification) | Installation medium verified out-of-band, APT archive keyring and system CA bundle **as shipped in the image**, owner-approved commit or release, hash-pinned lockfile, pre-registered host keys (AV-01) | **No** |
| Runtime acquisition and activation | TB-1 to TB-4 | AF02 | TB-0 anchors only (time bounds from TB-0(d), TB-0(b), TB-0(c), TB-0(e)) | **No** |
| Managed system truststore | TB-5 | AF07 | Declared, authorized trust configuration | Is AF07 |
| Subsequent trust expansion, rotation and revocation | TB-5 | AF07 | Declared configuration, plan output, explicit authorization, logging | Is AF07 |

AF07 depends on AF02 in the work package graph, so the initial runtime can never depend on AF07-managed trust.

**Lifecycle boundary.** The system CA bundle is an initial trust anchor (TB-0(c)) only in the state in which it is shipped in the image. Once AF07 is active, the same system truststore is the managed truststore owned by AF07. Two consequences:

1. Initial runtime acquisition (first bootstrap, and any re-acquisition from a fresh image) uses only the TB-0 anchors and must not rely on trust added through TB-5.
2. A later runtime update by AF02 on an already managed host reads the managed truststore (lifecycle relation, read-only). The trust it relies on is then the image anchors plus trust extensions that were declared, planned, confirmed and logged through AF07. AF02 never writes the truststore.

The hash check against the lockfile (TB-3) stays independent of TLS in both cases.

## Remote privilege management

**Privilege model.** The automation account runs Ansible with `become`. Ansible can thereby execute arbitrary code as root. An allowlist for sudo commands does not restrict that in practice. The account is therefore **classified as root-equivalent**. Control is exercised via access to this identity (who, from where, with which key, for how long), not via illusory restrictions on the host. P-03 and REQ-SEC-010 are aligned with this.

**Architecture conditions (must be fulfilled before the first automation run):**

| ID | Condition | Elaboration | Failure behavior |
|---|---|---|---|
| AV-01 | Trusted initial provisioning of **machine identity** | The SSH host key of a target is created on the host itself (first boot) and is recorded via a trusted channel (console, provisioning output of the platform, image build) in the `known_hosts` of the control node, before the first connection | Unknown or deviating host key → refuse; never TOFU |
| AV-02 | Trusted initial provisioning of **automation identity** | The automation account and the public keys of operators are installed via a trusted channel (image, cloud-init from a trusted source, console). Bootstrap never creates its own first access via an unauthenticated channel (no password login, no temporarily open account) | Missing identity → stop before any mutation |

| Measure | Elaboration |
|---|---|
| Account | One dedicated automation account per target, not shared with humans; no password; key per operator, preferably hardware-bound |
| SSH | `PermitRootLogin no`, public key only, `AllowUsers` restricted, no agent forwarding, `StrictHostKeyChecking yes` with AV-01 host keys |
| Privilege | `become` only in tasks that need it (limits the **blast radius of errors**, not the power of the account); sudo logging (I/O log or auditd) |
| Access duration | Keys revocable and periodically reviewed; revocation part of decommission (OL05) |
| Single-node | Local connection; no SSH daemon required for automation |
| Residual risk | R-23 (root-equivalent automation account) remains explicitly open |

## Public information handling and evidence separation

On "Use this template", GitHub copies all files. A marking such as `template-source only` does not prevent that. Therefore repository-specific information is **not** stored in the Git tree.

| Kind | Where | Example |
|---|---|---|
| Generic policy definitions and architecture decisions | Git tree | ADR-0004 as policy ("main ruleset with PR, linear history, no bypass") |
| Evidence keys | Git tree (the key only) | `EVD-G00` in ADR-0004 and in the requirements register |
| Actual IDs (repository, ruleset, Project, milestone, issue IDs) | GitHub itself; discovered via API or stable-key marker. Copies only in plans and evidence outside the tree | Ruleset IDs of this source |
| Execution evidence (readbacks, reports, CI runs, SHAs) | Gate PR of the template source (description/comments) and, if necessary, release assets of the template source; these are not copied by GitHub Templates | G00 report of assignment 01 |
| Instance configuration and secrets | Outside Git in the derived environment | — |

**Traceability:** each evidence key (`EVD-<gate>-<subject>`) refers to exactly one evidence source outside the tree. The mapping key → location is stored in the gate PR of the template source itself. `verify` ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract)) and the gate reports check that every key resolves (REQ-GOV-018). The evidence of assignment 01 (G00) is recorded as `EVD-G00` with the first documentation PR.

**Check:** the local validator (later CI via CR02) refuses repository locators, owner names, numeric GitHub IDs and evidence files in the reusable content (REQ-GOV-012). Generic planning content belongs in the tree; planning documents of one repository or one assignment do not.

**Planning content (decisions B-27 and B-28):**

| Inside the reusable Git tree: generic and normative | Outside the reusable Git tree: repository-specific and operational |
|---|---|
| Planning manifest | Executable materialization plans |
| Work package definitions | Assignment working documents |
| Contracts and schemas | Observed GitHub state |
| Stable evidence keys | Repository-specific identifiers and their mapping to stable keys |
| Execution and reconciliation policies | Execution reports and independent review packages |
| | Acceptance evidence of a repository |

Git is the only normative source for planning content. A materialization plan is derived from the merged manifest for one repository and Project. It never replaces or changes the manifest. Operational state in GitHub, such as status and assignees, is owned by the operator ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract)).

**Evidence management (decision B-28, Accepted):**

- Git is the normative source for generic principles, architecture, requirements, ADRs, policies, contracts, planning manifests, verification specifications and stable evidence keys.
- Execution evidence uses GitHub-native records: gate pull requests, CI records and release assets of the repository concerned. Every derived system has its own execution evidence and acceptance records.
- Evidence keys are resolved within the correct repository, release and gate context. Evidence integrity and provenance must be verifiable (for example checksums and attestations).
- Expiring CI artifacts are never the sole source of mandatory long-term evidence; long-term retention is addressed by EA06 (see the [acceptance policy](../docs/governance/acceptance-policy.md)).
- No confidential operational data in public issues, pull requests or release assets. Confidential evidence requires separately authorized secure storage.
- No additional evidence repository, external service or evidence management engine without authorization.

## Risk register

| ID | Risk | Likelihood | Impact | Measure | Status |
|---|---|---|---|---|---|
| R-01 | Tag creation `v*` not technically restricted | M | M | Policy ADR-0005 | **Acc** (01) |
| R-02 | 0 approvals | M | M | Independent review per gate | **Acc** (01) |
| R-03 | No required checks until CI exists | H | M | CR06 | **Acc** (01) |
| R-04 | Public forks cannot be blocked | H | L | No secrets for fork code | **Acc** (01) |
| R-05 | Publication irreversible | — | M | Public by Design, scanning | **Acc** (01) |
| R-06 | No Dependabot security PRs until CI | M | M | Reactivation criteria [Reactivation of Dependabot security updates](04-requirements-and-decisions.md#reactivation-of-dependabot-security-updates) | **Acc** (01) |
| R-07 | `require_extra_approval_for_unattributed_changes` | L | L | Accepted | **Acc** (01) |
| R-08 | Sensitive info in public issues | M | H | Content rule, templates, review | Open |
| R-09 | No VM capacity → structural dependency chain BLOCKED | M | H | B-07, early CR05 | Open |
| R-10 | Supply chain compromise | L | H | SHA pins, hash locks, alerts | Open |
| R-11 | Bootstrap trust circle → unsafe fallback | L | H | TB-0–TB-5 | Open |
| R-12 | Over-engineering / scope creep | H | M | P-27/P-28; capabilities only upon selection | Open |
| R-13 | Solo maintainer | H | M | Independent review per gate | Open |
| R-14 | Version drift Ubuntu/Ansible | M | M | ADR-0008/0009 | Open |
| R-15 | GitHub limits/features change | M | M | Read-only verification before materialization | Open |
| R-16 | Derived repos assume inherited security | H | H | REQ-INI-001, candidate test | Open |
| R-17 | Secret leak via logs/artifacts | L | H | Redaction, Gitleaks | Open |
| R-18 | Lockout on remote network mutation | M | H | REQ-NET-003 | Open |
| R-19 | `project` scope over all Projects | L | M | Project node ID binding in plan/apply | Open |
| R-20 | Planning automation grows into a PM engine | M | M | [GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract) boundaries | Open |
| R-21 | Template regarded as production-ready | M | H | Template status `uncertified` | Open |
| R-22 | Candidate template is accidentally used as real source | L | M | Clearly marked as disposable; no release; deletion after own consent | Open |
| R-23 | Automation account is root-equivalent | H | H | [Remote privilege management](#remote-privilege-management); key management, audit, revocation | Open |
| R-24 | `bounded` time does not protect against small drift | M | M | Authenticated time via NTS (CAP-NET); time-sensitive mutations blocked | Open |
| R-25 | Confusion between risk acceptance and requirement conformity | M | H | [Gate acceptance policy](../docs/governance/acceptance-policy.md#gate-acceptance-policy): separate registers | Open |
| R-26 | Review findings of the architecture review not fully traceable | — | — | All review findings mapped and processed during the architecture review | **Closed** (documentation finding) |
| R-27 | `execution_unknown` blocks for a long time (availability) | M | M | Independent check; authorized recovery; runbook | Open |
| R-28 | Validation matrix empty → no production selection at all eligible | H | M | Deliberate; matrix grows only via accepted gates | Open |

Risk acceptance (R-01–R-07) concerns residual risks. It is **no** evidence that a requirement has been met ([Gate acceptance policy](../docs/governance/acceptance-policy.md#gate-acceptance-policy)).
