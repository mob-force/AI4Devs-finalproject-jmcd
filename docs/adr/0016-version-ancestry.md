# ADR 0016: Model ancestry as a lookup to the immediate ancestor, with "no ancestor" stated explicitly

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-18

## Context

KYP shows a tree linking every version to its immediate ancestor, where a package can have several roots, and names that ancestor on the version page (FR-14, FR-15 in `docs/product/prd.md`). Information that cannot be shown is not presented as "none" (FR-20), so "this version has no ancestor" and "its ancestor is not known" have to be told apart (AC-5.5 of the user stories of KYP-10, an unmerged draft; requirement 3 of [TDD 0001](../architecture/tdd/0001-mvp-architecture.md#custom-objects)). An empty field alone cannot say which of the two it is.

In the source, `Package2Version.AncestorId` is empty for a root, and Salesforce's packaging library matches its value against the ancestor's `SubscriberPackageVersionId` [S1]. Salesforce's hierarchical relationship type exists only for users [S2]. The data is loaded by hand, and no KYP code checks it ([ADR 0013](0013-views-read-kyp-objects-loaded-by-hand.md)).

## Decision

1. `Package_Version__c` has an optional lookup to itself, `Ancestor_Version__c` (its type and delete rule follow [ADR 0015](0015-lookup-relationships.md)).
2. A checkbox, `Has_No_Ancestor__c`, off by default, is the explicit statement that the version has none. It is read as follows:

| `Ancestor_Version__c` | `Has_No_Ancestor__c` | Meaning |
|---|---|---|
| Filled | Off | That version is the immediate ancestor |
| Empty | On | The version has no ancestor: it is a root |
| Empty | Off | Not known: shown as not available, never as a root |
| Filled | On | Contradiction, refused when saved |

3. Validation rules (P-18) refuse the contradiction, and an ancestor that is the version itself or belongs to another package.
4. Only the immediate ancestor is stored. The tree is worked out from the versions of a package, read in one query (P-29).

## Consequences

- Positive: a load that leaves either field out shows "not available" and never a false root.
- Positive: ancestry is stored once, with nothing derived to keep in step.
- Positive: each ancestor is a real record, so it can be named and opened.
- Negative: the loader sets two fields, and ancestors in a second pass, after the versions exist.
- Negative: a version whose ancestor was not loaded can only be shown as not known.
- Negative: validation rules do not prevent a longer cycle, which the views have to report (TDD 0001).
- Negative: reading a chain of ancestors needs all the versions of the package, not only that chain.

## Alternatives considered

- **An empty lookup means no ancestor:** one field. Rejected: a missing link would be shown as a root (FR-20, AC-5.5).
- **A picklist with "has ancestor", "none" and "not known":** says the state in one place. Rejected: two of its values repeat what the lookup says, so it can disagree with it in more ways.
- **The ancestor's ID as text, without a relationship:** loads in one pass. Rejected: nothing checks that the version exists, and every reader would have to match IDs.
- **A separate object with one record per ancestry link:** needed only for several parents. Rejected: a version has one immediate ancestor, and the object would add no information (P-17).
- **A placeholder record meaning "no ancestor":** rejected: it would appear as a version in lists and counts.
- **A stored path or depth:** faster to draw. Rejected: derived data that a manual load would have to keep right (ADR 0013).

## Assumptions

Not verified: a custom object can have a lookup to itself, a checkbox is only on or off, and a validation rule can compare a field of the looked-up record.

## Sources

Checked on 2026-12-01, pages fetched.

[S1] [Salesforce packaging library: package ancestry](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/package/packageAncestry.ts) · [S2] Trailhead: [Object relationships](https://trailhead.salesforce.com/content/learn/modules/data_modeling/object_relationships)
