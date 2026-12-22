# Contracts and Capability Architecture

| Attribute | Value |
|---|---|
| Work package | EA05 |
| Document version | 1.0.0 |
| Status | Architecture accepted at G01; acceptance of a publication at G02 is repository-specific, see [Acceptance status](README.md#acceptance-status) |
| Purpose | Contract definitions, resource ownership, capability manifest, dependency and profile model, selection rules, validation matrix and runtime contracts |

## Contract definitions

All machine-readable registers, the capability manifest and the generic runtime contracts are defined as JSON Schema (draft 2020-12) in [`contracts/`](../contracts/).

Three things are deliberately kept apart:

| Subject | Status |
|---|---|
| Serialization of the published architecture registers, manifest and fixtures | JSON, chosen for this publication because it is parsed by the Python standard library |
| Configuration language of future infrastructure configuration (inventories, profiles, variables) | Not decided; ADR-0010 remains Proposed. The use of JSON here does not decide it |
| Contract validation | JSON Schema draft 2020-12 for every contract and register, independent of the serialization of the instance |

| Schema | Validates |
|---|---|
| [`capability-manifest.schema.json`](../contracts/capability-manifest.schema.json) | [`template/manifest.json`](../template/manifest.json) |
| [`selection-fixtures.schema.json`](../contracts/selection-fixtures.schema.json) | [`tests/fixtures/selection-examples.json`](../tests/fixtures/selection-examples.json) |
| [`profile.schema.json`](../contracts/profile.schema.json) | A system profile |
| [`validation-record.schema.json`](../contracts/validation-record.schema.json) | One validation matrix record |
| [`planning-manifest.schema.json`](../contracts/planning-manifest.schema.json) | Planning manifest for GitHub ([Planning model](06-verification-and-acceptance.md#planning-model-materialized-at-g03)) |
| [`settings-baseline.schema.json`](../contracts/settings-baseline.schema.json) | [`template/settings-baseline.json`](../template/settings-baseline.json) (repository settings; platform-specific, not a core contract) |
| [`requirements-register.schema.json`](../contracts/requirements-register.schema.json) | [`registers/requirements.json`](registers/requirements.json) |
| [`adr-register.schema.json`](../contracts/adr-register.schema.json) | [`registers/adrs.json`](registers/adrs.json) |
| [`decision-register.schema.json`](../contracts/decision-register.schema.json) | [`registers/decisions.json`](registers/decisions.json) |
| [`principles-register.schema.json`](../contracts/principles-register.schema.json) | [`registers/principles.json`](registers/principles.json) |
| [`work-packages.schema.json`](../contracts/work-packages.schema.json) | [`registers/work-packages.json`](registers/work-packages.json) |
| [`resource-ownership.schema.json`](../contracts/resource-ownership.schema.json) | [`registers/ownership.json`](registers/ownership.json) |
| [`capability-provider.schema.json`](../contracts/capability-provider.schema.json) | Runtime contract: capability and provider, exclusively owned resources, required capabilities, compatibility, lifecycle |
| [`service-interface.schema.json`](../contracts/service-interface.schema.json) | Runtime contract: service identity, placement, logical endpoints, protocols and ports, transport security, authentication |
| [`health-readiness.schema.json`](../contracts/health-readiness.schema.json) | Runtime contract: the single health and readiness contract |
| [`contract-coverage.schema.json`](../contracts/contract-coverage.schema.json) | [`registers/contract-coverage.json`](registers/contract-coverage.json) |
| [`contract-fixtures.schema.json`](../contracts/contract-fixtures.schema.json) | [`tests/fixtures/contract-examples.json`](../tests/fixtures/contract-examples.json) |

## Runtime contract coverage

The generic runtime contracts define interfaces only. They contain no concrete provider, PKI, service discovery, deployment or infrastructure implementation (REQ-CTR-002). Related concepts are combined in three schemas for cohesion. Every concept has at least one positive and one negative synthetic fixture.

| Concept | Authoritative schema | JSON pointers | Responsible WP | Implementing WPs | Requirements | Verification | Fixtures (+ / −) |
|---|---|---|---|---|---|---|---|
| capability/provider | capability-provider.schema.json | `/properties/capability`<br>`/properties/provider` | EA05 | AF03 | REQ-CTR-001, REQ-CTR-002 | VT-CTR-001, VT-CTR-002 | C-P01 / C-N11 |
| identity | service-interface.schema.json | `/properties/identity` | EA05 | AF07 | REQ-CTR-001 | VT-CTR-001 | C-P03 / C-N02 |
| endpoint and placement | service-interface.schema.json | `/properties/endpoints`<br>`/properties/placement` | EA05 | DF03 | REQ-CTR-001 | VT-CTR-001 | C-P03, C-P04 / C-N09 |
| protocol and ports | service-interface.schema.json | `/$defs/endpoint/properties/protocol`<br>`/$defs/endpoint/properties/port`<br>`/$defs/endpoint/properties/transport_security` | EA05 | DF03 | REQ-CTR-001 | VT-CTR-001 | C-P03 / C-N01, C-N07 |
| authentication | service-interface.schema.json | `/$defs/endpoint/properties/authentication`<br>`/properties/identity/properties/credential` | EA05 | AF07 | REQ-CTR-001 | VT-CTR-001 | C-P03, C-P04 / C-N08 |
| resource ownership | capability-provider.schema.json, resource-ownership.schema.json | `/properties/owns`<br>`/properties/resources` | EA05 | AF05 | REQ-CTR-001, REQ-ARC-005 | VT-CTR-001, VT-ARC-005 | C-P01 / C-N10 |
| lifecycle | capability-provider.schema.json | `/properties/lifecycle` | EA05 | DF03 | REQ-CTR-001 | VT-CTR-001 | C-P01, C-P02 / C-N04, C-N06 |
| health and readiness | health-readiness.schema.json | `/properties/checks`<br>`/properties/readiness_dependencies` | EA05 | AF06 | REQ-CTR-001, REQ-CTR-003 | VT-CTR-001, VT-CTR-003 | C-P05 / C-N05 |
| compatibility | capability-provider.schema.json | `/properties/compatibility` | EA05 | TC01 | REQ-CTR-001 | VT-CTR-001 | C-P01 / C-N03 |

Rules encoded in the contracts: credentials are referenced, never embedded; every lifecycle operation is idempotent; stateful relocation requires a data consistency check and a recovery procedure (P-53); external or public plaintext or anonymous access requires an explicit justification (no silent exceptions); group placement names its group; at least one readiness check exists.

## Resource ownership

Every managed resource has exactly one owner (ADR-0023): a work package, or the operator for operator-owned GitHub fields. Consumers have read or use access through the owner's contract and never modify the resource directly. Each consumer relation states its phase (initial, runtime, lifecycle) and its ordering:

- **build**: the owner is a predecessor of the consumer in the work package graph;
- **acceptance**: the owner is accepted before the consumer's Epic is accepted, but there is no build dependency;
- **lifecycle**: use after both are active, across the stated lifecycle boundary.

Build and acceptance relations never create a cycle with the work package graph (machine-checked).

| Resource | Owner | Lifecycle boundary | Consumers (phase, ordering, access) | Rule | Decision |
|---|---|---|---|---|---|
| Initial trust anchors (TB-0) | AF02 | Verified before runtime acquisition; read-only afterwards; never provided by AF07 | BF01 (initial, build, use) | Independently verified anchors from the image and the owner-approved release; never modified by any work package | B-16 |
| Ansible runtime (virtual environment and lockfile) | AF02 | Acquired and activated through TB-1 to TB-4; consumers use the activated runtime only | AF03 (runtime, build, use); BF01 (runtime, build, use); DF01 (runtime, build, use) | Only AF02 acquires, verifies and activates the runtime | ADR-0011 |
| Common managed trust contract and system truststore | AF07 | Exists only after AF07 is active (TB-5); trust expansion, rotation and revocation only through AF07 | BF01 (runtime, build, use); NF04 (runtime, build, use); IT03 (runtime, build, use); AF02 (lifecycle, lifecycle, read) | Sole owner; consumers declare trust needs through the trust contract and never write the truststore | B-16 |
| Host and shared-resource locks and lock records | AF05 | Held for the duration of one mutating run; unknown execution state persists until resolved | BF02 (runtime, build, use); BF03 (runtime, build, use); DF01 (runtime, build, use); DF03 (runtime, build, use); AF08 (runtime, build, use); AF09 (runtime, build, use) | Unknown execution state blocks conflicting runs; connection loss alone does not prove that a run has stopped; consumers acquire and release through the AF05 contract only; no automatic unsafe removal or forced recovery without authorization | B-30 |
| Capability manifest | EA05 | Changed only through reviewed pull requests | CR02 (runtime, build, read); TC01 (runtime, build, read) | Single source of capabilities, dependencies, profiles, selection rules and validation matrix | B-24 |
| Requirements, ADR and decision registers | EA04 | Changed only through reviewed pull requests | EA06 (runtime, build, read); RG04 (runtime, build, read); CR02 (runtime, build, read) | Stable identifiers; consumers read only | ADR-0026 |
| Evidence key catalogue and acceptance policy | EA06 | Changed only through reviewed pull requests | RG03 (runtime, build, read); CR06 (runtime, build, read); FA01 (runtime, build, read) | Evidence keys only in Git; evidence in GitHub-native records | B-28 |
| Tool-managed GitHub planning fields | RG04 | Changed only by apply of an accepted plan | TC04 (runtime, build, use) | Title, managed body block, issue type, milestone, parent and dependencies; changed only through plan, apply and verify | B-27 |
| Operator-owned GitHub fields | OPERATOR | Initialized at creation only; afterwards owned by the operator | RG04 (runtime, lifecycle, read) | Status, open/closed, assignees, Priority and comments are never modified by automation without explicit per-action authorization | B-27 |

**Bootstrap locking (decision B-30):** AF05 is an explicit build dependency of BF02. BF02 does not execute mutating bootstrap phases unless the AF05 locking mechanism is available and a valid applicable lock has been acquired; there is no separate bootstrap lock. AF05 remains the sole owner of host and shared-resource locking.

## Capability manifest

The machine-readable manifest (`template/manifest.json`, all statuses `designed`) is drawn up in **EA05**, together with the schema, the dependency types and the selection rules. CR02 validates it in CI. TC01 adds certification data (required tests, support matrix per capability); it does not redefine the manifest.

Capability selection never grants installation authorization. Installation of any selected capability requires its own authorized work package.

## Dependency model

| Type | Meaning | Form | Must be acyclic |
|---|---|---|---|
| **Build** | Capability uses code/contracts of another in order to be built | Always valid | Yes |
| **Runtime** | Capability needs the other in order to run | Always valid | Yes |
| **Conditional** | Runtime dependency that applies only if profile attributes are true | `cap → dep when [attributes]` | Yes (union of all conditions) |
| **Acceptance** | Capabilities are accepted together in one gate; no build or run order | Undirected group | N.A. |

There are no unconditional runtime dependencies between L2–L4 capabilities: all exist only conditionally. That keeps selections minimal.

| Capability | Name | Layer | Obligation | Build | Conditional (runtime) |
|---|---|---|---|---|---|
| CORE | Mandatory engineering foundation (L1) | L1 | Mandatory | — | — |
| NET | Network Foundation | L2 | Conditionally mandatory | CORE | SYS when production; IDT when production+multi_node |
| IDT | Identity & Trust | L2 | Conditionally mandatory | CORE | — |
| SYS | System Security | L2 | Conditionally mandatory | CORE | — |
| CMP | Compute | L2 | Optional | CORE | SYS when production; NET when networked; IDT when production |
| DAT | Data & Storage | L2 | Conditionally mandatory | CORE | IDT when remote_data_access; NET when remote_data_access |
| OBS | Observability | L2 | Conditionally mandatory | CORE | — |
| RES | Resilience & Recovery | L2 | Conditionally mandatory | CORE | DAT when stateful; IDT when production; OBS when production |
| APP | Application Engineering | L3 | Optional | CORE | CMP when deploy_workload; DAT when stateful |
| OPS | Operations & Lifecycle | L4 | Conditionally mandatory | CORE | OBS when production; RES when stateful+production; SYS when production |
| TPL | Template Certification | L5 | Mandatory before template flag | CORE | — |
| INIT | System Repo Initialization | L6 | Mandatory per instance | CORE | — |

Acceptance groups:

| Group | Capabilities | When | Note |
|---|---|---|---|
| AG-01 | DAT, RES | stateful | Accept data and recovery together for stateful systems |

Acceptance dependencies (gate accepted beforehand; no build or installation relation):

| Capability | Required gate | Note |
|---|---|---|
| NET | G06 | Core acceptance before capability acceptance |
| IDT | G06 | Core acceptance before capability acceptance |
| SYS | G06 | Core acceptance before capability acceptance |
| CMP | G06 | Core acceptance before capability acceptance |
| DAT | G06 | Core acceptance before capability acceptance |
| OBS | G06 | Core acceptance before capability acceptance |
| RES | G06 | Core acceptance before capability acceptance |
| APP | G06 | Core acceptance before capability acceptance |
| OPS | G06 | Core acceptance before capability acceptance |
| TPL | G06 | Core acceptance before capability acceptance |
| INIT | G-TC06 | Real instances; test mode within TC05 requires only TC04 + candidate snapshot |

```mermaid
flowchart LR
  CORE --> NET
  CORE --> IDT
  CORE --> SYS
  CORE --> CMP
  CORE --> DAT
  CORE --> OBS
  CORE --> RES
  CORE --> APP
  CORE --> OPS
  CORE --> TPL
  CORE --> INIT
  SYS -. production .-> NET
  IDT -. production+multi_node .-> NET
  SYS -. production .-> CMP
  NET -. networked .-> CMP
  IDT -. production .-> CMP
  IDT -. remote_data_access .-> DAT
  NET -. remote_data_access .-> DAT
  DAT -. stateful .-> RES
  IDT -. production .-> RES
  OBS -. production .-> RES
  CMP -. deploy_workload .-> APP
  DAT -. stateful .-> APP
  OBS -. production .-> OPS
  RES -. stateful+production .-> OPS
  SYS -. production .-> OPS
```

Solid line = build; dashed = conditional. For building, INIT depends only on CORE; the requirement that the template is certified (G-TC06) is an acceptance dependency, not an installation of CAP-TPL in an instance. DAT and RES have **no** mutual build relation; RES → DAT applies only with `stateful` (RES makes backups via the DS05 interface). Their joint acceptance is AG-01.

## Profile model and selection rules

The profile distinguishes the network aspects separately. **Multi-node requires internal connectivity, but no external ingress, egress or public exposure.** Default deny continues to apply: every system with any network connectivity selects CAP-NET (SEL-01), even if it is fully isolated.

| Attribute | Meaning |
|---|---|
| `internal_connectivity` | Network traffic between the system's own nodes/services within the system |
| `multi_node` | More than one node |
| `ingress_external` | Incoming traffic from outside the system |
| `egress_external` | Outgoing traffic to outside the system |
| `public_exposure` | Reachable from public networks (internet) |
| `isolated` | No external ingress or egress (air-gapped or closed segment) |
| `production` | Production use |
| `stateful` | Stores data that requires recovery |
| `remote_data_access` | Data is accessed over the network |
| `deploy_workload` | Rolls out a workload |
| `networked` (derived) | System has some network connectivity: any of internal_connectivity, ingress_external, egress_external |

| Profile constraint | If | Requires true | Requires false | Note |
|---|---|---|---|---|
| PC-MN | multi_node | internal_connectivity | — | Multi-node requires internal connectivity; it does not require external or public exposure |
| PC-PUB | public_exposure | ingress_external | — | Public exposure is a form of external ingress |
| PC-ISO | isolated | — | ingress_external, egress_external, public_exposure | Isolated excludes external ingress, egress and public exposure |
| PC-RDA | remote_data_access | networked | — | Remote data access requires network connectivity |

| Rule | When (all true) | Requires |
|---|---|---|
| SEL-01 | networked | NET |
| SEL-02 | production | SYS, IDT, OPS |
| SEL-03 | production+multi_node | IDT |
| SEL-04 | stateful | DAT, RES |
| SEL-06 | always | CORE, INIT |
| SEL-07 | public_exposure | SYS |

- **SEL-05** (eligibility): with `production` or `public_exposure`, every required runtime capability (all except TPL and INIT) must have a PASS record in the validation matrix for exactly the chosen provider, OS, architecture, topology (`single`/`multi`), template release and configuration of the target, validated as part of exactly the required capability set ([Validation matrix and eligibility](#validation-matrix-and-eligibility)).
- **SEL-07** (decision B-29, Accepted): `public_exposure` requires CAP-SYS regardless of production status. CAP-NET is already required through SEL-01.
- **Computation:** required = all applicable SEL rules ∪ requested capabilities, then closed under build and applicable conditional dependencies. Excluding a required capability is an error. An invalid profile is refused before selection. No generic bypass.
- **Isolated profile:** CAP-NET then manages only internal connectivity; external DNS upstreams, external NTS sources and the forward proxy are not applicable. Authenticated time requires an internal NTS source; until one exists, the time trust level remains `bounded` ([Initial trust boundary](03-security-and-privacy.md#initial-trust-boundary)).

## Positive and negative examples

| Ex. | Description | Profile (true) | Requested | Excluded | Eligibility | Expected |
|---|---|---|---|---|---|---|
| X1 | Stateless production, single-node, public | ingress_external+egress_external+public_exposure+production | — | — | — | Requires: CORE, INIT, NET, SYS, IDT, OPS, OBS; absent: DAT, RES |
| X2 | Stateful production, multi-node, remote data | internal_connectivity+multi_node+ingress_external+egress_external+production+stateful+remote_data_access | — | — | — | Requires: CORE, INIT, NET, SYS, IDT, OPS, OBS, DAT, RES |
| X3 | Local development environment without network | — | — | — | — | Requires: CORE, INIT; absent: NET, DAT, RES, OPS |
| X4 | Stateful, non-production, no network | stateful | — | — | — | Requires: CORE, INIT, DAT, RES; absent: OBS, OPS, IDT, NET |
| X5 | App skeleton with workload, non-production | ingress_external+egress_external+deploy_workload | APP | — | — | Requires: CORE, INIT, NET, APP, CMP; absent: DAT, SYS |
| X6 | Fully isolated multi-node production system | internal_connectivity+multi_node+isolated+production | — | — | — | Requires: CORE, INIT, NET, SYS, IDT, OPS, OBS; absent: DAT, RES |
| X7 | Public demo, non-production | ingress_external+public_exposure | — | — | — | Requires: CORE, INIT, NET, SYS; absent: OPS, IDT, OBS |
| X8 | Production eligibility with matching validation matrix (fixture) | ingress_external+egress_external+public_exposure+production | — | — | FIX-A → OS-A/amd64/single/1.0.0/CFG-A | Requires: CORE, INIT, NET, SYS, IDT, OPS, OBS |
| X9 | Public non-production demo with a validated security baseline for its combination (fixture) | ingress_external+public_exposure | — | — | FIX-C → OS-A/amd64/single/1.0.0/CFG-A | Requires: CORE, INIT, NET, SYS; absent: OPS, IDT, OBS |
| N1 | Stateful production, RES excluded | ingress_external+production+stateful | — | RES | — | Error: MISSING:RES |
| N2 | Production with current (empty) validation matrix | ingress_external+egress_external+public_exposure+production | — | — | CURRENT → OS-A/amd64/single/1.0.0/CFG-A | Error: NOT_VALIDATED:CORE, NOT_VALIDATED:IDT, NOT_VALIDATED:NET, NOT_VALIDATED:OBS, NOT_VALIDATED:OPS, NOT_VALIDATED:SYS |
| N3 | Multi-node without internal connectivity | multi_node | — | — | — | Error: PROFILE:PC-MN |
| N4 | Unknown capability requested | — | FOO | — | — | Error: UNKNOWN:FOO |
| N5 | Production, SYS excluded | production | — | SYS | — | Error: MISSING:SYS |
| N6 | Isolated but with external ingress | ingress_external+isolated | — | — | — | Error: PROFILE:PC-ISO |
| N7 | NET validation for an older release than the target (fixture) | ingress_external+egress_external+public_exposure+production | — | — | FIX-B → OS-A/amd64/single/1.0.0/CFG-A | Error: NOT_VALIDATED:NET |
| N8 | Validation only amd64, target arm64 (fixture) | ingress_external+egress_external+public_exposure+production | — | — | FIX-A → OS-A/arm64/single/1.0.0/CFG-A | Error: NOT_VALIDATED:CORE, NOT_VALIDATED:IDT, NOT_VALIDATED:NET, NOT_VALIDATED:OBS, NOT_VALIDATED:OPS, NOT_VALIDATED:SYS |
| N9 | Public exposure without external ingress | public_exposure | — | — | — | Error: PROFILE:PC-PUB |
| N10 | Public non-production demo with the current (empty) validation matrix | ingress_external+public_exposure | — | — | CURRENT → OS-A/amd64/single/1.0.0/CFG-A | Error: NOT_VALIDATED:CORE, NOT_VALIDATED:NET, NOT_VALIDATED:SYS |
| N11 | Public non-production demo with SYS excluded | ingress_external+public_exposure | — | SYS | — | Error: MISSING:SYS |
| N12 | Production with capabilities validated only individually, not as a combination (fixture) | ingress_external+egress_external+public_exposure+production | — | — | FIX-D → OS-A/amd64/single/1.0.0/CFG-A | Error: NOT_VALIDATED:CORE, NOT_VALIDATED:IDT, NOT_VALIDATED:NET, NOT_VALIDATED:OBS, NOT_VALIDATED:OPS, NOT_VALIDATED:SYS |

X1 is the regression test for the stateless rule: a stateless production system with CAP-OPS installs **no** Data & Storage Foundation. X6 shows a fully isolated multi-node system without external or public exposure; N3, N6 and N9 refuse invalid network profiles; X8, N2, N7 and N8 test eligibility against the validation matrix. X7, X9, N10 and N11 are the positive and negative verification of SEL-07; N12 shows that capabilities validated individually are not eligible as a combination.

## Public exposure safety conditions (decision B-29)

| Condition | Verification |
|---|---|
| Public exposure always selects System Security (SEL-07); excluding SYS is an error | X7 (positive), N11 (negative) |
| Public exposure is permitted only when the applicable security baseline is validated for the exact combination (SEL-05) | X9 (positive), N10 (negative) |
| Public development, test and demonstration environments are not exempt | X7, X9, N10 and N11 are non-production profiles |
| Public exposure is never enabled automatically during bootstrap or deployment | Acceptance criteria of BF and DF work packages; default deny (SEL-01, P-05) |
| Security controls follow the actual profile and threat model; there is no obligation to implement every available hardening mechanism | Review against the threat model |
| No paid security services, no unsupported compliance claims and no silent exceptions | Review |

## Validation matrix and eligibility

The general development status says nothing about a concrete target environment. Therefore there is a validation matrix: one record per proven combination.

Dimensions: `cap`, `provider`, `os`, `arch`, `topology`, `release`, `configuration`, `selection`, plus `result` (PASS) and `evidence` (evidence key).

Current validation matrix: **0 records**. Nothing has been validated; no selection is eligible for production or public exposure.

Synthetic fixtures (tests only, not validation evidence):

| Fixture | Capability | Provider | OS | Arch | Topology | Release | Configuration | Selection | Result |
|---|---|---|---|---|---|---|---|---|---|
| FIX-A | CORE | core | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-A | IDT | provider-idt-a | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-A | NET | provider-net-a | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-A | OBS | provider-obs-a | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-A | OPS | provider-ops-a | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-A | SYS | provider-sys-a | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-B | CORE | core | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-B | IDT | provider-idt-a | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-B | NET | provider-net-a | OS-A | amd64 | single | 0.9.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-B | OBS | provider-obs-a | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-B | OPS | provider-ops-a | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-B | SYS | provider-sys-a | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+IDT+NET+OBS+OPS+SYS | PASS |
| FIX-C | CORE | core | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+NET+SYS | PASS |
| FIX-C | NET | provider-net-a | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+NET+SYS | PASS |
| FIX-C | SYS | provider-sys-a | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE+NET+SYS | PASS |
| FIX-D | CORE | core | OS-A | amd64 | single | 1.0.0 | CFG-A | CORE | PASS |
| FIX-D | IDT | provider-idt-a | OS-A | amd64 | single | 1.0.0 | CFG-A | IDT | PASS |
| FIX-D | NET | provider-net-a | OS-A | amd64 | single | 1.0.0 | CFG-A | NET | PASS |
| FIX-D | OBS | provider-obs-a | OS-A | amd64 | single | 1.0.0 | CFG-A | OBS | PASS |
| FIX-D | OPS | provider-ops-a | OS-A | amd64 | single | 1.0.0 | CFG-A | OPS | PASS |
| FIX-D | SYS | provider-sys-a | OS-A | amd64 | single | 1.0.0 | CFG-A | SYS | PASS |

- A record arises only from an accepted gate (G-<CAP> or G-TC06) with an evidence key. The matrix is stored as data in the manifest; the check is a lookup on exact equality in the same validation step as the selection rules (no separate engine).
- No derivation between versions or architectures: a record for release 0.9.0 or `amd64` does not apply to 1.0.0 or `arm64` (N7, N8).
- TPL and INIT are exempt: they do not run on target hosts.
- **Combination, not individual capability (decision B-24):** a record proves only the capability set in its `selection` field. A capability validated on its own is not proof that an arbitrary combination is safe (N12).
- **Configuration:** the `configuration` dimension identifies the validated configuration baseline. Its content and the interoperability verification are defined by EA05 at the appropriate engineering stage.
- **Public exposure:** the eligibility check also applies to non-production profiles with `public_exposure` (B-29; X9, N10).
- **Target admission comes first:** a concrete target must be admitted to the approved support scope before eligibility or mutation authorization is considered ([Target admission](04-requirements-and-decisions.md#target-admission)). Admission is not validation, and a validation record never admits an unsupported platform. The platform names in the eligibility fixtures (OS-A) are synthetic and are not admitted.
- The validation matrix stays empty until genuine technical evidence exists. Synthetic fixtures are never validation evidence.

## Template certification strategy

```mermaid
flowchart LR
  TC01 --> TC02 --> TC03 --> TC04 --> TC05 --> TC06
  TC05 -. only after separate authorization .-> CAND[(Disposable candidate template)]
  CAND --> T14[Assignment 14 in test mode\n2x, negative cases]
  T14 --> EV[Evidence]
  EV --> TC06
  TC06 --> FLAG[is_template=true\nofficial source only]
  FLAG --> P14[Assignment 14 production instances]
```

- **TC05** creates, exclusively after future separate authorization, a **disposable candidate template** with the content of the official source at an exact candidate SHA. Only the candidate gets `is_template=true`. On it, assignment 14 is executed end-to-end in test mode ("Use this template", new root commit, nothing operational inherited, 2× without duplicates, negative selections, release dry run).
- Assignment 14 in **test mode** requires TC04 and a candidate snapshot, **not** TC06. Assignment 14 for **real instances** requires TC06.
- **TC06** certifies the official source on the basis of the candidate evidence on the same content (identical tree SHA). Only then `is_template=true` on the official source.
- The official source remains `uncertified` until all mandatory criteria are PASS. Deleting the candidate requires its own permission.
- **No test repository is created now.**

## Locking and connection loss

**Principle:** on connection loss it is **not** assumed that the remote process has terminated. An Ansible task can continue running on the target after the SSH session has dropped.

| Aspect | Elaboration |
|---|---|
| Lock record | Per target a host-local lock (flock semantics) plus a lock record with run ID, control node, process ID, start time and last heartbeat. No distributed lock service |
| Shared resource | Lock and lock record on the owner host from the ownership register (ADR-0023) |
| Ordering | Always fixed ordering (sorted inventory name, then resource ID) → no deadlock |
| Connection loss | Status of that node becomes `execution_unknown`. All conflicting runs on that host and shared resources are blocked |
| Independent check | Via a new, read-only session: who holds the lock (lock holder according to the OS), is the process from the lock record alive, what does the run's status file say? |
| Outcome A: process alive | Remains `execution_unknown`/`running`; start nothing; observe until completion or operator decision |
| Outcome B: process gone, lock free | Status `stale`; first a read-only validation run (drift/readiness), only then new mutations |
| Outcome C: contradictory or unreadable | Remains blocked; operator decides |
| Forced recovery | Terminating the process or releasing the lock only with **explicit authorization** (operator, reason, run ID recorded), followed by full revalidation. Without authorization the automation refuses |
| Timeout | Bounded; on timeout fail closed, never force automatically |
| Claim | No global transaction; reported per node |

**Negative tests (AF05/AF10, REQ-AUT-013):** network interruption during a run while the remote process continues → second run refused; remote process subsequently terminated → `stale` and validation run required; attempt at forced release without authorization → refused; concurrent runs on a shared resource from two control nodes → one refused.

## Independent verification of idempotence

In addition to `changed=0` on the second Ansible run, a state snapshot is taken **outside of Ansible** (package list with versions, checksums of managed files, unit states, effective firewall rules if NET) before and after the second run and again after a reboot. Deviation = FAIL, even if Ansible reports `changed=0` (REQ-AUT-011).

## GitHub automation contract

**Order (normative):**

1. The planning manifest (`template/planning/`) is drafted, validated against the schema and **accepted via a PR**. Git is the authoritative source for work package definitions (REQ-GOV-013).
2. Only then is GitHub metadata materialized **from the merged manifest at an exact SHA**.
3. Deviations in GitHub relative to the manifest are reported, never silently corrected or deleted.

**Why not Ansible `uri`:** according to the review, `ansible.builtin.uri` does not support check mode and diff mode. A safe plan phase would then require custom logic. (Own verification in the upstream documentation: UNVERIFIED, to be performed in phase B.) Ansible-first remains in force for infrastructure; GitHub metadata is not infrastructure (ADR-0030).

| Mode | Behavior | Mutations |
|---|---|---|
| `plan` | Reads the manifest at the specified SHA and the current GitHub state. Determines per stable key: create / update / unchanged / conflict. Records for each existing object a **fingerprint of the initial state** (hash of the tool-managed fields plus `updatedAt`). Writes a plan file with manifest SHA, repository ID, Project ID, creation time and plan hash | None |
| `apply` | Requires a plan file and checks plan hash, manifest SHA, repository ID and Project ID. Re-reads the current state of each object and compares it with the fingerprint: if it differs, the plan is **stale** → stop without further mutations. Executes only planned create/update actions, never delete. Stops at the first error | Planned only |
| `verify` | Full readback against the manifest: missing or extra relations, duplicates, deviating managed fields, unresolvable evidence keys. Exit ≠ 0 on any deviation | None |

**Contract extension:**

| Requirement | Elaboration |
|---|---|
| Initial state before apply | Each object to be changed is re-read immediately before the mutation and compared with the plan fingerprint |
| Stale plan | Fingerprint deviation, different manifest SHA or plan older than the configured maximum age → fail closed; a new `plan` is required |
| Conflict | More than one object with the same stable key, or an object with a stable key outside the manifest → stop; manual decision |
| Safe resumption | Each action is idempotent per stable key. After an interrupted `apply`, a new `plan` yields only the remaining actions; objects already created are found via their marker and not created again |
| No duplicates | Before each create, the stable-key marker is searched for; found → no create. This alone does not protect concurrent runs |
| Concurrency | Conflicting concurrent `apply` runs against the same repository or Project are refused (decision B-27) |
| Uncertain outcome | After a connection loss or unclear response, the actual state is read back before any further change; a create is never repeated blindly (GATE-2) |
| Field ownership | **Tool-managed:** title, managed block in body (marker, description, requirements), issue type, milestone, parent, dependencies. **Operator-managed:** Status, open/closed, assignees, Priority, comments. Operator-managed fields are only initialized at creation (Status = Backlog, Priority = the approved initial value, in accordance with [Workflow](06-verification-and-acceptance.md#workflow)) and are thereafter never overwritten without explicit authorization confirmed per action |
| No engine | No database, no state file outside the plan file, no scheduler, no status automation |
| RG04 and TC04: plan format | Strict deterministic JSON with canonical serialization, identified by its exact SHA-256. Duplicate keys, unknown keys and floating-point values are rejected (OD-02) |
| RG04 and TC04: plan age | At most 30 minutes until the start of `apply`. Timestamps are in UTC; a clock anomaly is rejected. Current-state and identity validation still apply: the time limit does not replace stale-plan protection (OD-11) |
| RG04 and TC04: object provenance | A stable key in an issue created or altered by an unauthorized actor is a conflict; the object is not automatically adopted. Text markers alone are not sufficient: trusted provenance and identity are verified (OD-11) |
| RG04 and TC04: missing operator values | A missing Status or Priority after a partial failure needs a separately authorized recovery action where operator ownership or the original authorized initialization boundary is uncertain. Operator choices are not silently overwritten (OD-11) |
| RG04 and TC04: manifest acceptance | An executable plan requires explicit owner acceptance of the manifest, its exact merged commit and SHA-256, the correct repository binding and the applicable acceptance evidence. A draft pull request is never the operational normative baseline (OD-11) |
| RG04 and TC04: Project initialization | The initial Project configuration needs separate authorization before backlog materialization. Default workflows that can close issues or set Done are disabled and verified before the first operational item is added. Limitations of native workflow configuration stay explicit (OD-11) |

Rows that start with *RG04 and TC04* come from OD-02 and OD-11 and are mandatory for both stages. This does not authorize implementing TC04. Each stage needs its own verification against these rules; for TC04, the verification specification VT-TPL-002 names OD-02 and each of the five OD-11 rules, and only evidence of TC04 itself counts for it. OD-04, OD-05 and OD-07 are not extended to TC04. The coordination of concurrent runs between hosts is an accepted design direction only (OD-04), not an accepted mechanism.

**Implementation language:** gh CLI driven by a small script. Options: (a) Python, standard library only; (b) Bash with `jq`. Preference (a): testable, native JSON, no extra dependencies, falls within "Python only where necessary" [B-27].

**Two stages (decision GATE-2).** Both stages meet this complete contract. They differ in scope and reusability, not in safety.

| | RG04 | TC04 |
|---|---|---|
| Purpose | Materialize the backlog of the development repository | Reusable planning automation for derived repositories |
| Location | Outside the reusable tree, with its operational artifacts | In the template |
| Binding | One authorized repository and Project | Any repository and Project, explicitly bound by identity |
| Identification | Version and checksum, recorded in the evidence | Template release |
| Verification | Two phases ([Staged verification](06-verification-and-acceptance.md#staged-verification-of-the-planning-automation)) | Candidate template test, end to end (REQ-TPL-002) |
| Acceptance | As work package, before G03 is accepted | At G-TC05, on its own evidence |

G03 does not need TC04. TC04 may reuse parts of the RG04 tool, but acceptance of RG04 is not acceptance of TC04.

**Required acceptance tests for RG04 and TC04 (REQ-GOV-016, REQ-TPL-002).** A read-before-create check or a stable-key lookup alone is not proof of safe concurrent execution.

| Test | Setup | Expected result |
|---|---|---|
| Concurrent apply | Two `apply` runs of the same plan started simultaneously | Exactly one proceeds; the other is refused before any mutation; no duplicate object |
| Stale plan | An object is changed after `plan` | `apply` refuses before mutating that object; a new `plan` is required |
| Partial execution recovery | `apply` interrupted after some actions | A new `plan` contains only the remaining actions; `verify` passes after completion |
| Duplicate prevention | Concurrent `apply` and repeated `apply` with existing stable-key markers | Zero duplicates; second `apply` reports 0 mutations |
| Operator-owned fields | Status, assignees and open/closed changed manually after creation | Values unchanged after `apply` and `verify` |

RG04 executes these tests in phase 1, locally and in the isolated test environment; TC04 repeats them in the candidate template test. Faults are never injected into the development repository.

**Points that the design must define.** The RG04 and TC04 designs each state how they meet these minimum conditions:

| Point | Minimum condition |
|---|---|
| Protected boundary | All `apply` runs against the same repository or Project, whatever process or host starts them |
| Lock owner and identity | The lock names its run, plan, repository and Project |
| Concurrent process and concurrent host | The second run is refused before any change. A local process lock does not protect against another host |
| Duplicate prevention | The marker search is necessary but does not exclude a race between two creates |
| Stale plan | Current state is compared with the fingerprint immediately before each change |
| Changes by the operator or another tool | Reported as conflict; operator-owned values stay unchanged |
| Loss of the lock | The run stops before its next change |
| Crash and recovery | The lock is released only after it is established that the run has stopped |
| Uncertain outcome | The actual state is read back first; a create is never repeated blindly |
| Resumption | Only through a new plan and its authorization |

A design that relies on a single executor states how this is enforced, against which runs it does and does not protect, and how it still meets REQ-GOV-016. Permitting only one host or process by agreement is a narrower rule than REQ-GOV-016 and needs an owner decision.

The GitHub automation itself, and any locking it needs, is implemented by RG04 and TC04, not in this publication; no distributed locking service is introduced.
