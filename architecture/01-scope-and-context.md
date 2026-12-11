# Architecture Scope and Context

| Attribute | Value |
|---|---|
| Work package | EA01 |
| Document version | 1.0.0 |
| Status | Architecture accepted at G01; this publication is pending G02 acceptance |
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
    PRJ[[Private Project\nEngineering Roadmap]]
    INST[(Derived system repo\nper instance)]
  end
  VM[[Isolated test VMs]]
  TGT[[Target hosts of derived system\noutside template scope]]
  Owner -->|PR, decisions, ADR| TPL
  Reviewer -->|review| TPL
  Contrib -->|fork PR, unprivileged| TPL
  TPL -. candidate snapshot .-> CAND
  CAND -. end-to-end template test .-> INST
  TPL -->|after TC06: Use this template + assignment 14| INST
  TPL -. planning via gh CLI .-> PRJ
  TPL -->|CI tests| VM
  INST -->|Ansible bootstrap/deploy| TGT
```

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
    TPLD[template/\nmanifest, planning manifest,\nsettings baseline]
    GHA[scripts/github/\ngh CLI plan/apply/verify]
    TST[tests/]
    WF[.github/]
  end
  EP --> RT --> AN
  AN --> PF
  AN --> SC
  POL --> SC
  WF --> TST --> AN
  TPLD --> SC
  GHA --> TPLD
```

`scripts/github/` is the only place for GitHub metadata automation (ADR-0030); infrastructure automation remains entirely in `automation/ansible/`.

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
│   └── github/                 # TC04 — gh CLI plan/apply/verify (ADR-0016/0030)
├── tests/
├── docs/governance/            # execution-contract, DoR/DoD, gate acceptance policy
├── template/
│   ├── manifest.json           # EA05 — capability manifest, status designed
│   ├── planning/               # RG04 — normative planning manifest, generic
│   └── (settings baseline)     # RG04 — required artifact; format not decided, does not exist yet
├── platform/                   # only when CAP-APP is selected
└── .github/
```

This publication creates only `architecture/`, `contracts/`, `docs/governance/`, `template/manifest.json` and `tests/fixtures/`. The other directories are created by their responsible work packages when they have real content.
