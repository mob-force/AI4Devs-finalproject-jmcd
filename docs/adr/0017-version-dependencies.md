# ADR 0017: Hold each declared dependency as a record that can point outside KYP

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-18

## Context

KYP shows the package versions a version depends on, as declared for it (FR-11, FR-12, A19 in `docs/product/prd.md`). A dependency on a package that is not one of the partner's own is marked as external, shown with whatever identifies it and never left out (FR-13). "Declares no dependency" has to be told apart from "not known" (FR-20; requirement 3 of [TDD 0001](../architecture/tdd/0001-mvp-architecture.md#custom-objects)).

In the source, the dependencies of a version are a list of IDs of subscriber package versions [S1]. The name and number of a needed version are on other records [S1], which may not be obtainable for an external package (RK-4 of TDD 0001). So the identifier is the only value KYP can count on. Data is loaded by hand, so a version of the partner's own may be missing from KYP.

## Decision

1. `Package_Version_Dependency__c` holds **one record per declared dependency**: the declaring version, the identifier of the needed version (always), and a lookup to that version when KYP holds it.
2. A checkbox, `Is_External__c`, off by default, states that the dependency is on a package that is not the partner's own. Only then are the optional name and version number kept on the record. A record is read as follows:

| `Required_Package_Version__c` | `Is_External__c` | Meaning |
|---|---|---|
| Filled | Off | On an own version: name and number come from that version and its package |
| Empty | On | External: shown with its identifier, and with the name and number if held |
| Empty | Off | Not known whether own or external: shown with its identifier as not available, never as external |
| Filled | On | Contradiction, refused when saved |

3. A checkbox on the version, `Is_Dependency_List_Complete__c`, off by default, states that every declared dependency of that version is held:

| Checkbox | Records | Meaning |
|---|---|---|
| On | None | The version declares no dependency |
| On | Some | These are all its dependencies |
| Off | None | Dependencies are not available |
| Off | Some | They are shown, and the list is said to be incomplete (NFR-04) |

4. Indirect dependencies are neither stored nor worked out (A19).

## Consequences

- Positive: own and external dependencies come from one object and one query, and none needs a package or version record that KYP does not have.
- Positive: forgetting either checkbox shows "not available" or "incomplete", never "none" or "external".
- Positive: the reverse question, which versions need a version, could later be answered from the same records (FR-27, outside the MVP).
- Negative: the loader decides what is external and sets the complete checkbox only after a version's records are saved.
- Negative: an external package needed by several versions repeats its name and number on each record.
- Negative: KYP cannot check that a checked "complete" is true.

## Alternatives considered

- **An empty lookup means external:** one field fewer. Rejected: an own version that was not loaded would be shown as external, which is a wrong answer to Q4 rather than a missing one.
- **Placeholder package and version records for external dependencies:** every dependency would have a real target. Rejected: external packages would need rules to stay out of counts and lists (FR-01), and their package, number and type may be unknown.
- **A separate object for external packages:** no repeated names. Rejected: no requirement lists external packages (P-17), and the source may give nothing but the version ID.
- **Dependencies as text on the version:** one object fewer. Rejected: no link to own versions, and the text would have to be parsed in code.
- **A fixed set of lookup fields on the version:** rejected: it caps the number of dependencies, most fields would be empty (P-14), and externals would not fit.
- **No "complete" checkbox, with no records meaning none:** rejected: dependencies not loaded would be shown as none (FR-20).

## Sources

Checked on 2026-12-01, page fetched.

[S1] [Salesforce packaging library: object types](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/interfaces/packagingSObjects.ts) (`SubscriberPackageVersion`, `SubscriberPackage`)
