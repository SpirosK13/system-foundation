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

## Open items (not accepted)

- Detailed Bash boundary — depends on ADR-0007
