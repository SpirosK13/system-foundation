# Contributing

Anyone can propose a change through an issue or a pull request. A proposal does not authorize work. It is not accepted automatically: the repository owner decides. Work is carried out only after a separate, explicit authorization by the owner.

This guide shows how a change moves from proposal to acceptance. The binding rules are in the [execution contract](docs/governance/execution-contract.md) and the [acceptance policy](docs/governance/acceptance-policy.md). If this guide seems to say something else, they apply.

## Before you post

- **Suspected vulnerability:** report it privately, as described in the [security policy](SECURITY.md). Do not open an issue or a pull request for it.
- **Public content:** never include secrets, internal hostnames, production IP addresses, inventories, personal data or sensitive logs. Use synthetic examples.
- **Generic files:** do not put names or identifiers of an actual repository, owner, host or account in the files, and no execution evidence. See [public information handling](architecture/03-security-and-privacy.md#public-information-handling-and-evidence-separation).
- **Language:** write repository content in English. Do not translate or renumber stable identifiers such as requirement IDs.

## Issues

Use the template for a bug report or a feature proposal. Work starts only when it meets the [Definition of Ready](docs/governance/acceptance-policy.md#definition-of-ready), which includes explicit authorization by the owner.

## Pull requests

Authorized work goes through a branch and a draft pull request:

1. Work on a branch, or in a fork if you have no write access. Nothing is pushed directly to the default branch.
2. Open the pull request as a **draft** and fill in the template.
3. Use a title in the form `type(scope): summary`, for example `docs(governance): describe the review process`.
4. Update documents, decision records and traceability when your change affects them.
5. Write tests first for contracts, schemas and security controls. Every security control needs a negative test.

Pull requests are squashed into one commit.

## References to issues

Refer to an issue with `Refs #<issue-number>`, one line per issue. If there is no issue, write `Refs: none`.

Closing keywords are prohibited in pull request descriptions, commit messages and squash-merge messages. These are all forms of *close*, *fix* and *resolve*. When an issue reference follows such a word, GitHub can close the issue on merge, before its evidence is accepted. Two cases are easy to miss:

- GitHub can copy the title and the description into the merge message, hidden comments included. Check all of them.
- A link made in the **Development** section of a pull request or issue also closes the issue on merge. Do not make one.

## Verification and evidence

Report each applicable requirement with its verification ID, status, evidence and the exact commit. Use only the statuses of the [gate acceptance policy](docs/governance/acceptance-policy.md#gate-acceptance-policy), and never report a result for a check that did not run.

Until the CI pipeline has been accepted, report CI as *not yet available* and follow the [CI transition policy](docs/governance/acceptance-policy.md#ci-transition-policy). This does not waive any required test.

Put evidence in the GitHub records of the repository, such as the pull request, and not in the files. Never put confidential evidence in a public record; see [evidence management](docs/governance/acceptance-policy.md#evidence-management-and-retention).

## Review, merge and acceptance

Each step below is separate. None of them implies the next one.

| Step | What it means | What it does not mean |
|---|---|---|
| Authorized to execute | The owner permitted this exact work | Permission to merge |
| Ready | The Definition of Ready is met, authorization included | The work is done |
| Implementation complete | The author finished the change | The change is verified |
| Validated by the author | The author ran the checks and reported them | Independent verification |
| Independently verified | An independent reviewer assessed the change and its evidence | Permission to merge |
| Authorized to merge | The owner permitted the merge of this exact commit | Acceptance of the work |
| Published | The merge is done and its content was checked | Acceptance of the work |
| Accepted | The owner explicitly accepted the work on its evidence | Permission to close the issue |
| Issue closed | The conditions below are met | Acceptance of an Epic, milestone or gate |

**No required approval is not the same as no review.** The repository settings can allow a merge without an approving review, for example when there is only one maintainer. Independent review and explicit owner acceptance are still needed. An automated review does not replace independent review.

## Closing issues

Work is finished only when the [Definition of Done](docs/governance/acceptance-policy.md#definition-of-done) is met. An issue is closed only after all of the following:

1. The work is complete and independently verified.
2. The publication is accepted, where applicable.
3. Every mandatory applicable requirement has the status PASS, with references to the evidence.
4. The owner has explicitly accepted the work.
5. The change to Done is explicitly authorized.

Epics and milestones are never closed only because their parts are closed. A mandatory work package is not closed as not planned or duplicate without an approved scope decision.

## Deviations

Report a deviation from a requirement, a decision or these rules before you continue, and ask for approval. Short acceptance criteria never waive a requirement. An accepted risk does not turn FAIL into PASS; see [risk acceptance boundaries](docs/governance/acceptance-policy.md#risk-acceptance-boundaries).
