# TDD 0003: API of the Apex layer for the UI

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-19

## Context

This is the contract between the Lightning web components of Know Your Package (KYP) and its Apex controllers: each operation, its input, response and errors, and the custom objects it reads. It serves FR-01 to FR-20 and NFR-01 to NFR-09 of the [PRD](../../product/prd.md).

It builds on documents that are confirmed, except the three ADRs of this branch:

- [TDD 0001](0001-mvp-architecture.md), [TDD 0002](0002-data-model.md) and ADRs [0012](../../adr/0012-ui-lightning-web-components.md) to [0020](../../adr/0020-source-identifiers.md) are `Adopted`. [ADR 0007](../../adr/0007-apex-layering.md) is still `Proposed`. ADRs 0021 to 0023 are written with this design and are `Proposed` with it.
- The user stories of KYP-10 (US-01 to US-05, criteria C- and AC-, open questions OQ-) are [merged](../../product/user-stories.md) and cited here by ID. A product review on that pull request raised two minor points, called F1 and F2 below.

TDD 0001 names the components, controllers and Services and leaves their inputs and outputs, which P-16 requires, to this design. Entry points only translate and call a Service (P-01 to P-03), Selectors hold the queries (P-07) and only current requirements are built (P-17).

## Options

- **One operation for each component, shaped on what it shows, with typed responses:** chosen ([ADR 0021](../../adr/0021-one-read-operation-per-component.md), [ADR 0023](../../adr/0023-response-classes.md)).
- **One operation for each page:** rejected: the package page's components would wait and fail together (ADR 0021).
- **Operations for each object, combined in the browser:** rejected: business rules would leave the Apex layers (ADR 0021).
- **Custom object records as responses:** rejected: derived counts and statuses do not fit them (ADR 0023).

## Decision

| Decision | Record |
|---|---|
| One imperative, non-cacheable read operation per component need | [ADR 0021](../../adr/0021-one-read-operation-per-component.md), [ADR 0013](../../adr/0013-views-read-kyp-objects-loaded-by-hand.md) |
| Availability as a status in the response; errors as two codes | [ADR 0022](../../adr/0022-availability-status-and-error-codes.md) |
| Top-level response classes | [ADR 0023](../../adr/0023-response-classes.md) |
| Access to all records or none | [ADR 0014](../../adr/0014-access-through-permission-sets.md) |

### Views and the data each needs

| View | Component | Data | Operation |
|---|---|---|---|
| Overview tab | `packageOverview`, `activeCustomerChart` | Packages, latest versions, active customers per version | O1 |
| Package page | `packageSummary` | Package details, versions, customers and orgs | O2 |
| Versions tab | `versionList` | Versions of all packages, packages to narrow by | O3 |
| Version page | `versionSummary` | Version details, ancestor, orgs and customers | O4 |
| Version page | `versionDependencyDiagram` | The version and its dependencies | O5 |
| Package page | `versionDependencyDiagram` | The version FR-12 chooses and its dependencies | O6 |
| Package page | `versionTree` | Versions of the package and their ancestry | O7 |

`dataStatusMessage` loads nothing: it shows what the others pass to it.

### Conventions

- Every operation is a `public static` method annotated `@AuraEnabled`, **without** `cacheable=true`, called imperatively [S1].
- A request is an object whose property names are the parameter names [S1], such as `packageId`. The only input is one KYP record ID, or none.
- Every operation only reads, so **repeating it is safe** (P-16).
- A controller calls its Service, which takes any ID in a collection (P-03) and returns the response, or nothing for a record KYP does not show. Only the controller turns that into an error (P-02).
- Record IDs in a response are those of KYP records, used to open pages. `orgId` and `requiredVersionIdentifier` are 15-character source IDs (ADR 0020).
- Values in `UPPER_SNAKE_CASE` below are fixed `String` constants. Components turn them into custom labels (P-26).

#### Statuses

| Status | Meaning | Value or list | What the view says |
|---|---|---|---|
| `AVAILABLE` | Complete, as held in KYP | Filled. Empty or 0 means none | The value, or that there is none |
| `INCOMPLETE` | Items may be missing, or the answer may be wrong | What could be worked out, possibly empty or 0 | The value, said to be incomplete. Never "none" |
| `NOT_AVAILABLE` | Cannot be shown | Null | That it is not available |

A part is `NOT_AVAILABLE` when a read it needs is refused or fails, and `INCOMPLETE` when such a read exceeds its bound or a [rule below](#rules-behind-the-values) says so. The worse status wins. In the tables, **Needs** names the reads: **P** packages, **V** versions (with their package and ancestor), **I** installations (with org and customer), **D** dependencies.

#### Empty values

Booleans, statuses and the other `UPPER_SNAKE_CASE` values are always filled. Any other property may be null or absent, which components treat alike, and it means **not available**, except:

| Property | Empty means |
|---|---|
| `branchName`, `commitReference` | Nothing to show (AC-3.6) |
| `customerName` with `isCustomerUnknown` on | The customer is unknown (A14) |
| `LatestVersionData.versionData` with `AVAILABLE` | There is no version of that kind |
| `VersionDependenciesResponse.versionData` with `versionStatus` `AVAILABLE` (O6) | The package has no version to show |
| `AncestryData.ancestor` | Read `state` |
| `TreeNodeData.parentVersionId` | Read `placement` |

#### Errors

| Code in `body.message` | When | Operations |
|---|---|---|
| `KYP_NOT_FOUND` | The ID is empty, or the read of the record succeeds and finds none that KYP shows: no such record, a record of another object, or one whose package is not `Managed` (FR-01, FR-24) | O2, O4 to O7 |
| `KYP_UNEXPECTED` | Any other failure the controller can catch | All |

A refused read is not an error (ADR 0022). The platform's own errors, such as a refused class or a limit exception, carry no KYP code: a component treats them as `KYP_UNEXPECTED` and never shows their content (P-16).

### Operations

| # | Controller and method | Serves | Custom objects read | Errors |
|---|---|---|---|---|
| O1 | `OverviewController`: `public static OverviewResponse getOverview()` | FR-01 to FR-04, FR-17 to FR-20 | `Package__c`, `Package_Version__c`, `Package_Installation__c`, `Subscriber_Org__c`, `Customer__c` | `KYP_UNEXPECTED` |
| O2 | `PackageController`: `public static PackageSummaryResponse getPackageSummary(Id packageId)` | FR-05 to FR-07, FR-17 to FR-20 | The same five | Both |
| O3 | `VersionListController`: `public static VersionListResponse getVersionList()` | FR-08, FR-19, FR-20 | `Package__c`, `Package_Version__c` | `KYP_UNEXPECTED` |
| O4 | `VersionController`: `public static VersionSummaryResponse getVersionSummary(Id versionId)` | FR-09, FR-10, FR-15, FR-17 to FR-20 | The same five as O1 | Both |
| O5 | `DependencyController`: `public static VersionDependenciesResponse getVersionDependencies(Id versionId)` | FR-11, FR-13, FR-19, FR-20 | `Package__c`, `Package_Version__c`, `Package_Version_Dependency__c` | Both |
| O6 | `DependencyController`: `public static VersionDependenciesResponse getPackageDependencies(Id packageId)` | FR-12, FR-13, FR-19, FR-20 | The same three as O5 | Both |
| O7 | `VersionTreeController`: `public static VersionTreeResponse getVersionTree(Id packageId)` | FR-14 to FR-16, FR-19, FR-20 | `Package__c`, `Package_Version__c` | Both |

All also serve NFR-03 to NFR-05 and NFR-07 to NFR-09.

### Responses

| Class and field | Type | Content | Needs |
|---|---|---|---|
| **`OverviewResponse`** (O1) | | | |
| `packagesStatus` | `String` | Status of `packages` | P |
| `packageCount` | `CountData` | Number of counted packages | P |
| `packages` | `List<OverviewPackageData>` | One per counted package | P |
| **`PackageSummaryResponse`** (O2) | | | |
| `packageStatus` | `String` | Status of the two fields below | P |
| `packageData` | `PackageData` | The package | P |
| `description` | `String` | `Description__c` | P |
| `promotedVersionCount`, `betaVersionCount` | `CountData` | Versions, deleted ones included (D13) | P, V |
| `versionsStatus` | `String` | Status of `versions`. `INCOMPLETE` also when I fails or exceeds its bound | P, V |
| `versions` | `List<VersionActivityData>` | All versions of the package, deleted ones flagged (D13) | P, V |
| `customersStatus` | `String` | Status of the two lists below | P, V, I |
| `customers` | `List<CustomerData>` | Each customer with a current installation, once | P, V, I |
| `unknownCustomerOrgs` | `List<PackageOrgData>` | Current installations with no customer | P, V, I |
| **`VersionListResponse`** (O3) | | | |
| `packagesStatus` | `String` | Status of `packages` | P |
| `packages` | `List<PackageData>` | Counted packages, to narrow by | P |
| `versionsStatus` | `String` | Status of `versions` | P, V |
| `versions` | `List<VersionData>` | Versions of counted packages, deleted ones flagged (D13) | P, V |
| **`VersionSummaryResponse`** (O4) | | | |
| `versionStatus` | `String` | Status of the version fields below | V |
| `versionData` | `VersionData` | The version | V |
| `versionName`, `branchName`, `commitReference` | `String` | `Version_Name__c`, `Branch__c`, `Commit__c` | V |
| `ancestry` | `AncestryData` | Immediate ancestor | V |
| `activeCustomers`, `unknownCustomerProductionOrgs` | `CountData` | For this version | V, I |
| `orgsStatus` | `String` | Status of `orgs` | V, I |
| `orgs` | `List<OrgData>` | One per current installation of the version | V, I |
| **`VersionDependenciesResponse`** (O5, O6) | | | |
| `versionStatus` | `String` | Status of `versionData` | V (O6: P, V) |
| `versionData` | `VersionData` | The version the diagram starts from | V (O6: P, V) |
| `dependenciesStatus` | `String` | Status of `dependencies` | V, D (O6: also P) |
| `dependencies` | `List<DependencyData>` | Declared dependencies only (A19) | V, D (O6: also P) |
| **`VersionTreeResponse`** (O7) | | | |
| `nodesStatus` | `String` | Status of `nodes` | P, V |
| `nodes` | `List<TreeNodeData>` | A flat list, one per version, deleted ones flagged (D13) | P, V |

### Shared types

| Class and field | Type | Content |
|---|---|---|
| **`CountData`** | | |
| `value`, `status` | `Integer`, `String` | A derived count and its status |
| **`PackageData`** | | |
| `packageId`, `name`, `namespacePrefix` | `Id`, `String`, `String` | `Id`, `Name`, `Namespace_Prefix__c` of `Package__c` |
| `isDeleted` | `Boolean` | `Is_Deleted__c` |
| **`VersionData`** | | |
| `versionId`, `versionNumber` | `Id`, `String` | `Id`, `Name` of `Package_Version__c` |
| `packageId`, `packageName` | `Id`, `String` | Its package |
| `isPromoted` | `Boolean` | `Is_Promoted__c`; off is beta |
| `isDeleted` | `Boolean` | `Is_Deleted__c` of the version. Its package has its own flag in `PackageData` |
| `createdDate` | `Datetime` | `Source_Created_Date__c` |
| **`VersionActivityData`** | | |
| `versionData` | `VersionData` | A version |
| `activeCustomers`, `unknownCustomerProductionOrgs` | `CountData` | For that version (A5, FR-17). Need I as well |
| **`OverviewPackageData`** | | |
| `packageData` | `PackageData` | Needs P |
| `latestPromoted`, `latestBeta` | `LatestVersionData` | Needs P, V |
| `activeCustomers` | `CountData` | Distinct over the package. Needs P, V, I |
| `chartStatus`, `chart` | `String`, `List<VersionActivityData>` | Promoted versions, and any other with a current installation, deleted ones flagged (D13). Needs P, V, I |
| `betaVersionsNotShown` | `CountData` | Beta versions not in `chart`. Needs P, V, I |
| **`LatestVersionData`** | | |
| `status`, `versionData` | `String`, `VersionData` | The latest of a kind |
| **`CustomerData`** | | |
| `customerId`, `customerName` | `Id`, `String` | `Id` (list key) and `Customer_Name__c` of `Customer__c` |
| `customerActivity` | `String` | On the package: `ACTIVE`, `NOT_ACTIVE` or `NOT_AVAILABLE` |
| `productionVersions`, `sandboxVersions`, `unknownOrgTypeVersions` | `List<VersionData>` | Versions it runs, by org type, each once in a list |
| **`OrgData`** | | |
| `orgId` | `String` | `Subscriber_Org__c.Source_Id__c` |
| `orgName`, `orgType`, `orgStatus` | `String` | `Org_Name__c`, `Org_Type__c` (`Production` or `Sandbox`), `Org_Status__c` |
| `customerName` | `String` | `Customer_Name__c` |
| `customerActivity` | `String` | On the version: `ACTIVE`, `NOT_ACTIVE` or `NOT_AVAILABLE`. An org with no known customer is `ACTIVE` (D18) |
| `isCustomerUnknown` | `Boolean` | No customer is linked to the org for the package (A14). Always filled |
| **`PackageOrgData`** | | |
| `versionData`, `orgData` | `VersionData`, `OrgData` | An org with no known customer and the version it runs. Its `isCustomerUnknown` is on and its `customerActivity` `ACTIVE`, and it adds to no customer count (D18) |
| **`AncestryData`** | | |
| `state`, `ancestor` | `String`, `VersionData` | `HAS_ANCESTOR` (with `ancestor`), `NO_ANCESTOR` or `NOT_AVAILABLE` |
| **`DependencyData`** | | |
| `requiredVersionIdentifier` | `String` | `Required_Subscriber_Version_Id__c`, always filled (FR-13) |
| `ownership` | `String` | `OWN`, `EXTERNAL` or `NOT_AVAILABLE` (ADR 0018) |
| `packageName`, `versionNumber` | `String` | `OWN`: from the needed version. `EXTERNAL`: from the dependency record. Otherwise empty |
| `isDeleted` | `Boolean` | On only for an own version that is deleted |
| **`TreeNodeData`** | | |
| `versionData` | `VersionData` | A version |
| `placement`, `parentVersionId` | `String`, `Id` | See the rules below |

### Rules behind the values

The Domain classes apply [How derived values are read](0002-data-model.md#how-derived-values-are-read) (TDD 0002). The contract adds:

- **Order:** versions, in every list of them, by creation date, newest first. The date is unique for each package (D16), so no rule for equal or empty dates is needed. Packages by name; customers and orgs by customer name (unknown last), then org name; dependencies by package name, then identifier.
- **Latest** (O1, O6): the first of its kind in that order, deleted versions included (D13).
- **O6 version:** the latest promoted, or the latest beta when there is no promoted one. `versionStatus` is that of this choice. With no version, `dependencies` is null with `NOT_AVAILABLE` and the component says only that there is no version to show.
- **Org with no type:** each count it could change is `INCOMPLETE` (TDD 0002). A customer with no current production installation in scope, but one in an org with no type, has `customerActivity` `NOT_AVAILABLE`.
- **Incomplete installations:** a `customerActivity` that would be `NOT_ACTIVE` is `NOT_AVAILABLE`, as a missing row could make the customer active.
- **Dependencies:** with `Is_Dependency_List_Complete__c` on, `AVAILABLE`. With it off, `INCOMPLETE` if there are records and `NOT_AVAILABLE` if there are none (ADR 0018).
- **Ancestry** (O4): as the table of [ADR 0017](../../adr/0017-version-ancestry.md).
- **Tree placement** (O7), so that nothing is dropped and following `parentVersionId` always ends:

| `placement` | When | `parentVersionId` |
|---|---|---|
| `CHILD` | The ancestor is a node of this list, deleted or not (D13) | Filled |
| `ROOT` | The version has no ancestor | Empty |
| `ANCESTOR_NOT_AVAILABLE` | The ancestor is not known (AC-5.5) | Empty |
| `UNPLACEABLE` | The version is on an ancestry cycle, or its ancestor is not among the versions read for the package | Empty |

The version to highlight in the tree is not sent to O7: the component receives it from the page.

### Security

- `KYP_Viewer` grants the six controller classes, the objects and the fields (P-41, ADR 0014). Without class access the platform refuses the call [S8]. There is no other check in Apex.
- Every class, response classes included, is `with sharing` (P-37). Every query is in a Selector and runs `WITH USER_MODE`, which applies the user's object and field permissions [S3] (P-07, P-38). No system mode and no removal of refused fields: a refused read becomes `NOT_AVAILABLE`.
- Queries are static with bind variables (P-40). An ID from the browser reaches no more than the user may read.
- No DML, callout, job, event or email (NFR-07, NFR-09). No `global` (P-44). API version 67.0 or later (P-43).
- Responses hold only the fields above. Errors expose no internal detail (P-16), and traces hold no customer data.

### Caching

- No cacheable method, `@wire`, platform or static cache, or browser storage. A component calls again each time its view is shown, also when Lightning reuses it or its record changes (NFR-03, ADR 0013).
- It keeps a response only while the view shows it. Until one arrives it shows that it is loading, never zero or "none", and it ignores the answer to an earlier call.

### Limits and pagination

There is **no pagination**: every list is returned whole up to a bound (TDD 0001). Each read has a fixed bound of at least the following and detects that there are more rows, which makes every part built from it `INCOMPLETE` (NFR-04).

| Read | Filtered by | Bound, at least |
|---|---|---|
| Packages | All (O1, O3), or the package ID | 50 |
| Versions | All (O1, O3), the package, or the version ID | 500 |
| Installations | All current (O1), or current ones of the package (O2) or version (O4) | 2,000 |
| Dependencies | The declaring version | 2,000 |

An operation runs at most three queries, one per read it needs, none in a loop (P-28, P-29). The largest responses, O2 and O4 with every installation in one package or version, are estimated at under 2 MB, against a synchronous heap of 10 MB ([key limits](../principles/platform-guardrails.md#key-limits); 6 MB in older documentation). Neither the sizes nor the 10 seconds of NFR-05 have been measured.

### Examples

Invented data. `«billing»`, `«B1»`, `«B2»`, `«B3»` and `«C1»` stand for these objects, which a response carries in full.

```text
«billing» {"packageId":"a00000000000002AAA","name":"Acme Billing","namespacePrefix":"acmebill","isDeleted":false}
«B1» {"versionId":"a01000000000001AAA","versionNumber":"1.0.0.1","packageId":"a00000000000002AAA",
      "packageName":"Acme Billing","isPromoted":true,"isDeleted":false,"createdDate":"2026-08-03T09:00:00.000Z"}
«B2» as «B1», with a01000000000002AAA, 1.1.0.1, 2026-10-05
«B3» as «B1», with a01000000000003AAA, 1.2.0.1, 2026-11-12, isPromoted false
«C1» version 2.0.0.1 of package "Acme Core" (a00000000000001AAA), promoted, a01000000000004AAA
```

**O1**, request `{}`. The second package is left out here for length.

```text
{"packagesStatus":"AVAILABLE","packageCount":{"value":2,"status":"AVAILABLE"},
 "packages":[{"packageData":«billing»,
   "latestPromoted":{"status":"AVAILABLE","versionData":«B2»},
   "latestBeta":{"status":"AVAILABLE","versionData":«B3»},
   "activeCustomers":{"value":1,"status":"AVAILABLE"},
   "chartStatus":"AVAILABLE",
   "chart":[
     {"versionData":«B3»,"activeCustomers":{"value":0,"status":"AVAILABLE"},
      "unknownCustomerProductionOrgs":{"value":0,"status":"AVAILABLE"}},
     {"versionData":«B2»,"activeCustomers":{"value":1,"status":"AVAILABLE"},
      "unknownCustomerProductionOrgs":{"value":0,"status":"AVAILABLE"}},
     {"versionData":«B1»,"activeCustomers":{"value":0,"status":"AVAILABLE"},
      "unknownCustomerProductionOrgs":{"value":1,"status":"AVAILABLE"}}],
   "betaVersionsNotShown":{"value":0,"status":"AVAILABLE"}}]}
```

**O2**, request `{"packageId":"a00000000000002AAA"}`. `versions` holds the three entries of the chart above.

```text
{"packageStatus":"AVAILABLE","packageData":«billing»,"description":null,
 "promotedVersionCount":{"value":2,"status":"AVAILABLE"},"betaVersionCount":{"value":1,"status":"AVAILABLE"},
 "versionsStatus":"AVAILABLE","versions":[ ... ],
 "customersStatus":"AVAILABLE",
 "customers":[{"customerId":"a02000000000001AAA","customerName":"Northwind","customerActivity":"ACTIVE",
   "productionVersions":[«B2»],"sandboxVersions":[«B3»],"unknownOrgTypeVersions":[]}],
 "unknownCustomerOrgs":[{"versionData":«B1»,"orgData":{"orgId":"00D000000000003","orgName":"Tailspin",
   "orgType":"Production","orgStatus":"Active","customerName":null,"customerActivity":"ACTIVE","isCustomerUnknown":true}}]}
```

**O3**, request `{}`. The second package object is that of `«C1»`.

```text
{"packagesStatus":"AVAILABLE","packages":[«billing»,
   {"packageId":"a00000000000001AAA","name":"Acme Core","namespacePrefix":"acmecore","isDeleted":false}],
 "versionsStatus":"AVAILABLE","versions":[«B3»,«B2»,«B1»,«C1»]}
```

**O4**, request `{"versionId":"a01000000000002AAA"}`. The org status is not available; there is no branch or commit.

```text
{"versionStatus":"AVAILABLE","versionData":«B2»,"versionName":"Autumn release",
 "branchName":null,"commitReference":null,
 "ancestry":{"state":"HAS_ANCESTOR","ancestor":«B1»},
 "activeCustomers":{"value":1,"status":"AVAILABLE"},
 "unknownCustomerProductionOrgs":{"value":0,"status":"AVAILABLE"},
 "orgsStatus":"AVAILABLE",
 "orgs":[{"orgId":"00D000000000001","orgName":"Northwind Production","orgType":"Production",
   "orgStatus":null,"customerName":"Northwind","customerActivity":"ACTIVE"}]}
```

The same request by a user who cannot read installations returns the version fields as above and:

```text
 "activeCustomers":{"value":null,"status":"NOT_AVAILABLE"},
 "unknownCustomerProductionOrgs":{"value":null,"status":"NOT_AVAILABLE"},
 "orgsStatus":"NOT_AVAILABLE","orgs":null
```

**O5**, request `{"versionId":"a01000000000002AAA"}`.

```text
{"versionStatus":"AVAILABLE","versionData":«B2»,"dependenciesStatus":"AVAILABLE",
 "dependencies":[
   {"requiredVersionIdentifier":"04t000000000001","ownership":"OWN",
    "packageName":"Acme Core","versionNumber":"2.0.0.1","isDeleted":false},
   {"requiredVersionIdentifier":"04t000000000009","ownership":"EXTERNAL",
    "packageName":null,"versionNumber":null,"isDeleted":false}]}
```

**O6**, request `{"packageId":"a00000000000002AAA"}` returns the response of O5, as `«B2»` is the latest promoted version. For a package with no version:

```text
{"versionStatus":"AVAILABLE","versionData":null,"dependenciesStatus":"NOT_AVAILABLE","dependencies":null}
```

**O7**, request `{"packageId":"a00000000000002AAA"}`.

```text
{"nodesStatus":"AVAILABLE","nodes":[
   {"versionData":«B3»,"placement":"CHILD","parentVersionId":"a01000000000002AAA"},
   {"versionData":«B2»,"placement":"CHILD","parentVersionId":"a01000000000001AAA"},
   {"versionData":«B1»,"placement":"ROOT","parentVersionId":null}]}
```

**Error**, for an ID that KYP does not show. Components rely on no other property of it.

```text
{"body":{"message":"KYP_NOT_FOUND"}}
```

### Coverage

| Requirements | Operations |
|---|---|
| FR-01 to FR-03 | O1 |
| FR-05 to FR-07 | O2 |
| FR-08 | O3 |
| FR-09, FR-10 | O4 |
| FR-11 | O5 |
| FR-12 | O6 |
| FR-13 | O5, O6 |
| FR-14 | O7 |
| FR-15 | O4 (ancestor), O7 (tree) |
| FR-17, FR-18 | O1, O2, O4 |
| FR-19, FR-20, NFR-03, NFR-04, NFR-05, NFR-07, NFR-08, NFR-09 | O1 to O7 |

| Stories' criteria | Operations |
|---|---|
| C-2, C-3, C-4, C-8, C-11 | O1 to O7 |
| C-9, C-10 | O1 to O7, with the record pages offering no change action and the permission sets guarding the app and tabs |
| C-5 | O1, O2, O4 |
| C-6 | O1, O2, O3, O6, O7 |
| AC-1.1 to AC-1.16 | O1 |
| AC-2.2 to AC-2.14 | O2 |
| AC-3.2 to AC-3.4 | O3 (AC-3.3 narrowed in the component) |
| AC-3.5 to AC-3.15 | O4 |
| AC-4.1 to AC-4.7 | O5 (AC-4.7: O4 also marks the page) |
| AC-4.8 to AC-4.11 | O6 |
| AC-5.1 to AC-5.4 | O7 |
| AC-5.5 | O4, O7 |
| AC-5.6, AC-5.7 | O4 |

**Served by no operation of their own:**

| Requirements and criteria | Why |
|---|---|
| FR-04, AC-2.1, AC-3.1 | Navigation, with `packageId` from O1 and `versionId` from O1 or O2 |
| FR-16, AC-5.9 | Navigation, with `versionId` from O7 |
| AC-5.8 | Navigation and highlight in the UI, with `packageId` and `versionId` from O4; O7 loads the tree |
| NFR-01, AC-1.17, AC-1.18, AC-2.15, AC-3.16, AC-4.12, AC-5.10 | Measured on users in the acceptance test; O1, O2, O4, O5 and O7 supply the answers |
| NFR-02, C-1 | Where KYP runs (ADR 0012) |
| NFR-06, C-7 | Presentation: promoted, org type and deleted arrive as values that the components label |

FR-21 to FR-29 are outside the MVP. On **F1** (AC-5.4 tests the tree of a package with no version, which has no version page): TDD 0001 puts `versionTree` on the package page and O7 takes a package ID, so the contract serves it; the stories do not name that route. **F2** (when empty means "none") is answered for the contract in [Empty values](#empty-values), for the product to confirm.

### Departures from principles

| Principle | Departure | Reason |
|---|---|---|
| P-23 | Two kinds of class the table does not have | [ADR 0023](../../adr/0023-response-classes.md) |
| P-30 | O1 and O3 read every package and version, and O1 every current installation; other filters may match most rows | As TDD 0001: FR-01 to FR-03 and FR-08 need them, at a small bounded volume |
| P-31 | Lists are not paged | As TDD 0001: no volume requires it yet (P-17, A21) |

The departure of TDD 0001 from P-16 ends here.

### Differences from TDD 0001 and TDD 0002

| Between | Difference | Reason or effect |
|---|---|---|
| This design and TDD 0001 | `VersionDependencyService` (O6) and `VersionTreeService` also call `PackagesSelector` | A package with no version has to be told apart from one KYP does not show (AC-4.11, AC-5.4) |
| This design and TDD 0001 | `VersionSummaryService`, `VersionDependencyService` and `VersionTreeService` also use `Packages` | Only versions of managed packages are answered |
| This design and TDD 0001 | A status for each part and count instead of one for each data group. "Not available" also comes from the data. Installation and dependency parts are lost when the package or version read fails | TDD 0002 and ADRs 0017 and 0018 need it (ADR 0022). Those parts cannot be placed without versions |
| This design and TDD 0001 | An empty branch or commit shows nothing, not "not available" | AC-3.6 |
| TDD 0001 and TDD 0002 | TDD 0001 has a dependency own or external; ADR 0018 adds "not known" | The contract follows ADR 0018 |
| TDD 0001 and TDD 0002 | Key of an installation | No effect: no operation returns it |

## Consequences

- Positive: UI and Apex can be built and tested separately against typed responses.
- Positive: every view tells "none", "incomplete" and "not available" apart in the same way.
- Positive: answers to the open questions mostly change Domain rules and not the response shape.
- Negative: 18 response classes, and responses that repeat version objects.
- Negative: beyond the bounds, views say they are incomplete and the user has no way to see the rest.
- Negative: the parts of the package page can reflect different moments.
- Negative: the contract rests on platform behaviour mostly not read in official pages and not tried in an org.

## Assumptions and open questions

Assumptions. None was tried in an org.

| ID | Assumption |
|---|---|
| AS-1 | The volume of TDD 0001 (AS-1) |
| AS-2 | A component receives the `@AuraEnabled` instance properties of a top-level class [S9] ([S5] is a sample of such a class, passed as a parameter). Not verified: that this holds for classes and lists held inside a response. Inner classes are described as unsupported [S6] |
| AS-3 | The message of an `AuraHandledException` arrives in `body.message` [S7]. A Trailhead step raises one [S2], and sample code reads `body.message` for Apex errors [S4] |
| AS-4 | In user mode a refused field or object fails the whole query with an exception Apex can catch, and nothing is silently left out. Users cannot run code that reaches hidden data [S3]; the exception type is not relied on |
| AS-5 | Not verified: `Datetime` arrives as ISO 8601 text and `Id` as 18 characters; a malformed ID fails before the method runs; no response size limit applies below the heap limit |
| AS-6 | A component can tell that it is shown again (TDD 0001) |

Questions answered. None is open. Q-1 to Q-7 apply the product decisions D13, D16 and D18, which are merged in the [PRD](../../product/prd.md#product-decisions) and supersede the answers this design first assumed.

| ID | Question | Answer |
|---|---|---|
| Q-1 | OQ-1: do deleted versions with current installations count? | A version cannot be deleted if it is installed in any org (D13), so the question is moot. Deleted versions count like any other |
| Q-2 | OQ-1: what happens to a deleted package? | Nothing special (D13). It stays in the overview and the version list, flagged `isDeleted`, and its versions are processed like any other |
| Q-3 | What does the page of a deleted record show when no view links to it? | It is answered and marked deleted |
| Q-4 | OQ-2: a deleted ancestor, and the tree from a deleted version | A deleted ancestor is a node of the tree like any other, flagged deleted, so its descendants are `CHILD` and there is no `ANCESTOR_DELETED` placement. The version page names it, marked deleted. From a deleted version the tree highlights that version, and its page leads to the tree |
| Q-5 | OQ-3: is an unknown customer active? | Yes, by default (D18). `customerActivity` is `ACTIVE` and `isCustomerUnknown` is on. The org still adds to no customer count |
| Q-6 | OQ-4: a dependency on a deleted version | Shown, marked deleted (D13) |
| Q-7 | OQ-5: equal or missing creation dates | Not a possible scenario (D16). The `INCOMPLETE` rule for dates is removed |
| Q-8 | Are the volumes of TDD 0001 enough (A21)? | Yes, so nothing is paged or filtered in Apex |

## Left to development

- Service, Selector and Domain signatures, queries, exact bounds and how extra rows are detected.
- How a controller makes its code reach the component, and how a caught failure is traced.
- Components: loading and error states, narrowing, building the tree, passing the highlight and detecting that a view is shown again.
- Custom label texts, tests and test data.

## Sources

Checked on 2026-12-01. S1 to S5 were fetched. S4 and S5 are Salesforce sample code, not platform references.

[S1] Trailhead: [Use Apex to work with data](https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-and-salesforce-data/use-apex-to-work-with-data) · [S2] Trailhead: [Handle server errors](https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-and-salesforce-data/handle-server-errors) · [S3] Trailhead: [Improve data operations with Apex DML](https://trailhead.salesforce.com/content/learn/modules/apex_database/apex_database_dml) · [S4] [LWC Recipes: error reduction](https://raw.githubusercontent.com/trailheadapps/lwc-recipes/main/force-app/main/default/lwc/ldsUtils/ldsUtils.js) · [S5] [LWC Recipes: CustomWrapper](https://raw.githubusercontent.com/trailheadapps/lwc-recipes/main/force-app/main/default/classes/CustomWrapper.cls)

Search result summaries only (the site refused direct reading): [S6] [Expose Apex methods to components](https://developer.salesforce.com/docs/platform/lwc/guide/apex-expose-method.html) · [S7] [Handle errors from Apex](https://developer.salesforce.com/docs/platform/lwc/guide/apex-error-handling.html) · [S8] [Secure Apex classes](https://developer.salesforce.com/docs/platform/lwc/guide/apex-security.html) · [S9] [Custom Apex class types](https://developer.salesforce.com/docs/platform/aura-platform/guide/ref-attr-types-apex.html)
