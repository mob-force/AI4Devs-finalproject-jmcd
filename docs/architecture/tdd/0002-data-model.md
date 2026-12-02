# TDD 0002: Salesforce data model of the KYP MVP

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-18

## Context

This is the data model of Know Your Package (KYP): the custom objects, their fields and relationships, and the source data that fills them. It has to hold everything the [PRD](../../product/prd.md) shows (D12, DEP-01), so that the reference questions Q1 to Q4 of the [product idea](../../product/idea.md) can be answered. It serves FR-01 to FR-20, NFR-03 and NFR-04.

It builds on documents that are confirmed:

- [TDD 0001](0001-mvp-architecture.md), [ADR 0013](../../adr/0013-views-read-kyp-objects-loaded-by-hand.md) and [ADR 0014](../../adr/0014-access-through-permission-sets.md) are `Adopted`. TDD 0001 names the six objects and sets [six requirements](0001-mvp-architecture.md#custom-objects) for this model.
- The [user stories](../../product/user-stories.md) of KYP-10 (US-01 to US-05, criteria C- and AC-) and the product decisions D13 to D18 that answer their open questions OQ-1 to OQ-6 are merged.

Constraints: only custom objects hold app data (P-12); relationships follow P-13, separate objects P-14, external IDs P-15, names P-19 to P-21 and descriptions P-22; only what a current requirement needs is built (P-17); data is loaded by hand (D12); the data describes one org, the Dev Hub with the License Management App (LMA) in it (D4).

## Options

- **One object for each source record type** (package, version, dependency list, subscriber, licence, LMA package, LMA version, account): the closest copy, and easy to fill by a later synchronisation. Rejected: KYP would match licences to installations itself, and would hold objects and fields no requirement uses (P-17).
- **A flat model, with org and customer as text on each installation:** the simplest to load. Rejected: distinct customers (A5) could only be told apart by name, org details would repeat and could disagree, and different things would share an object (P-14).
- **Six objects shaped on the requirements:** chosen. These are the objects TDD 0001 names.

## Decision

| Decision | Record |
|---|---|
| All relationships are lookups, and referenced records cannot be deleted | [ADR 0016](../../adr/0016-lookup-relationships.md) |
| Ancestry is a lookup to the immediate ancestor, with "no ancestor" stated | [ADR 0017](../../adr/0017-version-ancestry.md) |
| One record per declared dependency, own or external | [ADR 0018](../../adr/0018-version-dependencies.md) |
| Customers relate to orgs through installations; active customers are derived | [ADR 0019](../../adr/0019-customers-on-installations.md) |
| 15-character IDs; installations keyed on org and package | [ADR 0020](../../adr/0020-source-identifiers.md) |

### Rules for every object

- All six objects are custom. No standard object holds app data or gets a field (P-12), and no KYP relationship points to one. The system fields of every record (owner, creator, system dates) are not used: the system creation date is that of the load.
- `Source_Id__c` is text, required, unique, case-sensitive and an external ID (P-15, ADR 0020).
- Relationships are lookups set to "Don't allow deletion" (ADR 0016).
- Nothing derived is stored (ADR 0013). There is no record type, trigger or roll-up summary field.
- Access follows ADR 0014: org-wide default Public Read/Write for internal users and Private for external users on all six objects, granted by permission sets (P-41).
- In the object sections, the opening sentences are the content of the object's metadata description, and the description and source columns that of each field's (P-22). A checkbox is off by default.

### Entity-relationship diagram

```mermaid
erDiagram
    Package__c ||--o{ Package_Version__c : "has"
    Package_Version__c ||--o{ Package_Version_Dependency__c : "declares"
    Package_Version__c |o--o{ Package_Version_Dependency__c : "is needed by"
    Package_Version__c ||--o{ Package_Installation__c : "is installed as"
    Subscriber_Org__c ||--o{ Package_Installation__c : "has"
    Customer__c |o--o{ Package_Installation__c : "uses"
```

The one relationship of an object with itself is drawn apart, to keep both diagrams readable.

```mermaid
erDiagram
    Package_Version__c |o--o{ Package_Version__c : "is ancestor of"
```

### Relationships

All are lookups.

| Object | Field | Points to | Required | Meaning |
|---|---|---|---|---|
| `Package_Version__c` | `Package__c` | `Package__c` | Yes | The package of the version |
| `Package_Version__c` | `Ancestor_Version__c` | `Package_Version__c` | No | Immediate ancestor |
| `Package_Version_Dependency__c` | `Package_Version__c` | `Package_Version__c` | Yes | The version that declares the dependency |
| `Package_Version_Dependency__c` | `Required_Package_Version__c` | `Package_Version__c` | No | The version needed, when it is an own one held in KYP |
| `Package_Installation__c` | `Subscriber_Org__c` | `Subscriber_Org__c` | Yes | The org |
| `Package_Installation__c` | `Package_Version__c` | `Package_Version__c` | Yes | The version installed |
| `Package_Installation__c` | `Customer__c` | `Customer__c` | No | The customer of the org for this package; empty means unknown |

### `Package__c`

A 2GP package registered in the Dev Hub. **Source:** `Package2`, one record each, deleted ones included.

| Field | Type | Required | Description | Source |
|---|---|---|---|---|
| `Name` | Record name, text | Yes | Package name | `Name` |
| `Source_Id__c` | Text (15) | Yes | Package record ID | `Id` |
| `Namespace_Prefix__c` | Text (255) | No | Namespace | `NamespacePrefix` |
| `Description__c` | Long text area (32,768) | No | Description | `Description` |
| `Package_Type__c` | Restricted picklist: `Managed`, `Unlocked` | Yes | Package type; only managed packages count (FR-01) | `ContainerOptions` |
| `Is_Deleted__c` | Checkbox | Always set | Deleted at the source (FR-19) | `IsDeprecated` |

### `Package_Version__c`

A version of a package. **Source:** `Package2Version`, one record each, deleted ones included.

| Field | Type | Required | Description | Source |
|---|---|---|---|---|
| `Name` | Record name, text | Yes | Full version number, as major.minor.patch.build | `MajorVersion`, `MinorVersion`, `PatchVersion`, `BuildNumber` |
| `Source_Id__c` | Text (15) | Yes | Version record ID | `Id` |
| `Subscriber_Version_Id__c` | Text (15), unique, case-sensitive, external ID | Yes | ID of the installable version, used by ancestry, dependencies and installations | `SubscriberPackageVersionId` |
| `Package__c` | Lookup | Yes | Package | `Package2Id` |
| `Version_Name__c` | Text (255) | No | Version name | `Name` |
| `Is_Promoted__c` | Checkbox | Always set | On: promoted. Off: beta | `IsReleased` |
| `Source_Created_Date__c` | Date/time | No | When the version was created at the source, which orders versions (A13) | `CreatedDate` |
| `Branch__c` | Text (255) | No | Branch | `Branch` |
| `Commit__c` | Text (255) | No | Commit, where the partner records it | `Tag` (assumed, Q-1) |
| `Is_Deleted__c` | Checkbox | Always set | Deleted at the source | `IsDeprecated` |
| `Ancestor_Version__c` | Lookup | No | Immediate ancestor | `AncestorId` |
| `Has_No_Ancestor__c` | Checkbox | Always set | Confirmed to have no ancestor | On when `AncestorId` is empty at the source |
| `Is_Dependency_List_Complete__c` | Checkbox | Always set | Every declared dependency is held | Set by the load once the `Dependencies` of the version are saved |

### `Package_Version_Dependency__c`

One dependency declared by a version. **Source:** one entry of the `Dependencies` field of the version's `SubscriberPackageVersion`. For an external one, the name and number come from the `SubscriberPackageVersion` and `SubscriberPackage` of the needed version, when obtainable.

| Field | Type | Required | Description | Source |
|---|---|---|---|---|
| `Name` | Record name, auto number | Automatic | Record number | None |
| `Source_Id__c` | Text (31) | Yes | Declaring and needed version IDs (ADR 0020) | Composed |
| `Package_Version__c` | Lookup | Yes | Declaring version | The version whose `Dependencies` were read |
| `Required_Package_Version__c` | Lookup | No | Needed version, if own and held | Match of `subscriberPackageVersionId` on `Subscriber_Version_Id__c` |
| `Required_Subscriber_Version_Id__c` | Text (15) | Yes | Identifier of the needed version, which always identifies the dependency (FR-13) | `subscriberPackageVersionId` |
| `Is_External__c` | Checkbox | Always set | The needed package is not the partner's own | Set by the load |
| `Required_Package_Name__c` | Text (255) | No | Package name, kept for external ones only | `SubscriberPackage.Name` |
| `Required_Version_Number__c` | Text (255) | No | Version number, kept for external ones only | `SubscriberPackageVersion` version numbers |

### `Subscriber_Org__c`

An org where a package of the partner is or was installed. **Source:** `PackageSubscriber`, one record for each distinct org.

| Field | Type | Required | Description | Source |
|---|---|---|---|---|
| `Name` | Record name, text | Yes | Org ID, used as the label | `OrgKey` |
| `Source_Id__c` | Text (15) | Yes | Org ID, as shown to the user (FR-10) | `OrgKey` |
| `Org_Name__c` | Text (255) | No | Org name | `OrgName` |
| `Org_Type__c` | Restricted picklist: `Production`, `Sandbox` | No | Org type | `OrgType` |
| `Org_Status__c` | Text (255) | No | Org status, as the source words it | `OrgStatus` |

### `Package_Installation__c`

A package in an org: the version it runs and its customer. One record for each org and package (ADR 0019). **Source:** `PackageSubscriber`; the customer comes from the LMA licence.

| Field | Type | Required | Description | Source |
|---|---|---|---|---|
| `Name` | Record name, auto number | Automatic | Record number | None |
| `Source_Id__c` | Text (31) | Yes | Org ID and package ID (ADR 0020) | `OrgKey`, `MetadataPackageId` |
| `Subscriber_Org__c` | Lookup | Yes | Org | `OrgKey` |
| `Package_Version__c` | Lookup | Yes | Installed version | `MetadataPackageVersionId`, matched on `Subscriber_Version_Id__c` |
| `Customer__c` | Lookup | No | Customer; empty means unknown (A14) | Account of the licence (rule L-6) |
| `Is_Current__c` | Checkbox | Always set | The org has the package installed now (FR-18) | `InstalledStatus` says installed (rule L-5) |

### `Customer__c`

A company that uses a package. **Source:** the `Account` linked to a licence of a loaded installation, one record for each account.

| Field | Type | Required | Description | Source |
|---|---|---|---|---|
| `Name` | Record name, text | Yes | Customer name, cut to the length of a record name | `Account.Name` |
| `Source_Id__c` | Text (15) | Yes | Account ID | `Account.Id`, from `sfLma__License__c.sfLma__Account__c` |
| `Customer_Name__c` | Text (255) | Yes | Full customer name, the one KYP shows | `Account.Name` |

### Validation rules

Standard validation rules (P-18) refuse data that would contradict itself.

| ID | Object | Refuses |
|---|---|---|
| VR-1 | `Package_Version__c` | `Ancestor_Version__c` filled and `Has_No_Ancestor__c` on |
| VR-2 | `Package_Version__c` | An ancestor that is the version itself or belongs to another package |
| VR-3 | `Package_Version_Dependency__c` | `Required_Package_Version__c` filled and `Is_External__c` on |

### How derived values are read

The Domain classes of TDD 0001 apply these rules, so that every view reads the data in the same way.

| Value | Rule | Serves |
|---|---|---|
| Counted package | `Package_Type__c` is `Managed`. A deleted package is processed like any other and shown as deleted (D13) | FR-01, FR-19 |
| Latest promoted, latest beta | Among the versions of that kind, deleted ones included (D13), the latest `Source_Created_Date__c`. The date is unique for each package (D16), so equal dates do not occur | FR-02, FR-12 |
| Current installation | `Is_Current__c` is on. Others are neither counted nor listed | FR-18 |
| Active customers of a version (D3) | Distinct customers of its current installations in orgs of type `Production`, whatever the `Org_Status__c` | A5, A16 |
| Active customers of a package | The same over all its versions, each customer once. Deleted versions are included (D13) | FR-03, FR-07 |
| Customer active on a version | It has at least one such installation; then all its rows for that version show it as active | FR-10 |
| Unknown production orgs of a version | Its current installations in production orgs with an empty `Customer__c` | FR-17 |
| Org with no type | Listed with the type not available and not counted; each count it could change is reported incomplete | FR-20, NFR-04 |
| Ancestry | Table in ADR 0017 | FR-14, FR-15 |
| Dependencies | Tables in ADR 0018 | FR-11, FR-13 |

### Where the data comes from

The load reads the sources; KYP never does (ADR 0013). Of them, `PackageSubscriber` and `Account` are standard objects (P-12). The `Lead` records the LMA creates are not read.

| Source | Fills |
|---|---|
| `Package2` | `Package__c` |
| `Package2Version` | `Package_Version__c` |
| `SubscriberPackageVersion` (`Dependencies` of each own version) | `Package_Version_Dependency__c` |
| `SubscriberPackageVersion` and `SubscriberPackage` (external needed versions) | Name and number of an external dependency |
| `PackageSubscriber` | `Subscriber_Org__c`, `Package_Installation__c` |
| LMA: `sfLma__License__c`, `sfLma__Package_Version__c`, `sfLma__Package__c` | `Package_Installation__c.Customer__c` |
| `Account` | `Customer__c` |

No other licence data (status, seats, expiry) is copied, as no requirement shows it.

### Loading rules

Order: (1) packages, customers and subscriber orgs; (2) versions; (3) ancestry fields of the versions; (4) dependencies, then `Is_Dependency_List_Complete__c`; (5) installations with their customer.

| ID | Rule |
|---|---|
| L-1 | IDs are cut to 15 characters and keys composed as in ADR 0020 |
| L-2 | Exports include deleted packages and versions, which are marked and never removed |
| L-3 | A refresh writes every field the source feeds, checkboxes and empty values included, so that a value removed at the source is cleared in KYP |
| L-4 | `Has_No_Ancestor__c` is on only when the source gives no ancestor. `Is_Dependency_List_Complete__c` is on only after every declared dependency of the version is saved |
| L-5 | One row for each org and package; where the source lists several, the installed one. `Is_Current__c` is on only when the source says installed. An installation held in KYP that a complete new export no longer lists as installed is switched off. Packages KYP does not hold are skipped |
| L-6 | Take the licences of the org and package, matched on `sfLma__Subscriber_Org_ID__c` and `sfLma__Package__c.sfLma__Package_ID__c`, leaving out uninstalled ones. If they name exactly one account, it is the customer. With no account, or different ones, `Customer__c` is empty |

Test data may be invented, with any distinct 15-character values as IDs (D12, A12).

### How Q1 to Q4 are answered

| Question | Answered from |
|---|---|
| Q1: number of packages, latest promoted and beta version of each | Counted `Package__c` records; for each, the latest `Package_Version__c` with `Is_Promoted__c` on and off, shown with `Name` and `Source_Created_Date__c` |
| Q2: active customers on each version of a package | Current `Package_Installation__c` records of the package's versions, in production orgs (`Org_Type__c`), counting distinct `Customer__c` for each version |
| Q3: customers and orgs running a version | Current installations of the version, each with `Customer_Name__c` (or "Customer unknown"), and the org's `Org_Name__c`, `Source_Id__c`, `Org_Type__c` and `Org_Status__c` |
| Q4: ancestor and dependencies of a version | `Ancestor_Version__c` or `Has_No_Ancestor__c`; the version's dependency records, naming the needed own version and its package, or the external identifiers; `Is_Dependency_List_Complete__c` |

### Requirement coverage

| Requirements | Held in |
|---|---|
| FR-01, FR-05 | `Package__c`; version counts from `Package_Version__c` |
| FR-02, FR-06, FR-08, FR-09, FR-12 | `Package_Version__c` with its `Package__c` |
| FR-03, FR-06, FR-07, FR-09 (active customers) | Installations, `Org_Type__c`, `Customer__c`; beta versions not shown from `Is_Promoted__c` |
| FR-07, FR-10 | `Customer_Name__c`, subscriber org fields, installed version |
| FR-04, FR-16 | Links between KYP records; no field of their own |
| FR-11, FR-13 | `Package_Version_Dependency__c` |
| FR-14, FR-15 | `Ancestor_Version__c`, `Has_No_Ancestor__c` |
| FR-17, FR-18 | Empty `Customer__c`; `Is_Current__c` and one installation for each org and package |
| FR-19 | `Is_Deleted__c`; a deleted version keeps its record, installations and dependencies |
| FR-20, NFR-04 | Optional fields left empty when unknown; the two ancestry and dependency checkboxes |
| NFR-03 | Nothing derived is stored |

The six requirements TDD 0001 sets for this model are met by: (1) `Source_Created_Date__c`; (2) `Is_Deleted__c` and `Package_Type__c`; (3) `Has_No_Ancestor__c` and `Is_Dependency_List_Complete__c`; (4) `Required_Package_Version__c`, `Is_External__c`, `Required_Subscriber_Version_Id__c` and the optional name and number; (5) `Package_Installation__c.Customer__c`; (6) the key of an installation.

### Volume and queries

The assumed volume is that of TDD 0001 (AS-1): up to 50 packages, 500 versions, 2,000 dependencies and 2,000 installations, so at most 2,000 orgs and 2,000 customers. No owner or parent reaches 10,000 records (P-33). Selectors filter on external IDs and lookups, which are indexed (P-30). Filters on checkboxes and picklists are not selective, within the departure TDD 0001 already states.

### Departures from principles and from TDD 0001

| From | Difference | Reason |
|---|---|---|
| P-15; TDD 0001, custom objects table | The `Source_Id__c` of an installation is composed from org and package IDs, not the ID of the `PackageSubscriber` record. The dependency key is composed too, as TDD 0001 states | An upgraded org must stay one record, and licences must match it (ADR 0020) |
| TDD 0001, data sources | `SubscriberPackage` is also a source | It holds the name of an external package (FR-13) |

## Consequences

- Positive: Q1 to Q4 are answered from six objects, with no derived data to keep in step.
- Positive: unknown ancestry and dependencies show as unknown unless the load states otherwise.
- Positive: an upgraded org cannot be counted twice.
- Negative: the load carries rules (L-1 to L-6) that standard tools do not apply, and KYP cannot check that they were followed.
- Negative: a missing installation, customer link or branch looks the same as one that does not exist; only ancestry and dependencies have an "unknown" of their own.
- Negative: no history of installations or licences is kept.
- Negative: sorting by version number would need the text in `Name` to be taken apart.
- Negative: the model rests on source fields that nobody has read in a real org.

## Assumptions and open questions

Assumptions. None was checked in an org.

| ID | Assumption |
|---|---|
| AS-1 | Package and version fields are those of Salesforce's packaging library [S1] to [S5]; `IsDeprecated` marks deletion for packages as for versions [S3] [S6]. `AncestorId` matches `Subscriber_Version_Id__c` [S4]; if it holds the version record ID, the load matches it on `Source_Id__c` |
| AS-2 | `PackageSubscriber` fields are as in a community app [S6] and a search summary [S10]: `OrgType` is `Production` or `Sandbox`, and `InstalledStatus` `i` means installed. Its other values, and whether an uninstalled record remains, are not known |
| AS-3 | The LMA field names are those of the community app [S7] and a search summary [S11]. An uninstall is marked on the licence status [S9]. `MetadataPackageVersionId` is the subscriber package version ID, and `MetadataPackageId` equals `sfLma__Package_ID__c` |
| AS-4 | An org has at most one version of a package installed, and the dependencies of a version do not change after it is created |
| AS-5 | Package names fit in a record name, said to hold 80 characters (community posts, search summary), and the other text values in the lengths above |
| AS-6 | A custom text field can be a unique, case-sensitive external ID, two on one object (a search summary gives a limit of 25 [S12]). A field of length 15 refuses a longer value, or cuts it if the loading tool is set to |
| AS-7 | Standard tools upsert on an external ID, as Apex does [S8], set a lookup through the external ID of the record it points to, and may leave a field unchanged on an empty value unless told otherwise (L-3) |
| AS-8 | A required lookup and a required restricted picklist are possible. If the picklist cannot be required, a validation rule requires `Package_Type__c`. The assumptions of ADR 0016 and ADR 0017 also apply |

Questions answered by the Product Owner. None is open.

| ID | Question | Answer |
|---|---|---|
| Q-1 | Is the version tag an acceptable source of the commit (TDD 0001, Q-3 and RK-1)? | Yes; empty when the tag holds none |
| Q-2 | Who is the customer when the licences of an org for a package name different accounts? | Unknown (L-6) |
| Q-3 | Is a dependency on a partner's own package that KYP does not load, such as a first-generation one, marked as external? | Yes. An own version that should be loaded and is not stays "not known" (ADR 0018) |
| Q-4 | Is it right that an org with no type is not counted and makes counts incomplete? | Yes |
| Q-5 | What volumes must be supported (A21)? | Those of TDD 0001 |
| Q-6 | OQ-1 to OQ-4: deleted versions in counts, tree and diagram, and unknown customers as active | The model holds the data for either answer. The product decisions D13 and D18 are applied in the rules above and in TDD 0001 |
| Q-7 | OQ-5: order of versions with equal or missing dates | Not a possible scenario (D16). No number fields are needed to order versions |

## Left to development

- Labels, final wording of descriptions, auto number formats, child relationship names, page layouts and list views.
- Formulas and messages of the validation rules.
- Permission set contents and the sharing settings metadata.
- Load files, tool and settings, how IDs, keys and customer matching are prepared, and test data.
- Queries, and how an incomplete count is represented.

## Sources

Checked on 2026-12-01. S1 to S9 were fetched. S1 to S5 are source code of Salesforce's packaging library, not platform references; S6 and S7 belong to a community app in a personal account.

[S1] [Packaging library: object types](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/interfaces/packagingSObjects.ts) · [S2] [Packaging library: PackageType](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/interfaces/packagingInterfacesAndType.ts) · [S3] [Packaging library: version list](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/package/packageVersionList.ts) · [S4] [Packaging library: ancestry](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/package/packageAncestry.ts) · [S5] [Packaging library: package](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/package/package.ts) · [S6] [Package Visualizer: Package2Interface](https://raw.githubusercontent.com/ronitnuguru/Package-Visualizer/main/force-app/main/default/classes/Package2Interface.cls) · [S7] [Package Visualizer: PackageVisualizerCtrl](https://raw.githubusercontent.com/ronitnuguru/Package-Visualizer/main/force-app/main/default/classes/PackageVisualizerCtrl.cls) · [S8] Trailhead: [Improve data operations with Apex DML](https://trailhead.salesforce.com/content/learn/modules/apex_database/apex_database_dml) · [S9] Trailhead: [Manage your licenses](https://trailhead.salesforce.com/content/learn/modules/appexchange_licensing/appexchange_licensing_manage)

Search result summaries only (the pages were not read): [S10] [Object reference: PackageSubscriber](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_packagesubscriber.htm) · [S11] [Manage Licenses guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_lma_guide.pdf) · [S12] [Help: external ID field limit](https://help.salesforce.com/apex/HTViewSolution?id=000005081)
