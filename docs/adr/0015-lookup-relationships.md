# ADR 0015: Relate KYP objects with lookups only, and block the deletion of referenced records

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-18

## Context

The data model of [TDD 0002](../architecture/tdd/0002-data-model.md) has six custom objects and seven relationships between them, one of them from a version to another version. The type of each relationship decides what happens to a child when its parent is deleted, who controls access to it and whether the parent can summarise it, and changing it after data and code exist is costly.

Master-detail is for a child that cannot exist without its parent and whose access the parent should control (P-13). Access to KYP is all or nothing for records, with no requirement that tells packages or customers apart ([ADR 0014](0014-access-through-permission-sets.md), still `Proposed`). Nothing derived is stored, and a load removes nothing: packages, versions and installations are marked instead ([ADR 0013](0013-views-read-kyp-objects-loaded-by-hand.md), still `Proposed`).

On the platform, deleting a master record deletes its detail records [S1] and roll-up summary fields exist only on the master of a master-detail relationship [S2]. An optional lookup can clear its value or block the deletion of the record it points to; clearing is the default [S3].

## Decision

1. **Every relationship between KYP objects is a lookup.** There is no master-detail relationship and no roll-up summary field.
2. A lookup is **required** when the child means nothing without the parent: a version's package, a dependency's declaring version, and an installation's org and version. It is optional for a version's ancestor, the version a dependency needs and an installation's customer.
3. Every lookup uses **"Don't allow deletion"**: a record that another points to cannot be deleted.
4. Each of the six objects has its own sharing, so the org-wide default of ADR 0014 applies to all of them.

## Consequences

- Positive: one rule for every relationship, which satisfies P-13.
- Positive: an administrator cannot remove versions by deleting their package, or turn customers into unknown ones by deleting a customer, without first dealing with the records that point to them.
- Positive: an upgrade moves an installation to another version with an ordinary update.
- Negative: removing data, such as clearing test data, has to be done children first, and links between versions have to be cleared before the versions are removed.
- Negative: "required" is a field setting and not a property of the relationship, so each required lookup has to be set that way.
- Negative: every record has an owner. The loading user owns what it loads, which stays within P-33 at the volume TDD 0002 assumes.
- Negative: a count over child records can only be worked out by reading them.
- Negative: if access is later limited by package, parents will not pass access to their children, and relationships or sharing will have to change.

## Alternatives considered

- **Master-detail for the two compositions (version in package, dependency in version):** the platform would require the parent and remove children with it. Rejected: no requirement makes a parent control access (P-13, ADR 0014), cascade delete would remove versions that ADR 0013 only marks, and no roll-up summary is wanted.
- **Master-detail wherever the child cannot exist alone, installations included:** rejected for the same reasons, and an installation, which holds customer information, would take its access from a version or an org.
- **Lookups that clear their value on deletion:** easier clean-up. Rejected: the choice is described for optional lookups [S3], as a required one cannot be left empty, and an optional one would silently change what the data says: a known customer or ancestor would become unknown.
- **Lookups that delete the child:** rejected: it removes data without saying so, and it has to be enabled by Salesforce [S3].

## Assumptions

Not verified: "Don't allow deletion" is available for each of these lookups, including the one from a version to a version. If the platform refuses it for one, that lookup needs a decision before it is built.

## Sources

Checked on 2026-12-01. S1 and S2 were fetched.

[S1] Trailhead: [Object relationships](https://trailhead.salesforce.com/content/learn/modules/data_modeling/object_relationships) · [S2] Trailhead: [Roll-up summary fields](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic/roll_up_summary_fields)

Search result summary only, of a third-party book: [S3] [Lookup relationship options](https://subscription.packtpub.com/book/programming/9781789619782/4/ch04lvl1sec53/lookup-relationship-options)
