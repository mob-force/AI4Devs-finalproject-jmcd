# ADR 0015: Distribute KYP as a 2GP package installed in the partner's org

- **Status:** Proposed
- **Date:** 2026-12-02
- **Ticket:** KYP-17

## Context

KYP is used inside Salesforce (D7), but the product left open which org it runs in and how a partner installs it. The Product Owner answered that KYP runs in customer orgs, the orgs of the partners who use it, and is installed as a 2GP package (Q-2 of [TDD 0001](../architecture/tdd/0001-mvp-architecture.md)). KYP is itself an ISV product, so its own packaging is part of the architecture: it decides what the code and metadata may do, and it is costly to change once partners have installed versions.

## Decision

1. KYP is built and versioned as a **second-generation package** and installed in the partner's org. Customer, org and licence data stay in that org (NFR-09).
2. Every KYP component (objects, Apex classes, web components, permission sets, labels) belongs to the package. No component is created by hand in the partner's org, apart from the setup the partner does after installing (granting permission sets, loading data).
3. Whether the package is managed, and its namespace, are decided with the data model task. Nothing in the TDD depends on them.
4. Which of the partner's orgs holds KYP is the partner's choice. The MVP loads data by hand ([ADR 0013](0013-views-read-kyp-objects-loaded-by-hand.md)), so it needs no particular one. A later synchronisation needs the org that holds the Dev Hub and the License Management App, or an integration across orgs (RK-5, FR-25).

## Consequences

- Positive: a partner installs KYP and gets updates the way it already installs packages, and no data leaves its org.
- Positive: the packaging rules (no `global` Apex, permission sets inside the package, custom labels) already follow the TDD (P-26, P-41, P-44).
- Negative: the package must be versioned and upgraded, and removing a component or field after release is restricted, so the data model must be right before the first release.
- Negative: setup done by an administrator for a synchronisation, such as an OAuth client and credentials, may be lost on installation (RK-2).
- Negative: partners with the Dev Hub and LMA in different orgs need an integration that the MVP does not design.

## Alternatives considered

- **Source deployed to one org:** the TDD's earlier assumption. Rejected: partners could not install it themselves, and the product is for partners.
- **A first-generation package:** rejected: KYP is built for 2GP packages and should use the current packaging.
- **A web application outside Salesforce:** rejected: contradicts D7 and NFR-09 ([ADR 0012](0012-ui-lightning-web-components.md)).
