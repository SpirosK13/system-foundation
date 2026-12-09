# Execution Contract

| Attribute | Value |
|---|---|
| Contract version | 1.0.0 |
| Status | Proposed for acceptance at G02 (decision B-01, ADR-0026) |
| Source | Common execution contract of the original assignment package v5.0 (historical input, not stored in this repository), consolidated with the owner decisions recorded in [`architecture/registers/decisions.json`](../../architecture/registers/decisions.json) |
| Change control | Pull request, independent review and explicit owner acceptance (see [Change control](#7-change-control)) |

This document is the single authoritative source of the execution rules for every assignment and work package of this template. Other documents reference these rules; they do not repeat them. Where another document appears to conflict with this contract, execution stops until the conflict is resolved.

**This contract does not grant authorization.** Authorization is always a separate, explicit owner decision for a named assignment, repository and scope.

## 1. Scope and authorization

1. Act only on the repository the owner has explicitly designated for the assignment: `OWNER/TEMPLATE_REPO`, or `OWNER/SYSTEM_REPO` for a derived system. These placeholders are technical locators, not product identity.
2. Before acting, verify owner, repository ID, default branch, permissions, visibility, current commit SHA and scope. If any value is missing, unverifiable or different from the authorized baseline, stop and ask for confirmation.
3. An assignment file or prompt is not authorization by itself.
4. Every assignment references an explicitly approved version of this contract, by contract version or by commit SHA. The contract that applies to an active assignment is never replaced automatically during that assignment.
5. Missing or conflicting authorization conditions cause execution to stop. Do not resolve them by assumption.

## 2. Read-only start

1. Begin read-only. Read the approved architecture, requirements, ADRs, contracts, policies, dependency graph and evidence at the relevant exact commit.
2. On a conflict, a missing predecessor acceptance or unexpected access, stop.
3. Decisions recorded in Git are authoritative. Proposals are not automatically accepted.

## 3. Phases

| Phase | Content | Stop condition |
|---|---|---|
| A | Gap analysis, threat model, alternatives, requirements, ADR proposals, dependencies, test plan and change plan | Stop for design approval |
| B | After separate authorization: publish planning and documentation through a branch and pull request; create native GitHub issues, milestones and relationships where supported | Stop for planning acceptance |
| C | Execute only separately authorized work packages, through a branch and a draft pull request; independent review; explicit merge and release approval | No direct pushes to the default branch |
| D | Demonstrable acceptance | Stop for the owner's decision |

Assignments that manage authorized GitHub metadata may specify exceptions to these phases. No code changes are made without approval.

## 4. Prohibitions without separate authorization

1. Do not change other repositories, account-wide settings, visibility, bypass actors, permanent credentials, paid services, real production hosts or live customer data.
2. Do not place secrets, internal hostnames, production IP addresses, inventories, personal data or sensitive logs in GitHub, including in a private Project.
3. Use isolated virtual machines and synthetic fixtures for tests.
4. Never run untrusted pull request code with write tokens, secrets or persistent trusted runners.
5. Never print tokens.
6. Do not create tokens, secrets, variables or deploy keys, request additional permissions, or change authentication.

## 5. Engineering rules

1. Ansible-first for infrastructure: standard playbooks, roles, inventory, host groups and handlers. Ansible-first does not mean Ansible-only; the division of automation responsibilities is defined by ADR-0030 and ADR-0016.
2. Bash only for minimal trusted initialization, entrypoints or a necessary, documented exception. No own automation, dependency or discovery engine.
3. Name-, application-, repository- and topology-agnostic where meaningful. No universal compatibility claims.
4. One owner per resource; contract-driven; fail closed; least privilege; privacy, security and public by design; reproducibility.
5. Select one tested implementation per capability. Alternatives are not an obligation.
6. Use standard GitHub functionality and the official CLI and API. Check permissions and availability. Do not simulate native relationships or status checks that do not exist.
7. Use one private Project per concrete project context, milestones as acceptance milestones, parent and leaf issues, and native dependencies. No duplicates. Use stable requirement and capability IDs, not fixed issue or milestone numbers. Submit deviations for approval.
8. Before choosing a technology, verify upstream documentation, supported operating systems and architectures, tool versions, licenses, dependencies and maintenance. Pin and validate versions.
9. Reuse the existing logging, schemas, runtime, locking, status, recovery and readiness mechanisms. No parallel framework.
10. All repository engineering content is written in English (ADR-0025). Stable identifiers are never translated or renumbered.

## 6. Acceptance and reporting

1. Acceptance follows the gate acceptance policy in [`acceptance-policy.md`](acceptance-policy.md). Only evidence-supported PASS satisfies an applicable mandatory requirement.
2. No issue, Epic or milestone is closed or marked Done without accepted evidence.
3. No simulated acceptance and no automatic rollout.
4. The final report of an assignment contains: repository ID and links; exact base, head and tested SHA; scope; changes; the requirement–verification–evidence matrix; CI results; before and after state where applicable; risks; tests not performed; remaining decisions; and a GO/NO-GO recommendation per gate. PASS, FAIL, BLOCKED, DEFERRED, UNVERIFIED and NOT APPLICABLE are reported explicitly and separately.
5. Stop after reporting, for the owner's acceptance.

## 7. Change control

1. This contract changes only through a pull request that changes this file and its version number, followed by independent review and explicit owner acceptance.
2. A new contract version applies only to assignments that reference it explicitly.
3. The original assignment package v5.0 is preserved outside this repository as historical input. It is not normative where this contract or an accepted decision differs from it.
