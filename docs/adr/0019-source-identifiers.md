# ADR 0019: Key loaded records on 15-character Salesforce IDs, and installations on org and package

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-18

## Context

Every loaded object has a unique external ID taken from the source record's identifier, and loads upsert on it (P-15), in a field named `Source_Id__c` (P-21). Records come from several sources and are matched to each other by ID: ancestry and dependencies refer to a version by its subscriber package version ID [S1] [S2], installations are assumed to do the same [S3], and licences have to be matched to installations by org and package.

A Salesforce ID has a 15-character form, which is case-sensitive, and an 18-character form; Salesforce's packaging library cuts IDs to 15 characters to compare them [S4]. The sources do not agree on a form: the org ID of `PackageSubscriber` is described as 18 characters [S3] and that of a licence as 15 [S5]. Matching on an external ID ignores case when the field is unique and case-insensitive [S6]. The same ID loaded in two forms would create two records.

It is not known whether upgrading an org keeps its `PackageSubscriber` record (RK-6 of [TDD 0001](../architecture/tdd/0001-mvp-architecture.md#assumption-a10-raised-as-a-risk)). TDD 0001 takes that record as what `Source_Id__c` of an installation identifies. If an upgrade created a new record, an upgraded org could be counted twice (FR-18).

## Decision

1. KYP stores every Salesforce ID in its **15-character form**: the first 15 characters of what the source gives. A field that holds one ID has length 15.
2. Every `Source_Id__c` is a required text field, **unique, case-sensitive and an external ID**.
3. `Package_Version__c` has a second external ID with the same settings, `Subscriber_Version_Id__c`, which loads use to resolve references to a version.
4. Two keys are **composed** of two IDs joined by a colon, 31 characters:

| Object | `Source_Id__c` |
|---|---|
| `Package_Version_Dependency__c` | Subscriber package version ID of the declaring version, then of the needed one |
| `Package_Installation__c` | Org ID, then the ID of the installed package (`PackageSubscriber.MetadataPackageId`) |

5. The key of an installation **replaces the `PackageSubscriber` record ID** that TDD 0001 names. This departs from P-15, which takes the external ID from the source record's identifier: that identifier may not stay the same across upgrades, while org and package are what an installation is.

## Consequences

- Positive: any source form becomes the stored form by cutting it, with no calculation.
- Positive: reloading cannot add a second installation for an org and package, whatever the source does on upgrade.
- Positive: licence data is expected to give the same installation key, so customers can be matched to installations (A14). That the licence and the installation name the package by the same ID is not verified.
- Negative: the loader has to cut IDs and compose keys before loading.
- Negative: IDs in KYP are not in the 18-character form that Salesforce tools often show, so comparing them by eye or in a spreadsheet needs care with case and length.
- Negative: nothing checks that the package in an installation's key is that of its version.
- Negative: when the source lists several records for an org and package, the loader has to choose one.
- Negative: a later synchronisation has to apply the same rules, and changing them means reloading the data.

## Alternatives considered

- **The 18-character form:** safe whatever the case sensitivity. Rejected: a source that gives 15 characters would need the suffix calculated, which is hard by hand.
- **Each ID as its source gives it:** nothing to transform. Rejected: the same org would not match between installations and licences.
- **Unique, case-insensitive fields:** the platform's usual choice for 18-character IDs. Rejected: two 15-character IDs differing only in case would be taken as one.
- **The `PackageSubscriber` record ID as the installation key (TDD 0001):** one value, directly from the source. Rejected: it relies on the unknown behaviour of upgrades, and licence data does not have it.
- **That ID, plus a second unique field for org and package:** keeps the source ID. Rejected: a new source record would make the load fail instead of replacing the earlier state, and no requirement uses the ID (P-17).

## Sources

Checked on 2026-12-01. S1, S2 and S4 were fetched.

[S1] [Salesforce packaging library: package ancestry](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/package/packageAncestry.ts) · [S2] [Salesforce packaging library: object types](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/interfaces/packagingSObjects.ts) · [S4] [Salesforce packaging library: package](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/package/package.ts)

Search result summaries only: [S3] [Object reference: PackageSubscriber](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_packagesubscriber.htm) · [S5] [Manage Licenses guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_lma_guide.pdf) · [S6] [Apex: upserting records](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/langCon_apex_dml_examples_upsert.htm)
