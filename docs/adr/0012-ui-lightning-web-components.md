# ADR 0012: Build the UI with Lightning web components and base components, without third-party libraries

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-17

## Context

KYP is used inside Salesforce (D7 in `docs/product/idea.md`, NFR-02 in `docs/product/prd.md`), and making the information easy to see is the heart of its goal (D8, NFR-01). The MVP needs pages for the overview, a package, the version list and a version (FR-01 to FR-10), a chart of active customers per version (FR-03), a diagram of a version and what it depends on (FR-11 to FR-13) and a version hierarchy tree (FR-14 to FR-16). Charts and diagrams are labelled with text (NFR-06), no customer information leaves the org (NFR-09), and each page shows the data held when it is opened (NFR-03). Changing the UI technology after the pages exist means writing them again.

The diagrams are small in shape: only declared dependencies are shown, with no indirect ones (A19), and each version has at most one immediate ancestor, so the ancestry of a package is a set of trees.

## Decision

1. The UI is built with **Lightning web components** in a KYP Lightning app, for Lightning Experience.
2. The overview and the version list are app pages with their own tabs. The package page and the version page are **Lightning record pages** of `Package__c` and `Package_Version__c` that carry KYP components and offer no action that changes data (NFR-07). Pages are opened with standard Lightning navigation.
3. Base components and standard platform features come first (P-18). The version hierarchy uses the `lightning-tree` base component [S1].
4. **No third-party JavaScript library** and no externally hosted resource. KYP draws the customer chart and the dependency diagram with its own components.

## Consequences

- Positive: sign-in, navigation, page addresses and access to a record come from the platform.
- Positive: no third-party code to load, update, check against Lightning Web Security or include in a security review (P-42), and nothing is fetched from outside the org.
- Negative: KYP writes and tests its own chart and dependency diagram, including their layout and accessibility.
- Negative: `lightning-tree` is an indented outline, not a drawn graph. A package whose versions form a long chain of ancestors nests one level per version and may be hard to read. If UX design or testing shows this, drawing the tree in an own component needs a new ADR.
- Negative: base components limit how far KYP can look and behave differently from other Salesforce apps, while a better user experience is its aim (D1, not validated, A6).
- Negative: nothing is designed for Salesforce Classic or for phones.

## Alternatives considered

- **Standard record pages, list views, reports and dashboards only:** the least code, and what P-18 would favour. Rejected: as far as we know none of them draws a dependency diagram or an ancestry tree (FR-11, FR-14, not verified), and the rules for unknown customers, deleted versions and unavailable information (FR-17 to FR-20) could not be applied the same way on every page.
- **Aura components:** rejected: no requirement needs them, and Lightning web components are taken to be Salesforce's current component model (not verified).
- **Visualforce pages:** rejected: base components and Lightning navigation would be lost, and each page would need its own look and behaviour.
- **A chart or graph library as a static resource (for example Chart.js or D3):** the official guide describes this route and says that Salesforce does not support third-party libraries [S2]. Rejected for the MVP: a bar chart with numbers and a one-level diagram are simple enough to draw, and a library adds code to review and keep compatible. Reconsider if the diagrams need automatic layout.
- **One app page for everything, with its own routing for packages and versions:** one place to control the layout. Rejected: it rebuilds navigation, page addresses and back behaviour that record pages give (P-18).
- **React on Salesforce Multi-Framework:** seen only as a title in a search result, with its availability and packaging support not checked. Rejected: no requirement needs it.
- **A web application outside Salesforce:** contradicts D7 and NFR-09.

## Sources

Checked on 2026-12-01, both through search result summaries only (the site refused direct reading).

[S1] [lightning-tree](https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-tree.html): nested items with supplemental text and a selected item · [S2] [Use third-party JavaScript libraries](https://developer.salesforce.com/docs/platform/lwc/guide/js-third-party-library.html)
