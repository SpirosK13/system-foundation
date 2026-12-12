# Security and Privacy Architecture

| Attribute | Value |
|---|---|
| Work package | EA03 |
| Document version | 1.0.0 |
| Status | Architecture accepted at G01; acceptance of a publication at G02 is repository-specific, see [Acceptance status](README.md#acceptance-status) |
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

**Actors:** the owner authorizes; the operator runs the tool with a GitHub session; the independent reviewer assesses evidence. A second run, another tool or a manual change can act at the same time. External contributors have no role in planning execution. They can still supply input: in a public repository anyone can open an issue, so issue text is untrusted input. Further actors are a person, app or stolen session with write access; a previous executor that is still running after it lost its hold; the person who carries out an authorized recovery; and the separate test identity (OD-05).

**Assets:** approved manifest; executable plan; GitHub session; temporary private test repository and test Project; synthetic test data; development repository and its Project; evidence. Added for the threats PT-13 to PT-22: stable-key markers and their provenance; the coordination record of the accepted design direction OD-04; the test identity and its credentials; the operational credential; stored logins on the operator's workstation; authorization statements.

| Trust boundary | Data flow | Condition to cross |
|---|---|---|
| PB-1 Git to tool | Planning manifest | Operational use only of the merged manifest at an exact commit with its SHA-256 |
| PB-2 Plan to apply | Executable plan | Plan hash and all recorded identities match; exactly this plan is authorized |
| PB-3 Tool to GitHub | Session, reads and changes | Native identity of repository and Project equals the authorized identity |
| PB-4 Isolated test to operation | Result of phase 1 | Gives only eligibility to request authorization. Operation needs a fresh plan; test plans, identifiers and objects are not reused |
| PB-5 Execution to evidence | Readbacks, reports, checksums | Stored outside the reusable tree and outside the test environment, with the repository and gate it belongs to |
| PB-6 Issue content to tool | Title, body, stable-key marker, creator and editors | A stable key counts only when the provenance of the object is trusted and its identity is verified; a text marker alone is not sufficient (OD-11). Proposed: all content is treated as data, never as an instruction |
| PB-7 Coordination record to tool | State and owner of the hold on the repository and Project | The record names its run, plan, repository and Project ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract)); a conflict fails closed (REQ-GOV-016). Proposed: if anything is missing, unknown or different, this run does not hold the lock and stops; it never means that the lock is available. The record gives no authorization |
| PB-8 Operator environment to tool | Credential used by the tool | Isolated tests: a separate test authentication context, not a stored operational login (OD-05). Operational use: the login is separately authorized (OD-05) and not decided |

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
| PT-13 Unauthorized stable key injected by creating an issue | S, T, D | PB-6, PB-3 | A marker search alone is not sufficient (B-27); a conflict fails closed (REQ-GOV-016); a key on an object of an unauthorized actor is a conflict and the object is not automatically adopted (OD-11) | Compare the native account identity of the creator with the trusted accounts; report a conflict instead of reusing the object; search again directly before each create | Refusal shown locally and in isolation, with an issue from another account | An outsider can still block execution, repeatedly; a person must then act |
| PT-14 Unauthorized stable key injected by editing an issue | S, T | PB-6, PB-3 | As PT-13: an altered object counts the same as a created one (OD-11, REQ-GOV-016); the tool-managed fields are defined ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract)) | Check every editor and the actor of each change to a tool-managed field, not only the creator; incomplete history or an unknown editor is a conflict | Refusal shown locally, also with truncated history, and in isolation for an issue created by a trusted account | A stolen trusted session passes this check (R-17); the platform can drop old edit history |
| PT-15 Coordination record manipulated without authorization | S, T, D | PB-7 | Conflicting runs are refused and a conflict fails closed (REQ-GOV-016); no deletes (REQ-GOV-014); OD-04 is a design direction, not a mechanism | Every move names the exact expected position; forward moves only; content, chain and owner checked; unknown or missing means stop, without automatic repair | Forged, moved, rewritten and deleted records in simulation; moves by a third party in isolation | Detection, not prevention: anyone with write access can move the record, and a change past its last check can still complete |
| PT-16 Previous executor continues after loss of the lock | T, E | PB-7, PB-3 | The run stops before its next change when the lock is lost ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract), REQ-GOV-016); the design direction allows no automatic lock expiry (OD-04) | Check the hold directly before each change; no take-over without an authorized recovery. Option, not decided: a separate credential per execution that can be revoked on its own | A paused, sleeping or disconnected executor resumes after recovery and changes nothing, in simulation and between two hosts | A check followed by a change is not atomic. Revocation is not fencing, and its delay is not documented |
| PT-17 In-flight change completes during or after recovery | T, R | PB-3, PB-7 | Safe resumption without duplicates (REQ-GOV-016); an uncertain outcome is read back first (GATE-2); every remaining race is documented (OD-04) | **Unresolved.** GitHub documents no condition that ties a planning change to the hold. Waiting, repeated complete readback and a new plan reduce the chance; they do not exclude a late effect | Measure late effects in isolation. A finite test gives no proof; an independent review judges whether REQ-GOV-016 is met | A change already received by GitHub can still take effect after recovery. `apply` stays blocked while the required safety is not established |
| PT-18 Test identity reaches operational resources | E, T | PB-4, PB-8, PB-3 | Isolated environment and synthetic data only (GATE-3); identity binding (REQ-GOV-013, ADR-0016); no access for the test identity to change the development repository (OD-05) | Separate account without operational membership; refusal list of operational targets; account, repository and Project identity checked before the first change | Permission readback; refusal of a wrong target; comparison of the operational repository before and after the test | An account can still open issues in a public repository; a broad credential reaches every object of its own account |
| PT-19 Stale execution authorization reused | E, R | PB-2, PB-4 | Authorization of exactly one plan (GATE-1, GATE-3); resumption only through a new plan (GATE-2, REQ-GOV-016); maximum initial plan age (OD-11) | Bind authorization to plan hash, environment and native identities; refuse an expired, future-dated or already used plan and every clock anomaly; validate the current state as well | Refusal of an old, reused, changed or test plan, locally and in isolation | The tool cannot establish who gave an authorization or whether it was withdrawn; this stays procedural, as in PT-02 |
| PT-20 Conflicting recovery attempts | T, R, D | PB-7, PB-3 | The lock is released only after it is established that the run has stopped ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract), REQ-GOV-016); recovery is controlled and authorized by the owner (OD-04, design direction); a missing Status or Priority needs a separately authorized recovery action where operator ownership or the original authorized initialization boundary is uncertain (OD-11) | Recovery starts from the exact observed record, so that at most one attempt can begin; completion needs evidence about the old run | Two simultaneous recoveries, an interrupted recovery and a recovery while the old run is alive | A person can give wrong evidence under time pressure; recovery also inherits PT-17. Without proof, execution stays blocked (R-27) |
| PT-21 Sensitive metadata exposed through coordination or planning data | I | PB-5, PB-7 | The record names its Project ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract)), but a public record contains no confidential data (B-28, OD-04); repository-specific identifiers stay outside the tree (REQ-GOV-012) | Bind the Project without exposing a private identifier, also not as a digest that can be guessed back. **The method is not decided.** Fixed record fields without free text; scan before publication | Review of a real record in isolation; scan of all outgoing text | A public record cannot reliably be withdrawn; the times of planning activity stay visible (R-08) |
| PT-22 Unintended fallback to an everyday GitHub login | S, E | PB-8, PB-3 | Identity binding (REQ-GOV-013); isolated tests use a separate authentication context; operational authentication is separately authorized (OD-05) and not decided | In isolated tests: refuse a missing or empty credential; make stored logins unreachable for the process. In every run: compare the native account identity with the authorized account before the first change | Negative tests on every host with the selected GitHub CLI version: missing, empty and invalid test credential | Behavior can change with a GitHub CLI update; other processes of the same user may read the credential (R-17, R-19) |

An accepted safeguard is a rule, not a working control. The columns *to be built* and *still needed* are open until RG04 has been verified. Residual risks are described here, not accepted. The [risk register](#risk-register) and earlier risk acceptances are unchanged. The protection between hosts is an open RG04 design point ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract)).

**Supplementary threats PT-13 to PT-22.** They are identified by analysis; none is a demonstrated vulnerability. No control in these rows has been built. The OD numbers are owner decisions listed in [Requirements and decisions](04-requirements-and-decisions.md); a decision is not a working control and authorizes no execution. The controls to be built in these rows, and the parts marked *Proposed* in PB-6 and PB-7, are design proposals, not accepted decisions.

- OD-04 accepts GitHub-native coordination as a design direction only. No mechanism is technically accepted, so the statement in PT-07 remains valid.
- OD-05 requires a separate authentication context for isolated tests. It does not decide the login for operational use.
- PT-17 is an unresolved problem, not only a residual risk. Stopping or revoking the previous executor does not recall a change that GitHub has already received. Accepting a residual risk does not replace the requirement: while REQ-GOV-016 is not shown to be met, operational `apply` stays blocked.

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
