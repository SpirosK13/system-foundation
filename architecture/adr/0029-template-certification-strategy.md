# ADR-0029: Template certification strategy

| Attribute | Value |
|---|---|
| Status | Accepted |
| Owner decisions | B-26 |
| Decision dependencies | ADR-0006, ADR-0017, ADR-0028 |
| Design constraint with | — |
| Requirements | REQ-REL-002, REQ-TPL-001, REQ-TPL-003, REQ-TPL-004, REQ-TPL-005, REQ-TPL-006, REQ-INI-001 |

## Decision

Separately authorized disposable candidate template tied to an exact approved tree SHA; synthetic data only; official source uncertified and Template Repository status disabled until formal TC06 acceptance

## Accepted scope

Isolated, separately authorized disposable candidate template tied to an exact approved tree SHA; Template Repository status disabled until TC06 (B-26).

## Unresolved prerequisites (not accepted)

| Item | Depends on | Blocks | Why the accepted scope does not depend on it |
|---|---|---|---|
| Template versioning | ADR-0006 | TC01 and TC05 implementation | Isolation, tree-SHA binding and authorization hold for any version scheme; candidate identification needs the scheme |
| Capability development status model and early manifest | ADR-0017 | TC01 certified manifest | The strategy does not depend on status names; the certified manifest does |
