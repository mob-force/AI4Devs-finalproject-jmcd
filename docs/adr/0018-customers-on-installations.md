# ADR 0018: Relate customers to subscriber orgs through installations, and derive who is active

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-18

## Context

A customer may have several orgs, which can be linked to it (A4 in `docs/product/idea.md`). The customer of an org **for a package** is the company the partner linked to the licence of that org for that package; without the link it is unknown (A14 in `docs/product/prd.md`). An active customer has the package currently installed in at least one production org (D3), counts once on each version and once for the package (A5), whatever the org or licence status (A16). Orgs with an unknown customer are listed and counted apart (FR-17), and only current installations count (FR-18). Nothing derived is stored ([ADR 0013](0013-views-read-kyp-objects-loaded-by-hand.md)). [TDD 0001](../architecture/tdd/0001-mvp-architecture.md#custom-objects) requires the customer on the installation, empty meaning unknown, and that a reload replaces the earlier state of an installation.

## Decision

1. `Subscriber_Org__c` and `Customer__c` have **no direct relationship**. `Package_Installation__c` points to the org, to the version installed and, optionally, to the customer. A customer's orgs are those of its installations.
2. There is **one installation record per org and package** ([ADR 0019](0019-source-identifiers.md) gives its key). An upgrade changes its version; an uninstall turns `Is_Current__c` off. No history is kept.
3. An unknown customer is an **empty** lookup.
4. Active customers are **derived** when a view is opened: the distinct customers of the installations that are current and in an org whose type is production, taken per version and per package. Orgs with an unknown customer are the current production installations with no customer.
5. A customer record exists once per account that a loaded licence links to an installation.

## Consequences

- Positive: A14 is held as stated: one org can have different customers for different packages.
- Positive: an upgraded org cannot be counted twice, because it has one record per package.
- Positive: no stored status or count can disagree with the installations.
- Negative: the same org and customer pairing is repeated on one installation per package, and KYP does not notice when the pairings differ.
- Negative: a customer with no installation loaded does not appear.
- Negative: no history: KYP cannot say what an org ran before.
- Negative: every view that shows customers reads the installations and works the counts out (NFR-05).

## Alternatives considered

- **Customer on the subscriber org:** each link stored once, and simpler to load. Rejected: it contradicts A14, which depends on the package, and requirement 5 of TDD 0001.
- **A customer-to-org object:** holds several customers per org. Rejected: without the package it does not express A14, and with it, it duplicates the installation (P-17).
- **One record per org and version, keeping past ones as not current:** keeps history. Rejected: no requirement asks for it (P-17), and a load that misses one flag counts an upgraded org twice (FR-18).
- **A stored "active" flag or counts on customers and versions:** quicker reads. Rejected by ADR 0013.
- **A placeholder "Unknown" customer:** the lookup would never be empty. Rejected: it would be counted as a customer unless every rule excluded it (FR-17).
