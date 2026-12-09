# Security Policy

## Current status

This repository is under active development. No stable release has been published, and no version is formally supported yet.

## Reporting a vulnerability

Please report suspected vulnerabilities **privately**. Do not open a public issue, pull request or discussion for a security problem.

1. Open the **Security** tab of this repository.
2. Select **Report a vulnerability** (GitHub private vulnerability reporting).
3. Describe the issue, the affected files, commit or version, the steps to reproduce it and the potential impact.

Private vulnerability reporting is the only reporting channel. Do not include real secrets, credentials, personal data or production details in a report. Use synthetic examples.

## Supported versions

| Version | Status | Security handling |
|---|---|---|
| Default branch (development) | No formal support | Best effort: reports are triaged and fixes are made on the default branch through the normal reviewed pull request process |
| Formally supported releases | None exist yet | Will be defined by the published version and support policy once the first stable release is accepted; until then no release receives formal security support |

Derived systems created from this template are owned by their operators. A vulnerability in template content that is inherited by derived systems is in scope; operating those systems is not.

## What to expect

- Reports are handled on a best-effort basis by the maintainer. There is no paid support, no service level and no guaranteed response or fix time.
- An acknowledgement is given in the private advisory once the report has been reviewed.
- Confirmed vulnerabilities are fixed through the normal reviewed pull request process. Disclosure is coordinated with the reporter through the private advisory.
- Credit is given in the published advisory unless you ask otherwise.

## Scope

In scope:

- the content of this repository, including documentation, schemas, contracts, automation and workflows;
- privilege escalation, trust boundary violations, bypass of initial trust anchors, unauthorized trust extension, unsafe defaults, credential exposure and bypass of review or acceptance controls, including issues that start from a limited or partially privileged position.

Out of scope:

- the operation of systems derived from this template by third parties (report to the operator);
- vulnerabilities in third-party dependencies themselves (report upstream; how this template pins, verifies or uses a dependency remains in scope);
- issues that require an attacker who already has full, legitimate administrative control of the affected host and gains nothing beyond that control.
