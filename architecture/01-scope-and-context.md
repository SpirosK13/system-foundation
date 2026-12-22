# Architecture Scope and Context

| Attribute | Value |
|---|---|
| Work package | EA01 |
| Document version | 1.0.0 |
| Status | Architecture accepted at G01; acceptance of a publication at G02 is repository-specific, see [Acceptance status](README.md#acceptance-status) |
| Purpose | System purpose and boundaries, architecture layers, scope categories, C4 views and capability catalog |

## System purpose and boundaries

This repository is a reusable engineering template. It provides a secure, modular and technology-agnostic foundation for designing, deploying, operating and scaling systems. A derived system is created from the certified template and is operated in its own repository with its own evidence and acceptance records.

**In scope:** the mandatory engineering foundation (governance, architecture, CI and release, automation, bootstrap and deploy), a catalog of selectable infrastructure capabilities, application engineering, operational lifecycle management, template certification and initialization of derived systems.

**Out of scope:** operation of derived systems, production data, real production hosts, provider accounts, paid services and any repository-specific operational data. These belong to derived systems or require separate authorization.

## Scope categories

Every requirement has exactly one scope. The scope determines where the requirement is verified and accepted.

| Scope | Meaning | Accepted at |
|---|---|---|
| Template source | Applies to this template source repository and its GitHub configuration; not copied into derived systems as content | Core gates |
| Core | Mandatory engineering foundation, present in every derived system | G02–G06 |
| Capability | Selectable infrastructure, application or lifecycle capability; applies only when selected | G-&lt;CAP&gt;, G-AG01 |
| Certification | Template certification through a disposable candidate template | G-TC05, G-TC06 |
| Instance | Initialization and acceptance of a concrete derived system | G-INIT |

## Six architecture layers

| Layer | Assignments | Character | Obligation |
|---|---|---|---|
| **L1 Mandatory engineering foundation** | 01, 02, 03 | Always present | Mandatory |
| **L2 Selectable infrastructure provisions** | 04–10 | Catalog; selection per system | Optional or conditionally mandatory ([Profile model and selection rules](05-contracts-and-capabilities.md#profile-model-and-selection-rules)) |
| **L3 Application development** | 11 | Standard + optional skeleton in `platform/` | Optional |
| **L4 Operational lifecycle management** | 12 (cross-cutting with 09, 10) | Way of working and runbooks | Conditionally mandatory (production) |
| **L5 Template certification** | 13 | Template source only | Mandatory before `is_template=true` |
| **L6 Initialization of future systems** | 14 | Per derived system | Mandatory per instance |

## C4 — Context view

```mermaid
flowchart LR
  Owner([Owner / maintainer])
  Contrib([External contributor])
  Reviewer([Independent reviewer])
  subgraph GH[GitHub]
    TPL[(Template source\nrepository\npublic)]
    CAND[(Disposable candidate template\nonly after separate authorization)]
    PRJ[[Private Project\nEngineering Roadmap\ndevelopment repository only]]
    INST[(Derived system repo\nper instance)]
    subgraph TENV[Isolated RG04 test environment, only after separate authorization]
      TREPO[(Temporary private\ntest repository)]
      TPRJ[[Temporary private\ntest Project]]
    end
  end
  RG04T[RG04 planning tool\nexternal, development repository only]
  OPS[(Operational plans and evidence\noutside the reusable tree)]
  VM[[Isolated test VMs]]
  TGT[[Target hosts of derived system\noutside template scope]]
  Owner -->|PR, decisions, ADR| TPL
  Reviewer -->|review| TPL
  Contrib -->|fork PR, unprivileged| TPL
  TPL -. candidate snapshot .-> CAND
  CAND -. end-to-end template test .-> INST
  TPL -->|after TC06: Use this template + assignment 14| INST
  TPL -. merged planning manifest at exact commit .-> RG04T
  Owner -. authorizes exactly one plan .-> RG04T
  RG04T -. phase 1, synthetic data .-> TENV
  RG04T -. phase 2, issues, milestones and relations .-> TPL
  RG04T -. phase 2, Project items and fields .-> PRJ
  RG04T -. plans, readbacks, reports .-> OPS
  Reviewer -. reviews evidence .-> OPS
  TPL -->|CI tests| VM
  INST -->|Ansible bootstrap/deploy| TGT
  classDef designed stroke-dasharray: 5 5
  class CAND,PRJ,INST,TREPO,TPRJ,RG04T,VM,TGT designed
```

A dashed border marks a component that is designed and does not exist yet. Derived repositories do not use the RG04 tool: they receive the reusable automation of TC04 with the template.

## C4 — Container view (template source)

```mermaid
flowchart TB
  subgraph Repo[Template source repository]
    EP[Entrypoints\nbootstrap.sh / deploy.sh]
    RT[automation/runtime\npinned Ansible environment]
    AN[automation/ansible\nplaybooks, roles, handlers]
    PF[automation/profiles]
    SC[automation/schemas + contracts/]
    POL[policy/]
    ARC[architecture/\nprinciples, ADR, C4, ownership]
    TPLD[template/\nmanifest, canonical planning manifest]
    SETB[template/\nsettings baseline]
    GHA[scripts/github/\nTC04, reusable automation\nfor derived repositories]
    TST[tests/]
    WF[.github/]
  end
  subgraph Ext[Outside the reusable tree]
    RG04X[RG04 planning tool\ngh CLI plan/apply/verify]
    OPSX[(Repository-specific plans,\nobserved state, evidence)]
  end
  subgraph GHN[GitHub native]
    API[Repository APIs\nissues, milestones, relations]
    PRJX[[Projects]]
  end
  EP --> RT --> AN
  AN --> PF
  AN --> SC
  POL --> SC
  WF --> TST --> AN
  TPLD --> SC
  SETB --> SC
  GHA --> TPLD
  TPLD -. merged manifest at exact commit .-> RG04X
  RG04X -. test environment in phase 1,\ndevelopment repository in phase 2 .-> API
  RG04X -. same binding .-> PRJX
  RG04X -. writes .-> OPSX
  GHA -. in a derived repository only .-> API
  GHA -. in a derived repository only .-> PRJX
  classDef designed stroke-dasharray: 5 5
  class EP,RT,AN,PF,POL,GHA,RG04X,PRJX designed
```

A dashed border marks a component that is designed and does not exist yet. Of `automation/schemas + contracts/` only `contracts/` exists, of `tests/` only the fixtures, and of `.github/` only the issue and pull request templates. *Projects* stands for the Project of the repository concerned, which exists only after its authorized creation.

**Planning components (decision GATE-2).** Inside the repository tree, `scripts/github/` is the only place for reusable GitHub metadata automation (ADR-0030). The RG04 tool for the development repository is not part of the tree. Infrastructure automation remains entirely in `automation/ansible/`.

| Component | Responsibility | Location | Status |
|---|---|---|---|
| Canonical planning manifest | Only normative source for work package definitions and planning | `template/planning/` in Git | Defined; used for execution only after merge, at an exact commit |
| RG04 planning tool | Materializes the backlog of the development repository; bound to one authorized repository and Project | Outside the tree | Designed, not implemented |
| RG04 test environment | Temporary private repository and Project with synthetic data for phase 1 (GATE-3) | GitHub, separate from the development repository | Designed, not created; every creation, change and deletion needs separate authorization |
| GitHub Projects and repository APIs | Native planning functions; show and store operational state | GitHub | Functions provided by GitHub; objects exist only after authorized materialization |
| TC04 automation | Reusable planning automation for derived repositories | `scripts/github/` in the tree | Designed, not implemented; the directory does not exist |
| Operational plans and evidence | Repository-specific plans, observed state, readbacks and reports | Outside the tree ([Public information handling and evidence separation](03-security-and-privacy.md#public-information-handling-and-evidence-separation)) | Created only by authorized execution |

The RG04 tool reads the manifest and is not a source of normative state. It is run when authorized and is no permanent service. Both stages meet the same contract ([GitHub automation contract](05-contracts-and-capabilities.md#github-automation-contract)). Acceptance of the RG04 tool does not implement or accept TC04.

## Deployment views

```mermaid
flowchart LR
  subgraph Single[Single-node profile]
    C1[Control = target\nlocal connection, no SSH] --> S1[Services A, B]
  end
  subgraph Multi[Multi-node profile]
    C2[Control node\nAnsible runtime] -->|SSH, pre-registered host keys,\nautomation account| N1[Node A]
    C2 -->|same| N2[Node B]
    EPX{{Logical endpoint}} --> N1
    EPX -. cutover .-> N2
  end
```

## Capability and instance status model

- **Capability development status (template)**: `designed` → `implemented` → `validated`; or `unsupported`. This status is a general, informative summary. Eligibility for production use or public exposure follows **exclusively** from the validation matrix ([Validation matrix and eligibility](05-contracts-and-capabilities.md#validation-matrix-and-eligibility)): PASS records for the exact combination of capability set, provider, OS, architecture, topology, template release and configuration (SEL-05).
- **Instance status**: `proposed` → `selected` → `implemented` → `accepted` → `operational` → `decommissioned`; only in the instance repo.
- **Template status**: `uncertified` → `candidate` (snapshot in candidate template) → `certified` (TC06, official source). The official source remains `uncertified` until all mandatory acceptance criteria are PASS.

## Capability catalog

All capabilities now have status **`designed`**. Candidate providers are candidates, not a choice.

| Capability | WPs | Candidate providers |
|---|---|---|
| CORE | EA, RG, CR, AF, BF, DF, FA01 | GitHub native, GitHub Actions, ansible-core |
| NET | NF01–NF13 | Netplan, nftables, Unbound, chrony/NTS, Squid (optional) |
| IDT | IT01–IT05 | System-native accounts, existing IdP, age/SOPS, external vault |
| SYS | SS01–SS06 | CIS profiles, USG (where supported/authorized), AppArmor, auditd |
| CMP | CO01–CO06 | systemd native, Podman/Quadlet rootless |
| DAT | DS01–DS06 | Per system need |
| OBS | OB01–OB06 | journald, logrotate; OpenTelemetry optional |
| RES | RR01–RR06 | Per system need |
| APP | AE01–AE06 | Native toolchain per instance ADR |
| OPS | OL01–OL06 | GitHub Project (planning), external confidential storage |
| TPL | TC01–TC06 | GitHub native |
| INIT | Assignment 14 A–D | gh CLI (ADR-0016) |

## Repository structure

Only directories with actual content are created (P-28).

```text
.
├── LICENSE                     # RG02 — Apache-2.0 [A]
├── README.md                   # RG01
├── SECURITY.md                 # RG02
├── CONTRIBUTING.md             # RG03
├── CHANGELOG.md                # CR04
├── bootstrap.sh                # BF01
├── deploy.sh                   # DF01
├── architecture/               # EA01–EA06 (principles, C4, threat model, requirements, ADR, ownership)
├── contracts/                  # EA05 — JSON Schema
├── policy/                     # CR02/CR03
├── automation/
│   ├── runtime/                # AF02 — lockfile, trust boundary TB-0–TB-4
│   ├── ansible/                # AF01+
│   ├── profiles/               # AF04
│   └── schemas/                # AF03
├── scripts/
│   └── github/                 # TC04 — reusable planning automation (ADR-0016/0030), does not exist yet; the RG04 tool stays outside the tree
├── tests/
├── docs/governance/            # execution-contract, DoR/DoD, gate acceptance policy
├── template/
│   ├── manifest.json           # EA05 — capability manifest, status designed
│   ├── planning/               # RG04 — normative planning manifest, generic
│   └── settings-baseline.json  # RG04 — settings baseline, status Proposed; JSON with JSON Schema (OD-03), values OD-09
├── platform/                   # only when CAP-APP is selected
└── .github/
```

Of these directories only `.github/` (issue and pull request templates), `architecture/`, `contracts/`, `docs/governance/`, `template/` (capability manifest, planning manifest and settings baseline) and `tests/fixtures/` exist. The other directories are created by their responsible work packages when they have real content.
