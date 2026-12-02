# ADR 0022: Report missing information as a status in the response, and raise errors only when a request cannot be answered

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-19

## Context

Information that cannot be shown, for lack of permission or because a value is missing, is never presented as zero, as "none" or as an empty list (FR-20 in `docs/product/prd.md`), and a view that cannot include everything says so (NFR-04). One response therefore has to tell apart "none", "incomplete" and "not available", and show what it can when part of the data is refused. [TDD 0001](../architecture/tdd/0001-mvp-architecture.md#how-a-view-is-served) asks for these three states for each data group. The data model needs them more finely: for one count ([TDD 0002](../architecture/tdd/0002-data-model.md#how-derived-values-are-read), orgs with no type), for the ancestor of one version ([ADR 0016](0016-version-ancestry.md)) and for the dependencies of one version ([ADR 0017](0017-version-dependencies.md)). No product document says when an empty value means "none" and when "not available".

An operation states its errors, which expose no internal detail (P-16), and text shown to users is in custom labels (P-26). An Apex exception that is not handled is described as reaching the component with its type, message and stack trace, while an `AuraHandledException` carries a chosen message without the stack trace [S1].

## Decision

1. Every list a view shows, every derived count and every value that can be either "none" or "not available" has a **status**: `AVAILABLE`, `INCOMPLETE` or `NOT_AVAILABLE`. A list inside an item shares the status of the outer list. Where there are other answers, such as ancestry or whether a customer is active, a fixed value that includes "not available" takes the place of the status. Both are always filled.
2. With `NOT_AVAILABLE` the list or value under a status is null. **An empty list or a zero means "none" only with `AVAILABLE`.**
3. Any other empty value means "not available", except where [TDD 0003](../architecture/tdd/0003-api-specification.md#empty-values) gives it another meaning, field by field.
4. **A read that is refused or fails is a status, not an error.** The Service catches it and marks every part that needs that read, and returns the rest.
5. **An error is raised only when the request cannot be answered.** Only a controller raises it, as an `AuraHandledException` whose message is one code: `KYP_NOT_FOUND` or `KYP_UNEXPECTED`. A controller lets no other exception it can catch reach the component.
6. Responses and errors carry **no text for the user**: the component turns statuses, fixed values and codes into custom labels. It treats any error without a KYP code as `KYP_UNEXPECTED` and never shows its content.

## Consequences

- Positive: a component decides what to say from the status alone, the same way in every view, and never from an empty list.
- Positive: a user refused one kind of data still sees the others.
- Positive: errors are two codes, with nothing internal in them.
- Negative: responses are more verbose, and a component that reads a value without its status can still get it wrong.
- Negative: catching a failed read also hides a defect in it behind "not available". Development has to leave a trace that holds no customer data.
- Negative: a code says nothing about the cause, so support has to find it in the org.
- Negative: a limit exception cannot be handled (P-28), so the platform's own error can still reach the browser, which KYP does not show but cannot clean.

## Alternatives considered

- **An error whenever a read fails:** simplest to build. Rejected: one refused field would blank the whole component, and the user would not learn what is not available (FR-20).
- **Null or an omitted value means "not available", with no status:** smaller responses. Rejected: it cannot say "incomplete", and a component cannot tell a value that is "none" from one that is not known.
- **One status for each data group in a response:** closest to TDD 0001. Rejected: one org without a type would mark every installation figure incomplete, and a part that needs two groups would leave each component to combine them.
- **A common envelope with data and a list of problems:** one shape for every operation. Rejected: Apex is taken to have no user-defined generic types, so the data would be untyped (not verified), and each problem would have to be matched to the value it affects.
- **Error messages written in Apex, shown as received:** less work in the components. Rejected: it spreads user text and internal detail through the controllers (P-16, P-26).

## Sources

Checked on 2026-12-01, through a search result summary only (the site refused direct reading).

[S1] [Handle errors from Apex](https://developer.salesforce.com/docs/platform/lwc/guide/apex-error-handling.html)
