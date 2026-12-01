# ADR 0013: Views read only KYP's custom objects, which the MVP loads and refreshes by hand

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-17

## Context

The information KYP shows lives in the partner's org: package and version records in the Dev Hub, installations in `PackageSubscriber`, and customers through the License Management App (LMA), assumed to be in the same org (D4 in `docs/product/idea.md`). Whether a tool inside Salesforce can obtain all of it is not confirmed (A10; the risks are in [TDD 0001](../architecture/tdd/0001-mvp-architecture.md#assumption-a10-raised-as-a-risk)).

The product has decided that the data model of the app holds everything the requirements show, that the MVP uses data loaded by hand, and that synchronisation is a later phase (D12, FR-29 in `docs/product/prd.md`). Open for the architecture are what the views read, how loaded data is refreshed and how derived values, such as active customers, stay in step with it. Each view shows the data held in KYP when it is opened (NFR-03), counts only current installations (FR-18), treats deleted packages and versions apart (FR-19) and changes nothing (NFR-07). The app stores its data only in custom objects (P-12), and builds only what a current requirement needs (P-17).

## Decision

1. KYP keeps **its own copy** of the data in custom objects. Views read only those objects, never the sources, so they work the same whatever fills them.
2. In the MVP a person loads the data **by hand with standard Salesforce data tools** (for example Data Loader or the Salesforce CLI). KYP contains no import screen, synchronisation, callout, trigger or scheduled job.
3. **Refreshing is loading again.** Records are upserted on `Source_Id__c` (P-15), parents before children. A load removes nothing by itself: it marks a package or version as deleted, and an installation as no longer current.
4. **Nothing derived is stored.** Latest versions, active customers and unknown orgs are worked out each time a view is opened. Components call Apex imperatively, with methods that are not cacheable, so that a view never shows a cached result [S1].
5. A later synchronisation writes into the same objects. How it reaches the sources and when it runs are not decided here.

## Consequences

- Positive: the MVP does not depend on A10, on credentials or on a partner's real data, and its test data can be invented and loaded.
- Positive: no stored count can disagree with the records, and no code has to keep one up to date after a load.
- Positive: synchronisation can be added without changing what the views read, as long as it fills the same objects.
- Negative: keeping the data current takes manual work (R-07 in the PRD).
- Negative: KYP cannot tell an outdated or partly loaded dataset from a complete one. A stopped load leaves what it saved, and views show it as the data held.
- Negative: no KYP code checks loaded data, so a wrong file can leave an earlier installation marked as current or a link missing.
- Negative: values are computed on every opening, and data is read from the server each time, which costs response time as data grows.
- Negative: loading from files puts customer data on the loader's computer, outside the reach of KYP (NFR-09 covers what KYP itself does). The repository holds only invented sample data.
- Negative: the model is designed before any real source has been read, so a synchronisation may find values that do not fit it.

## Alternatives considered

- **Read the sources when a view is opened:** always current, with no copy to maintain. Rejected: D12 loads the data by hand, A10 is not confirmed, package data would need authenticated callouts on every view, dependencies appear to be queried one version at a time [S2], and the test data could not be loaded by hand.
- **Read live what Apex can query and copy the rest:** fewer copies. Rejected: two data paths to build and test, and the live part still depends on real sources.
- **Build the synchronisation now:** removes the manual work. Rejected: out of scope (D12) and needed by no current requirement (P-17).
- **A KYP screen that imports files:** friendlier for the person loading. Rejected: standard tools load custom objects (P-18), no requirement asks for it (P-17), and KYP features do not change data (NFR-07).
- **Store counts and "latest" on the records:** faster reads. Rejected: something would have to recalculate them after each manual load, and the stated volume does not need it (P-17).
- **Cacheable Apex with wired components and a refresh:** fewer server calls. Rejected: cached results can miss changes until refreshed [S1], and data loaded outside KYP gives no signal to refresh.
- **Custom metadata or external objects as the store:** rejected: the app's data goes in custom objects (P-12).

## Sources

Checked on 2026-12-01, pages fetched.

[S1] Trailhead: [Use Apex to work with data](https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-and-salesforce-data/use-apex-to-work-with-data) · [S2] [Salesforce packaging library: SubscriberPackageVersion](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/package/subscriberPackageVersion.ts), which queries one version by its ID
