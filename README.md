# Engineering Foundation Template

A modular, technology-agnostic template for designing, deploying, operating and scaling systems. Its goal is a reusable, reviewed engineering foundation that a new system can start from, so that governance, security, automation and acceptance do not have to be designed again.

## Status

| Aspect | Status |
|---|---|
| Development | Pre-1.0, under active development. No stable release and no supported version |
| Template certification | `uncertified`. Do not create a system from this template yet |
| Architecture and planning | Designed and documented, not implemented. Each [decision record](architecture/04-requirements-and-decisions.md#adr-register) has its own status; in a Proposed record only the accepted principles that it lists are binding |
| Content | Architecture, requirements, decisions, contracts and planning definitions. There is no bootstrap, deployment or other automation yet |
| Technical validation | None. Nothing has been tested on a target system, and nothing here is approved for production use |

This table describes the template. It says nothing about a system derived from it: a derived system has its own status, evidence and acceptance.

## Design scope

A system is composed from a mandatory core and a catalog of [selectable capabilities](architecture/01-scope-and-context.md#capability-catalog). All capabilities have the status `designed`: there is a design, but no working implementation.

The core is designed for Ubuntu 24.04 LTS and Ubuntu 26.04 LTS on amd64, for single-node and multi-node systems. The arm64 architecture is deferred. This is the scope for development and testing, not a statement of support: no combination has been validated yet. See the [support matrix](architecture/04-requirements-and-decisions.md#support-matrix).

Operating derived systems, production data, provider accounts and paid services are out of scope. See [scope and context](architecture/01-scope-and-context.md).

## Content

| Path | Content |
|---|---|
| [`architecture/`](architecture/README.md) | Architecture documents, decision records and machine-readable registers. Start here |
| [`contracts/`](contracts/) | JSON Schemas for machine-readable files and interfaces |
| [`docs/governance/`](docs/governance/) | Execution contract and acceptance policy |
| [`.github/`](.github/) | Templates for issues and pull requests |
| [`template/`](template/) | Generic machine-readable definitions, such as the capability manifest and the planning manifest |
| [`tests/fixtures/`](tests/fixtures/) | Synthetic examples for checking the contracts and selection rules |

Directories are added only when they have real content. The [repository structure](architecture/01-scope-and-context.md#repository-structure) shows what is planned and which work package adds it.

Configuration, secrets, identifiers and evidence of an actual system or repository do not belong in these files. See [public information handling](architecture/03-security-and-privacy.md#public-information-handling-and-evidence-separation).

## Contributing

Read the [contribution guide](CONTRIBUTING.md) before you open an issue or a pull request. Every change goes through a pull request and review. The rules are in the [execution contract](docs/governance/execution-contract.md) and the [acceptance policy](docs/governance/acceptance-policy.md).

## Security

Report a suspected vulnerability privately, as described in the [security policy](SECURITY.md). Do not open a public issue for it.

## License

[Apache License 2.0](LICENSE)
