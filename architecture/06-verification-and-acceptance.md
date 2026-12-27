# Verification and Acceptance Architecture

| Attribute | Value |
|---|---|
| Work package | EA06 |
| Document version | 1.0.0 |
| Status | Architecture accepted at G01; acceptance of a publication at G02 is repository-specific, see [Acceptance status](README.md#acceptance-status) |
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
| G05 | Implementation authorization, per work package, only for work packages accepted at G06 (GATE-1) | 03 |
| G06 | Core acceptance (FA01) | 03 |
| G-<CAP> | Capability acceptance; AG-01 for DAT+RES | 04–12 |
| G-TC05 | Candidate template test | 13 |
| G-TC06 | Certification and template flag official source | 13 |
| G-INIT-A…D | Per instance | 14 |

**Scope of G05 (GATE-1).** G05 is mandatory before implementation of every work package whose acceptance gate is G06. A work package with an earlier acceptance gate, such as RG01, RG03 or RG04, can be authorized before G05. It always needs its own explicit authorization.

**Early G05 for AF01 only (GATE-4).** Only while GATE-4 is Accepted can G05 be given to AF01 before G04, through S34, followed by S35 for the same assignment. Admission and start each check exactly one current assignment, the Definition of Ready, S04, S09 and the validity of EVD-G02-A1 (EA05) and EVD-RG01 (RG01). Every other work package accepted at G06, and AF01 whenever S34 is not used or no longer valid, keeps S26 after S25. No successor of AF01 is released, contract 1.0.0 stays in force, and no G05 or acceptance grants operational use.

**Early G05 for CR01, CR02, CR03, CR05, AF02 and AF03 (GATE-5).** Only while GATE-5 is Accepted can G05 be given before G04, separately per work package: to CR01 through S38 after RG01 (S09) and PART-RG03-CI (S36); to CR02 through S40 after CR01 is accepted on EVD-CR01, EA05 (S04) and PART-RG04-STATIC (S37); to CR03 through S42 after CR01 is accepted on EVD-CR01 and B-18 is accepted; to CR05 through S48 after CR01 is accepted on EVD-CR01 and B-07 is decided and accepted; to AF02 through S44 after CR02 is accepted on EVD-CR02, the AF01 takeover checks of S27 pass and B-17 is Accepted; to AF03 through S46 after AF02 is accepted on EVD-AF02 and EA05. Each is followed by its own implementation step under the same assignment. Admission and start each check exactly one current assignment, the Definition of Ready, the required steps and the validity of every required evidence for its exact version. A partial result never accepts RG03, RG04, G03 or G04, and the dependency relation ends only with the acceptance of the predecessor; REQ-GOV-008 part 2 and the operational acceptance of RG04 stay mandatory. Every other work package, and these six whenever their early step is not used or no longer valid, keeps S26 after S25. G06 still requires G03 and G04, no successor is released, contract 1.0.0 stays in force, and no G05 or acceptance grants operational use. Precedence: while GATE-5 is Accepted, and only for its six work packages through S38 to S49, the GATE-4 sentences above that require S26 after S25 read "or through its own authorization step under GATE-5"; for AF02 and AF03 only with the separate owner decision on relying on AF01 before S27. GATE-4 itself is unchanged.

**Five kinds of prerequisite.** They are not interchangeable:

| Kind | Meaning |
|---|---|
| Dependency | This work builds on another work package. The relation ends when that work package is accepted |
| Authorization | The owner has explicitly permitted this exact step |
| Execution | Something must exist or be configured before the step can run |
| Verification | Evidence must exist before the next step |
| Acceptance | The owner has accepted a work package or gate on evidence |

A work package can be accepted as soon as its own criteria are met with evidence. A gate is accepted only when all its requirements are PASS. RG01 is therefore accepted before implementation of RG04 starts, and G03 only after both. Acceptance, a status, a priority or a gate decision never authorizes execution.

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

** Terminology:** without substantiated execution durations, the term used is the **structural dependency chain**: the longest chain of dependencies in number of steps. No Critical Path Method analysis has been performed; that requires a time model that is missing. Over all 35 work packages the structural chain has 19 work packages, EA01 → EA02 → EA03 → EA04 → EA05 → EA06 → RG03 → CR01 → CR02 → AF02 → AF03 → AF07 → BF01 → BF02 → BF03 → DF02 → DF03 → DF04 → FA01; among the 25 work packages accepted at G06 it has twelve, from CR01 to FA01, and AF01 is not on it. CR05 (VM infrastructure, B-07) is an external precondition.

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

General for each WP: DoD (ES-03) and gate acceptance policy ([Gate acceptance policy](../docs/governance/acceptance-policy.md#gate-acceptance-policy)). The following rules apply to every criterion below:

- Work package criteria are cumulative with the applicable requirements and never replace, narrow or waive them.
- Every applicable mandatory verification specification stays binding, also where a criterion does not repeat it.
- A criterion is a short summary. Where it seems to say less than a requirement, the requirement applies.
- A successful schema or validator run does not by itself prove that a result meets a requirement in substance.

Specific (changes):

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
| RG04 | Planning contract [GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract) (fingerprints, stale plans, resumption, field ownership) recorded; the five concurrency and recovery tests of [GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract) specified and executed (GATE-2, GATE-3); normative planning manifest (6 Epics, 35 leaves, all relations, stable keys, no instance IDs) schema-valid and machine-equal to [Work package baseline](#work-package-baseline)/[Core — native "blocked by" relations (leaf level)](#core--native-blocked-by-relations-leaf-level); accepted via PR **before** materialization; settings baseline in `template/` (required artifact; JSON with JSON Schema, OD-03; desired values: OD-09) equal to ADR-0004 |
| CR01 | SHA pins, minimal permissions, no `pull_request_target` with PR checkout; negative fixture fails |
| CR02 | All lint jobs plus manifest, graph and evidence separation check; negative fixtures fail |
| CR03 | Gitleaks detects synthetic secret fixture; SBOM; CodeQL where applicable |
| CR04 | Release dry run with changelog, LICENSE presence, SBOM, checksums, attestation plan; no publication; release/support/upgrade policy ([Template versioning and release](04-requirements-and-decisions.md#template-versioning-and-release)) published |
| CR05 | ≥2 isolated Ubuntu VMs reproducible; otherwise BLOCKED |
| CR06 | Gates at exact SHA; check names for ruleset; criteria for reactivation of Dependabot security updates demonstrably met ([Reactivation of Dependabot security updates](04-requirements-and-decisions.md#reactivation-of-dependabot-security-updates)); changes only after owner consent |
| AF01 | Layout with inventory model; ansible-lint clean |
| AF02 | TB-0–TB-4 demonstrable on clean VM; hash mismatch, missing anchor and clock out of bounds fail closed; offline installation from the trusted wheelhouse makes no network access; read-only and dry run install nothing and change nothing |
| AF03 | Schemas reject unknown/duplicate keys; allowlist |
| AF04 | Same role local and via SSH; measures [Remote privilege management](03-security-and-privacy.md#remote-privilege-management) demonstrable; host or identity not provisioned via AV-01/AV-02 is rejected |
| AF05 | Host and shared resource lock with lock record ([Locking and connection loss](05-contracts-and-capabilities.md#locking-and-connection-loss)); `execution_unknown` blocks; independent lock/process check; forced recovery only with authorization; negative tests [Locking and connection loss](05-contracts-and-capabilities.md#locking-and-connection-loss) |
| AF06 | Atomic status per node and overall, invalidated on error, reboot or drift (interruption test); no personal data in logs, status or tests, synthetic fixtures only (redaction test and review); one health/readiness contract, reviewed and schema-checked with positive and negative fixtures; test status and fixtures cannot issue production status (fixture attempt fails) |
| AF07 | Redaction; host key mismatch fails; undeclared trust extension rejected; time trust level in status |
| AF08 | Only tested backup/rollback paths |
| AF09 | `changed=0` and independent snapshot comparison ([Independent verification of idempotence](05-contracts-and-capabilities.md#independent-verification-of-idempotence)) |
| AF10 | Contract and VM tests green at exact SHA |
| BF01 | Thin entrypoint; ShellCheck/shfmt/Bats |
| BF02 | Phases demonstrable; time plausibility before trust use; AV-01/AV-02 checked in preflight; mutating phases refused without a valid AF05 lock (B-30) |
| BF03 | `unknown`, `stale`, `failed`, `reboot_required` and `unreachable` each block mutation (negative readiness tests); required reboot detected (VM demonstration); status invalidated |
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
| Backlog | Overview of the applicable engineering work | Table | `is:issue` | — | Title | Documented |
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

| Step | Assignment | Activity | Kind | Requires | Separate authorization | Gate |
|---|---|---|---|---|---|---|
| S01 | 02-A | Architecture review and owner decisions | Acceptance | — | — | **G01** |
| S02 | 02-B | Publish LICENSE and SECURITY.md | Implementation | S01 | RG02 | — |
| S03 | 02-B | Publish architecture, registers and contracts | Implementation | S01 | EA01 to EA06 | — |
| S04 | 02-B | Accept the architecture in Git | Acceptance | S03 | — | **G02** |
| S05 | 02-B | Review the planning manifest independently | Review | S04 | — | — |
| S06 | 02-B | Merge the planning manifest | Publication | S05 | Publication of the reviewed manifest | — |
| S07 | 02-B | Verify GitHub limits and the Ansible `uri` claim, read-only | Verification | — | Read-only verification | — |
| S08 | 02-B | Complete repository structure and README | Implementation | S04 | RG01 | — |
| S09 | 02-B | Accept RG01 as work package | Acceptance | S08 | — | — |
| S10 | 02-B | Complete the settings baseline | Implementation | S09 | Settings baseline of RG04 | — |
| S11 | 02-B | Build the external planning tool. Condition: Plan file format decided (OD-02) | Implementation | S07, S09 | Planning tool of RG04 | — |
| S12 | 02-B | Verify the tool locally, with a simulated GitHub API | Verification, phase 1 | S11 | — | — |
| S13 | 02-B | Verify the tool on GitHub in the isolated test environment | Verification, phase 1 | S12 | Test environment, test objects, changes and deletions, each listed | — |
| S14 | 02-B | Review the tool independently; result: eligible for operational use or not | Review, phase 1 | S13 | — | — |
| S15 | 02-B | Establish missing GitHub prerequisites, such as issue type Epic | Execution | — | Each change at account level; the initial Project configuration (OD-11) | — |
| S16 | 02-B | Generate a fresh plan from the merged manifest, read-only. Condition: Merged manifest explicitly accepted by the owner at its exact commit and SHA-256 (OD-11) | Plan, phase 2 | S06, S10, S14, S15 | — | — |
| S17 | 02-B | Apply the plan | Execution, phase 2 | S16 | Exactly this plan | — |
| S18 | 02-B | Read back objects, relations, Project configuration and workflows | Verification, phase 2 | S17 | — | — |
| S19 | 02-B | Attach evidence to earlier accepted work and close it | Execution, phase 2 | S18 | Each closure | — |
| S20 | 02-B | Plan again: no remaining actions, operator values unchanged | Verification, phase 2 | S18, S19 | — | — |
| S21 | 02-B | Review the materialization and its evidence independently | Review, phase 2 | S20 | — | — |
| S22 | 02-B | Accept RG04 as work package | Acceptance | S10, S21 | — | — |
| S23 | 02-B | Accept the materialized planning | Acceptance | S09, S22 | — | **G03** |
| S24 | 02-C | Complete review and contribution process | Implementation | S09 | RG03 | — |
| S25 | 02-D | Report on assignment 02 and accept the governance publication | Acceptance | S02, S23, S24 | — | **G04** |
| S26 | 03 | Authorize implementation, per work package | Authorization | S25 | — | **G05** |
| S27 | 03 | Implement the work packages accepted at G06, in dependency order. Condition: AF01 is taken over only when its earlier work has S34 and S35 history, an owner acceptance, valid EVD-AF01 and the predecessor evidence of that admission confirmed again (EA05 on EVD-G02-A1, RG01 on EVD-RG01). Active AF01 work is not doubled. Otherwise that work is terminated explicitly and AF01 is implemented once in full under a new assignment with its own valid G05 through S26; no evidence from S35 is taken over. CR01, CR02, CR03, CR05, AF02 and AF03 are taken over from work under GATE-5 only when it has the history of its own early steps (S38 and S39, S40 and S41, S42 and S43, S48 and S49, S44 and S45, or S46 and S47), an owner acceptance, valid own evidence and its predecessor evidence confirmed again, with RG03 accepted on EVD-RG03 and RG04 accepted on EVD-RG04; where a file bound in PART-RG03-CI or PART-RG04-STATIC differs in the accepted version, that evidence is first verified again against it. Active work is not doubled. Otherwise that work is terminated explicitly and the work package is implemented once in full under a new assignment with its own valid G05 through S26; no evidence from its early implementation step is taken over | Implementation | S26 | G05, per work package | — |
| S28 | 03 | Accept the core (FA01) | Acceptance | S27 | — | **G06** |
| S29 | 04–12 | Build selected capabilities, in parallel where dependencies permit | Implementation | S28 | Each capability after its selection decision | **G-<CAP>** |
| S30 | 13 | Build certification and reusable planning automation | Implementation | S28 | TC01 to TC04 | — |
| S31 | 13 | Test the candidate template | Verification | S30 | Candidate repository (B-26) | **G-TC05** |
| S32 | 13 | Certify and enable the template | Acceptance | S31 | Template Repository setting | **G-TC06** |
| S33 | 14 | Create a new system from the certified template | Implementation | S32 | Each system | **G-INIT** |
| S34 | 03 (early, GATE-4) | Authorize implementation of AF01 early. Condition: Only while GATE-4 is Accepted and unchanged, and only for the work packages it lists (AF01). Checked at admission: exactly one current owner assignment for AF01; Definition of Ready of AF01 met; S04 and S09 completed; EA05 accepted on EVD-G02-A1 and RG01 accepted on EVD-RG01, both still valid. Zero or two or more current assignments refuse admission. No other gate is needed or given. Otherwise S26 after S25 applies | Authorization | S04, S09 | — | **G05** |
| S35 | 03 (early, GATE-4) | Implement AF01 after its own G05 under S34. Condition: Only with the separate valid G05 of S34 for the same assignment and work package. At the start every check of S34 is repeated: GATE-4 still Accepted and unchanged, exactly one current owner assignment for AF01 and it is the same one, Definition of Ready met, S04 and S09 completed, EVD-G02-A1 (EA05) and EVD-RG01 (RG01) still valid. At most one start per assignment and no overlapping AF01 work. Ansible project layout and synthetic inventory model only; no operational use; no successor released. Otherwise S26 after S25 applies and only that route is recorded | Implementation | S34 | G05 for AF01 under GATE-4 through S34, same assignment | — |
| S36 | 02 (partial, GATE-5) | Verify and accept the CI part of RG03 (PART-RG03-CI) as a partial result. Condition: Only while GATE-5 is Accepted and unchanged. PART-RG03-CI holds exactly REQ-GOV-006, accepted by the owner on the independent VT-GOV-006 inspection for the exact blobs of the four RG03 files and README.md, and REQ-GOV-008 part 1, the closing-keyword policy check of pull request text and commit messages, verified independently with PASS for the exact checker, pattern and inputs; both bound in EVD-RG03-CI and accepted by the owner as a partial result. A changed bound blob invalidates the part for that file. It accepts neither RG03, REQ-GOV-008 nor G04; REQ-GOV-008 part 2 at S15 and S18 to S20, EVD-RG03, S24 and S25 stay mandatory | Verification | S09 | — | — |
| S37 | 02 (partial, GATE-5) | Verify and accept the static part of RG04 (PART-RG04-STATIC) as a partial result. Condition: Only while GATE-5 is Accepted and unchanged. PART-RG04-STATIC holds exactly the planning manifest merged after independent review (S05, S06) with the OD-11 owner confirmation of the exact commit and manifest SHA-256 valid for the commit read; the manifest, the registers it is derived from and the settings baseline in template/ valid against their schemas in contracts/, and the manifest machine-equal to those registers; verified independently with PASS for the exact commit, schema blobs and manifest SHA-256, bound in EVD-RG04-STATIC and accepted by the owner as a partial result; the verdict is given within the independent review of the governance change and its OD-11 re-acceptance, not as a separate review. A different commit or manifest SHA-256 without OD-11 rebinding invalidates it. It accepts neither RG04, REQ-GOV-001 nor G03; the tool (S11 to S14), S15, the actual creation (S16, S17), readback (S18), closures (S19), the re-plan without remaining actions (S20), resumption only through a new plan, refusal of a concurrent run, S21, S22 and S23 stay mandatory | Verification | S06 | — | — |
| S38 | 03 (early, GATE-5) | Authorize implementation of CR01 early. Condition: Only while GATE-5 is Accepted and unchanged, and only for CR01. Checked at admission: exactly one current owner assignment for CR01; Definition of Ready of CR01 met; S09 and S36 completed; RG01 accepted on EVD-RG01 and PART-RG03-CI accepted on EVD-RG03-CI, both still valid for their exact versions. Missing, expired or version-mismatched evidence, or zero or two or more current assignments, refuse admission. No other gate is needed or given. Otherwise S26 after S25 applies | Authorization | S09, S36 | — | **G05** |
| S39 | 03 (early, GATE-5) | Implement CR01 after its own G05 under S38. Condition: Only with the separate valid G05 of S38 for the same assignment and work package. At the start every check of S38 is repeated: GATE-5 still Accepted and unchanged, exactly one current owner assignment for the work package and it is the same one, Definition of Ready met, S09 and S36 completed, EVD-RG01 and EVD-RG03-CI still valid. At most one start per assignment and no overlapping work on the same work package. Local development in an isolated clone only; pushing or activating a workflow, a setting change, a network session, a VM or a live readback needs its own listed authorization; no operational use; no successor released. Otherwise S26 after S25 applies and only that route is recorded | Implementation | S38 | G05 for CR01 under GATE-5 through S38, same assignment | — |
| S40 | 03 (early, GATE-5) | Authorize implementation of CR02 early. Condition: Only while GATE-5 is Accepted and unchanged, and only for CR02. Checked at admission: exactly one current owner assignment for CR02; Definition of Ready of CR02 met; S04, S37 and S39 completed; CR01 accepted as a work package on EVD-CR01 after independent review and owner acceptance, EA05 accepted on EVD-G02-A1 and PART-RG04-STATIC accepted on EVD-RG04-STATIC, all still valid for their exact versions. Missing, expired or version-mismatched evidence, or zero or two or more current assignments, refuse admission. A G05 or acceptance of CR01 never gives this G05. No other gate is needed or given. Otherwise S26 after S25 applies | Authorization | S04, S37, S39 | — | **G05** |
| S41 | 03 (early, GATE-5) | Implement CR02 after its own G05 under S40. Condition: Only with the separate valid G05 of S40 for the same assignment and work package. At the start every check of S40 is repeated: GATE-5 still Accepted and unchanged, exactly one current owner assignment for the work package and it is the same one, Definition of Ready met, S04, S37 and S39 completed, EVD-CR01, EVD-G02-A1 and EVD-RG04-STATIC still valid. At most one start per assignment and no overlapping work on the same work package. Local development in an isolated clone only; pushing or activating a workflow, a setting change, a network session, a VM or a live readback needs its own listed authorization; no operational use; no successor released. Otherwise S26 after S25 applies and only that route is recorded | Implementation | S40 | G05 for CR02 under GATE-5 through S40, same assignment | — |
| S42 | 03 (early, GATE-5) | Authorize implementation of CR03 early. Condition: Only while GATE-5 is Accepted and unchanged, and only for CR03. Checked at admission: exactly one current owner assignment for CR03; Definition of Ready of CR03 met; S39 completed and CR01 accepted on EVD-CR01, still valid; its own owner decision B-18 for CR03 accepted; its tool named under OD-01. Missing, expired or version-mismatched evidence, or zero or two or more current assignments, refuse admission. An open B-18 refuses admission. A G05 or acceptance of CR01 never gives this G05. No other gate is needed or given. Otherwise S26 after S25 applies | Authorization | S39 | — | **G05** |
| S43 | 03 (early, GATE-5) | Implement CR03 after its own G05 under S42. Condition: Only with the separate valid G05 of S42 for the same assignment and work package. At the start every check of S42 is repeated: GATE-5 still Accepted and unchanged, exactly one current owner assignment for the work package and it is the same one, Definition of Ready met, S39 completed, EVD-CR01 still valid, B-18 accepted. At most one start per assignment and no overlapping work on the same work package. Local development in an isolated clone only; pushing or activating a workflow, a setting change, a network session, a VM or a live readback needs its own listed authorization; no operational use; no successor released. Otherwise S26 after S25 applies and only that route is recorded | Implementation | S42 | G05 for CR03 under GATE-5 through S42, same assignment | — |
| S44 | 03 (early, GATE-5) | Authorize implementation of AF02 early. Condition: Only while GATE-5 is Accepted and unchanged, and only for AF02. Checked at admission: exactly one current owner assignment for AF02; Definition of Ready of AF02 met; S35 and S41 completed; CR02 accepted on EVD-CR02, still valid; the AF01 takeover checks of S27 (S34 and S35 history, owner acceptance, valid EVD-AF01, EA05 on EVD-G02-A1 and RG01 on EVD-RG01 confirmed again, GATE-4 and the AF01 record unchanged) passed; B-17 Accepted at the commit that is read, with ADR-0009, and the OD-11 re-acceptance of that manifest present; the owner has explicitly replaced the deferral of the B-17 registration until after G04; the separate owner decision on relying on AF01 before its takeover at S27 recorded. Missing, expired or version-mismatched evidence, or zero or two or more current assignments, refuse admission. A failed AF01 takeover check or B-17 not Accepted refuses admission. A G05 or acceptance of CR02 or AF01 never gives this G05. No other gate is needed or given. Otherwise S26 after S25 applies | Authorization | S35, S41 | — | **G05** |
| S45 | 03 (early, GATE-5) | Implement AF02 after its own G05 under S44. Condition: Only with the separate valid G05 of S44 for the same assignment and work package. At the start every check of S44 is repeated: GATE-5 still Accepted and unchanged, exactly one current owner assignment for the work package and it is the same one, Definition of Ready met, S35 and S41 completed, EVD-CR02 still valid, the AF01 takeover checks of S27 (S34 and S35 history, owner acceptance, valid EVD-AF01, EA05 on EVD-G02-A1 and RG01 on EVD-RG01 confirmed again, GATE-4 and the AF01 record unchanged) passed again, B-17 still Accepted, the OD-11 re-acceptance and the separate owner decision on relying on AF01 before S27 still valid. At most one start per assignment and no overlapping work on the same work package. Local development in an isolated clone only; pushing or activating a workflow, a setting change, a network session, a VM or a live readback needs its own listed authorization; no operational use; no successor released. Otherwise S26 after S25 applies and only that route is recorded | Implementation | S44 | G05 for AF02 under GATE-5 through S44, same assignment | — |
| S46 | 03 (early, GATE-5) | Authorize implementation of AF03 early. Condition: Only while GATE-5 is Accepted and unchanged, and only for AF03. Checked at admission: exactly one current owner assignment for AF03; Definition of Ready of AF03 met; S04 and S45 completed; AF02 accepted on EVD-AF02 and EA05 accepted on EVD-G02-A1, both still valid for their exact versions. Missing, expired or version-mismatched evidence, or zero or two or more current assignments, refuse admission. A G05 or acceptance of AF02 never gives this G05. No other gate is needed or given. Otherwise S26 after S25 applies | Authorization | S04, S45 | — | **G05** |
| S47 | 03 (early, GATE-5) | Implement AF03 after its own G05 under S46. Condition: Only with the separate valid G05 of S46 for the same assignment and work package. At the start every check of S46 is repeated: GATE-5 still Accepted and unchanged, exactly one current owner assignment for the work package and it is the same one, Definition of Ready met, S04 and S45 completed, EVD-AF02 and EVD-G02-A1 still valid. At most one start per assignment and no overlapping work on the same work package. Local development in an isolated clone only; pushing or activating a workflow, a setting change, a network session, a VM or a live readback needs its own listed authorization; no operational use; no successor released. Otherwise S26 after S25 applies and only that route is recorded | Implementation | S46 | G05 for AF03 under GATE-5 through S46, same assignment | — |
| S48 | 03 (early, GATE-5) | Authorize implementation of CR05 early. Condition: Only while GATE-5 is Accepted and unchanged, and only for CR05. Checked at admission: exactly one current owner assignment for CR05; Definition of Ready of CR05 met; S39 completed and CR01 accepted on EVD-CR01, still valid; its own owner decision B-07 for CR05 decided and accepted, so that CR05 is never admitted before B-07 is decided and Accepted; its VM environment named under OD-01. Missing, expired or version-mismatched evidence, or zero or two or more current assignments, refuse admission. An open B-07 refuses admission. A G05 or acceptance of CR01 or CR03 never gives this G05. No other gate is needed or given. Otherwise S26 after S25 applies | Authorization | S39 | — | **G05** |
| S49 | 03 (early, GATE-5) | Implement CR05 after its own G05 under S48. Condition: Only with the separate valid G05 of S48 for the same assignment and work package. At the start every check of S48 is repeated: GATE-5 still Accepted and unchanged, exactly one current owner assignment for the work package and it is the same one, Definition of Ready met, S39 completed, EVD-CR01 still valid, B-07 decided and accepted. At most one start per assignment and no overlapping work on the same work package. Local development in an isolated clone only; pushing or activating a workflow, a setting change, a network session, a VM or a live readback needs its own listed authorization; no operational use; no successor released. Otherwise S26 after S25 applies and only that route is recorded | Implementation | S48 | G05 for CR05 under GATE-5 through S48, same assignment | — |

No direct pushes to `main`; every PR as Draft until review.

S34 and S35 are listed last to keep stable identifiers. They can run in parallel with S10 to S25, apply to AF01 only, and never replace S26 or a step of RG03, RG04, G03 or G04.

S36 to S49 are listed last to keep stable identifiers. They can run in parallel with S10 to S25, apply only to the work packages they list, and never replace S26, S27 or a step of RG03, RG04, G03 or G04.

The order of the steps is the intended order; only *Requires* is binding, together with the [work package dependencies](#core--native-blocked-by-relations-leaf-level). The steps are not gates. A dash under *Separate authorization* means that the step needs nothing beyond the authorization of its assignment. The machine-readable source is `execution_sequence` in [`registers/work-packages.json`](registers/work-packages.json). Drafting, reviewing and merging the planning manifest is separately authorized preparation; it does not start or accept the rest of RG04.

## Staged verification of the planning automation

Decision GATE-3 sets two phases for the RG04 tool within the existing gates:

| Phase | Where | Purpose | Result | Not established |
|---|---|---|---|---|
| 1 Pre-execution verification | Local with simulated GitHub API; isolated GitHub test environment | Show that the planning tool is safe enough for operational use | Eligibility to request authorization for one exact plan | Acceptance of any requirement; Acceptance of RG04; Acceptance of G03; Authorization of apply |
| 2 Operational verification | Development repository | Verify the actual materialization | Evidence for the acceptance of RG04 and G03, after independent review | Acceptance of TC04; Certification of the template |

Phase 2 uses a fresh plan from the merged manifest and needs authorization for exactly that plan. Final acceptance of RG04 and G03 follows only after readback, repeated planning and independent review.

**Verification order of the planning tool.** Steps S11 to S14 are passed twice: first for a minimal concurrency prototype, then for the complete tool. The order is binding; a stage that covers several steps is listed under the last of them. The machine-readable source is `stages` of these steps in `execution_sequence`. The order adds no gate and changes no work package acceptance gate. Documenting it authorizes nothing: each separate authorization below must be given explicitly, and operational planning and apply still follow only through S16 and S17, with their own conditions and authorization.

| Order | Stage | Activity | Step | Separate authorization |
|---|---|---|---|---|
| 1 | Prototype | Separately authorize the minimal concurrency prototype | S11 | Minimal concurrency prototype of RG04 |
| 2 | Prototype | Implement the minimal prototype | S11 | — |
| 3 | Prototype | Complete applicable local prototype safety verification. Condition: With a simulated GitHub API and without live credentials | S12 | — |
| 4 | Prototype | Complete applicable S11 and S12 prototype activities | S12 | — |
| 5 | Prototype | Perform the separately authorized live feasibility experiment F1 as the applicable prototype-level S13 activity. Condition: Only after orders 3 and 4 have passed; in the repository of environment A before its Project exists; no third test environment; a single-host result is not verification across hosts | S13 | Experiment F1: test environment, test objects, changes and deletions, each listed |
| 6 | Prototype | Conduct independent technical feasibility review. Condition: Its result can justify continuation; it authorizes nothing | S14 | — |
| 7 | Complete tool | Permit separately authorized local full-tool development where the evidence justifies continuation. Condition: A successful single-host result of experiment F1 can justify this stage; it does not authorize it | S11 | Local development of the complete tool of RG04 |
| 8 | Complete tool | Apply S11–S13 again to the complete tool. Condition: Its S13 part is verification on GitHub in environment A under the authorization of S13; no third test environment | S13 | Test environment, test objects, changes and deletions, each listed |
| 9 | Complete tool | Complete all remaining mandatory safety and recovery verification. Condition: Includes concurrency verification across hosts; a single-host result of experiment F1 does not replace verification across hosts, which is mandatory before operational use | S13 | Test environment, test objects, changes and deletions, each listed |
| 10 | Complete tool | Complete full Environment A verification. Condition: Environment A of OD-07; an additional synthetic test object beyond the functional baseline of environment A needs its own explicit bounded authorization | S13 | Test environment, test objects, changes and deletions, each listed |
| 11 | Complete tool | Complete full-scale Environment B verification. Condition: Environment B of OD-07; only after the applicable safety requirements of environment A are satisfied | S13 | Test environment, test objects, changes and deletions, each listed |
| 12 | Complete tool | Obtain the applicable independent pre-execution approval before operational planning and apply. Condition: The S14 result for the complete tool: eligible for operational use or not; operational planning and apply follow only through S16 and S17, with their own conditions and authorization | S14 | — |

| Activity | Local (phase 1) | Isolated GitHub (phase 1) | Operational (phase 2) | Basis |
|---|---|---|---|---|
| Manifest syntax, schema and consistency | Yes | — | — | REQ-GOV-009, REQ-ARC-012 |
| Exact approved manifest and exact authorized plan | — | — | Yes | REQ-GOV-013, REQ-GOV-014 |
| Repository and Project identity; a mismatch is refused | Yes | Yes | Yes | REQ-GOV-013 |
| Plan hash; a changed plan is refused | Yes | Yes | — | REQ-GOV-014 |
| Stale plan is refused | Yes | Yes | — | REQ-GOV-016 |
| Duplicate stable keys are detected and prevented | Yes | Yes | Yes | REQ-GOV-009, REQ-GOV-016 |
| Reconciliation logic | Yes | Yes | — | REQ-GOV-014 |
| Simulated permission failure, rate limit and connection loss | Yes | — | — | REQ-GOV-016 |
| Simulated uncertain outcome of a change | Yes | Yes | — | REQ-GOV-016, GATE-2, OD-07 |
| Partial execution and safe resumption | Yes | Yes | — | REQ-GOV-016 |
| Concurrent apply is refused | Yes | Yes | — | REQ-GOV-016 |
| Operator-owned values are preserved | Yes | Yes | Yes | REQ-GOV-017 |
| Issue creation and issue types, where supported and authorized | — | Yes | Yes | B-09 |
| Parent relations and dependencies | — | Yes | Yes | B-09, B-12 |
| Milestone creation and assignment | — | Yes | Yes | B-15 |
| Private Project, membership, Status and Priority | — | Yes | Yes | B-10, B-11, B-13, REQ-GOV-015 |
| Views and Project workflows | — | Yes | Yes | B-12, B-13 |
| Complete backlog: number of objects, parents, dependencies and milestones | — | Yes | Yes | REQ-ARC-012; isolated: synthetic backlog in environment B (OD-07) |
| Evidence attachment and authorized closure of earlier accepted work | — | — | Yes | B-14 |
| Complete readback | — | Yes | Yes | REQ-GOV-014 |
| Repeated planning gives no actions | Yes | Yes | Yes | REQ-GOV-014 |
| Evidence per requirement for acceptance | — | — | Yes | REQ-GOV-011 |

"Yes" is required. A simulated GitHub API never proves the behavior of GitHub. Faults are never injected into the development repository.

**Isolated test environment.**

- A temporary private repository and a separate temporary private Project, both bound by their native identity.
- Two such pairs are used in succession (OD-07): environment A for safety and recovery, then environment B for full scale. B begins only after the applicable safety requirements of A are satisfied. The conditions of OD-07 in the [decision register](registers/decisions.json) list what each environment verifies.
- The tests use a separate authentication context without access to change the development repository (OD-05). It does not replace the binding by native identity. Local simulated tests use no live credentials.
- The eight synthetic issues of environment A are its functional synthetic baseline, not an unlimited allowance; an additional synthetic test object needs its own explicit bounded authorization (OD-07).
- A feasibility experiment on a single host does not verify coordination across hosts. Its success can justify separately authorized local development of the complete tool; verification across hosts stays mandatory before operational use (OD-04).
- Synthetic issues, milestones, relations and operator values only; no production, personal or confidential data, no credentials in fixtures, no paid features.
- Never the development repository, and never the candidate repository of B-26.
- Creation, test changes and deletion each need separate authorization; one authorization may list several exact objects and operations.
- Evidence is stored outside the test environment before anything is deleted.

**Separate authorization** is needed to: create the test repository; create the test Project; create or change issue types at account level; create test objects; run tests that change GitHub; delete test objects; delete the test Project; delete the test repository; apply a materialization plan; attach evidence, close issues and set Done.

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
