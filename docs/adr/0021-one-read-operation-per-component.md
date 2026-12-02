# ADR 0021: Give each UI component one read operation shaped on what it shows

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-19

## Context

[TDD 0001](../architecture/tdd/0001-mvp-architecture.md) has Lightning web components call Apex controllers, each with one Service, and puts three of those components on the package page. [ADR 0013](0013-views-read-kyp-objects-loaded-by-hand.md) (`Proposed`) settles that the calls are imperative and not cacheable. Still open are how much one call returns, what a component may send and whether a component may also read records another way. The UI and the Apex layer are built from that answer, and changing it later changes both.

Entry points only translate and call a Service (P-02), rules about one object sit in Domain classes (P-05) and only current requirements are built (P-17). A view includes every item that applies or says that it cannot (NFR-04 in `docs/product/prd.md`), shows the data held when it is opened (NFR-03) and does so within 10 seconds with the test data (NFR-05).

## Decision

1. Each component that loads data has **its own operation, and one call returns everything it shows**, with counts, "latest", ordering and statuses already worked out in Apex. The dependency diagram has two operations, as it starts from a version or from a package.
2. A component sends **at most one KYP record ID**. Operations take no filter, sort or page parameter. Narrowing the version list to one package is done in the component, on the list it received.
3. These operations are the **only way KYP components read data**: no `@wire`, and no read through Lightning Data Service or other platform data services. A record page supplies the record ID, and navigation may pass a choice such as the version to highlight, but no data.
4. The calls are imperative and not cacheable, as ADR 0013 states.

The operations are listed in [TDD 0003](../architecture/tdd/0003-api-specification.md#operations).

## Consequences

- Positive: every rule is applied once, in Apex, and each component is built and tested against one contract.
- Positive: one request per component, so a slow or failed one leaves the others on its page usable.
- Positive: the only input is a record ID, which leaves little to validate.
- Negative: the package page makes three calls that read some of the same versions, and a load running between them can make its parts disagree.
- Negative: the version list is sent whole, however narrow the user's choice.
- Negative: a change to what a component shows usually changes its operation and response, and an operation is of little use to another caller.
- Negative: nothing is shared with the platform's record cache, and every opening reads from the server.

## Alternatives considered

- **One operation for each page:** fewer calls, and one consistent read. Rejected: the package page's components would have to share one result, all of it would wait for the slowest part, and an unexpected error would blank the page.
- **Operations for each object (packages, versions, installations), combined in the browser:** reusable and small. Rejected: the rules on latest versions, active customers and unknown orgs would move into the components, outside the Apex layers (P-01, P-05).
- **Platform data services for a record's own fields, Apex only for derived values:** less Apex. Rejected: two data paths, each with its own caching and its own way of saying that something is not available (FR-20, NFR-03).
- **Filter and page parameters:** smaller responses and a complete narrowed list beyond the bounds. Rejected: no requirement needs them at the assumed volume (P-17); revisit with real volumes (A21).
- **One generic operation that takes the name of a view:** one method to grant and call. Rejected: its response could not be typed, and it joins use cases that a Service each should own (P-03).
- **Wired, cacheable methods:** rejected by ADR 0013.
