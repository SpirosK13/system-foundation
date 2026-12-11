# ADR-0030: Separation of GitHub and infrastructure automation

| Attribute | Value |
|---|---|
| Status | Accepted |
| Owner decisions | B-27 |
| Decision dependencies | ADR-0007 |
| Design constraint with | — |
| Requirements | REQ-GOV-014, REQ-AUT-001 |

## Decision

Ansible Core for infrastructure; minimal Bash for trusted initialization and entrypoints; GitHub CLI for GitHub automation; Python standard library only where necessary; GitHub Actions for CI/CD; declarative manifests and schemas

## Accepted scope

Responsibility split: Ansible Core for infrastructure, minimal Bash for trusted initialization and entrypoints, GitHub CLI for GitHub, Python standard library only where necessary, GitHub Actions for CI/CD (B-27).

## Unresolved prerequisites (not accepted)

| Item | Depends on | Blocks | Why the accepted scope does not depend on it |
|---|---|---|---|
| Detailed Bash boundary (allowed functions of entrypoints) | ADR-0007 | BF01 and DF01 implementation | The split itself is accepted directly by B-27; only the detailed limits remain Proposed |
