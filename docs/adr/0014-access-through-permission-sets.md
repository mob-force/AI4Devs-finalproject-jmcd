# ADR 0014: Give access to all KYP records or none, through permission sets

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-17

## Context

Only users to whom the partner grants access can see information in KYP (NFR-08 in `docs/product/prd.md`), which includes customer information. At the same time a view includes every item that applies or says that it cannot (NFR-04), and never presents information it cannot show as zero or as none (FR-20). No requirement gives different users different customers or packages.

Apex runs `with sharing` and queries in user mode (P-37, P-38), which applies the user's object permissions, field permissions and sharing rules [S1]. A query that sharing limits returns fewer rows without saying so, so partial record access would give wrong counts that look right. Access is granted by permission sets with the least access needed (P-41).

## Decision

1. Access to KYP is **all or nothing for records**. For internal users, the org-wide default of KYP objects with their own sharing is Public Read/Write, so that sharing never hides a row; a detail object follows its master. For external users it is Private.
2. The **object permission is the only gate**, granted by two permission sets and no profile:
   - `KYP_Viewer`: the app, its tabs and Apex classes, and read access to the KYP objects and fields.
   - `KYP_Data_Loader`: create, read and edit access to the KYP objects and fields, for loading by hand. No delete, as deleted and past records are marked, not removed ([ADR 0013](0013-views-read-kyp-objects-loaded-by-hand.md)).
3. KYP has no sharing rules, no `without sharing` class, no system mode query and no access check of its own in Apex.

## Consequences

- Positive: a user either reads every record of an object or is refused, which a view can report as not available (FR-20).
- Positive: one thing to grant and to review.
- Negative: access cannot be limited to some customers or packages.
- Negative: anyone given the object permissions by another route also reads, and with edit permission changes, every record. Administrators with permission to view all data see everything.
- Negative: the guarantee depends on the org-wide default. An administrator who makes it stricter makes views partial without a warning.
- Negative: users with read access also see the raw records through search, reports and list views, where the KYP rules (FR-17 to FR-19) are not applied.
- Negative: loaders can edit each other's records through standard screens, and removing a record needs an administrator.

## Alternatives considered

- **Private records opened by sharing rules or manual sharing:** allows access by customer or team. Rejected: no requirement asks for it (P-17), and a row that is not shared disappears silently (NFR-04, FR-20).
- **Private records with "View All Records" in the viewer permission set (and "Modify All" for loaders):** records stay closed by default. Rejected: two gates that can disagree, so a user given only object read access by another route sees part of the data with no warning, and broader permissions have to be justified.
- **Public Read Only:** enough for viewers. Rejected: a loader could not update records another loader created without a broader permission.
- **Queries in system mode or `without sharing`:** everyone with the app sees everything whatever the sharing settings. Rejected: it departs from P-37 and P-38 and moves access control from reviewable permissions into code.
- **A custom permission checked in Apex:** rejected: object and class permissions already refuse the user (P-18).

## Assumptions

The org-wide default behaviour described above, including that Public Read/Write gives non-owners no delete access, was not verified against a page for this ADR.

## Sources

Checked on 2026-12-01 through a search result summary only (the site refused direct reading).

[S1] [Set an access mode for database operations](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_classes_enforce_usermode.htm)
