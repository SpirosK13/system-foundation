# Requirements, ADRs and Decisions

| Attribute | Value |
|---|---|
| Work package | EA04 |
| Document version | 1.0.0 |
| Status | Architecture accepted at G01; acceptance of a publication at G02 is repository-specific, see [Acceptance status](README.md#acceptance-status) |
| Purpose | Requirements register, verification identifiers, ADR register, owner decisions, support matrix, target admission, service objectives framework and release policy |

## Requirements register

The machine-readable source is [`registers/requirements.json`](registers/requirements.json) (schema: [`requirements-register.schema.json`](../contracts/requirements-register.schema.json)). Every requirement has a stable ID, one verification specification (verification ID), a scope, a responsible capability, a responsible work package and a latest acceptance gate. Verification methods: T = test, I = inspection, A = analysis, D = demonstration, R = review.

### Core (L1)

| ID | Requirement | Scope | Capability | Responsible WP | Principles | Method | Verification ID | Latest gate |
|---|---|---|---|---|---|---|---|---|
| REQ-GOV-001 | Settings baseline recorded and verifiable via readback | Template source | CORE | RG04 | P-03, P-06 | I | VT-GOV-001 | G03 |
| REQ-GOV-002 | main exclusively via PR, squash, linear history, without bypass | Template source | CORE | OPD01 | P-01, P-32 | I | VT-GOV-002 | G00 |
| REQ-GOV-003 | v* tags cannot be modified/deleted; tag creation according to ADR-0005 | Template source | CORE | CR04 | P-07 | I | VT-GOV-003 | G06 |
| REQ-GOV-004 | Apache-2.0 LICENSE in root [A] | Core | CORE | RG02 | P-12 | I | VT-GOV-004 | G04 |
| REQ-GOV-005 | SECURITY.md describes private disclosure route | Core | CORE | RG02 | P-01, P-12 | I | VT-GOV-005 | G04 |
| REQ-GOV-006 | CONTRIBUTING, PR template with DoR/DoD/security/evidence, issue templates | Core | CORE | RG03 | P-32 | I | VT-GOV-006 | G04 |
| REQ-GOV-007 | No secrets, internal hostnames, production IPs, inventory or personal data in repo, issues or Project | Core | CORE | CR02 | P-11, P-12 | T | VT-GOV-007 | G06 |
| REQ-GOV-008 | Issues/milestones closed only after accepted evidence; no closing keywords in PRs | Template source | CORE | RG03 | P-32 | T | VT-GOV-008 | G04 |
| REQ-GOV-009 | Stable IDs; no dependency on issue/milestone numbers | Core | CORE | RG04 | P-32, P-38 | T | VT-GOV-009 | G03 |
| REQ-GOV-010 | Accepted decisions as ADR in Git; Git is authoritative | Core | CORE | EA04 | P-15 | I | VT-GOV-010 | G02 |
| REQ-GOV-011 | Gate acceptance: mandatory applicable requirements only with PASS | Core | CORE | EA06 | P-05, P-32 | I | VT-GOV-011 | G02 |
| REQ-GOV-012 | Generic policy definitions and ADRs in Git; ruleset, Project and repository IDs and execution evidence outside the reusable template content | Core | CORE | RG01 | P-13, P-36, P-38 | T | VT-GOV-012 | G03 |
| REQ-GOV-013 | Planning manifest in Git is authoritative; materialization only from an accepted manifest SHA | Template source | CORE | RG04 | P-15, P-32 | I | VT-GOV-013 | G03 |
| REQ-GOV-014 | GitHub automation via gh CLI with separate plan/apply/verify, no deletes, no external state | Template source | CORE | RG04 | P-28, P-24 | T | VT-GOV-014 | G03 |
| REQ-GOV-015 | Planning without fictitious deadlines | Template source | CORE | RG04 | P-32 | I | VT-GOV-015 | G03 |
| REQ-GOV-016 | Apply checks the current initial state against plan fingerprints; stale plan or conflict fails closed; concurrent conflicting apply attempts are refused; safe resumption after partial execution without duplicates | Template source | CORE | RG04 | P-05, P-24 | T | VT-GOV-016 | G03 |
| REQ-GOV-017 | Planning automation does not overwrite manual operational status (status, open/closed, assignees) without explicit authorization | Template source | CORE | RG04 | P-15, P-17 | T | VT-GOV-017 | G03 |
| REQ-GOV-018 | Traceability to accepted evidence via stable evidence keys (EVD-…) resolved in the correct repository, release and gate context; evidence integrity and provenance verifiable; expiring CI artifacts never the sole long-term evidence | Core | CORE | EA06 | P-32 | I | VT-GOV-018 | G02 |
| REQ-ARC-001 | C4 context, container and deployment views up to date | Core | CORE | EA01 | P-32 | R | VT-ARC-001 | G02 |
| REQ-ARC-002 | Principles register with ID, definition, applicability, requirement, evidence | Core | CORE | EA02 | P-32 | R | VT-ARC-002 | G02 |
| REQ-ARC-003 | Capability catalogue with status model; instance status separated | Core | CORE | EA01 | P-16 | T | VT-ARC-003 | G02 |
| REQ-ARC-004 | Capability and work package graphs machine-verified acyclic; unknown/unvalidated capability rejected | Core | CORE | CR02 | P-05, P-16 | T | VT-ARC-004 | G06 |
| REQ-ARC-005 | Ownership register: one owner per resource, conflicts fail CI | Core | CORE | AF05 | P-17 | T | VT-ARC-005 | G06 |
| REQ-ARC-006 | Portability criteria PC-01–05 as review criteria | Core | CORE | EA02 | P-39, P-40 | R | VT-ARC-006 | G02 |
| REQ-ARC-007 | Explicit support matrix (Ubuntu 24.04 LTS and 26.04 LTS on amd64, single-node and multi-node; arm64 deferred); no support claim without validation; unsupported configurations rejected before mutation | Core | CORE | EA04 | P-33 | I | VT-ARC-007 | G02 |
| REQ-ARC-008 | Reusable code without repo locators, owner names, repo IDs or product names | Core | CORE | CR02 | P-35, P-36, P-38 | T | VT-ARC-008 | G06 |
| REQ-ARC-009 | Structure separates source, templates/fixtures, instance config, evidence; no empty abstractions | Core | CORE | RG01 | P-13, P-28 | R | VT-ARC-009 | G03 |
| REQ-ARC-010 | Machine-readable capability manifest available from EA05 onward | Core | CORE | EA05 | P-15, P-16 | T | VT-ARC-010 | G02 |
| REQ-ARC-011 | Typed dependency model; selection rules validated with positive and negative examples | Core | CORE | EA05 | P-16, P-26 | T | VT-ARC-011 | G02 |
| REQ-ARC-012 | All mandatory core work packages are ancestors of FA01; milestones monotonic; gates closed | Core | CORE | RG04 | P-32 | T | VT-ARC-012 | G03 |
| REQ-ARC-013 | Network profile semantics: distinguish internal connectivity, multi-node, external ingress, external egress, public exposure and isolation; default deny preserved | Core | CORE | EA05 | P-05, P-42 | T | VT-ARC-013 | G02 |
| REQ-ARC-014 | Eligibility for production or public exposure only via validation matrix records for the exact combination of capability, provider, OS, architecture, topology, release, configuration and required capability set; individual capability validation is not proof of a combination | Core | CORE | EA05 | P-33, P-05 | T | VT-ARC-014 | G02 |
| REQ-SEC-001 | STRIDE threat model for template, core and template supply chain | Core | CORE | EA03 | P-01 | R | VT-SEC-001 | G02 |
| REQ-SEC-002 | Readiness unknown/stale/failed/reboot_required/unreachable blocks mutation | Core | CORE | BF03 | P-05 | T | VT-SEC-002 | G06 |
| REQ-SEC-003 | Workflows with minimal permissions per job; default read-only | Core | CORE | CR01 | P-03 | T | VT-SEC-003 | G06 |
| REQ-SEC-004 | Fork code never with secrets or write token; no privileged untrusted triggers | Core | CORE | CR01 | P-02 | T | VT-SEC-004 | G06 |
| REQ-SEC-005 | All actions and reusable workflows on full SHA | Core | CORE | CR01 | P-07 | T | VT-SEC-005 | G06 |
| REQ-SEC-006 | No curl-pipe-shell, TLS bypass or plaintext fallback | Core | CORE | AF02 | P-06, P-07 | T | VT-SEC-006 | G06 |
| REQ-SEC-007 | Strict host key verification, no TOFU | Core | CORE | AF07 | P-02, P-03 | T | VT-SEC-007 | G06 |
| REQ-SEC-008 | Secrets never in extra-vars, logs, status or artifacts; redaction | Core | CORE | AF07 | P-11 | T | VT-SEC-008 | G06 |
| REQ-SEC-009 | No arbitrary privileged extra-vars or plugins; allowlist | Core | CORE | AF03 | P-03 | T | VT-SEC-009 | G06 |
| REQ-SEC-010 | Remote privilege management: dedicated automation account classified as root-equivalent; control via access to the identity (no root login, no agent forwarding, key management, sudo audit), not via illusory restriction | Core | CORE | AF04 | P-03, P-02 | T | VT-SEC-010 | G06 |
| REQ-SEC-011 | Runtime acquisition and activation rely only on TB-0 anchors | Core | CORE | AF02 | P-05, P-06, P-07 | T | VT-SEC-011 | G06 |
| REQ-SEC-012 | No silent trust extension; every trust addition, rotation and revocation declared, planned, explicitly authorized and logged; no TLS verification bypass, plaintext fallback or trust on first use | Core | CORE | AF07 | P-05, P-06 | T | VT-SEC-012 | G06 |
| REQ-PRV-001 | Synthetic fixtures; no personal data in logs/status/tests | Core | CORE | AF06 | P-09, P-10 | T | VT-PRV-001 | G06 |
| REQ-SUP-001 | Runtime and dependencies pinned with hashes/digests from approved sources | Core | CORE | AF02 | P-07, P-25 | T | VT-SUP-001 | G06 |
| REQ-SUP-002 | SBOM per release | Core | CORE | CR03 | P-07 | I | VT-SUP-002 | G06 |
| REQ-SUP-003 | Provenance/attestation according to target level | Core | CORE | CR04 | P-07 | I | VT-SUP-003 | G06 |
| REQ-SUP-004 | Secret scanning in CI (Gitleaks) alongside push protection | Core | CORE | CR03 | P-11 | T | VT-SUP-004 | G06 |
| REQ-SUP-005 | Dependency scanning; CodeQL where applicable | Core | CORE | CR03 | P-07 | T | VT-SUP-005 | G06 |
| REQ-SUP-006 | Re-enable Dependabot security updates only after established criteria and owner consent | Core | CORE | CR06 | P-07, P-05 | I | VT-SUP-006 | G06 |
| REQ-CI-001 | CI: ShellCheck, shfmt, Bats, ansible-lint, yamllint, JSON-Schema, docs-lint | Core | CORE | CR02 | P-29 | T | VT-CI-001 | G06 |
| REQ-CI-002 | Gates on exact SHA; required checks only after proven CI and consent | Core | CORE | CR06 | P-05 | I | VT-CI-002 | G06 |
| REQ-CI-003 | OS behavior on real Ubuntu VMs; otherwise BLOCKED | Core | CORE | CR05 | P-29 | D | VT-CI-003 | G06 |
| REQ-REL-001 | SemVer and release identity; first release dry run first | Core | CORE | CR04 | P-25, P-33 | T | VT-REL-001 | G06 |
| REQ-REL-002 | No automatic release or privileged workflow in derived repo before instance acceptance | Certification | TPL | TC05 | P-05 | T | VT-REL-002 | G-TC05 |
| REQ-REL-003 | Release, support and upgrade policy published and applied per release | Core | CORE | CR04 | P-33 | I | VT-REL-003 | G06 |
| REQ-AUT-001 | Ansible-first; no custom engine | Core | CORE | AF01 | P-51, P-23 | R | VT-AUT-001 | G06 |
| REQ-AUT-002 | Thin Bash entrypoints; no existing Bash framework | Core | CORE | BF01 | P-51, P-28 | T | VT-AUT-002 | G06 |
| REQ-AUT-003 | Isolated pinned runtime; read-only/dry run installs nothing | Core | CORE | AF02 | P-25 | T | VT-AUT-003 | G06 |
| REQ-AUT-004 | Schemas reject unknown/duplicate keys; precedence documented | Core | CORE | AF03 | P-18, P-05 | T | VT-AUT-004 | G06 |
| REQ-AUT-005 | Same roles single-node (local) and multi-node (SSH) | Core | CORE | AF04 | P-42, P-52 | D | VT-AUT-005 | G06 |
| REQ-AUT-006 | Per-host lock shared by bootstrap/deploy | Core | CORE | AF05 | P-47 | T | VT-AUT-006 | G06 |
| REQ-AUT-007 | Atomic status per node + overall report; invalidation on error/reboot/drift | Core | CORE | AF06 | P-30, P-05 | T | VT-AUT-007 | G06 |
| REQ-AUT-008 | Idempotence and drift detection | Core | CORE | AF09 | P-24 | D | VT-AUT-008 | G06 |
| REQ-AUT-009 | Check mode not as universal dry run; explicit plan output | Core | CORE | AF09 | P-05 | R | VT-AUT-009 | G06 |
| REQ-AUT-010 | Backup/rollback only where tested | Core | CORE | AF08 | P-31 | T | VT-AUT-010 | G06 |
| REQ-AUT-011 | Idempotence independently verified via state snapshot outside Ansible | Core | CORE | AF09 | P-24, P-29 | D | VT-AUT-011 | G06 |
| REQ-AUT-012 | Shared-resource locks on owner host, fixed order, fail-closed timeout, no forced release without authorization | Core | CORE | AF05 | P-17, P-47 | T | VT-AUT-012 | G06 |
| REQ-AUT-013 | Unknown execution status after connection loss blocks conflicting runs; independent lock/process check; forced recovery only with explicit authorization | Core | CORE | AF05 | P-05, P-47 | T | VT-AUT-013 | G06 |
| REQ-SEC-013 | Trusted initial provisioning of machine and automation identity is an architectural precondition (AV-01/AV-02) | Core | CORE | AF04 | P-02, P-06 | T | VT-SEC-013 | G06 |
| REQ-BOOT-001 | Bootstrap phases init/preflight/plan/confirmation/backup/roles/validation/reboot/status | Core | CORE | BF02 | P-05 | D | VT-BOOT-001 | G06 |
| REQ-BOOT-002 | Reboot-required detected and blocking | Core | CORE | BF03 | P-05 | D | VT-BOOT-002 | G06 |
| REQ-BOOT-003 | Bounded time plausibility before trust use; time trust level in status | Core | CORE | BF02 | P-05 | T | VT-BOOT-003 | G06 |
| REQ-DEP-001 | Deploy checks readiness of all relevant nodes and services | Core | CORE | DF02 | P-05 | D | VT-DEP-001 | G06 |
| REQ-DEP-002 | Placement-independent endpoint; synthetic service A→B with cutover and recovery | Core | CORE | DF03 | P-53 | D | VT-DEP-002 | G06 |
| REQ-CTR-001 | Generic contracts in JSON Schema covering capability/provider, identity, endpoint and placement, protocol and ports, authentication, resource ownership, lifecycle, health and readiness, and compatibility | Core | CORE | EA05 | P-18 | T | VT-CTR-001 | G02 |
| REQ-CTR-002 | Interfaces without concrete providers in core | Core | CORE | EA05 | P-39 | R | VT-CTR-002 | G02 |
| REQ-CTR-003 | One health/readiness contract | Core | CORE | AF06 | P-15 | R | VT-CTR-003 | G06 |
| REQ-TST-001 | Negative test for every security control | Core | CORE | AF10 | P-29 | T | VT-TST-001 | G06 |
| REQ-TST-002 | Test status/fixtures cannot issue production status | Core | CORE | AF06 | P-05 | T | VT-TST-002 | G06 |
| REQ-TST-003 | Integrated core acceptance: all applicable requirements with latest acceptance gate ≤ G06 demonstrably PASS on one exact SHA | Core | CORE | FA01 | P-32, P-05 | I | VT-TST-003 | G06 |
| REQ-OPS-001 | Framework for SLO/RTO/RPO and risk acceptance | Core | CORE | EA04 | P-31 | R | VT-OPS-001 | G02 |

### Template certification and initialization (L5, L6)

| ID | Requirement | Scope | Capability | Responsible WP | Principles | Method | Verification ID | Latest gate |
|---|---|---|---|---|---|---|---|---|
| REQ-TPL-001 | Certified manifest with versions, dependencies, OS/topology, status, required tests | Certification | TPL | TC01 | P-16 | T | VT-TPL-001 | G-TC05 |
| REQ-TPL-002 | Reusable planning automation in the template (TC04) based on manifests without instance IDs | Certification | TPL | TC04 | P-36 | T | VT-TPL-002 | G-TC05 |
| REQ-TPL-003 | Template maintenance and instance workflows separated | Certification | TPL | TC03 | P-05 | T | VT-TPL-003 | G-TC05 |
| REQ-TPL-004 | is_template only after TC06 and owner acceptance | Certification | TPL | TC06 | P-05 | I | VT-TPL-004 | G-TC06 |
| REQ-TPL-005 | Candidate test: new root commit, nothing operational inherited, onboarding 2× without duplicates | Certification | TPL | TC05 | P-24 | D | VT-TPL-005 | G-TC05 |
| REQ-TPL-006 | Official source remains uncertified until all mandatory criteria PASS; candidate separate and separately authorized | Certification | TPL | TC06 | P-05 | I | VT-TPL-006 | G-TC06 |
| REQ-INI-001 | Derived repo executes settings baseline itself | Instance | INIT | INIT-B | P-06 | I | VT-INI-001 | G-INIT |
| REQ-INI-002 | Selection proposal from requirements and risk obligations; no automatic installation | Instance | INIT | INIT-A | P-16 | R | VT-INI-002 | G-INIT |
| REQ-INI-003 | Source and target SHA recorded; source unchanged | Instance | INIT | INIT-B | P-32 | I | VT-INI-003 | G-INIT |

### Capabilities (L2–L4)

| ID | Requirement | Scope | Capability | Responsible WP | Principles | Method | Verification ID | Latest gate |
|---|---|---|---|---|---|---|---|---|
| REQ-NET-001 | Central declarative network policy contract; deploy does not change the firewall itself | Capability | NET | NF02 | P-15, P-18 | T | VT-NET-001 | G-NET |
| REQ-NET-002 | nftables default-deny, one owner, atomic activation | Capability | NET | NF07 | P-05, P-17 | T | VT-NET-002 | G-NET |
| REQ-NET-003 | Remote network mutation only with independent recovery route and tested rollback | Capability | NET | NF03 | P-31 | D | VT-NET-003 | G-NET |
| REQ-NET-004 | DNSSEC validation, DoT to approved upstreams, no plaintext fallback | Capability | NET | NF05 | P-06 | T | VT-NET-004 | G-NET |
| REQ-NET-005 | Authenticated NTS time; untrusted time blocks critical mutations | Capability | NET | NF06 | P-05 | T | VT-NET-005 | G-NET |
| REQ-NET-006 | Optional forward proxy without TLS interception; fail closed | Capability | NET | NF08 | P-05 | T | VT-NET-006 | G-NET |
| REQ-IDT-001 | Unique host/service identity | Capability | IDT | IT02 | P-48 | T | VT-IDT-001 | G-IDT |
| REQ-IDT-002 | Secrets provider behind contract with rotation and revocation | Capability | IDT | IT04 | P-11 | T | VT-IDT-002 | G-IDT |
| REQ-IDT-003 | Outage of IdP/provider is not a bypass | Capability | IDT | IT05 | P-05 | T | VT-IDT-003 | G-IDT |
| REQ-SYS-001 | OS baseline with exception register and ADR per deviation | Capability | SYS | SS01 | P-06 | R | VT-SYS-001 | G-SYS |
| REQ-SYS-002 | Audit distinguishes fail/not-applicable/invalid | Capability | SYS | SS06 | P-29 | T | VT-SYS-002 | G-SYS |
| REQ-SYS-003 | No destructive or paid change without approval | Capability | SYS | SS03 | P-05 | R | VT-SYS-003 | G-SYS |
| REQ-CMP-001 | Workload contract | Capability | CMP | CO01 | P-18 | T | VT-CMP-001 | G-CMP |
| REQ-CMP-002 | No privileged container/host network without ADR; no nftables/proxy bypass | Capability | CMP | CO03 | P-03 | T | VT-CMP-002 | G-CMP |
| REQ-DAT-001 | Data classification, ownership, retention | Capability | DAT | DS01 | P-10 | R | VT-DAT-001 | G-DAT |
| REQ-DAT-002 | Data and recovery accepted together for stateful systems | Capability | DAT | DS05 | P-31 | T | VT-DAT-002 | G-AG01 |
| REQ-OBS-001 | Observability extends AF06 schema | Capability | OBS | OB01 | P-15 | R | VT-OBS-001 | G-OBS |
| REQ-OBS-002 | Mandatory audit fail closed; telemetry degrades | Capability | OBS | OB02 | P-05 | T | VT-OBS-002 | G-OBS |
| REQ-RES-001 | RPO/RTO measured via restore on clean node | Capability | RES | RR03 | P-31 | D | VT-RES-001 | G-RES |
| REQ-APP-001 | platform/ standalone build; deploy consumes validated artifact | Capability | APP | AE03 | P-13 | T | VT-APP-001 | G-APP |
| REQ-LCM-001 | Runbooks with owner, stop conditions, evidence; no confidential data in GitHub | Capability | OPS | OL06 | P-12 | R | VT-LCM-001 | G-OPS |

## Traceability matrix

| Requirement | Principles | ADRs | Contributing WPs | Responsible WP | Capability | Verification ID | Method | Verification specification | Latest gate |
|---|---|---|---|---|---|---|---|---|---|
| REQ-GOV-001 | P-03, P-06 | 0004 | RG04 | RG04 | CORE | VT-GOV-001 | I | Settings readback equal to settings baseline | G03 |
| REQ-GOV-002 | P-01, P-32 | 0004 | OPD01 | OPD01 | CORE | VT-GOV-002 | I | Readback of active main ruleset against settings baseline (evidence EVD-G00) | G00 |
| REQ-GOV-003 | P-07 | 0004, 0005 | OPD01, CR04 | CR04 | CORE | VT-GOV-003 | I | Readback of tag ruleset against settings baseline (EVD-G00); tag policy in release dry run | G06 |
| REQ-GOV-004 | P-12 | 0002 | RG02 | RG02 | CORE | VT-GOV-004 | I | GET /license = apache-2.0 | G04 |
| REQ-GOV-005 | P-01, P-12 | 0003 | RG02 | RG02 | CORE | VT-GOV-005 | I | Inspection + PVR readback | G04 |
| REQ-GOV-006 | P-32 | 0001 | RG03 | RG03 | CORE | VT-GOV-006 | I | Inspection of templates | G04 |
| REQ-GOV-007 | P-11, P-12 | 0003 | CR02, CR03 | CR02 | CORE | VT-GOV-007 | T | Gitleaks + pattern scan + push protection | G06 |
| REQ-GOV-008 | P-32 | 0022, 0028 | RG03 | RG03 | CORE | VT-GOV-008 | T | Policy check of PR text for closing keywords; Project workflow readback | G04 |
| REQ-GOV-009 | P-32, P-38 | 0022 | EA04, RG04 | RG04 | CORE | VT-GOV-009 | T | Schema: stable keys unique | G03 |
| REQ-GOV-010 | P-15 | 0001 | EA04 | EA04 | CORE | VT-GOV-010 | I | Inspection of ADR status | G02 |
| REQ-GOV-011 | P-05, P-32 | 0028 | EA06 | EA06 | CORE | VT-GOV-011 | I | Policy recorded; each gate report shows per requirement status, VT, evidence key, SHA | G02 |
| REQ-GOV-012 | P-13, P-36, P-38 | 0014 | RG01, EA06 | RG01 | CORE | VT-GOV-012 | T | Local validator (later CI via CR02): no IDs, locators or evidence files in the Git tree | G03 |
| REQ-GOV-013 | P-15, P-32 | 0016 | RG04 | RG04 | CORE | VT-GOV-013 | I | Plan file contains manifest SHA equal to merged SHA | G03 |
| REQ-GOV-014 | P-28, P-24 | 0016, 0030 | RG04 | RG04 | CORE | VT-GOV-014 | T | Plan read-only; apply only with plan hash; verify exit≠0 on drift; second apply = 0 mutations | G03 |
| REQ-GOV-015 | P-32 | 0022 | RG04 | RG04 | CORE | VT-GOV-015 | I | Readback: no date fields filled without owner decision | G03 |
| REQ-GOV-016 | P-05, P-24 | 0016 | RG04 | RG04 | CORE | VT-GOV-016 | T | Tests: two concurrent apply attempts (one refused, no duplicate); stale plan refused; interrupted apply resumed with only remaining actions; duplicate prevention under concurrency; operator-owned fields preserved | G03 |
| REQ-GOV-017 | P-15, P-17 | 0016 | RG04 | RG04 | CORE | VT-GOV-017 | T | Manually changed Status remains unchanged after apply | G03 |
| REQ-GOV-018 | P-32 | 0014, 0028 | EA06 | EA06 | CORE | VT-GOV-018 | I | Every evidence key resolves to retained, integrity-verifiable evidence outside the tree | G02 |
| REQ-ARC-001 | P-32 | — | EA01 | EA01 | CORE | VT-ARC-001 | R | Review | G02 |
| REQ-ARC-002 | P-32 | — | EA02 | EA02 | CORE | VT-ARC-002 | R | Review | G02 |
| REQ-ARC-003 | P-16 | 0017 | EA01, EA05 | EA01 | CORE | VT-ARC-003 | T | Schema validation of manifest | G02 |
| REQ-ARC-004 | P-05, P-16 | 0017, 0027 | EA05, CR02 | CR02 | CORE | VT-ARC-004 | T | Cycle fixture and unknown-capability fixture fail | G06 |
| REQ-ARC-005 | P-17 | 0023 | EA05, AF05 | AF05 | CORE | VT-ARC-005 | T | Conflict fixture fails | G06 |
| REQ-ARC-006 | P-39, P-40 | — | EA02 | EA02 | CORE | VT-ARC-006 | R | Review | G02 |
| REQ-ARC-007 | P-33 | 0008 | EA04 | EA04 | CORE | VT-ARC-007 | I | Inspection of support matrix; unsupported-platform fixture is rejected before mutation | G02 |
| REQ-ARC-008 | P-35, P-36, P-38 | — | CR02 | CR02 | CORE | VT-ARC-008 | T | Planted-locator fixture fails | G06 |
| REQ-ARC-009 | P-13, P-28 | 0014 | RG01 | RG01 | CORE | VT-ARC-009 | R | Structure review | G03 |
| REQ-ARC-010 | P-15, P-16 | 0017 | EA05 | EA05 | CORE | VT-ARC-010 | T | Manifest validates against schema; status designed | G02 |
| REQ-ARC-011 | P-16, P-26 | 0027 | EA05 | EA05 | CORE | VT-ARC-011 | T | All positive and negative examples; SEL-07 positive (X7, X9) and negative (N10, N11) | G02 |
| REQ-ARC-012 | P-32 | 0027 | EA05, RG04 | RG04 | CORE | VT-ARC-012 | T | Graph validation | G03 |
| REQ-ARC-013 | P-05, P-42 | 0027 | EA05 | EA05 | CORE | VT-ARC-013 | T | Examples X6, N3, N6, N9; property tests over all valid profiles | G02 |
| REQ-ARC-014 | P-33, P-05 | 0017, 0027 | EA05 | EA05 | CORE | VT-ARC-014 | T | Examples X8, X9, N2, N7, N8, N10, N12 | G02 |
| REQ-SEC-001 | P-01 | 0021 | EA03 | EA03 | CORE | VT-SEC-001 | R | Review | G02 |
| REQ-SEC-002 | P-05 | — | BF03, DF02 | BF03 | CORE | VT-SEC-002 | T | Negative readiness tests | G06 |
| REQ-SEC-003 | P-03 | 0004 | CR01 | CR01 | CORE | VT-SEC-003 | T | Policy check + negative workflow fixture | G06 |
| REQ-SEC-004 | P-02 | 0004 | CR01 | CR01 | CORE | VT-SEC-004 | T | Policy check pull_request_target + fixture | G06 |
| REQ-SEC-005 | P-07 | 0004 | CR01 | CR01 | CORE | VT-SEC-005 | T | Setting sha_pinning_required + lint | G06 |
| REQ-SEC-006 | P-06, P-07 | 0009 | AF02, CR02 | AF02 | CORE | VT-SEC-006 | T | Policy pattern test | G06 |
| REQ-SEC-007 | P-02, P-03 | 0024 | AF07, AF10 | AF07 | CORE | VT-SEC-007 | T | Wrong/unknown host key fails | G06 |
| REQ-SEC-008 | P-11 | 0019 | AF07 | AF07 | CORE | VT-SEC-008 | T | Redaction test | G06 |
| REQ-SEC-009 | P-03 | 0010 | AF03 | AF03 | CORE | VT-SEC-009 | T | Allowlist negative test | G06 |
| REQ-SEC-010 | P-03, P-02 | 0024 | AF04, AF07 | AF04 | CORE | VT-SEC-010 | T | sshd/sudoers readback + negative login tests | G06 |
| REQ-SEC-011 | P-05, P-06, P-07 | 0011 | AF02 | AF02 | CORE | VT-SEC-011 | T | Acquisition on clean VM without trust installed by the runtime; hash mismatch fails | G06 |
| REQ-SEC-012 | P-05, P-06 | 0011, 0012 | AF07 | AF07 | CORE | VT-SEC-012 | T | Undeclared CA/host key is rejected; unauthorized rotation or revocation is rejected | G06 |
| REQ-PRV-001 | P-09, P-10 | 0021 | EA03, AF06 | AF06 | CORE | VT-PRV-001 | T | Redaction test + review | G06 |
| REQ-SUP-001 | P-07, P-25 | 0009 | AF02 | AF02 | CORE | VT-SUP-001 | T | Hash mismatch fails | G06 |
| REQ-SUP-002 | P-07 | 0018 | CR03 | CR03 | CORE | VT-SUP-002 | I | SBOM artifact | G06 |
| REQ-SUP-003 | P-07 | 0018 | CR04 | CR04 | CORE | VT-SUP-003 | I | Attestation verification | G06 |
| REQ-SUP-004 | P-11 | 0018 | CR03 | CR03 | CORE | VT-SUP-004 | T | Synthetic secret fixture detected | G06 |
| REQ-SUP-005 | P-07 | 0018 | CR03 | CR03 | CORE | VT-SUP-005 | T | Scan jobs run on exact SHA | G06 |
| REQ-SUP-006 | P-07, P-05 | 0004 | CR06 | CR06 | CORE | VT-SUP-006 | I | Criteria checklist + settings readback after re-enabling | G06 |
| REQ-CI-001 | P-29 | — | CR02 | CR02 | CORE | VT-CI-001 | T | Negative fixture per linter | G06 |
| REQ-CI-002 | P-05 | 0004, 0028 | CR06 | CR06 | CORE | VT-CI-002 | I | Run on exact SHA; ruleset readback | G06 |
| REQ-CI-003 | P-29 | 0015 | CR05 | CR05 | CORE | VT-CI-003 | D | VM run evidence | G06 |
| REQ-REL-001 | P-25, P-33 | 0005, 0006 | CR04 | CR04 | CORE | VT-REL-001 | T | Dry-run evidence | G06 |
| REQ-REL-002 | P-05 | 0029 | TC03, TC05 | TC05 | TPL | VT-REL-002 | T | Candidate template test | G-TC05 |
| REQ-REL-003 | P-33 | 0006 | CR04 | CR04 | CORE | VT-REL-003 | I | Release checklist | G06 |
| REQ-AUT-001 | P-51, P-23 | 0007, 0030 | AF01 | AF01 | CORE | VT-AUT-001 | R | ansible-lint + review | G06 |
| REQ-AUT-002 | P-51, P-28 | 0007 | BF01, DF01 | BF01 | CORE | VT-AUT-002 | T | Bats + size check | G06 |
| REQ-AUT-003 | P-25 | 0009 | AF02 | AF02 | CORE | VT-AUT-003 | T | Offline mode test | G06 |
| REQ-AUT-004 | P-18, P-05 | 0010 | AF03 | AF03 | CORE | VT-AUT-004 | T | Negative schema tests | G06 |
| REQ-AUT-005 | P-42, P-52 | 0024 | AF04, BF04, DF04 | AF04 | CORE | VT-AUT-005 | D | Single + ≥2 VMs | G06 |
| REQ-AUT-006 | P-47 | 0013 | AF05, BF02 | AF05 | CORE | VT-AUT-006 | T | Parallel run test; mutating bootstrap phase without a valid AF05 lock is refused | G06 |
| REQ-AUT-007 | P-30, P-05 | 0013 | AF06 | AF06 | CORE | VT-AUT-007 | T | Interruption test | G06 |
| REQ-AUT-008 | P-24 | — | AF09 | AF09 | CORE | VT-AUT-008 | D | Second run changed=0 | G06 |
| REQ-AUT-009 | P-05 | — | AF09 | AF09 | CORE | VT-AUT-009 | R | Review plan output | G06 |
| REQ-AUT-010 | P-31 | — | AF08 | AF08 | CORE | VT-AUT-010 | T | Restore test of documented paths | G06 |
| REQ-AUT-011 | P-24, P-29 | — | AF09, AF10 | AF09 | CORE | VT-AUT-011 | D | Snapshot before/after second run and after reboot identical | G06 |
| REQ-AUT-012 | P-17, P-47 | 0013, 0023 | AF05 | AF05 | CORE | VT-AUT-012 | T | Concurrent runs on shared resource; deadlock test | G06 |
| REQ-AUT-013 | P-05, P-47 | 0013 | AF05, AF10 | AF05 | CORE | VT-AUT-013 | T | Network interruption with remote process still active; second run refused; forced release without authorization refused | G06 |
| REQ-SEC-013 | P-02, P-06 | 0024 | AF04, BF02 | AF04 | CORE | VT-SEC-013 | T | Unregistered host or identity is rejected; no first access via unauthenticated channel | G06 |
| REQ-BOOT-001 | P-05 | — | BF02 | BF02 | CORE | VT-BOOT-001 | D | VM demonstration | G06 |
| REQ-BOOT-002 | P-05 | — | BF03 | BF03 | CORE | VT-BOOT-002 | D | VM demonstration | G06 |
| REQ-BOOT-003 | P-05 | 0011 | BF02, AF07 | BF02 | CORE | VT-BOOT-003 | T | Clock outside bounds fails closed | G06 |
| REQ-DEP-001 | P-05 | — | DF02 | DF02 | CORE | VT-DEP-001 | D | Negative test | G06 |
| REQ-DEP-002 | P-53 | — | DF03, DF04 | DF03 | CORE | VT-DEP-002 | D | Relocation test | G06 |
| REQ-CTR-001 | P-18 | 0020 | EA05 | EA05 | CORE | VT-CTR-001 | T | Contract coverage matrix complete; positive and negative contract fixtures validate as expected | G02 |
| REQ-CTR-002 | P-39 | 0020 | EA05 | EA05 | CORE | VT-CTR-002 | R | Review plus check that core contract schemas contain no provider-specific names or enumerations | G02 |
| REQ-CTR-003 | P-15 | 0020 | AF06 | AF06 | CORE | VT-CTR-003 | R | Review; health/readiness contract schema with positive and negative fixtures | G06 |
| REQ-TST-001 | P-29 | — | EA06, AF10 | AF10 | CORE | VT-TST-001 | T | Matrix coverage | G06 |
| REQ-TST-002 | P-05 | 0017 | AF06, AF10 | AF06 | CORE | VT-TST-002 | T | Fixture attempt fails | G06 |
| REQ-TST-003 | P-32, P-05 | 0028 | FA01 | FA01 | CORE | VT-TST-003 | I | G06 report with requirement-VT-evidence matrix on exact SHA | G06 |
| REQ-OPS-001 | P-31 | — | EA04 | EA04 | CORE | VT-OPS-001 | R | Review | G02 |
| REQ-TPL-001 | P-16 | 0017, 0029 | TC01 | TC01 | TPL | VT-TPL-001 | T | Schema validation | G-TC05 |
| REQ-TPL-002 | P-36 | 0016 | RG04, TC04 | TC04 | TPL | VT-TPL-002 | T | Candidate test: plan/apply/verify in test repo without duplicates, including the five concurrency and recovery tests of REQ-GOV-016. For TC04, explicit verification against OD-02: deterministic canonical JSON executable plans, explicit format version, exact plan SHA-256 identity, duplicate key rejection, unknown key rejection, no floating-point values in the canonical format, repository and Project identity binding, exact manifest commit and SHA-256, actual-state fingerprint, ordered intended mutations and explicit authorization binding; and against each OD-11 rule: (1) maximum initial plan age of 30 minutes until apply starts, with actual identity and stale-state checks still mandatory; (2) stable-key provenance verification, where unauthorized creation or alteration of a stable key produces a conflict, not automatic adoption; (3) separately authorized recovery where a missing Status or Priority makes operator ownership or the original authorized initialization boundary uncertain; (4) explicit manifest acceptance, exact merged commit and manifest SHA-256 before operational execution; (5) safe initial Project configuration, separately authorized and verified before operational backlog items are introduced, with no unsafe workflow that automatically closes issues or sets Done. Only evidence of TC04 itself counts for this part; verification of the RG04 tool does not satisfy it | G-TC05 |
| REQ-TPL-003 | P-05 | 0029 | TC03 | TC03 | TPL | VT-TPL-003 | T | Workflow inventory of candidate | G-TC05 |
| REQ-TPL-004 | P-05 | 0029 | TC06 | TC06 | TPL | VT-TPL-004 | I | Readback | G-TC06 |
| REQ-TPL-005 | P-24 | 0029 | TC05 | TC05 | TPL | VT-TPL-005 | D | Candidate run | G-TC05 |
| REQ-TPL-006 | P-05 | 0029 | TC05, TC06 | TC06 | TPL | VT-TPL-006 | I | Status readback + authorization dossier | G-TC06 |
| REQ-INI-001 | P-06 | 0029 | INIT-B | INIT-B | INIT | VT-INI-001 | I | Settings readback of target repo | G-INIT |
| REQ-INI-002 | P-16 | 0027 | INIT-A | INIT-A | INIT | VT-INI-002 | R | Selection validation | G-INIT |
| REQ-INI-003 | P-32 | — | INIT-B | INIT-B | INIT | VT-INI-003 | I | SHA readback | G-INIT |
| REQ-NET-001 | P-15, P-18 | — | NF02, NF11 | NF02 | NET | VT-NET-001 | T | Contract test | G-NET |
| REQ-NET-002 | P-05, P-17 | — | NF07 | NF07 | NET | VT-NET-002 | T | Effective policy test | G-NET |
| REQ-NET-003 | P-31 | — | NF03 | NF03 | NET | VT-NET-003 | D | Rollback test | G-NET |
| REQ-NET-004 | P-06 | — | NF05 | NF05 | NET | VT-NET-004 | T | Positive/negative DNS tests | G-NET |
| REQ-NET-005 | P-05 | 0011 | NF06 | NF06 | NET | VT-NET-005 | T | NTS tests | G-NET |
| REQ-NET-006 | P-05 | — | NF08 | NF08 | NET | VT-NET-006 | T | Proxy ACL tests | G-NET |
| REQ-IDT-001 | P-48 | 0024 | IT02, IT03 | IT02 | IDT | VT-IDT-001 | T | Identity tests | G-IDT |
| REQ-IDT-002 | P-11 | 0019 | IT04 | IT04 | IDT | VT-IDT-002 | T | Rotation test | G-IDT |
| REQ-IDT-003 | P-05 | — | IT05 | IT05 | IDT | VT-IDT-003 | T | Outage test | G-IDT |
| REQ-SYS-001 | P-06 | — | SS01 | SS01 | SYS | VT-SYS-001 | R | Register review | G-SYS |
| REQ-SYS-002 | P-29 | — | SS06 | SS06 | SYS | VT-SYS-002 | T | Audit parsing test | G-SYS |
| REQ-SYS-003 | P-05 | — | SS03 | SS03 | SYS | VT-SYS-003 | R | Review | G-SYS |
| REQ-CMP-001 | P-18 | 0020 | CO01 | CO01 | CMP | VT-CMP-001 | T | Contract test | G-CMP |
| REQ-CMP-002 | P-03 | — | CO03 | CO03 | CMP | VT-CMP-002 | T | Bypass test | G-CMP |
| REQ-DAT-001 | P-10 | — | DS01 | DS01 | DAT | VT-DAT-001 | R | Review | G-DAT |
| REQ-DAT-002 | P-31 | 0027 | DS05, RR06 | DS05 | DAT | VT-DAT-002 | T | Acceptance group AG-01 | G-AG01 |
| REQ-OBS-001 | P-15 | 0020 | OB01 | OB01 | OBS | VT-OBS-001 | R | Review | G-OBS |
| REQ-OBS-002 | P-05 | — | OB02 | OB02 | OBS | VT-OBS-002 | T | Collector-down test | G-OBS |
| REQ-RES-001 | P-31 | — | RR03 | RR03 | RES | VT-RES-001 | D | Restore exercise | G-RES |
| REQ-APP-001 | P-13 | — | AE03 | AE03 | APP | VT-APP-001 | T | Build test | G-APP |
| REQ-LCM-001 | P-12 | — | OL06 | OL06 | OPS | VT-LCM-001 | R | Exercise | G-OPS |

## ADR register

Each ADR has its own file in [`adr/`](adr/). Every ADR separates its accepted scope, accepted principles (inside Proposed ADRs), Proposed implementation choices, unresolved prerequisites and design constraints. An Accepted ADR that depends on a Proposed ADR states why the accepted scope does not depend on that choice and which implementation work the unresolved prerequisite blocks. Unresolved prerequisites and Proposed choices are **not** accepted.

| ADR | Title | Status | Owner decisions | Decision dependencies | Design constraint with | Unresolved prerequisites | Proposed choices |
|---|---|---|---|---|---|---|---|
| [0001](adr/0001-adr-process-and-format.md) | ADR process and format | Proposed | — | — | — | — | — |
| [0002](adr/0002-license-apache-20.md) | License Apache-2.0 | Accepted | B-04 | — | — | — | — |
| [0003](adr/0003-visibility-public-repo-private-project.md) | Visibility: public repo, private Project | Accepted | — | — | — | — | — |
| [0004](adr/0004-repository-security-baseline.md) | Repository security baseline | Accepted | B-04, B-28 | 0003 | — | — | — |
| [0005](adr/0005-release-identity-tag-creation-immutable-releases.md) | Release identity, tag creation, immutable releases | Proposed | — | 0006, 0018 | — | — | 1 |
| [0006](adr/0006-template-versioning-policy.md) | Template versioning policy | Proposed | — | — | — | — | — |
| [0007](adr/0007-ansible-first-and-bash-boundary.md) | Ansible-first and Bash boundary | Proposed | — | — | — | — | 1 |
| [0008](adr/0008-support-matrix.md) | Support matrix | Accepted | B-06 | — | — | — | 1 |
| [0009](adr/0009-ansible-runtime-distribution.md) | Ansible runtime distribution | Accepted | B-17 | 0008 | — | — | 2 |
| [0010](adr/0010-configuration-language-and-schemas.md) | Configuration language and schemas | Proposed | — | — | — | — | — |
| [0011](adr/0011-initial-trust-boundary.md) | Initial trust boundary | Proposed | — | 0009, 0012 | — | — | — |
| [0012](adr/0012-ownership-of-the-managed-trust-store.md) | Ownership of the managed trust store | Accepted | B-16 | — | — | — | — |
| [0013](adr/0013-locking-and-status-storage.md) | Locking and status storage | Proposed | — | 0010, 0023 | 0024 | — | 1 |
| [0014](adr/0014-template-catalog-location-and-evidence-separation.md) | Template catalog location and evidence separation | Accepted | B-28 | — | — | — | — |
| [0015](adr/0015-vm-test-infrastructure.md) | VM test infrastructure | Proposed | — | 0008 | — | — | — |
| [0016](adr/0016-planning-automation-with-github-cli.md) | Planning automation with GitHub CLI | Accepted | B-27 | 0010, 0030 | 0022 | ADR-0010 | 1 |
| [0017](adr/0017-capability-and-status-model-early-manifest.md) | Capability and status model, early manifest | Proposed | — | 0014, 0027 | — | — | 1 |
| [0018](adr/0018-supply-chain-target-level.md) | Supply chain target level | Proposed | — | — | — | — | — |
| [0019](adr/0019-secrets-in-core.md) | Secrets in core | Proposed | — | 0012 | — | — | — |
| [0020](adr/0020-contract-format.md) | Contract format | Proposed | — | 0010 | — | — | — |
| [0021](adr/0021-threat-model-method.md) | Threat model method | Proposed | — | — | — | — | — |
| [0022](adr/0022-project-and-issue-model.md) | Project and issue model | Accepted | B-03, B-09, B-10, B-11, B-12, B-13, B-14, B-15, B-19 | 0003 | 0016 | — | 1 |
| [0023](adr/0023-ownership-register.md) | Ownership register | Proposed | — | 0010 | — | — | — |
| [0024](adr/0024-remote-execution-host-identity-and-privilege-management.md) | Remote execution, host identity and privilege management | Proposed | — | 0012 | 0013 | — | 1 |
| [0025](adr/0025-documentation-and-engineering-language.md) | Documentation and engineering language | Accepted | B-21 | — | — | — | — |
| [0026](adr/0026-canonical-execution-contract.md) | Canonical execution contract | Accepted | B-01 | 0001 | — | — | 1 |
| [0027](adr/0027-dependency-and-profile-model.md) | Dependency and profile model | Accepted | B-24, B-29 | — | — | — | 1 |
| [0028](adr/0028-gate-acceptance-policy.md) | Gate acceptance policy | Accepted | B-25 | — | — | — | — |
| [0029](adr/0029-template-certification-strategy.md) | Template certification strategy | Accepted | B-26 | 0006, 0017, 0028 | — | ADR-0006, ADR-0017 | — |
| [0030](adr/0030-separation-of-github-and-infrastructure-automation.md) | Separation of GitHub and infrastructure automation | Accepted | B-27 | 0007 | — | ADR-0007 | — |

```mermaid
flowchart LR
  ADR0003 --> ADR0004
  ADR0006 --> ADR0005
  ADR0018 --> ADR0005
  ADR0008 --> ADR0009
  ADR0009 --> ADR0011
  ADR0012 --> ADR0011
  ADR0010 --> ADR0013
  ADR0023 --> ADR0013
  ADR0008 --> ADR0015
  ADR0010 --> ADR0016
  ADR0030 --> ADR0016
  ADR0014 --> ADR0017
  ADR0027 --> ADR0017
  ADR0012 --> ADR0019
  ADR0010 --> ADR0020
  ADR0003 --> ADR0022
  ADR0010 --> ADR0023
  ADR0012 --> ADR0024
  ADR0001 --> ADR0026
  ADR0006 --> ADR0029
  ADR0017 --> ADR0029
  ADR0028 --> ADR0029
  ADR0007 --> ADR0030
  ADR0016 -.- ADR0022
  ADR0013 -.- ADR0024
```

Solid arrow = decision dependency; dotted line = joint design constraint (no decision order).

## Owner decisions

The machine-readable source is [`registers/decisions.json`](registers/decisions.json).

| ID | Decision | Status | Needed before | ADRs | Responsible |
|---|---|---|---|---|---|
| B-01 | Single canonical execution contract in the repository | Accepted | G02 | 0026 | EA04 |
| B-02 | Add principles P-51 to P-53 | Accepted | G02 | — | EA02 |
| B-03 | Standalone foundation acceptance work package | Accepted | G03 | 0022 | RG04 |
| B-04 | Separate repository governance publication | Accepted | G04 | 0002, 0004 | RG02 |
| B-05 | Consolidation of principles | Open | non-blocking | — | EA02 |
| B-06 | Dual Ubuntu LTS support scope | Accepted | G02 | 0008 | EA04, CR05 |
| B-07 | VM test infrastructure | Open | CR05 | 0015 | CR05 |
| B-08 | Planning-as-code mechanism | Superseded (by B-27) | — | — | — |
| B-09 | GitHub-native issue classification | Accepted | G03 | 0022 | RG04 |
| B-10 | Engineering roadmap | Accepted | G03 | 0022 | RG04 |
| B-11 | Four-level priority model | Accepted | G03 | 0022 | RG04 |
| B-12 | Native dependency-driven blocking | Accepted | G03 | 0022 | RG04 |
| B-13 | Controlled native Project automation | Accepted | G03 | 0022 | RG04 |
| B-14 | Evidence-gated issue closure | Accepted | G04 | 0022 | RG03 |
| B-15 | On-demand capability milestones | Accepted | first capability selection | 0022 | — |
| B-16 | Central trust ownership | Accepted | G01 | 0012 | AF07 |
| B-17 | Ansible runtime distribution and version | Accepted | AF02 | 0009 | AF02 |
| B-18 | SBOM format and SLSA target | Open | CR03/CR04 | 0018 | CR03, CR04 |
| B-19 | Dependency-driven scheduling | Accepted | non-blocking | 0022 | — |
| B-20 | Pages and Discussions disabled | Open | non-blocking | — | — |
| B-21 | English as the canonical engineering language | Accepted | G02 | 0025 | EA01 |
| B-22 | Commit signing / DCO | Open | non-blocking | — | — |
| B-23 | Immutable releases | Open | CR04 | 0005 | CR04 |
| B-24 | Typed and profile-driven dependency model | Accepted | G01 | 0027 | EA05 |
| B-25 | Strict evidence-based acceptance | Accepted | G01 | 0028 | EA06 |
| B-26 | Isolated candidate template certification | Accepted | G01 | 0029 | TC05, TC06 |
| B-27 | Separation of automation responsibilities | Accepted | G01 | 0016, 0030 | RG04, TC04 |
| B-28 | GitHub-native evidence management | Accepted | G01 | 0004, 0014 | EA06, RG01, RG04 |
| B-29 | Exposure-driven security (SEL-07) | Accepted | G02 | 0027 | EA05 |
| B-30 | Explicit AF05 dependency of BF02 | Accepted | G02 | — | AF05, BF02 |

### Gate decisions

Five owner decisions clarify how existing gates are used. They add no gate, work package or requirement and are separate from the 30 B-decisions. None of them authorizes any execution. Conditions, limits and rationale are in `gate_decisions` of the same register.

| ID | Decision | Status | Meaning | ADRs | Work packages |
|---|---|---|---|---|---|
| GATE-1 | Implementation authorization scope | Accepted | G05 applies only to work packages whose acceptance gate is G06. Governance and preparation work packages with an earlier acceptance gate can be separately authorized and executed before G05. | 0028 | RG01, RG03, RG04 |
| GATE-2 | Staged planning automation | Accepted | RG04 provides an external planning tool that materializes the backlog of the development repository. TC04 later provides the reusable planning automation for derived repositories. | 0016, 0030 | RG04, TC04 |
| GATE-3 | Staged technical verification | Accepted | The RG04 tool is verified in two phases within the existing gates. Phase 1 verifies it before operational use. Phase 2 verifies the actual materialization in the development repository. | 0016, 0028, 0029 | RG04, TC04 |
| GATE-4 | Early implementation authorization for AF01 | Accepted | G05 may be given to AF01, and only to AF01, before G04 through S34; AF01 is then implemented through S35 under the same assignment. Every other work package accepted at G06, and AF01 whenever S34 is not used or no longer valid, keeps S26 after S25 (G04). The decision changes only when G05 may be given to AF01. It changes no gate, work package, acceptance gate, dependency, requirement, verification specification, acceptance criterion, planning manifest or execution contract; contract 1.0.0 stays in force. | 0028 | AF01 |
| GATE-5 | Early implementation route for CR01, CR02, CR03, CR05, AF02 and AF03 on verified partial prerequisites | Accepted | G05 may be given before G04, separately per work package, to CR01 through S38, to CR02 through S40, to CR03 through S42, to CR05 through S48, to AF02 through S44 and to AF03 through S46, one work package per step; each is then implemented through S39, S41, S43, S49, S45 or S47 under the same assignment. In place of the full acceptance of RG03 and RG04, admission relies only on two named partial results that are verified independently and accepted by the owner: PART-RG03-CI (S36) and PART-RG04-STATIC (S37). Every other work package accepted at G06, and each of these six whenever its early step is not used or no longer valid, keeps S26 after S25 (G04). The decision changes only when G05 may be given to these six work packages and on which evidence. It changes no gate, work package, acceptance gate, dependency, requirement, verification specification, acceptance criterion, planning manifest or execution contract; GATE-1 to GATE-4 are unchanged and contract 1.0.0 stays in force. | 0009, 0028 | CR01, CR02, CR03, CR05, AF02, AF03 |

Earlier owner decisions that remain valid:

- Repository visibility: public repository, private future Project (ADR-0003)
- License: Apache-2.0 (ADR-0002)
- Ansible-first for infrastructure (P-51, ADR-0007)
- Name agnosticism is mandatory (P-35–P-40)
- Repository security and governance baseline of assignment 01 (G00), including accepted residual risks (ADR-0004, evidence key EVD-G00)

### Operational decisions

Eleven accepted owner decisions concern software versions, planning automation, RG01, settings and evidence. They are separate from the 30 B-decisions and the five gate decisions, and add no principle, requirement, ADR, gate or work package. None of them authorizes any execution. Conditions and limits are in `operational_decisions` of the same register.

OD-04 is accepted as a design direction only. No coordination mechanism is technically accepted, and REQ-GOV-014 and REQ-GOV-016 apply in full.

OD-02 and OD-11 apply to both RG04 and TC04 (owner clarification of these two decisions). This does not authorize implementing TC04. TC04 needs its own verification and acceptance; acceptance of RG04 is not acceptance of TC04.

OD-03, OD-04, OD-07, OD-09 and OD-10 also carry owner clarifications. Each is one condition of the record that begins with its label followed by ", by owner clarification:"; another artifact, such as the settings baseline, refers to it by record ID and label. They clarify accepted decisions and authorize nothing.

| ID | Decision | Status | Kind | Meaning | ADRs | Work package |
|---|---|---|---|---|---|---|
| OD-01 | Latest Stable Compatible | Accepted | Policy | Software is selected at implementation time as the latest stable, actively supported and security-maintained version that satisfies the applicable compatibility, trust, licensing and operational requirements. The policy covers the whole project. | 0008, 0030 | EA04 |
| OD-02 | Deterministic JSON executable plans | Accepted | Policy | The RG04 tool and the TC04 automation use the same strict deterministic JSON format for their executable plans. | 0016 | RG04, TC04 |
| OD-03 | Settings-baseline format | Accepted | Policy | The normative settings baseline uses JSON with JSON Schema. | 0004, 0014 | RG04 |
| OD-04 | GitHub-native cross-host coordination | Accepted | Design direction | Investigation and future development of a repository-native coordination record, based on a GitHub lock reference, is accepted as a design direction only. GitHub-native coordination metadata in the explicitly bound repository is potentially compatible with the prohibition on an external state service. | 0016 | RG04 |
| OD-05 | Separate test authentication | Accepted | Policy | Isolated tests use a separate test authentication context. | 0003, 0016 | RG04 |
| OD-06 | Native Epic Issue Type | Accepted | Policy | Native availability of the issue type Epic is established through a future controlled manual owner action. | 0022 | RG04 |
| OD-07 | Two isolated verification environments | Accepted | Policy | Isolated GitHub verification uses two successive pairs of a private repository and a private Project. | 0014, 0016, 0028, 0029 | RG04 |
| OD-08 | RG01 implementation scope and sequence | Accepted | Policy | RG01 follows the controlled publication of the planning manifest. | 0008, 0014, 0028, 0029 | RG01 |
| OD-09 | Settings-baseline desired policy | Accepted | Policy | The settings baseline consolidates the previously accepted governance values of G00 and the approved settings-baseline proposal. | 0003, 0004, 0029 | RG04 |
| OD-10 | Local tooling and evidence management | Accepted | Policy | The RG04 tool stays outside the reusable repository tree. The existing local project organization is preserved. | 0014, 0016 | RG04 |
| OD-11 | Operational tool rules | Accepted | Policy | Five operational rules apply to the RG04 tool and the TC04 automation: plan validity, stable-key integrity, recovery of missing operator fields, manifest acceptance and safe Project initialization. | 0016, 0022 | RG04, TC04 |

## Support matrix

Accepted initial scope (decision B-06, ADR-0008). Required means mandatory development and VM-based validation; Deferred means not supported and rejected before any mutation.

| Operating system | Architecture | Single-node | Multi-node |
|---|---|---|---|
| Ubuntu 24.04 LTS | amd64 | Required | Required |
| Ubuntu 26.04 LTS | amd64 | Required | Required |
| Ubuntu 24.04 LTS | arm64 | Deferred | Deferred |
| Ubuntu 26.04 LTS | arm64 | Deferred | Deferred |

Upstream verification (verification date 2026-12-09):

| Fact | Source |
|---|---|
| Ubuntu 24.04 LTS: released April 2024; standard security maintenance until May 2029; expanded security maintenance (Ubuntu Pro) until May 2034 | https://ubuntu.com/about/release-cycle |
| Ubuntu 26.04 LTS ("Resolute Raccoon"): released April 2026; standard security maintenance until May 2031; expanded security maintenance (Ubuntu Pro) until May 2036 | https://ubuntu.com/about/release-cycle, https://wiki.ubuntu.com/Releases |
| Standard security maintenance for packages in Main does not require Ubuntu Pro | https://ubuntu.com/about/release-cycle |
| Default `python3`: 3.12 on Ubuntu 24.04, 3.14 on Ubuntu 26.04 | https://packages.ubuntu.com/noble/python3, https://packages.ubuntu.com/resolute/python3 |
| ansible-core 2.20 and 2.21: control node Python 3.12–3.14, target Python 3.9–3.14; ansible-core 2.22: control node Python 3.13–3.15 | https://docs.ansible.com/ansible/latest/reference_appendices/release_and_maintenance.html |
| Ubuntu 26.04 packages ansible-core 2.20.1 (universe) | https://packages.ubuntu.com/resolute/ansible-core |

Consequences for later decisions (not decided here): an ansible-core release whose control-node range includes Python 3.12 and 3.14 can use the distribution Python on both LTS releases; ansible-core 2.22 cannot use the Python 3.12 of Ubuntu 24.04 as a control node. The final ansible-core version is decision B-17; the VM infrastructure is decision B-07. The Ubuntu 24.04 ansible-core package version could not be retrieved (the package site did not respond) and is UNVERIFIED.

### Target admission

Target admission decides whether a concrete target platform lies within the approved support scope (REQ-ARC-007, ADR-0008). The machine-readable rule is `target_admission` in [`template/manifest.json`](../template/manifest.json). It reads only the support matrix above: it depends neither on the system profile nor on validation records, so an unsupported platform is rejected in every profile, production or not.

- A target is identified by operating system (distribution and release), architecture and topology. Values are compared exactly; nothing is normalized or guessed.
- A target is admitted only if all three are present and the combination is **Required** in the support matrix. Every other target is rejected before mutation authorization (fail closed).
- Where no concrete target is involved, for example when capabilities are selected for an architecture study, admission is not evaluated and capability selection is unchanged. As soon as a concrete target is required, a missing identity is a rejection.

| Error | Rejected when |
|---|---|
| `ADMISSION:MISSING-OS` | Operating system identity absent or empty |
| `ADMISSION:UNSUPPORTED-OS` | Operating system identity (distribution and release) not in the support matrix |
| `ADMISSION:MISSING-ARCH` | Architecture identity absent or empty |
| `ADMISSION:UNSUPPORTED-ARCH` | Architecture not in the support matrix for the operating system |
| `ADMISSION:MISSING-TOPOLOGY` | Topology absent or empty |
| `ADMISSION:INVALID-TOPOLOGY` | Topology is neither single nor multi |
| `ADMISSION:DEFERRED-PLATFORM` | Combination is in the support matrix but Deferred |

Four decisions stay separate. Admission is a precondition for the other three, and a positive result of one never implies another:

| Step | Question | Established by |
|---|---|---|
| 1. Target admission | Is the platform within the approved support scope? | This rule |
| 2. Technical validation | Has the exact combination been tested on actual virtual machines? | Validation matrix records; currently none |
| 3. Eligibility | May the combination be used for production or public exposure? | SEL-05 and SEL-07 in [Contracts and capabilities](05-contracts-and-capabilities.md) |
| 4. Mutation authorization | May this target be changed now? | Separate explicit authorization |

Synthetic fixtures ([`selection-examples.json`](../tests/fixtures/selection-examples.json), `admission_examples`):

| Fixture | Description | Target (OS / architecture / topology) | Profile | Expected |
|---|---|---|---|---|
| AP01 | Approved scope: Ubuntu 24.04 LTS, amd64, single-node | Ubuntu 24.04 LTS / amd64 / single | — | Admitted |
| AP02 | Approved scope: Ubuntu 24.04 LTS, amd64, multi-node | Ubuntu 24.04 LTS / amd64 / multi | — | Admitted |
| AP03 | Approved scope: Ubuntu 26.04 LTS, amd64, single-node | Ubuntu 26.04 LTS / amd64 / single | — | Admitted |
| AP04 | Approved scope: Ubuntu 26.04 LTS, amd64, multi-node | Ubuntu 26.04 LTS / amd64 / multi | — | Admitted |
| AN01 | Unsupported operating system | Debian 13 / amd64 / single | — | Error: ADMISSION:UNSUPPORTED-OS |
| AN02 | Unsupported release of a supported distribution | Ubuntu 22.04 LTS / amd64 / single | — | Error: ADMISSION:UNSUPPORTED-OS |
| AN03 | Deferred arm64, single-node | Ubuntu 24.04 LTS / arm64 / single | — | Error: ADMISSION:DEFERRED-PLATFORM |
| AN04 | Deferred arm64, multi-node | Ubuntu 26.04 LTS / arm64 / multi | — | Error: ADMISSION:DEFERRED-PLATFORM |
| AN05 | Unsupported processor architecture | Ubuntu 24.04 LTS / riscv64 / single | — | Error: ADMISSION:UNSUPPORTED-ARCH |
| AN06 | Missing operating system identity | (missing) / amd64 / single | — | Error: ADMISSION:MISSING-OS |
| AN07 | Missing architecture identity | Ubuntu 24.04 LTS / (missing) / single | — | Error: ADMISSION:MISSING-ARCH |
| AN08 | Invalid topology | Ubuntu 24.04 LTS / amd64 / cluster | — | Error: ADMISSION:INVALID-TOPOLOGY |
| AN09 | Missing topology | Ubuntu 24.04 LTS / amd64 / (missing) | — | Error: ADMISSION:MISSING-TOPOLOGY |
| AN10 | Unsupported platform in a non-production profile without public exposure | Debian 13 / amd64 / single | non-production, no attributes | Error: ADMISSION:UNSUPPORTED-OS |
| AN11 | Unsupported platform in a production profile | Debian 13 / amd64 / single | production | Error: ADMISSION:UNSUPPORTED-OS |
| AN12 | Deferred platform in a public non-production profile | Ubuntu 24.04 LTS / arm64 / single | ingress_external+public_exposure | Error: ADMISSION:DEFERRED-PLATFORM |
| AN13 | Incomplete identity that resembles a supported platform (no normalization) | Ubuntu 24.04 / amd64 / single | — | Error: ADMISSION:UNSUPPORTED-OS |
| AN14 | Empty target identity | (missing) / (missing) / (missing) | — | Error: ADMISSION:MISSING-OS, ADMISSION:MISSING-ARCH, ADMISSION:MISSING-TOPOLOGY |

These fixtures demonstrate the rule at design level only. Rejection on an actual host, based on facts read from that host, is a future obligation of the bootstrap implementation (BF02) and has not been implemented or tested.

## Service objectives and risk acceptance framework

Generic framework for service level objectives, recovery objectives and formal risk acceptance (REQ-OPS-001, P-31). It defines how objectives and accepted risks are stated, measured, evidenced and reviewed. It sets **no targets**: availability percentages, recovery targets, retention periods, criticality tiers and products are determined later, per system, from the system profile, the service requirements and the capability decisions concerned. Nothing in this section claims that monitoring, backup or recovery has been implemented or tested.

| Term | Definition |
|---|---|
| Service level indicator (SLI) | A measurement: the quantity observed at the logical endpoint of a service, with its unit and measuring point. An indicator has a value, never a target |
| Service level objective (SLO) | A target for exactly one indicator over a stated measurement window. An objective without a defined indicator is invalid |
| Recovery time objective (RTO) | Maximum accepted time from the recovery starting point to the restoration condition. Starting point: the start of the disruption or, if that cannot be established, its first detection; the record states which one was used. Restoration condition: the service passes its readiness and health checks at its logical endpoint and, for stateful services, the data consistency check |
| Recovery point objective (RPO) | Maximum accepted data-loss interval: the time between the last consistent recoverable state and the disruption, for an explicitly stated data scope. Data outside the stated scope has no recovery claim |
| Accepted residual risk | A risk that remains after the applicable requirements have been met, or that lies outside their scope, accepted by the owner for a stated scope and period |

Each objective or accepted risk is a record that covers every aspect below. A record with a missing aspect is incomplete and cannot support acceptance.

| Aspect | SLO | RTO | RPO | Risk acceptance |
|---|---|---|---|---|
| Purpose and applicability | States the service quality users may rely on; applies to services with a logical endpoint that declare an objective | Bounds the interruption of a service; applies to every service for which recovery is claimed | Bounds the loss of data; applies to stateful services, per data scope. Stateless services state that no data scope applies | Makes a remaining risk explicit; applies to residual risks only |
| Responsible owner | Service owner; the system owner approves the target | Service owner; the system owner approves the target | Data owner; the system owner approves the target | System owner decides; for this template the repository owner |
| Measurement method | Indicator, unit, measuring point and calculation, defined before the target | Timed recovery exercise from starting point to restoration condition | Comparison of the recovered state with the state at the disruption, for the data scope | Likelihood and impact assessed with the rating of the risk register, including existing measures |
| Measurement window | Stated with the objective; the target has no meaning without it | Each exercise and each actual recovery; no averaging across events | Each exercise and each actual recovery; no averaging across events | Validity period stated in the record |
| Required target definition | Numeric target, unit and window; set per system, none set here | Duration, starting point and restoration condition; set per system, none set here | Interval and data scope; set per system, none set here | Scope, remaining likelihood and impact, rationale and conditions |
| Evidence requirements | Measurements over a complete window, bound to the configuration measured | Result of a restore exercise on a clean node (REQ-RES-001), bound to the configuration tested | Result of the same exercise, including the data consistency check | Explicit owner decision with date, under a stable evidence key |
| Handling of deviations | Record, find the cause, correct, or have the owner approve a changed objective; the target is never adjusted silently | The recovery claim is withdrawn until a new exercise meets the objective | The recovery claim is withdrawn until a new exercise meets the objective | Conditions no longer met: the acceptance lapses and the risk is open again |
| Review and expiry conditions | Review date in the record; also on a change of service, indicator or criticality. Expired: no claim | Review date in the record; also after a change of the recovery path or an actual recovery. Expired: no claim | Review date in the record; also after a change of data scope or classification. Expired: no claim | Expiry date or review moment is mandatory; also on changed scope, threat or exposure. Expired: not accepted |
| Relationship to service criticality and data classification | Criticality, declared by the system owner, determines whether an objective is required and how strict it is | Criticality determines the objective and the recovery order, including dependencies | Data classification (REQ-DAT-001) and criticality determine data scope and objective; recovered copies keep the classification of the source | Criticality, classification and public exposure weigh in the impact; they never justify omitting a mandatory control |
| Relationship to the acceptance and risk policies | A missed or unmeasured objective is never PASS | Without an exercise the status is UNVERIFIED | Without an exercise the status is UNVERIFIED | Recorded in the [risk register](03-security-and-privacy.md#risk-register) within the [risk acceptance boundaries](../docs/governance/acceptance-policy.md#risk-acceptance-boundaries) |

Rules:

1. **Risk acceptance is not conformity (decision B-25).** An accepted residual risk never changes the status of a requirement. A failed mandatory requirement remains FAIL and blocks its gate, whatever risk is accepted. Mandatory security requirements cannot be bypassed through risk acceptance.
2. Objectives are consistent along dependencies: a service cannot claim a stricter recovery objective than the dependencies it needs for recovery.
3. An objective is a design statement until its evidence exists. Design documents, exercises on synthetic data and test environments never prove a production objective.
4. Concrete values and records belong to the derived system. Work packages of the observability, data, recovery and lifecycle capabilities define them at their own gates (REQ-OBS-001, REQ-DAT-001, REQ-DAT-002, REQ-RES-001, REQ-LCM-001); this template stores no values.
5. The risks accepted at G00 (R-01 to R-07) predate this framework and keep their status. Aspects that the risk register does not yet record for them, such as the review moment, are added at their next review; every new or renewed acceptance meets the framework in full.

## Template versioning and release

| Topic | Policy |
|---|---|
| Version scheme | SemVer; `0.y.z` until G-TC06; `1.0.0` = first certified template |
| MAJOR / MINOR / PATCH | Breaking contract/schema/structure/CLI or support matrix removal / new capability or status promotion / fixes without behavior change |
| Release identity | Tag `vX.Y.Z` on an accepted `main` SHA; release by owner (policy, not technically enforced: R-01); release notes refer to gate evidence |
| Release artifacts | Changelog, SBOM, checksums, attestation (ADR-0018); immutable releases from the first real release [B-23] |
| Pre-1.0 | No support commitment; breaking changes permitted in MINOR, always in changelog |

## Support and upgrade

| Topic | Policy |
|---|---|
| Supported versions | From 1.0: only the latest MINOR of the latest MAJOR; security fixes only there |
| End-of-support | Announced in changelog and manifest with each MAJOR |
| Deprecation | At least one MINOR advance notice |
| Derived repos | Record source version and SHA (REQ-INI-003); **no automatic synchronization** |
| Upgrade path | Per release an upgrade note: changes per contract/schema, migration steps, compatibility matrix. A derived repository performs an upgrade via its own PR with its own gates |
| Support matrix | Initial scope as above (B-06); validated combinations per capability and release in the validation matrix of the manifest; recalibration at each Ubuntu LTS or ansible-core release |

## Dependency version and lifecycle policy

This policy applies project-wide (decision OD-01). It selects no version and authorizes no installation or upgrade. It works within the existing principles and adds none.

1. **Selection.** At implementation time, the latest stable, actively supported and security-maintained version is selected that satisfies the applicable compatibility, trust, licensing and operational requirements. Within a selected release line, the latest suitable stable security-maintained patch release is preferred.
2. **Preference.** Supported LTS releases and distribution-maintained packages are preferred where appropriate. An Ubuntu package is not replaced by an external source merely because upstream offers a higher version number.
3. **Support scope.** Ubuntu 24.04 LTS and 26.04 LTS stay supported ([support matrix](#support-matrix)). A selected version is validated against all applicable supported configurations.
4. **Excluded versions.** No alpha, beta, release candidate or nightly dependency is part of the accepted production scope.
5. **Sources and identity.** Only authoritative trusted sources are used. The exact selected version and its integrity identity are recorded.
6. **Deployment.** A deployment never selects an unverified latest version dynamically.
7. **Upgrade.** An upgrade is evaluated and verified in a controlled way before use.
8. **Security maintenance.** Required security maintenance is preserved. Operating system packages are not pinned so rigidly that applicable security updates are blocked.

The general rules apply to every category. The table adds only rules that come from an accepted decision or requirement, each with its source.

| Category | Specific rule and source |
|---|---|
| Ubuntu packages | Distribution package preferred where appropriate; not replaced by an external source merely because of a higher upstream version number; no rigid pinning that prevents applicable security updates (OD-01) |
| Kernel and firmware | General rules only |
| Ansible Core | Runtime isolated, and pinned with hashes or digests from approved sources (REQ-AUT-003, REQ-SUP-001); ansible-core 2.21.x in an isolated venv with the distribution Python, installed from a hash-pinned offline wheelhouse (B-17, ADR-0009) |
| Python runtimes | General rules only |
| Python dependencies | Pinned with hashes or digests from approved sources (REQ-SUP-001) |
| GitHub CLI | Verified official upstream release with exact version and checksum preferred, where the distribution package does not satisfy the accepted security and support requirements; checked again against current official release and security information at implementation time (OD-01) |
| GitHub Actions | Full commit SHA (ES-10, REQ-SEC-005) |
| Container images | Pinned with a digest from an approved source (REQ-SUP-001) |
| Infrastructure services | General rules only |
| External APIs | General rules only |
| Development and validation tools | General rules only |

Response periods, the review interval, the lead time before end of life and the maximum length of an exception are not decided. They need an owner decision.

## Reactivation of Dependabot security updates

Disabled since assignment 01 (R-06, accepted). Reactivation only if **all** criteria are demonstrably PASS:

1. CI with lint, test and security jobs runs green on `main` (CR02, CR03).
2. Required checks have been added to the `main` ruleset (CR06, owner consent).
3. `dependabot.yml` exists and keeps actions at full SHA.
4. Dependabot PRs run with a read-only token, without secrets; auto-merge remains off.
5. Owner gives explicit consent.

Thereafter: enable via API, readback, record in the CR06 evidence. Dependabot version updates follow the same criterion.
