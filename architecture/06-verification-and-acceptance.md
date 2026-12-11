# Verification and Acceptance Architecture

| Attribute | Value |
|---|---|
| Work package | EA06 |
| Document version | 1.0.0 |
| Status | Architecture accepted at G01; this publication is pending G02 acceptance |
| Purpose | Verification specifications, test strategy, gates, requirement-to-gate binding, work package baseline and remaining implementation conditions |

## Verification specifications

Every requirement has exactly one verification specification, identified by its verification ID (`VT-<DOMAIN>-<NNN>`), with a method and a verification statement. The complete list is in the [traceability matrix](04-requirements-and-decisions.md#traceability-matrix) and in [`registers/requirements.json`](registers/requirements.json). Acceptance rules, Definition of Ready and Definition of Done are in the [acceptance policy](../docs/governance/acceptance-policy.md).

Architecture verification (graph, schema, selection and binding checks on these registers) is distinct from technical implementation verification (tests on virtual machines and in CI). Architecture verification does not prove technical behavior. Until CI is accepted, the [CI transition policy](../docs/governance/acceptance-policy.md#ci-transition-policy) applies; CI is reported as not yet available.

## Test layers

| Layer | What | Where | Gate |
|---|---|---|---|
| T0 Static | ShellCheck, shfmt, yamllint, ansible-lint, markdownlint, JSON Schema | CI | Every PR |
| T1 Policy | Permissions, SHA pins, forbidden patterns, name agnosticism, ownership, graph and manifest consistency, evidence separation | CI | Every PR |
| T2 Unit/contract | Bats, schema fixtures, contract tests, selection examples X/N | CI | Every PR |
| T3 Security | Gitleaks, dependency scanning, CodeQL, SBOM | CI | PR/release |
| T4 VM integration | Single + ≥2 nodes; idempotency **with independent snapshot**, reboot, partial failure, locking, drift, host identity, trust boundary, relocation | VM infra | WP, G06 |
| T5 Acceptance | Requirements-VT-evidence matrix | Report | Every gate |
| T6 Template | Candidate template, assignment 14 test mode | TC05 | G-TC06 |

## Rules

- Negative test mandatory for every security control.
- Fixtures synthetic.
- Evidence = exact SHA + run URL + artifact checksum, stored outside the Git tree ([Public information handling and evidence separation](03-security-and-privacy.md#public-information-handling-and-evidence-separation)).
- Containers only T0–T3; OS behavior only T4.

## Gate register

| Gate | Meaning | Assignment |
|---|---|---|
| G00 | Repository security & governance | 01 — **GO [A]** |
| G01 | Design approval | 02 phase A |
| G02 | Architecture, requirements and ADRs accepted in Git (M01) | 02 phase B |
| G03 | Planning manifest accepted **and** materialized from it, verified | 02 phase B |
| G04 | Publication acceptance assignment 02 (M01 + M02) | 02 phase D |
| G05 | Work package authorization core (per WP) | 03 |
| G06 | Core acceptance (FA01) | 03 |
| G-<CAP> | Capability acceptance; AG-01 for DAT+RES | 04–12 |
| G-TC05 | Candidate template test | 13 |
| G-TC06 | Certification and template flag official source | 13 |
| G-INIT-A…D | Per instance | 14 |

## Gate requirements (machine-checked for closure)

| Gate | Required work packages | Count |
|---|---|---|
| G02 | EA01, EA02, EA03, EA04, EA05, EA06 | 6 |
| G03 | EA01, EA02, EA03, EA04, EA05, EA06, RG01, RG04 | 8 |
| G04 | EA01, EA02, EA03, EA04, EA05, EA06, RG01, RG02, RG03, RG04 | 10 |
| G06 | AF01, AF02, AF03, AF04, AF05, AF06, AF07, AF08, AF09, AF10, BF01, BF02, BF03, BF04, CR01, CR02, CR03, CR04, CR05, CR06, DF01, DF02, DF03, DF04, EA01, EA02, EA03, EA04, EA05, EA06, FA01, RG01, RG02, RG03, RG04 | 35 |

"Closed" means that every dependency of a required WP is itself also required. There is therefore no gate that depends on work that only falls later in the planning.

## Binding of requirements to gates

Each requirement has one **latest acceptance gate**: the gate at which it must demonstrably be PASS at the latest. Rules (machine-checked):

1. The latest gate is not before the gate of any contributing work package. There is therefore no gate that needs evidence that is only produced later.
2. The responsible work package is one of the contributing WPs and determines the responsible capability.
3. Core WP relations never run from a later to an earlier gate.
4. Requirements of template certification and instances never have a core gate (G00–G06).

| Gate | Work packages accepted at this gate | Requirements with this latest gate |
|---|---|---|
| G00 | OPD01 | 1 |
| G01 | — | 0 |
| G02 | EA01, EA02, EA03, EA04, EA05, EA06 | 16 |
| G03 | RG01, RG04 | 10 |
| G04 | RG02, RG03 | 4 |
| G06 | 25 work packages (CR01 … FA01) | 51 |
| G-NET | 13 work packages (NF01 … NF13) | 6 |
| G-IDT | IT01, IT02, IT03, IT04, IT05 | 3 |
| G-SYS | SS01, SS02, SS03, SS04, SS05, SS06 | 3 |
| G-CMP | CO01, CO02, CO03, CO04, CO05, CO06 | 2 |
| G-DAT | DS01, DS02, DS03, DS04, DS05, DS06 | 1 |
| G-OBS | OB01, OB02, OB03, OB04, OB05, OB06 | 2 |
| G-RES | RR01, RR02, RR03, RR04, RR05, RR06 | 1 |
| G-APP | AE01, AE02, AE03, AE04, AE05, AE06 | 1 |
| G-OPS | OL01, OL02, OL03, OL04, OL05, OL06 | 1 |
| G-AG01 | — | 1 |
| G-TC05 | TC01, TC02, TC03, TC04, TC05 | 5 |
| G-TC06 | TC06 | 2 |
| G-INIT | INIT-A, INIT-B, INIT-C, INIT-D | 3 |

## Milestones

| Milestone | Name | Leaves | Exit |
|---|---|---|---|
| M01 | Architecture | EA01, EA02, EA03, EA04, EA05, EA06 | G02 |
| M02 | Governance | RG01, RG02, RG03, RG04 | G04 (G03 intermediate) |
| M03 | Pipeline | CR01, CR02, CR03, CR04, CR05, CR06 | Milestone review |
| M04 | Automation | AF01, AF02, AF03, AF04, AF05, AF06, AF07, AF08, AF09, AF10 | Milestone review |
| M05 | Bootstrap | BF01, BF02, BF03, BF04 | Milestone review |
| M06 | Deploy | DF01, DF02, DF03, DF04 | Milestone review |
| M07 | Core acceptance | FA01 | G06 |

Capability milestones (`M-NET` … `M-OPS`) and `M-TC` are only created upon selection or after G06. No calendar dates [B-19].

## Work package baseline

The machine-readable source is [`registers/work-packages.json`](registers/work-packages.json). The normative planning manifest ([`planning-manifest.json`](../template/planning/planning-manifest.json)) and its materialization in GitHub belong to RG04 (G03).

Six Epic parents and FA01 without parent [B-03]. The Requirements column is derived from the register ([Requirements register](04-requirements-and-decisions.md#requirements-register)): a WP shows every requirement that refers to it.

### Epic EA — Engineering Architecture (M01)

| Key | Title | Area | Work type | Requirements | Depends on |
|---|---|---|---|---|---|
| EA01 | Scope, context, capability catalogue and C4 views | Architecture | Architecture | REQ-ARC-001, REQ-ARC-003 | — |
| EA02 | Principles register (P-01–P-53, PC-01–05) | Architecture | Architecture | REQ-ARC-002, REQ-ARC-006 | EA01 |
| EA03 | Security and privacy architecture, threat model incl. template supply chain | Architecture | Architecture | REQ-SEC-001, REQ-PRV-001 | EA01, EA02 |
| EA04 | Requirements register and ADRs | Architecture | ADR | REQ-GOV-009, REQ-GOV-010, REQ-ARC-007, REQ-OPS-001 | EA02, EA03 |
| EA05 | Contracts, schemas, ownership register, early capability manifest, dependency model | Architecture | Architecture | REQ-ARC-003, REQ-ARC-004, REQ-ARC-005, REQ-ARC-010, REQ-ARC-011, REQ-ARC-012, REQ-ARC-013, REQ-ARC-014, REQ-CTR-001, REQ-CTR-002 | EA04 |
| EA06 | Test and acceptance strategy, gate acceptance policy, DoR/DoD, evidence model | Architecture | Test | REQ-GOV-011, REQ-GOV-012, REQ-GOV-018, REQ-TST-001 | EA04, EA05 |

### Epic RG — Repository Governance (M02)

| Key | Title | Area | Work type | Requirements | Depends on |
|---|---|---|---|---|---|
| RG01 | Repository structure and README | Governance | Documentation | REQ-GOV-012, REQ-ARC-009 | EA01 |
| RG02 | LICENSE (Apache-2.0) and SECURITY.md | Governance | Governance | REQ-GOV-004, REQ-GOV-005 | — |
| RG03 | Review and contribution process: CONTRIBUTING, PR/issue templates, DoR/DoD | Governance | Governance | REQ-GOV-006, REQ-GOV-008 | RG01, EA06 |
| RG04 | Normative planning manifest and settings baseline in template/ | Governance | Governance | REQ-GOV-001, REQ-GOV-009, REQ-GOV-013, REQ-GOV-014, REQ-GOV-015, REQ-GOV-016, REQ-GOV-017, REQ-ARC-012, REQ-TPL-002 | EA04, EA05, RG01 |

### Epic CR — CI & Release (M03)

| Key | Title | Area | Work type | Requirements | Depends on |
|---|---|---|---|---|---|
| CR01 | CI foundation: workflow structure, permissions, fork safety | CI/Release | Implementation | REQ-SEC-003, REQ-SEC-004, REQ-SEC-005 | RG01, RG03 |
| CR02 | Lint, schema, graph and name-agnosticism jobs | CI/Release | Implementation | REQ-GOV-007, REQ-ARC-004, REQ-ARC-008, REQ-SEC-006, REQ-CI-001 | CR01, EA05, RG04 |
| CR03 | Supply chain: Gitleaks, dependency scanning, CodeQL where applicable, SBOM | CI/Release | Implementation | REQ-GOV-007, REQ-SUP-002, REQ-SUP-004, REQ-SUP-005 | CR01 |
| CR04 | Release design and dry run (SemVer, changelog, license, attestation) | CI/Release | Implementation | REQ-GOV-003, REQ-SUP-003, REQ-REL-001, REQ-REL-003 | CR03, RG02 |
| CR05 | VM test infrastructure | CI/Release | Implementation | REQ-CI-003 | CR01 |
| CR06 | Gates on exact SHA, proposed required checks, re-enabling Dependabot security updates | CI/Release | Governance | REQ-SUP-006, REQ-CI-002 | CR02, CR03, CR05 |

### Epic AF — Automation Foundation (M04)

| Key | Title | Area | Work type | Requirements | Depends on |
|---|---|---|---|---|---|
| AF01 | Initialization: Ansible project layout and inventory model | Automation | Implementation | REQ-AUT-001 | RG01, EA05 |
| AF02 | Initial trust boundary: runtime acquisition, integrity and activation | Automation | Implementation | REQ-SEC-006, REQ-SEC-011, REQ-SUP-001, REQ-AUT-003 | AF01, CR02 |
| AF03 | CLI contract and config schemas (precedence, allowlist) | Automation | Implementation | REQ-SEC-009, REQ-AUT-004 | AF02, EA05 |
| AF04 | Profiles, host groups and remote privilege management | Automation | Implementation | REQ-SEC-010, REQ-AUT-005, REQ-SEC-013 | AF03 |
| AF05 | Host and shared-resource locking, resource ownership | Automation | Implementation | REQ-ARC-005, REQ-AUT-006, REQ-AUT-012, REQ-AUT-013 | AF03 |
| AF06 | Logs, status and health/readiness contract | Automation | Implementation | REQ-PRV-001, REQ-AUT-007, REQ-CTR-003, REQ-TST-002 | AF03 |
| AF07 | Secrets interface, host identity and managed trust extension | Automation | Implementation | REQ-SEC-007, REQ-SEC-008, REQ-SEC-010, REQ-SEC-012, REQ-BOOT-003 | AF02, AF03 |
| AF08 | Recovery: backup/rollback boundaries | Automation | Implementation | REQ-AUT-010 | AF05, AF06 |
| AF09 | Idempotence (incl. independent verification), validation, drift, plan output | Automation | Implementation | REQ-AUT-008, REQ-AUT-009, REQ-AUT-011 | AF04, AF05, AF06 |
| AF10 | Contract tests and core VM integration tests | Automation | Test | REQ-SEC-007, REQ-AUT-011, REQ-AUT-013, REQ-TST-001, REQ-TST-002 | AF07, AF08, AF09, CR05 |

### Epic BF — Bootstrap Foundation (M05)

| Key | Title | Area | Work type | Requirements | Depends on |
|---|---|---|---|---|---|
| BF01 | bootstrap.sh entrypoint (thin) | Bootstrap | Implementation | REQ-AUT-002 | AF03, AF07 |
| BF02 | Bootstrap profile, phases and time plausibility | Bootstrap | Implementation | REQ-AUT-006, REQ-SEC-013, REQ-BOOT-001, REQ-BOOT-003 | BF01, AF04, AF05 |
| BF03 | Readiness, reboot detection, status invalidation | Bootstrap | Implementation | REQ-SEC-002, REQ-BOOT-002 | BF02, AF06, AF08 |
| BF04 | Synthetic bootstrap example and VM evidence | Bootstrap | Test | REQ-AUT-005 | BF03, AF10 |

### Epic DF — Deploy Foundation (M06)

| Key | Title | Area | Work type | Requirements | Depends on |
|---|---|---|---|---|---|
| DF01 | deploy.sh entrypoint (thin) | Deploy | Implementation | REQ-AUT-002 | AF03, AF05 |
| DF02 | Readiness gate for all nodes and services | Deploy | Implementation | REQ-SEC-002, REQ-DEP-001 | DF01, BF03 |
| DF03 | Lifecycle: plan, confirmation, execution, health, recovery, relocation | Deploy | Implementation | REQ-DEP-002 | DF02, AF08 |
| DF04 | Synthetic deploy example incl. A→B relocation and VM evidence | Deploy | Test | REQ-AUT-005, REQ-DEP-002 | DF03, BF04, AF10 |

### Standalone leaf (M07)

| Key | Title | Area | Work type | Requirements | Depends on |
|---|---|---|---|---|---|
| FA01 | Integrated core acceptance (G06) | Acceptance | Acceptance | REQ-TST-003 | BF04, DF04, CR06, CR04 |

Capability Epics are not materialized before selection.

## Core — native "blocked by" relations (leaf level)

```mermaid
flowchart LR
  EA01 --> EA02
  EA01 --> EA03
  EA02 --> EA03
  EA02 --> EA04
  EA03 --> EA04
  EA04 --> EA05
  EA04 --> EA06
  EA05 --> EA06
  EA01 --> RG01
  RG01 --> RG03
  EA06 --> RG03
  EA04 --> RG04
  EA05 --> RG04
  RG01 --> RG04
  RG01 --> CR01
  RG03 --> CR01
  CR01 --> CR02
  EA05 --> CR02
  RG04 --> CR02
  CR01 --> CR03
  CR03 --> CR04
  RG02 --> CR04
  CR01 --> CR05
  CR02 --> CR06
  CR03 --> CR06
  CR05 --> CR06
  RG01 --> AF01
  EA05 --> AF01
  AF01 --> AF02
  CR02 --> AF02
  AF02 --> AF03
  EA05 --> AF03
  AF03 --> AF04
  AF03 --> AF05
  AF03 --> AF06
  AF02 --> AF07
  AF03 --> AF07
  AF05 --> AF08
  AF06 --> AF08
  AF04 --> AF09
  AF05 --> AF09
  AF06 --> AF09
  AF07 --> AF10
  AF08 --> AF10
  AF09 --> AF10
  CR05 --> AF10
  AF03 --> BF01
  AF07 --> BF01
  BF01 --> BF02
  AF04 --> BF02
  AF05 --> BF02
  BF02 --> BF03
  AF06 --> BF03
  AF08 --> BF03
  BF03 --> BF04
  AF10 --> BF04
  AF03 --> DF01
  AF05 --> DF01
  DF01 --> DF02
  BF03 --> DF02
  DF02 --> DF03
  AF08 --> DF03
  DF03 --> DF04
  BF04 --> DF04
  AF10 --> DF04
  BF04 --> FA01
  DF04 --> FA01
  CR06 --> FA01
  CR04 --> FA01
```

Properties: **35 nodes, 69 dependencies**, acyclic. Roots: EA01, RG02. Only sink: FA01. FA01 has **34 of 34** other work packages as (transitive) predecessors. Topological order: EA01, EA02, EA03, EA04, EA05, EA06, RG01, AF01, RG02, RG03, CR01, CR03, CR04, CR05, RG04, CR02, AF02, AF03, AF04, AF05, AF06, AF07, AF08, AF09, AF10, BF01, BF02, BF03, BF04, CR06, DF01, DF02, DF03, DF04, FA01.

** Terminology:** without substantiated execution durations, the term used is the **structural dependency chain**: the longest chain of dependencies in number of steps. No Critical Path Method analysis has been performed; that requires a time model that is missing. The structural chain runs via EA01 → … → EA05 → AF01/AF03 → … → AF10 → BF04 → DF04 → FA01, with CR05 (VM infrastructure, B-07) as an external precondition.

## Epic level (derived, not created as a native relation)

Epic dependencies are **not** created as separate native relations (no duplication). They follow from the leaf relations: Epic X depends on Epic Y if a leaf in X depends on a leaf in Y.

| From (predecessor) | To (dependent) | Through leaf dependencies |
|---|---|---|
| AF | BF | AF03→BF01, AF07→BF01, AF04→BF02, AF05→BF02, AF06→BF03, AF08→BF03, AF10→BF04 |
| AF | DF | AF03→DF01, AF05→DF01, AF08→DF03, AF10→DF04 |
| BF | DF | BF03→DF02, BF04→DF04 |
| BF | FA01 | BF04→FA01 |
| CR | AF | CR02→AF02, CR05→AF10 |
| CR | FA01 | CR06→FA01, CR04→FA01 |
| DF | FA01 | DF04→FA01 |
| EA | AF | EA05→AF01, EA05→AF03 |
| EA | CR | EA05→CR02 |
| EA | RG | EA01→RG01, EA06→RG03, EA04→RG04, EA05→RG04 |
| RG | AF | RG01→AF01 |
| RG | CR | RG01→CR01, RG03→CR01, RG04→CR02, RG02→CR04 |

## Acceptance criteria per work package

General for each WP: DoD (ES-03) and gate acceptance policy ([Gate acceptance policy](../docs/governance/acceptance-policy.md#gate-acceptance-policy)). Specific (changes):

| Key | Specific acceptance criteria |
|---|---|
| EA01 | C4 views; six layers; capability catalog with status `designed`; non-scope explicit |
| EA02 | P-01–P-53 + PC-01–05 complete; consolidation proposals marked, not executed |
| EA03 | STRIDE per asset/trust boundary incl. template supply chain, initial trust boundary and planning |
| EA04 | `architecture/registers/requirements.json` schema-valid; each REQ with source, principle, VT-ID; ADRs with status and typed relations; ADR graph acyclic |
| EA05 | Contract schemas, ownership schema, `template/manifest.json` with dependency types, profile model, selection rules and validation matrix schema; all examples ([Positive and negative examples](05-contracts-and-capabilities.md#positive-and-negative-examples)) succeed with the expected outcome |
| EA06 | Test strategy, gate acceptance policy ([Gate acceptance policy](../docs/governance/acceptance-policy.md#gate-acceptance-policy)), DoR/DoD, evidence model with separation in accordance with [Public information handling and evidence separation](03-security-and-privacy.md#public-information-handling-and-evidence-separation) |
| RG01 | Structure without empty directories; README with status pre-1.0, `uncertified` |
| RG02 | `LICENSE` = unmodified Apache-2.0; `SECURITY.md` with private vulnerability reporting; both in one separate pull request (B-04); `GET /license` = apache-2.0 |
| RG03 | PR template with DoR/DoD, security, evidence, name agnosticism; `Refs #` line |
| RG04 | Planning contract [GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract) (fingerprints, stale plans, resumption, field ownership) recorded; the five concurrency and recovery tests of [GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract) specified as acceptance tests; normative planning manifest (6 Epics, 35 leaves, all relations, stable keys, no instance IDs) schema-valid and machine-equal to [Work package baseline](#work-package-baseline)/[Core — native "blocked by" relations (leaf level)](#core--native-blocked-by-relations-leaf-level); accepted via PR **before** materialization; settings baseline in `template/` (required artifact; format not decided) equal to ADR-0004 |
| CR01 | SHA pins, minimal permissions, no `pull_request_target` with PR checkout; negative fixture fails |
| CR02 | All lint jobs plus manifest, graph and evidence separation check; negative fixtures fail |
| CR03 | Gitleaks detects synthetic secret fixture; SBOM; CodeQL where applicable |
| CR04 | Release dry run with changelog, LICENSE presence, SBOM, checksums, attestation plan; no publication; release/support/upgrade policy ([Template versioning and release](04-requirements-and-decisions.md#template-versioning-and-release)) published |
| CR05 | ≥2 isolated Ubuntu VMs reproducible; otherwise BLOCKED |
| CR06 | Gates at exact SHA; check names for ruleset; criteria for reactivation of Dependabot security updates demonstrably met ([Reactivation of Dependabot security updates](04-requirements-and-decisions.md#reactivation-of-dependabot-security-updates)); changes only after owner consent |
| AF01 | Layout with inventory model; ansible-lint clean |
| AF02 | TB-0–TB-4 demonstrable on clean VM; hash mismatch, missing anchor and clock out of bounds fail closed; offline mode installs nothing |
| AF03 | Schemas reject unknown/duplicate keys; allowlist |
| AF04 | Same role local and via SSH; measures [Remote privilege management](03-security-and-privacy.md#remote-privilege-management) demonstrable; host or identity not provisioned via AV-01/AV-02 is rejected |
| AF05 | Host and shared resource lock with lock record ([Locking and connection loss](05-contracts-and-capabilities.md#locking-and-connection-loss)); `execution_unknown` blocks; independent lock/process check; forced recovery only with authorization; negative tests [Locking and connection loss](05-contracts-and-capabilities.md#locking-and-connection-loss) |
| AF06 | Atomic status; per node + total; invalidation |
| AF07 | Redaction; host key mismatch fails; undeclared trust extension rejected; time trust level in status |
| AF08 | Only tested backup/rollback paths |
| AF09 | `changed=0` and independent snapshot comparison ([Independent verification of idempotence](05-contracts-and-capabilities.md#independent-verification-of-idempotence)) |
| AF10 | Contract and VM tests green at exact SHA |
| BF01 | Thin entrypoint; ShellCheck/shfmt/Bats |
| BF02 | Phases demonstrable; time plausibility before trust use; AV-01/AV-02 checked in preflight; mutating phases refused without a valid AF05 lock (B-30) |
| BF03 | `reboot_required`, `stale`, `unknown` block |
| BF04 | Single node and ≥2 VMs |
| DF01 | Thin entrypoint |
| DF02 | Deploy refuses if one node/service is not ready |
| DF03 | Plan → confirmation → execution → health → recovery |
| DF04 | A→B relocation and recovery; no HA claim |
| FA01 | All applicable mandatory core requirements **PASS** ([Gate acceptance policy](../docs/governance/acceptance-policy.md#gate-acceptance-policy)); N.A. substantiated; DEFERRED only with formal decision outside scope; no FAIL/BLOCKED/UNVERIFIED; residual risks registered separately; G06 report |

## Planning model (materialized at G03)

The machine-readable definition is the planning manifest, [`planning-manifest.json`](../template/planning/planning-manifest.json), checked against [`planning-manifest.schema.json`](../contracts/planning-manifest.schema.json). It derives work packages, dependencies, milestones and requirement links from the registers and adds only planning definitions. It implements decisions B-03, B-09 to B-15 and B-19. Nothing is created in GitHub before the manifest is accepted and merged and the materialization is separately authorized.

### Project

| Attribute | Definition |
|---|---|
| Owner | The repository owner (user account) |
| Title | `Engineering Roadmap` [B-10] |
| Visibility | **Private [A]** |
| Identity | Native Project ID, kept in the execution context; never the title alone [B-10] |
| Link | Only the repository that holds the manifest |
| Content | Only issues from this repository; pull requests are not added automatically; no draft items with confidential content |
| Issue types | Epic, Task, Bug, Feature [B-09]; initially 6 Epics and 35 Tasks |

### Fields

| Field | Type | Values |
|---|---|---|
| Status | Single select | Backlog, Ready, In progress, In review, Pending acceptance, Done [B-13] |
| Priority | Single select | P0 Critical, P1 High, P2 Normal (default), P3 Low [B-11] |
| *Native* | Issue type, Milestone, Parent, Sub-issues, Dependencies, Assignees, Linked PRs | Do not duplicate |

There are no date or iteration fields [B-19]. There are no other custom fields: Area and Work Type exist only in the work package register (ADR-0022).

Stable key in the title prefix and in the hidden marker `<!-- stable-key: EA01 -->`.

### Views

| View | Approved purpose | Proposed layout | Filter | Grouped by | Sorted by | Support |
|---|---|---|---|---|---|---|
| Backlog | Overview of the open work that has not started | Table | `is:issue is:open status:Backlog,Ready` | — | Title | Documented |
| Board | Work by engineering status | Board | `is:issue` | Status | Title | Documented |
| Blocked | Open work packages that are blocked by an open issue | Table | `is:issue is:open is:blocked` | Milestone | Title | Unverified |
| Blocking | Open work packages that block another open issue | Table | `is:issue is:open is:blocking` | Milestone | Title | Unverified |
| Sequence | Dependency-driven execution order, as far as GitHub supports it | Table | `is:issue -type:Epic` | Milestone | Title | Unverified |

The owner approved these five views and their purpose. The configuration is a proposal: it is checked in the actual Project before a view is relied on. *Documented* means that GitHub documents every part of it; *unverified* means that at least one part is not documented for Projects. If a filter does not work there, this is reported and not replaced by a label, status or other register. Sequence shows a static order; GitHub does not calculate a dependency order. A roadmap layout needs date or iteration fields and is not used [B-19] (REQ-GOV-015).

### Workflow

Status flow: Backlog → Ready (DoR) → In progress (work authorized) → In review (result under review) → Pending acceptance (waiting for the owner) → Done (only after owner acceptance in accordance with [Gate acceptance policy](../docs/governance/acceptance-policy.md#gate-acceptance-policy)). A status never grants authorization. Issues are closed only on accepted evidence and with explicit authorization; references use `Refs #`, never closing keywords [B-14].

Project automation [B-13]: only adding open issues and setting the initial status Backlog are enabled. Every other built-in workflow is disabled, in particular those that set Done, close or reopen issues, synchronize status or archive. This is established before items are added, because a new Project may have such workflows enabled.

**Work packages accepted before materialization:** all issues are created open and in Backlog. For EA01 to EA06 (`EVD-G02`) and RG02 (`EVD-RG02`) the approved final state is closed as completed, with status Done. It applies only where the evidence key resolves to accepted evidence of the repository concerned. Attaching the evidence, closing the issue and setting Done are separate, explicitly authorized steps. Epic EA and milestone M01 follow only after their own criteria have been assessed and their closure is authorized. All other work stays open. A derived repository does not inherit any acceptance.

### Labels

No new planning labels; existing default labels remain. Type, priority and blocking are never expressed as labels [B-09, B-11, B-12].

## Phased execution strategy

| Step | Phase | Action | Authorization | Stop |
|---|---|---|---|---|
| 1 | 02-A | Architecture review; owner decisions [Owner decisions](04-requirements-and-decisions.md#owner-decisions) | — | **G01** (accepted) |
| 2 | 02-B | PR: `LICENSE` + `SECURITY.md` (RG02) | Separate | Merge approval |
| 3 | 02-B | PR: `architecture/`, ADRs, requirements, execution contract, `template/manifest.json` (EA01–EA06) | Separate | **G02** |
| 4 | 02-B | PR: README/structure (RG01) + normative planning manifest and settings baseline (RG04), validated locally | Separate | Manifest accepted |
| 5 | 02-B | Read-only verification of GitHub limits and Ansible `uri` claim | Separate | Report |
| 6 | 02-B | `plan` from merged manifest SHA → owner reviews plan → `apply` → `verify` → second `apply` (0 mutations) | Separate (GitHub metadata) | **G03** |
| 7 | 02-C | PR: RG03 (CONTRIBUTING, templates) | Per WP | Review |
| 8 | 02-D | Final report | — | **G04** |
| 9 | 03 | Core WPs per G05 according to DAG | Per WP | G06 |
| 10 | 04–12 | Capabilities after selection decision | Per capability | G-<CAP> |
| 11 | 13 | TC01–TC04; candidate template **only after separate authorization**; TC06 | Separate | G-TC06 |
| 12 | 14 | Per new system | Separate | G-INIT |

No direct pushes to `main`; every PR as Draft until review.

## Remaining technical implementation conditions

These conditions are part of the accepted architecture. They are resolved by their responsible work packages at the appropriate engineering stage. Design validation in this publication does not prove the technical behavior.

| Work package | Condition |
|---|---|
| AF02 | Secure initial runtime acquisition and offline installation; offline installation is distinct from read-only mode |
| AF04, AF07 | Trusted identity provisioning (AV-01, AV-02), protected root-equivalent automation credentials and revocation |
| AF05 | Durable unknown-execution state, process identity verification and safe locking after connection loss |
| BF02 | Host-level enforcement of target admission before any mutating phase, based on facts read from the target (REQ-ARC-007); only the design-level rule exists now |
| RG04 | Concurrent GitHub mutation protection, stale-plan handling, partial execution recovery and duplicate prevention |
| EA05 | Applicable capability configuration validation and interoperability verification |
| EA06 | Durable and integrity-verifiable acceptance evidence |
| CR04 | Release identity, attestation, first-release behavior and recovery procedure |
| CR05 | Actual VM infrastructure feasibility |
| NF05, NF06 | Internal DNS and trusted time services for isolated infrastructure |
| TC05, TC06 | Isolated candidate certification and formal publication authorization |
