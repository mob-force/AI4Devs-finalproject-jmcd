# TDD 0001: Architecture and components of the KYP MVP

- **Status:** Proposed
- **Date:** 2026-12-01
- **Ticket:** KYP-17

## Context

This design fixes the main building blocks of Know Your Package (KYP) inside Salesforce and how data gets from its sources to the screen. The data model and the API specification build on it.

It serves FR-01 to FR-20 and NFR-01 to NFR-09 of the [PRD](../../product/prd.md), for the goal and reference questions of the [product idea](../../product/idea.md). The user stories of KYP-10 (US-01 to US-05, common criteria C-1 to C-11) and the product decisions D13 to D18 that answer their open questions OQ-1 to OQ-6 are an **unmerged draft** (draft pull request #17), cited here by ID. They are applied to this design as the Product Owner answered them on 2026-12-02, and the stories are revisited once this design is confirmed (D17). Where the PRD of this branch still says otherwise (FR-19, FR-17, A17, A21), that draft and this design follow the answers.

Constraints that shape it:

- Used inside Salesforce (D7), installed in the partner's org as a 2GP package ([ADR 0015](../../adr/0015-kyp-distributed-as-2gp-package.md)), and only shows information, about 2GP managed packages (D5).
- Data is loaded by hand. Synchronisation (FR-29) is outside the MVP (D12).
- The data described is that of one org, the partner's Dev Hub with the License Management App (LMA) in it (D4).
- App data goes only in custom objects (P-12), Apex is layered (P-01 to P-07, [ADR 0007](../../adr/0007-apex-layering.md)) and only current requirements are built for (P-17).

## Options

- **Standard platform only (objects, record pages, reports, dashboards):** the least code (P-18). Rejected: as far as we know it draws no dependency diagram or version tree (FR-11, FR-14, not verified) and cannot apply FR-17 to FR-20 consistently.
- **Lightning web components reading records through the platform's data services, with no Apex:** fewer layers. Rejected: the rules for latest versions, distinct active customers, unknown orgs and completeness (FR-02, FR-03, FR-17, NFR-04) work across many records and would live in browser code, outside the layers of P-01 to P-07. Cached results also work against NFR-03. The limits of those services were not checked.
- **Lightning web components over layered, read-only Apex over KYP's own custom objects:** chosen. It meets the requirements without depending on any source (D12).
- **The same, reading the sources when a view opens:** rejected ([ADR 0013](../../adr/0013-views-read-kyp-objects-loaded-by-hand.md)).
- **A web application outside Salesforce:** rejected: contradicts D7 and NFR-09.

## Decision

KYP is a Salesforce-native, view-only application. Decisions explained elsewhere:

| Decision | Record |
|---|---|
| Lightning web components, record pages, base components, no third-party library | [ADR 0012](../../adr/0012-ui-lightning-web-components.md) |
| Views read only KYP custom objects, loaded and refreshed by hand | [ADR 0013](../../adr/0013-views-read-kyp-objects-loaded-by-hand.md) |
| All-or-nothing access through permission sets | [ADR 0014](../../adr/0014-access-through-permission-sets.md) |
| Apex layers (still `Proposed`) | [ADR 0007](../../adr/0007-apex-layering.md) |
| KYP is a 2GP package installed in the partner's org | [ADR 0015](../../adr/0015-kyp-distributed-as-2gp-package.md) |

### Components and data flows

Arrows show where data goes, except the one from the permission sets, which shows who gets access. A dotted arrow is a manual step outside KYP or, for the synchronisation, a later phase.

```mermaid
flowchart LR
    subgraph org["Partner's Dev Hub org, with the LMA (D4)"]
        tooling["Package, version and<br/>dependency records<br/>(Tooling API)"]
        subs["PackageSubscriber"]
        lma["LMA licences<br/>and Account"]
    end

    loader(["Person loading data"])
    tools["Standard data<br/>loading tools"]

    subgraph kyp["Know Your Package (2GP package installed in the partner's org)"]
        db[("KYP custom objects")]
        sel["Selectors"]
        svc["Services and<br/>Domain classes"]
        ctl["Controllers"]
        ui["Lightning app and<br/>web components"]
        perm["Permission sets"]
    end

    user(["Package Owner and<br/>other granted users"])

    tooling -. "obtained by hand" .-> loader
    subs -. "obtained by hand" .-> loader
    lma -. "obtained by hand" .-> loader
    loader --> tools
    tools -- "upsert on Source_Id__c" --> db
    db --> sel --> svc --> ctl --> ui --> user
    perm -- "grants access" --> user
    org -. "later synchronisation, FR-29: not designed" .-> db
```

### Layers

Arrows are calls. Each component that needs data calls one controller, which calls one Service (P-02, P-03). The tables below say which Domain classes and Selectors each Service calls. Class names follow P-23 and component names P-25.

```mermaid
flowchart TB
    subgraph ui["UI: Lightning web components"]
        ov["packageOverview<br/>activeCustomerChart"]
        pk["packageSummary"]
        vl["versionList"]
        vs["versionSummary"]
        dd["versionDependencyDiagram"]
        vt["versionTree"]
        msg["dataStatusMessage<br/>(used by all)"]
    end

    ov --> c1["OverviewController"] --> s1["OverviewService"]
    pk --> c2["PackageController"] --> s2["PackageSummaryService"]
    vl --> c3["VersionListController"] --> s3["VersionListService"]
    vs --> c4["VersionController"] --> s4["VersionSummaryService"]
    dd --> c5["DependencyController"] --> s5["VersionDependencyService"]
    vt --> c6["VersionTreeController"] --> s6["VersionTreeService"]

    s1 & s2 & s3 & s4 & s5 & s6 --> dom["Domain classes<br/>rules, no queries"]
    s1 & s2 & s3 & s4 & s5 & s6 --> sel["Selectors<br/>the only SOQL"]
    sel --> db[("KYP custom objects")]
```

### UI components

Every view serves NFR-01, NFR-03 and NFR-05. The package page and the version page are record pages.

| Component and place | Responsibility | Requirements | Talks to |
|---|---|---|---|
| **Know Your Package** Lightning app | Holds the Overview tab, the Versions tab and the two record pages, which offer no action that changes data | FR-04, NFR-02, NFR-07 | The components below |
| `packageOverview`, Overview tab | Number and list of packages, latest versions, one chart per package | FR-01, FR-02, FR-04, FR-17 | `OverviewController`, `activeCustomerChart`, package and version pages |
| `activeCustomerChart`, in the overview | Active customers per version with numbers, total, unknown orgs, beta versions not shown | FR-03, FR-04, FR-17, NFR-06 | Gets data from `packageOverview`; opens version pages |
| `packageSummary`, package page | Package details, its versions and its customers | FR-05 to FR-07, FR-17, FR-19, NFR-06 | `PackageController`, version pages |
| `versionList`, Versions tab | Versions of all packages, narrowed by package | FR-08, FR-19 | `VersionListController`, version pages |
| `versionSummary`, version page | Version details, immediate ancestor, list of customers and orgs, way to the tree | FR-09, FR-10, FR-15, FR-17, FR-19, NFR-06 | `VersionController`, package page (tree) |
| `versionDependencyDiagram`, package and version pages | A version and its declared dependencies, external ones marked | FR-11 to FR-13, NFR-06 | `DependencyController` |
| `versionTree`, package page | Ancestry tree with an optional highlighted version | FR-14 to FR-16, NFR-06 | `VersionTreeController`, version pages |
| `dataStatusMessage`, all views | Says that there is none, that something is not available or that it is incomplete | FR-01, FR-20, NFR-04 | Used by the components above |

### Controllers and Services

A controller only translates input and output and calls its Service (P-02). Its requirements are those of the Service. All serve NFR-07, NFR-08 and FR-18 to FR-20.

| Controller and Service | Use case | Requirements | Service calls |
|---|---|---|---|
| `OverviewController`, `OverviewService` | Packages, latest versions, active customers | FR-01 to FR-04, FR-17 | `PackagesSelector`, `PackageVersionsSelector`, `PackageInstallationsSelector`; `Packages`, `PackageVersions`, `PackageInstallations` |
| `PackageController`, `PackageSummaryService` | One package with versions and customers | FR-05 to FR-07, FR-17 | Same as the overview |
| `VersionListController`, `VersionListService` | List of versions | FR-08 | `PackagesSelector`, `PackageVersionsSelector`; `Packages`, `PackageVersions` |
| `VersionController`, `VersionSummaryService` | One version with ancestor, orgs and customers | FR-09, FR-10, FR-15, FR-17 | `PackageVersionsSelector`, `PackageInstallationsSelector`; `PackageVersions`, `PackageInstallations` |
| `DependencyController`, `VersionDependencyService` | Dependencies of a version, or of the version FR-12 chooses for a package | FR-11 to FR-13 | `PackageVersionsSelector`, `PackageVersionDependenciesSelector`; `PackageVersions`, `PackageVersionDependencies` |
| `VersionTreeController`, `VersionTreeService` | Ancestry tree of a package | FR-14 to FR-16 | `PackageVersionsSelector`; `PackageVersions` |

### Domain classes and Selectors

Services call them (P-01). Domain classes work on the records given to them and run no query (P-05). Selectors only read the KYP objects (P-07).

| Component | Responsibility | Requirements | Talks to |
|---|---|---|---|
| `Packages` | Which packages count: 2GP managed. A deleted package is processed like any other and flagged as deleted (D13) | FR-01, FR-19 | Nothing |
| `PackageVersions` | Latest of each kind and order, both by creation date, which is unique per package (D16); counts; ancestry. A deleted version stays in all of them, flagged as deleted (D13) | FR-02, FR-05, FR-06, FR-12, FR-14, FR-15, FR-19 | Nothing |
| `PackageInstallations` | Current, production or sandbox, known customer; distinct active customers per version and package; unknown production orgs. A customer that is unknown is shown as active, and its org adds to no customer count (D18) | FR-03, FR-06, FR-07, FR-09, FR-10, FR-17, FR-18 | Nothing |
| `PackageVersionDependencies` | Declared dependencies only; own or external. A dependency on a deleted version stays, flagged as deleted (D13) | FR-11, FR-13 | Nothing |
| `PackagesSelector` | Reads packages | FR-01, FR-05, FR-08, FR-20, NFR-08 | `Package__c` |
| `PackageVersionsSelector` | Reads versions with their package and ancestor | FR-02, FR-03, FR-05, FR-06, FR-08, FR-09, FR-11, FR-12, FR-14, FR-15, FR-20, NFR-08 | `Package_Version__c` |
| `PackageVersionDependenciesSelector` | Reads dependencies with the version needed | FR-11 to FR-13, FR-20, NFR-08 | `Package_Version_Dependency__c` |
| `PackageInstallationsSelector` | Reads installations with version, subscriber org and customer | FR-03, FR-06, FR-07, FR-09, FR-10, FR-17, FR-18, FR-20, NFR-08 | `Package_Installation__c`, `Subscriber_Org__c`, `Customer__c` |

### Other components

| Component | Responsibility | Requirements | Talks to |
|---|---|---|---|
| Permission sets `KYP_Viewer`, `KYP_Data_Loader` | The only grant of access ([ADR 0014](../../adr/0014-access-through-permission-sets.md), P-41) | NFR-08 | App, Apex classes, objects |
| Standard data loading tools (not built by KYP) | Fill and refresh the objects by hand (P-18, D12) | NFR-03 (the data views match) | Custom objects |

### Custom objects

```mermaid
erDiagram
    Package__c ||--o{ Package_Version__c : "has"
    Package_Version__c |o--o{ Package_Version__c : "is ancestor of"
    Package_Version__c ||--o{ Package_Version_Dependency__c : "declares"
    Package_Version__c |o--o{ Package_Version_Dependency__c : "is needed by"
    Package_Version__c ||--o{ Package_Installation__c : "is installed as"
    Subscriber_Org__c ||--o{ Package_Installation__c : "has"
    Customer__c |o--o{ Package_Installation__c : "is linked to"
```

The data loading tools fill these objects.

| Object | Holds | Source, and what `Source_Id__c` identifies (P-15) | Requirements | Read by |
|---|---|---|---|---|
| `Package__c` | A package | `Package2` record | FR-01, FR-05 | `PackagesSelector` |
| `Package_Version__c` | A version and its ancestor | `Package2Version` record | FR-02, FR-06, FR-08, FR-09, FR-14, FR-15, FR-19 | `PackageVersionsSelector` |
| `Package_Version_Dependency__c` | One declared dependency | Entry of a version's dependencies; composed from the identifiers of both versions | FR-11 to FR-13 | `PackageVersionDependenciesSelector` |
| `Subscriber_Org__c` | A subscriber org | Org ID | FR-07, FR-10, FR-17 | `PackageInstallationsSelector` |
| `Package_Installation__c` | A package installed in an org, the version it runs and its customer | `PackageSubscriber` record | FR-03, FR-06, FR-07, FR-09, FR-10, FR-17, FR-18 | `PackageInstallationsSelector` |
| `Customer__c` | A customer. Not `Account`, which may not hold app data (P-12) | `Account` linked to the licence (A14) | FR-03, FR-07, FR-10, FR-17 | `PackageInstallationsSelector` |

The next task designs the fields and relationship types (P-13, P-19 to P-22). Its model must:

1. keep the source's creation date in its own field, as the system date is that of the load (A13). It is when the version was created and is unique for each package (D16), so the model should refuse a second version with the same date;
2. mark deleted packages and versions instead of removing them (D13, FR-19), and hold the package type (FR-01). A version with a current installation cannot be deleted (D13): no KYP code checks loaded data (ADR 0013), so the model should refuse that load or the views report it as data that cannot be placed;
3. tell "has no ancestor" and "declares no dependency" apart from "not known" (FR-20, US-04 AC-4.4, US-05 AC-5.5);
4. tell a dependency on an own package from an external one, keeping whatever identifies the external one, with name and number optional (FR-13);
   - keep the commit of a version optional: it stays empty in the MVP (Q-3);
5. put the customer on the installation, as it depends on org and package; empty means unknown (A14, FR-17);
6. let a reload replace the earlier state of an installation, so that an upgraded org is not counted twice (FR-18).

### Data sources and how they are reached

**The MVP reaches none of them: a person loads the data (D12).** The third column is how a later synchronisation would reach each one from Apex inside Salesforce. It informs A10 and decides nothing.

| Source | Gives | Reached from inside Salesforce | Fills |
|---|---|---|---|
| `Package2` (Dev Hub) | Name, namespace, description, type, deleted | Tooling API [S1] [S5]: an Apex callout to the own org through named and external credentials (P-39) | `Package__c` |
| `Package2Version` (Dev Hub) | Number, name, promoted, creation date, branch, tag, ancestor, deleted [S2] | Same | `Package_Version__c` |
| `SubscriberPackageVersion`, field `Dependencies` | Declared dependencies of one version by its ID, with an installation key if it is key-protected [S3] [S4] | Same | `Package_Version_Dependency__c` |
| `PackageSubscriber` (standard object) | One record per installation: version, org name, ID, type, status, installed status [S5] [S11] | Apex SOQL [S5] | `Subscriber_Org__c`, `Package_Installation__c` |
| LMA objects `sfLma__License__c`, `sfLma__Package__c`, `sfLma__Package_Version__c` | Licence of an org for a package, and its account [S6] [S12] | Apex SOQL in the org where the LMA is installed [S6] [S8] | Customer of `Package_Installation__c` |
| `Account` (standard object) | Customer name | Apex SOQL through the licence's account lookup [S6] | `Customer__c` |

The MVP reads no standard object. A synchronisation would read these (P-12): `Package2`, `Package2Version`, `SubscriberPackageVersion`, `PackageSubscriber` and `Account`. Package records are taken to be unavailable to Apex SOQL, hence the callout (not verified). Sessions of Lightning components cannot call the API [S10], so a credential is needed; a community app also uses a session ID from a Visualforce page [S5], which P-39 rules out.

### Assumption A10: raised as a risk

**A10 is not confirmed.** The sources above suggest that most of the data can be obtained: a community app running inside Salesforce reads package records, dependencies, subscribers and licences [S5] [S6]. But nothing was tried in an org, the app is not a Salesforce statement, and Salesforce reference pages could only be seen as search summaries. It does not block the MVP (D12). To settle before FR-29:

| ID | Risk | Affects |
|---|---|---|
| RK-1 | No commit field was found among the version fields that the CLI library and the community app read, only branch and tag [S2] [S5] [S9]. The commit may exist only if the partner records it in the tag. **For the MVP the commit stays empty (Q-3)**; how it is filled is decided in a later phase | FR-09 |
| RK-2 | Package data needs an OAuth client and credentials set up by an administrator; a packaged app may lose part of that setup on installation [S7], and KYP is now a packaged app ([ADR 0015](../../adr/0015-kyp-distributed-as-2gp-package.md)) | FR-01, FR-02, FR-09, FR-14 |
| RK-3 | The customer is known only if the partner linked the licence to an account, which comes from converting its lead [S12]. Sandbox orgs may well have no link (R-02) | FR-03, FR-07, FR-10, FR-17 |
| RK-4 | Dependencies take one query per version, so volume needs asynchronous work (P-32). Protected versions need their keys, which KYP would have to keep as secrets (P-39). An external package's name and number may not be obtainable | FR-11 to FR-13 |
| RK-5 | Subscriber and licence data exist only in the org that holds them. KYP is installed in the partner's org (Q-2), so a synchronisation works if that org is the one that holds the data (D4) and needs an integration across orgs if not (FR-25). The permissions needed were not checked (A23) | FR-07, FR-10, NFR-09 |
| RK-6 | Not known: whether an upgrade updates the same `PackageSubscriber` record, its values other than installed, and how reliably it matches a licence (the community app uses the 15-character org ID [S7]) | FR-18, P-15 |

### How a view is served

- **Freshness:** components call controllers imperatively each time a view is shown, also when Lightning reuses the component; methods are not cacheable (NFR-03, [ADR 0013](../../adr/0013-views-read-kyp-objects-loaded-by-hand.md)).
- **View only:** no DML, callout, trigger, asynchronous job, unit of work or API client in the MVP (NFR-07, NFR-09, P-17). Every operation is safe to repeat and its errors show no internal detail (P-16). Inputs and outputs are left to the API specification.
- **Availability (FR-20):** three data groups are queried separately, so that one failing does not hide the others: packages and versions; installations with orgs and customers; dependencies. A Service reports each as shown (possibly none), not available (the query was refused or failed) or incomplete. A missing value stays empty and is shown as not available, never as zero. "Customer unknown" is said only of data that was read (FR-17). Data that cannot be placed, such as an ancestry cycle, is reported and not dropped (NFR-04).
- **Volume (answered, Q-1):** a dozen packages with at most 20 versions each, 100 customers and 300 subscriber orgs. That is about 240 versions and, if every org ran every package, 3,600 installations. The number of dependencies was not given, and 2,000 is assumed. Each query has a fixed bound with room above that (packages 50, versions 500, dependencies 2,000, installations 4,000) and detects further rows, which makes the group incomplete (NFR-04). One request reads a few thousand rows at most, with no query in a loop (P-28, P-29), and no object nears 10,000 records (P-33).
- **Deleted records (D13):** no view or rule leaves a deleted package, version or dependency out. Each shows it highlighted as deleted, in lists, counts, charts, the tree, diagrams and "latest". Its page leads to the tree.
- **Transactions (P-34):** each request only reads, so a failure leaves nothing behind. A load is outside KYP: one that stops leaves what it saved, and running it again is safe (P-15).
- **Security:** `with sharing` and user mode (P-37, P-38), static SOQL (P-40), no secrets (P-39), no `global` (P-44), no external resources (NFR-09), texts in custom labels (P-26), API version 67.0 or later (P-43).
- **Tests:** singletons and mocks as in P-46, P-49 and P-50.

### Departures from principles

| Principle | Departure | Reason |
|---|---|---|
| P-30 | The overview and version list read every version, and the overview every current installation; other filters may match most rows | FR-01 to FR-03 and FR-08 need all of them, and the assumed volume is small and bounded |
| P-31 | Lists are returned whole, without paging, up to the bound | No volume requires paging yet (P-17, A21). Revisit with real volumes |
| P-16 | Only errors and repeat safety are stated here, not inputs and outputs | The API contract is out of scope of KYP-17; the API specification task states them |

## Consequences

- Positive: the MVP works with no source, credential or external service, and customer data stays in the org.
- Positive: each rule has one home, so a change to the rules of OQ-1 to OQ-5 changes Domain classes and not every view.
- Positive: a later synchronisation fills the same objects without changing the views.
- Negative: a view is only as current and complete as what was loaded, and KYP cannot tell.
- Negative: many classes for a small application, including Services that do little more than read.
- Negative: beyond the assumed volume, views report themselves incomplete until paging or stored counts are designed.
- Negative: one field the user cannot read makes its whole data group unavailable.
- Negative: the objects are modelled on sources that nobody has read in a real org.

## Assumptions and open questions

Assumptions of this design:

- **AS-1:** the volume of Q-1 is enough for the MVP, and about 2,000 dependencies is enough.
- **AS-2:** KYP is used in desktop Lightning Experience. It is packaged and installed in the partner's org (Q-2). Which of the partner's orgs holds it, and the namespace, are not decided, and nothing here depends on them.
- **AS-3:** platform behaviour not verified: package records cannot be queried with Apex SOQL; a user-mode query without object or field access fails (only seen in a search summary [S13]); no base component draws charts; a record page can carry only custom components; standard tools upsert custom objects on an external ID.
- **AS-4:** the draft user stories and decisions D13 to D18, and [ADR 0007](../../adr/0007-apex-layering.md) (still `Proposed`), stay as read.

Questions answered by the Product Owner on 2026-12-02. None is open.

| ID | Question | Answer | Applied in |
|---|---|---|---|
| Q-1 | What volumes must be supported (A21)? | A dozen packages with at most 20 versions each, 100 customers and 300 orgs | How a view is served (volume), AS-1 |
| Q-2 | Which org does KYP run in, and how is it installed (D7)? | In customer orgs (the partners' orgs), installed as a 2GP package | [ADR 0015](../../adr/0015-kyp-distributed-as-2gp-package.md), AS-2, RK-2, RK-5 |
| Q-3 | FR-09 asks for the commit. Is the tag an acceptable source, or may the commit stay empty (RK-1)? | It may stay empty in the MVP. How it is filled is decided in a later phase | RK-1, data model requirement 4 |
| Q-4 | Is access to all KYP data or none enough (ADR 0014)? | Yes, for the MVP | [ADR 0014](../../adr/0014-access-through-permission-sets.md) stays as written |
| Q-5 | Is an indented tree readable enough for long ancestry chains (ADR 0012)? | Yes, for now. If development or testing shows it is not, another option is considered | [ADR 0012](../../adr/0012-ui-lightning-web-components.md) stays as written |
| Q-6 | OQ-1 to OQ-5 of the user stories are still open and decide rules in the Domain classes | Answered in the user stories as D13 (deleting is logical and a deleted record is processed like any other), D16 (creation date) and D18 (unknown customer is active) | Domain classes, data model requirements 1 and 2 |

The PRD of this branch still holds the earlier wording of FR-17, FR-19, A17 and A21. The decisions are recorded in the PRD by the KYP-10 branch, and the volume, installation and commit answers (Q-1 to Q-3) are still to be recorded in the product documentation.

## Left to development

- Fields, relationship types and validation (data model task), and the input and output of each operation (API specification task).
- Layout, navigation details, how the tree highlight is passed between pages and the look of the chart and diagram.
- Apex method signatures, query bounds above the stated minimum and how availability is represented.
- Load file formats, tool choice, test data, permission set contents and deployment steps.

## Sources

Checked on 2026-12-01. S1 to S9 were fetched. Apart from S8, they are source code or help texts of tools, not platform references, and S5 to S7 belong to a community app in a personal account.

[S1] [Packaging library: Package2](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/package/package.ts) · [S2] [Packaging library: version list](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/package/packageVersionList.ts) · [S3] [Packaging library: SubscriberPackageVersion](https://raw.githubusercontent.com/forcedotcom/packaging/main/src/package/subscriberPackageVersion.ts) · [S4] [CLI help: version dependencies](https://raw.githubusercontent.com/salesforcecli/plugin-packaging/main/messages/package_version_displaydependencies.md) · [S5] [Package Visualizer: Package2Interface](https://raw.githubusercontent.com/ronitnuguru/Package-Visualizer/main/force-app/main/default/classes/Package2Interface.cls) · [S6] [Package Visualizer: PackageVisualizerCtrl](https://raw.githubusercontent.com/ronitnuguru/Package-Visualizer/main/force-app/main/default/classes/PackageVisualizerCtrl.cls) · [S7] [Package Visualizer: README](https://raw.githubusercontent.com/ronitnuguru/Package-Visualizer/main/README.md) · [S8] [Trailhead: Manage your licenses](https://trailhead.salesforce.com/content/learn/modules/appexchange_licensing/appexchange_licensing_manage) · [S9] [CLI help: version create](https://raw.githubusercontent.com/salesforcecli/plugin-packaging/main/messages/package_version_create.md)

Search result summaries only (the site refused direct reading): [S10] [Call APIs from Apex](https://developer.salesforce.com/docs/platform/lwc/guide/data-api-calls-apex.html) · [S11] [Object reference: PackageSubscriber](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-packagesubscriber.html) · [S12] [License object fields](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/lma-license-details.html) · [S13] [Set an access mode](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_classes_enforce_usermode.htm)
