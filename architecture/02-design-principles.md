# Design Principles and Engineering Standards

| Attribute | Value |
|---|---|
| Work package | EA02 |
| Document version | 1.0.0 |
| Status | Architecture accepted at G01; acceptance of a publication at G02 is repository-specific, see [Acceptance status](README.md#acceptance-status) |
| Purpose | Register of design principles P-01 to P-53, portability criteria PC-01 to PC-05 and engineering standards |

The machine-readable source is [`registers/principles.json`](registers/principles.json). Principle identifiers are stable; they are never renumbered or consolidated without a separate owner decision (B-05 is open).

Status: principles marked Accepted were decided by the owner; P-51 to P-53 were added by decision B-02. All other principles are part of the architecture accepted at G01 and carry status Proposed until G02 acceptance of this register.

- Source: 50 principles from assignment 02, retained 1:1 with stable IDs (traceability). Consolidation of overlap is **only proposed** (field `consolidation` in the register), not carried out. Three principles established by the owner that are not among the 50 have been added as P-51–P-53 (decision B-02). Other owner principles have been mapped.

## Design principles

### D1 Security

| ID | Principle | Status | Statement | Applies to | Requirement | Evidence |
|---|---|---|---|---|---|---|
| P-01 | Security by Design | Proposed | Security is a design input, not an afterthought | All | Threat model per epic/capability before G01-equivalent | Threat model document + review |
| P-02 | Zero Trust | Proposed | No implicit trust based on network location | All | Every remote interaction authenticated and authorized | Negative tests (unknown host/identity) |
| P-03 | Least Privilege | Proposed | Minimal privileges where technically enforceable; actors that are root-equivalent in practice are explicitly classified as such | All | Workflow `permissions:` per job; minimal account and network privileges; root-equivalent automation identity controlled via access to that identity ([Remote privilege management](03-security-and-privacy.md#remote-privilege-management)), not via illusory restrictions | Lint rule, settings readback, privilege classification per actor |
| P-04 | Defense in Depth | Proposed | Multiple independent layers of protection | All | No security that relies on a single control | Threat model checklist |
| P-05 | Fail Closed | Proposed | Unknown/error = deny | All | Readiness `unknown/stale/failed/reboot_required/unreachable` blocks mutation | Negative readiness tests |
| P-06 | Secure Defaults | Proposed | Secure default values without configuration | All | Opt-in for every relaxation, with ADR | Schema defaults review |
| P-07 | Supply-chain Security | Proposed | Provenance and integrity of everything that is executed | All | SHA pins, hash locks, digests, SBOM | CI checks + SBOM artifact |
| P-08 | No Security by Obscurity | Proposed | Security does not depend on secrecy of the design | All | Design is public; only secrets are secret | Public repo + secret scanning |

### D2 Privacy & publication

| ID | Principle | Status | Statement | Applies to | Requirement | Evidence |
|---|---|---|---|---|---|---|
| P-09 | Privacy by Design | Proposed | Protection of personal data from the design stage | All | Privacy impact in threat model | Review |
| P-10 | Data Minimization | Proposed | Only strictly necessary data | All | Logs/status contain no personal data; query logs off | Redaction tests |
| P-11 | Secrets Isolation | Proposed | Secrets never in Git, vars, logs, artifacts | All | Secrets exclusively via provider interface | Gitleaks + push protection + log scan |
| P-12 | Public by Design | Accepted | Everything in the repo is fit for publication | All | No internal hostnames/IPs/inventory/personal data in GitHub | CI pattern scan + review |

### D3 Structure

| ID | Principle | Status | Statement | Applies to | Requirement | Evidence |
|---|---|---|---|---|---|---|
| P-13 | Separation of Concerns | Proposed | Each component has one area of concern | All | Directory/role boundaries according to [Repository structure](01-scope-and-context.md#repository-structure) | Structure review |
| P-14 | Single Responsibility | Proposed | One reason to change per unit | Core/Cap | Role = one capability aspect | ansible-lint + review |
| P-15 | Single Source of Truth | Proposed | Each data item has one authoritative source | All | No duplicated config/metadata (incl. Project fields vs native) | Ownership register |
| P-16 | Modularity | Proposed | Independently selectable modules | Core/Cap | Capability on/off without core change | Selection test TC05 |
| P-17 | Ownership | Proposed | One owner per resource | All | `architecture/registers/ownership.json` covers every managed resource | Schema + conflict test |
| P-18 | Contract-driven | Proposed | Interaction via explicit, versioned contracts | All | JSON Schema per contract; unknown keys rejected | Contract tests |
| P-19 | Loose Coupling | Proposed | Minimal knowledge between modules | All | Modules communicate only via contract | Dependency review |
| P-20 | High Cohesion | Proposed | Related responsibilities kept together | All | ditto | ditto |

### D4 Engineering & automation

| ID | Principle | Status | Statement | Applies to | Requirement | Evidence |
|---|---|---|---|---|---|---|
| P-21 | Infrastructure as Code | Proposed | Infrastructure entirely in version-controlled code | Core/Cap | No manual host changes outside runbook | Drift detection |
| P-22 | Configuration as Code | Proposed | Configuration version-controlled and validated | All | Config via schema-validated YAML | Schema tests |
| P-23 | Declarative | Proposed | Describe desired state, not steps | Core/Cap | Ansible modules over `command/shell` | ansible-lint rules |
| P-24 | Idempotence | Proposed | Repeated run without side effect | Core/Cap | Second run: `changed=0` | VM idempotence test |
| P-25 | Reproducibility | Proposed | Same input → same result | All | Pinned versions, lockfiles, digests | Rebuild comparison |
| P-26 | Dependency Minimization | Proposed | No dependency without demonstrable necessity | All | Every dependency with ADR or standard list | Dependency inventory |
| P-27 | Simplicity (by Design) | Accepted | Simplest solution that covers the requirements | All | Review question "can this be simpler?" mandatory | PR checklist |
| P-28 | No Unnecessary Abstraction | Accepted | No layer without a current consumer | All | No empty directories/wrappers; abstraction only at ≥2 real consumers | Structure review |

### D5 Quality

| ID | Principle | Status | Statement | Applies to | Requirement | Evidence |
|---|---|---|---|---|---|---|
| P-29 | Testability | Proposed | All behavior testable | All | Every requirement has a verification method | Traceability matrix |
| P-30 | Observability | Proposed | State readable without intervention | All | Structured status/logs per run and node | Status schema test |
| P-31 | Recoverability | Proposed | Recovery designed and tested | All | Backup/rollback only where tested | Restore test |
| P-32 | Traceability | Proposed | Principle → requirement → ADR → WP → test → evidence | All | Stable IDs in all artifacts | Matrix [Traceability matrix](04-requirements-and-decisions.md#traceability-matrix) |
| P-33 | Controlled Compatibility | Proposed | Compatibility explicit and versioned | All | SemVer + support matrix; no universal claims | Compat tests |
| P-34 | Maintainability | Proposed | Understandable and maintainable | All | Docs with every module; lint clean | CI + review |

### D6 Agnosticism

| ID | Principle | Status | Statement | Applies to | Requirement | Evidence |
|---|---|---|---|---|---|---|
| P-35 | Product Agnostic | Proposed | No product-/application-specific assumptions | Core/Cap | No product names in reusable code | CI pattern scan |
| P-36 | Repository Agnostic | Proposed | Works in every derived repo | Core | No repo locators/IDs in code | CI pattern scan (REQ-ARC-008) |
| P-37 | Environment Agnostic | Proposed | No environment assumptions | Core/Cap | Environment via profile/inventory | Profile test |
| P-38 | No Hardcoded Identities | Proposed | No fixed names, hosts, accounts, IDs | All | Identities via vars/contract | CI pattern scan |
| P-39 | Vendor Neutrality | Proposed | No unnecessary vendor lock-in | All | Provider behind contract; one tested implementation | Capability catalog |
| P-40 | Portable Configuration | Proposed | Config independent of platform/location | All | Config schema without host paths/IPs | Schema review |

### D7 Distribution & topology

| ID | Principle | Status | Statement | Applies to | Requirement | Evidence |
|---|---|---|---|---|---|---|
| P-41 | Location Independence | Proposed | Service not bound to a specific host | Core/Cap | Placement via inventory | Relocation test A→B |
| P-42 | Topology Independence | Proposed | Works single- and multi-node | Core/Cap | Same roles in both profiles | Single + ≥2 VM test |
| P-43 | Service Independence | Proposed | Services independently relocatable | Core/Cap | One service per endpoint contract | Relocation test |
| P-44 | Horizontal Scaling (readiness) | Proposed | Design does not preclude scaling out | Cap | No singleton assumption without ADR | Review (T4) |
| P-45 | Vertical Scaling (readiness) | Proposed | Resources adjustable without redesign | Cap | Resource limits as parameters | Review |
| P-46 | Service Discovery (endpoint indirection) | Proposed | Clients via logical endpoint (T3) | Core/Cap | No host address in client config | Relocation test |
| P-47 | Failure Isolation | Proposed | Failure stays confined to the unit | All | Per-node status, partial failure reported | Partial-failure test |
| P-48 | Distributed Trust | Proposed | No shared identity between nodes | Cap | Unique host/service identity | IT tests |
| P-49 | State Portability | Proposed | State explicitly external or local, relocatable | Cap | State location in workload contract | DS/RR migration test |
| P-50 | HA Readiness | Proposed | HA possible later, not claimed | Cap | No HA claim without test | Review (T4) |

### D8 Additional principles

| ID | Principle | Status | Statement | Applies to | Requirement | Evidence |
|---|---|---|---|---|---|---|
| P-51 | Ansible-first | Accepted | Infrastructure is configured, provisioned and managed over its lifecycle through declarative Ansible automation. Ansible-first is not Ansible-only: minimal trusted initialization that must run before the trusted Ansible runtime exists, and GitHub metadata automation (B-27), use their own standard tools | Core/Cap: infrastructure configuration, provisioning and lifecycle automation. Not applicable to trusted initialization before the Ansible runtime is verified and activated (TB-0 to TB-4), nor to GitHub-specific automation (ADR-0016, ADR-0030) | Infrastructure via standard Ansible constructs; Bash only as thin trusted initialization; no custom engine; no dependency on existing Bash bootstrap framework | ansible-lint; Bash line budget per entrypoint; review |
| P-52 | Single- and multi-node support | Accepted | Core infrastructure functions and capabilities are designed to work on a single node and across multiple nodes with the same reusable roles; topology is a declared property, and multi-node operation uses authenticated remote execution. Support is a design obligation and is claimed as validated only after actual VM-based tests in the topology concerned | Core/Cap: every core infrastructure function, and every capability within its declared supported topology | Every core function and every `validated` capability tested in both profiles | VM test matrix |
| P-53 | Service portability | Accepted | A portable service or workload can be relocated between nodes in a controlled way: clients use logical endpoints, placement is declared, the new location is ready and its health verified before cutover, and recovery to the earlier location remains possible. Stateful relocation also preserves the applicable data consistency and recovery requirements | Core/Cap: services and workloads declared as portable, stateless and stateful. Does not require a migration engine, a discovery engine or high availability | Controlled relocation with plan, readiness, cutover, recovery | Relocation test |

## Portability criteria

Testable criteria; no universal implementation is claimed.

| ID | Criterion | Test |
|---|---|---|
| PC-01 | Language portability | Contracts language-neutral (JSON Schema/OpenAPI) |
| PC-02 | Compute portability | Workload contract independent of native/container |
| PC-03 | Infrastructure portability | No cloud-/hypervisor-specific assumption in core |
| PC-04 | Data portability | Export/import format documented per datastore |
| PC-05 | Provider portability | Provider behind capability contract, replaceable per ADR |

## Engineering standards

| ID | Standard | Content |
|---|---|---|
| ES-01 | Branching & merge | Only PR to `main`; squash; title = Conventional Commits style (`type(scope): …`); `Refs #n`, never closing keywords (T14) |
| ES-02 | Definition of Ready | Stable key, goal, scope/non-scope, requirement IDs, dependencies resolved or planned, acceptance criteria, test approach, risks, authorization present |
| ES-03 | Definition of Done | Acceptance criteria demonstrable; CI green on exact SHA; docs/ADR updated; traceability updated; review done; evidence linked; owner acceptance; **only then** close. Until the applicable CI pipeline is accepted, the CI condition is met only through the CI transition policy of the acceptance policy; CI is reported as not yet available. |
| ES-04 | ADR format | MADR variant: context, decision, alternatives, consequences, status (Proposed/Accepted/Superseded/Rejected), date, owner; numbered `NNNN-titel.md`, never renumber |
| ES-05 | Secure SDLC | Threat model → requirements → design → implementation → negative tests → review → acceptance; security checklist in PR template |
| ES-06 | Testing | Proportional TDD: tests first for contracts, schemas and security controls; Bats for Bash; VM integration for OS behavior; idempotence mandatory |
| ES-07 | Ansible | FQCN modules; `ansible-lint` production profile (to be verified); no `shell/command` without `changed_when` and justification; handlers for restarts; no `ignore_errors` without ADR; variables prefixed per role |
| ES-08 | Bash | `set -euo pipefail`; ShellCheck + shfmt; no network download-and-execute; at most thin entrypoint logic (≈ init, preflight, delegate to Ansible) |
| ES-09 | YAML/JSON | yamllint; JSON Schema draft 2020-12; unknown and duplicate keys rejected |
| ES-10 | GitHub Actions | Full SHA pins (enforced); `permissions:` minimal per job; no `pull_request_target` with checkout of PR code; no secrets in fork runs; `persist-credentials: false` |
| ES-11 | Version control | SemVer for template ([Template versioning and release](04-requirements-and-decisions.md#template-versioning-and-release)); Keep a Changelog |
| ES-12 | Documentation | English in repo (decision B-21); every module has a README with purpose, contract, limitations; no claims without evidence |
| ES-13 | Evidence | Evidence = exact SHA + CI run URL + artifact checksum; PASS only with evidence; FAIL/BLOCKED/DEFERRED/UNVERIFIED explicit. Until CI is accepted: exact content SHA, reproducible local validation output and independent review record instead of a CI run URL (CI transition policy). |
| ES-14 | Policy as code | Policy rules (name agnosticism, forbidden patterns, workflow permissions) as machine-checkable rules in `policy/` |
| ES-15 | GitOps principles | Git is the desired state; change via PR; no permanent reconciler required; drift is detected and corrected via an approved run |
| ES-16 | GitHub metadata | GitHub metadata exclusively via the gh CLI with separate plan, apply and verify ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract)). Reusable automation in the repository tree: only in `scripts/github/` (TC04). The external RG04 tool for the development repository stays outside the tree and meets the same contract (GATE-2). |

ES-03 refers to the [gate acceptance policy](../docs/governance/acceptance-policy.md) for acceptance.
