# ADR 0022: Return responses as top-level Apex classes named `<Name>Response` and `<Name>Data`

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-19

## Context

What a component shows is mostly derived when the view is opened, such as active customers, "latest" and statuses, and no custom object holds it ([ADR 0013](0013-views-read-kyp-objects-loaded-by-hand.md), [ADR 0021](0021-availability-status-and-error-codes.md)). Each operation therefore needs a response of its own shape.

An Apex class returned to a component is described as passing on the instance properties marked `@AuraEnabled` [S1], and an Apex inner class as not supported as a parameter or return value of a method called by a Lightning web component [S2]. A Salesforce sample does pass an inner class as a parameter [S3], so it may work without being supported.

Apex class names follow a table of kinds (P-23) that has none for response classes. Names avoid abbreviations (P-19), and every class declares its sharing (P-37). An exception to a principle that lasts needs an ADR.

## Decision

1. Every operation returns a **top-level Apex class** with `@AuraEnabled` properties. It never returns custom object records, maps or JSON text.
2. The class an operation returns is `<Name>Response`. A class used inside responses is `<Name>Data`, and is shared where two operations show the same thing.
3. These classes hold data and no rule. They are `public`, never `global` (P-44), and declared `with sharing`. Services fill them, and controllers pass them on.
4. This adds two kinds to the table of P-23, as a lasting exception. The principles are left unchanged here.

The classes are listed in [TDD 0003](../architecture/tdd/0003-api-specification.md#shared-types).

## Consequences

- Positive: each contract is typed, visible in one class and within what is described as supported.
- Positive: a response holds only the fields listed, so adding a field to an object exposes nothing.
- Negative: 18 small classes, in the same flat set of classes as the layers, plus their tests.
- Negative: a Service returns classes that carry a UI annotation. P-03 is read as limiting what Service methods accept; if it also covers what they return, a second set of classes and a copy in each controller would be needed.
- Negative: `Data` says little by itself, and only the convention ties it to responses.
- Negative: a change to a shared class affects every operation that uses it.

## Alternatives considered

- **Inner classes of the controllers:** fewer files and no new kind of name. Rejected: described as not supported [S2], and a Service could not return them without calling upwards (P-01).
- **Custom object records, with derived values beside them:** the fewest classes. Rejected: counts and statuses do not belong to a record, and the response would follow the data model instead of the view.
- **Maps or JSON text:** no classes. Rejected: no typed contract to build and review against (P-16).
- **The suffix `Dto` or `Wrapper`:** common in Apex code. Rejected: `Dto` is an abbreviation (P-19), and `Wrapper` says how a class is built, not what it is for.

## Sources

Checked on 2026-12-01. S3 was fetched. S1 and S2 were seen as search result summaries only (the site refused direct reading).

[S1] [Custom Apex class types](https://developer.salesforce.com/docs/platform/aura-platform/guide/ref-attr-types-apex.html) · [S2] [Expose Apex methods to components](https://developer.salesforce.com/docs/platform/lwc/guide/apex-expose-method.html) · [S3] [E-Bikes sample: ProductController](https://raw.githubusercontent.com/trailheadapps/ebikes-lwc/main/force-app/main/default/classes/ProductController.cls)
