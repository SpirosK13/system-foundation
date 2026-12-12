# Acceptance Policy

| Attribute | Value |
|---|---|
| Policy version | 1.0.0 |
| Status | Policy accepted (decision B-25, ADR-0028); acceptance of a publication of this text at G02 is repository-specific, see [Acceptance status](../../architecture/README.md#acceptance-status) |
| Responsible work package | EA06 |

This policy defines how requirements and gates are accepted. It applies together with the [execution contract](execution-contract.md).

Status of this text: the policy is accepted by decision B-25 and ADR-0028. The acceptance of a publication of this text is repository-specific. In the source repository in which this template is maintained, the owner accepted the reviewed G02 publication; that acceptance is recorded under the stable evidence key `EVD-G02` and binds exactly the publication that was reviewed, so a later change is covered only by its own evidence and owner acceptance. A derived repository does not inherit it: there, G02 starts as Not executed, and acceptance there requires that repository's own evidence records and an explicit owner decision.

## Gate acceptance policy

| Status | Meaning | Effect on gate |
|---|---|---|
| **PASS** | Demonstrably met, with evidence at exact SHA | Only status that accepts a mandatory applicable requirement |
| **FAIL** | Tested, not met | **Blocks** |
| **BLOCKED** | Cannot be tested (e.g. no VM capacity) | **Blocks** |
| **UNVERIFIED** | Not (sufficiently) demonstrated | **Blocks** |
| **DEFERRED** | Formally placed outside the scope of this gate | Only permitted through an explicitly approved scope decision; otherwise invalid and therefore blocking. Mandatory security requirements are never silently bypassed through scope changes |
| **NOT APPLICABLE** | Requirement does not apply in this context | Only with documented justification (e.g. selection rule not applicable), confirmed by independent review |

Rules:

1. A gate is **GO** if and only if every applicable mandatory requirement is **PASS**, every N.A. is substantiated and confirmed, and every DEFERRED refers to a formal scope decision.
2. **Risk acceptance ≠ conformity.** An accepted residual risk is registered separately (risk register, with scope and review moment). It does not change the status of a requirement: a FAIL with accepted risk remains FAIL and blocks. If the owner does not want to enforce such a requirement, a formal scope decision is required (requirement becomes DEFERRED or is changed via ADR).
3. Test status is never production status.
4. A gate report contains per requirement: status, VT-ID, evidence link, exact SHA.
5. Reclassification of a status requires new evidence or a formal decision; never silently.
6. A requirement is applicable to a gate if its latest acceptance gate ([Binding of requirements to gates](../../architecture/06-verification-and-acceptance.md#binding-of-requirements-to-gates)) is that gate or lies earlier, and the scope applies. Previously demonstrated PASS remains valid unless a later change invalidates the evidence.
7. No gate uses evidence that is only produced after that gate (machine-checked).
8. Evidence is linked to the exact commit SHA or configuration version it applies to. A relevant later change invalidates the affected evidence.
9. Formal gate acceptance requires independent review and explicit owner acceptance.
10. Issues, Epics and milestones are closed only after acceptance of their required evidence.

## Repository governance publication (decision B-04)

LICENSE (unmodified Apache-2.0 text) and SECURITY.md are published together in one separate repository governance pull request (RG02), independent of the architecture publication.

| Decision | Status |
|---|---|
| License selection (Apache-2.0) | Accepted |
| Publication strategy (one separate RG02 pull request) | Accepted (B-04) |

RG02 execution is repository-specific. In every repository each execution item moves through the following states, and each state is established only by evidence of that repository:

| Execution item | States | Required evidence |
|---|---|---|
| RG02 draft pull request publication | Not executed, Authorized, Completed | Owner authorization; pull request record |
| Repository publication of LICENSE and SECURITY.md | Not executed, Published | Merge into the default branch; file identities |
| RG02 work package acceptance | Not executed, Pending acceptance, Accepted | Independently reviewed evidence record under the stable key `EVD-RG02` and explicit owner acceptance |

A derived repository does not inherit the RG02 execution status or acceptance of the source repository; every execution item starts as Not executed. The execution status of the source repository is recorded in [ADR-0002](../../architecture/adr/0002-license-apache-20.md#execution-status-in-the-source-repository-not-inherited) and is not evidence for any other repository.

## CI transition policy

Scope: only until the applicable CI pipeline is operational and accepted (CR01 to CR06).

1. Applicable architecture and governance requirements are verified through reproducible local validation, independent review, and evidence bound to the exact applicable content (commit SHA or tree hash).
2. CI is reported as **not yet available**. No simulated CI result and no fabricated PASS is permitted.
3. Required technical tests are never waived because CI is unavailable. A requirement whose verification needs a technical test that has not run remains UNVERIFIED or BLOCKED.
4. The transition policy expires for a requirement when the CI pipeline that verifies it is accepted. From then on, the Definition of Done (ES-03) applies in full.

## Definition of Ready

Stable key, goal, scope/non-scope, requirement IDs, dependencies resolved or planned, acceptance criteria, test approach, risks, authorization present (ES-02)

## Definition of Done

Acceptance criteria demonstrable; CI green on exact SHA; docs/ADR updated; traceability updated; review done; evidence linked; owner acceptance; **only then** close. Until the applicable CI pipeline is accepted, the CI condition is met only through the CI transition policy of the acceptance policy; CI is reported as not yet available. (ES-03)

## Evidence management and retention

1. Git holds stable evidence keys (`EVD-<gate>-<subject>`), never execution evidence or repository-specific IDs (decision B-28).
2. Evidence lives in GitHub-native records of the repository concerned: gate pull requests, CI records and release assets.
3. Evidence integrity and provenance must be verifiable, for example through checksums and attestations.
4. Expiring CI artifacts are never the sole source of mandatory long-term evidence. Evidence needed beyond the CI retention period is attached to the gate pull request or a release of the repository concerned.
5. Confidential evidence is never stored in public records. It requires separately authorized secure storage.

## Independent review

A gate is accepted only after an independent review of the evidence and an explicit owner decision. Generated documents are reviewed against their machine-readable source; the reviewer reproduces the validation from an isolated working directory.

## Risk acceptance boundaries

1. Risk acceptance is not evidence of conformity. An accepted risk does not change the status of a requirement.
2. Accepted risks are recorded in the [risk register](../../architecture/03-security-and-privacy.md#risk-register) with scope and review moment.
3. Risks cannot be accepted to bypass a mandatory security requirement; that requires a formal, explicit scope decision.
4. Test status never implies production status.
