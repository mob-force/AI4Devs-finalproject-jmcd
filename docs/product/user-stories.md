# Know Your Package (KYP): user stories for the MVP

- **Ticket:** KYP-10 (Epic KYP-7, Product Documentation)
- **Based on:** [the PRD](prd.md), which holds the requirements (**FR** and **NFR**), and [the product idea](idea.md), which holds the terms, the reference questions (**Q1** to **Q4**) and the acceptance test.
- **Status:** proposal. The priority order and the open questions were answered on 2026-12-02 by the human Product Owner, Jesús Manuel Cantero, and the answers are applied below (see [Questions and answers](#questions-and-answers)). The stories are revisited once the technical design is confirmed **[D17]**.
- **Markers:** **[D…]** is a product decision and **[A…]** an assumption, both defined in the [idea](idea.md) or the [PRD](prd.md#assumptions). The assumptions listed there are validated by the criteria of the human Product Owner **[D11]**, not tested.

## Stories at a glance

| Priority | Story | Feature | Reference questions | Depends on |
|---|---|---|---|---|
| 1 | [US-01: Overview of all packages](#us-01-overview-of-all-packages) | F1 | Q1, Q2 | No other story |
| 2 | [US-02: Package page](#us-02-package-page) | F2 | Q2 | US-01 |
| 3 | [US-03: Versions and who runs them](#us-03-versions-and-who-runs-them) | F3 | Q3 | US-01, US-02 |
| 4 | [US-04: Version dependencies](#us-04-version-dependencies) | F4 | Q4 (dependencies) | US-03 |
| 5 | [US-05: Version hierarchy](#us-05-version-hierarchy) | F5 | Q4 (ancestor) | US-03. US-04 to test the whole of Q4 |

## Priority and dependencies

Priority is the proposed delivery order. All five stories are needed: each holds Must requirements, and success means answering 4 of the 4 reference questions **[D6]**.

- **US-01 first:** it gives a useful picture on its own, answering Q1 and showing active customers per version.
- **US-02 and US-03 next:** they customize the package and version pages, which the later stories build on. US-03 answers Q3.
- **US-04 and US-05 last:** each answers one half of Q4. Neither needs the other to be built. Only the timed test of the whole of Q4 needs both.
- **Detail pages and links:** US-01 delivers a link to the detail page of every package and version it shows, and the Packages and Versions tabs, with the standard Salesforce page and no customization **[D14]**. Each later story customizes its own page: US-02 the package page and US-03 the version page. US-04 adds the dependencies page and its link on the version page, and US-05 the tree.
- **Timed criteria:** the NFR-01 criteria are measured in the MVP acceptance test **[D6]**, once all five stories are delivered.

Dependencies outside the stories, from the [PRD](prd.md#dependencies-and-risks):

| ID | Dependency | Needed by |
|---|---|---|
| DEP-01 | The data model holds all the information the stories show **[D12]**, including a deleted flag on packages and versions and a creation date of the version that is unique for each package **[D13] [D16]** | All stories |
| DEP-02 | The test data is loaded by hand **[D12] [A12]**, including the [edge-case test data](#edge-case-test-data) | All stories |
| DEP-03 | The user has been given access to the KYP application (NFR-08) | All stories |

The points the PRD lists in [Before the scope is closed](prd.md#before-the-scope-is-closed) are still to be settled, among them the revision of these stories after the technical design **[D17]**.

If the scope has to shrink, the Should requirements are the first candidates to move out, by changing the PRD: FR-08 (AC-3.2 to AC-3.4), FR-16 (AC-5.9), NFR-05 (C-8) and NFR-06 (C-7).

## Common acceptance criteria

These apply to every view of every story, and each story is done only when its views meet them.

| ID | Requirement | Criterion |
|---|---|---|
| C-1 | NFR-02 | Given a user with access, when they use a view, then they see all its information inside Salesforce, with no other tool, application or additional sign-in |
| C-2 | NFR-03 | Given the data held in KYP has changed since a view was last opened, when the user opens it again, then it shows the data held at that moment |
| C-3 | NFR-04 | Given the items that apply to a count, list, chart or diagram, when the view is opened, then all of them are included. When KYP cannot include them all, the view says so |
| C-4 | FR-20 | Given information that cannot be shown, for example for lack of permission or because a value is missing, when the view is opened, then it says what is not available and does not present it as zero, as "none" or as an empty list |
| C-5 | FR-18 | Given an installation that is no longer current, such as an uninstalled package or the earlier version of an upgraded org, when a view is opened, then that installation is neither counted nor listed |
| C-6 | FR-19 | Given a package or version flagged as deleted, when a view is opened, then it is processed like any other: it is in every list, count, tree, diagram and "latest", and it is highlighted as deleted. No record is ever removed, and a version with a current installation is never deleted **[D13]** |
| C-7 | NFR-06 (Should) | Given a view with a chart or diagram, when it is opened, then every element is labelled with text. In every view, promoted or beta, production or sandbox and deleted are never shown by colour alone |
| C-8 | NFR-05 (Should) | Given the acceptance test data, when a view is opened, then it shows its content within 10 seconds **[A21]** |
| C-9 | NFR-07 | Given a user of any view, when they use it, then no KYP feature lets them create, change, flag as deleted or delete package, version, customer or licence information, or start an operation in a subscriber org, and viewing changes none of it **[D5]**. Loading data by hand is not one of these features **[D12]** |
| C-10 | NFR-08 | Given a user to whom the partner has not granted access, when they try to open a view by any route, then they see no KYP information. Access to the KYP application is the first control **[D14]** |
| C-11 | NFR-09 | Given any use of a view, when its information is retrieved and shown, then no customer, org or licence information is sent outside the partner's Salesforce orgs **[A22]** |

## US-01: Overview of all packages

**Priority:** 1. **Depends on:** no other story. **Requirements:** FR-01 to FR-04, FR-17 to FR-20, NFR-01 to NFR-09.

### Context (Why)

As a Package Owner, I want an overview of all my 2GP managed packages with their latest versions and their active customers per version, so that I can see at a glance what we have built and who is running it.

Parent Epic: the MVP implementation Epic, not created yet. This is the first level of the [proposed solution](idea.md#proposed-solution) and addresses the scattered and hard to read information (P1, P2) **[A1] [A2]**.

### Acceptance Criteria / Definition of Done (What)

Packages and latest versions:

- **AC-1.1** (FR-01) Given KYP holds several 2GP managed packages, when the user opens the overview, then it shows how many there are and lists each one by name and namespace.
- **AC-1.2** (FR-01) Given KYP also holds information about a package of another type, when the user opens the overview, then that package is neither counted nor listed.
- **AC-1.3** (FR-01) Given there is no 2GP managed package, when the user opens the overview, then it shows 0 and says that there are none.
- **AC-1.4** (FR-02) Given a package with several promoted and several beta versions, when the user opens the overview, then it shows, for that package, the number and creation date of the most recently created promoted version and of the most recently created beta version **[A13] [D16]**.
- **AC-1.5** (FR-02) Given a patch of an older version was created after a newer version of the same kind, when the user opens the overview, then the patch is shown as the latest of that kind **[A13]**.
- **AC-1.6** (FR-02) Given a package that lacks a promoted version, a beta version or both, when the user opens the overview, then it says that there is no version of each missing kind.
- **AC-1.7** (FR-02, FR-19) Given the most recently created version of a kind is deleted, when the user opens the overview, then it is still the latest of that kind, highlighted as deleted **[D13]**.

Active customers:

- **AC-1.8** (FR-03) Given a package with an active customer, when the user opens the overview, then a chart compares by number of active customers all its promoted versions, including those with no active customer and those that are deleted, and any other version with a current installation, with the number written for each, and the package's total of distinct active customers is shown. A deleted version is included like any other and highlighted as deleted **[D13]**.
- **AC-1.9** (FR-03) Given a package with beta versions that are not in the chart, when the user opens the overview, then it says how many beta versions are not shown.
- **AC-1.10** (FR-03) Given a customer with two production orgs on the same version, when the user opens the overview, then it counts once on that version and once in the package's total of distinct active customers **[A5]**.
- **AC-1.11** (FR-03) Given a customer with production orgs on two versions of a package, when the user opens the overview, then it counts once on each version and once in the package's total, so the total can be lower than the sum of the versions **[A5]**.
- **AC-1.12** (FR-03) Given a customer with the package only in sandbox orgs, when the user opens the overview, then it is not counted as active **[D3]**.
- **AC-1.13** (FR-03) Given a production org with a current installation, linked to a customer, when the user opens the overview, then that customer is counted whatever the org status or licence status, also when the org is the partner's own **[A16]**.
- **AC-1.14** (FR-03) Given a package with no active customer, including one with no version, when the user opens the overview, then it says that there is no active customer.
- **AC-1.15** (FR-17) Given a version installed in a production org with no known customer **[A14]**, when the user opens the overview, then that org adds nothing to the version's count or the package's total, and the number of production orgs with an unknown customer on that version is shown.
- **AC-1.16** (FR-20) Given the customer information of a package cannot be shown, when the user opens the overview, then it says that active customers are not available, and shows neither 0 nor that there is no active customer.

Opening pages:

- **AC-1.17** (FR-04) Given a package shown on the overview, when the user selects it, then its detail page opens, as the standard Salesforce page with no customization **[D14]**.
- **AC-1.18** (FR-04) Given a version shown on the overview, when the user selects it, then its detail page opens, as the standard Salesforce page with no customization **[D14]**.
- **AC-1.19** (FR-04, FR-19) Given a deleted package or version, when the user selects it, then its detail page opens, highlighted as deleted.
- **AC-1.20** (FR-04) Given the KYP application, when the user opens its menu, then it has a tab for the overview, one for packages and one for versions, and the last two list the records, each of which opens its detail page. The tab of the dependencies page is added by US-04 **[D14]**.

Success measure:

- **AC-1.21** (NFR-01) Given the [test conditions and data](idea.md#how-we-will-know-it-is-achieved) of the MVP acceptance test, when the user is asked Q1, then they answer it correctly in under 1 minute **[D6]**.
- **AC-1.22** (NFR-01) Given the same conditions, when the user is asked Q2, then they answer it correctly in under 1 minute, from this view or from the package page (US-02) **[D6]**.

Definition of Done:

- [ ] All [common acceptance criteria](#common-acceptance-criteria) are met
- [ ] Reviewed, tested and documented

### Scope / Details (How)

- **Functional notes:** one view covering all packages, and the links and tabs that open the standard detail pages. Layout and type of chart are left to UX design. What a detail page shows beyond the standard page belongs to US-02 and US-03.
- **Data involved:** package name, namespace and type. Version number, creation date of the version, promoted or beta and deleted state. Current installations with their org, org type (production or sandbox) and customer, where known.
- **Dependencies:** DEP-01 to DEP-03.
- **Out of scope:** customizing the package and version pages (US-02, US-03), links to customers or orgs, which have no detail page in the MVP (FR-26), filling or synchronising data **[D12]**, usage analytics (FR-23) and packages that are not 2GP managed packages (FR-24).

## US-02: Package page

**Priority:** 2. **Depends on:** US-01. **Requirements:** FR-05, FR-06, FR-07, FR-17 to FR-20, NFR-01 to NFR-09.

### Context (Why)

As a Package Owner, I want one page for each package with its details, versions and customers, so that I can decide which versions to keep supporting and which customers should upgrade **[A2]**.

Parent Epic: the MVP implementation Epic, not created yet. This is the second level of the [proposed solution](idea.md#proposed-solution). The page lists both versions and customers **[D9]** and answers in customers as well as orgs (P3) **[A3]**.

### Acceptance Criteria / Definition of Done (What)

- **AC-2.1** (FR-05) Given a package, when the user opens its page from the overview, from the Packages tab or from a link in another detail page, then the same package page opens, customized as in the criteria below.
- **AC-2.2** (FR-05) Given a package, when its page is opened, then it shows the name, namespace, description, number of promoted versions and number of beta versions.
- **AC-2.3** (FR-05, FR-19) Given a package with deleted versions, when its page is opened, then those versions are included in the number of promoted or beta versions like any other **[D13]**.
- **AC-2.4** (FR-05, FR-20) Given a package with no description held, when its page is opened, then it says that the description is not available.
- **AC-2.5** (FR-06) Given a package with versions, when its page is opened, then they are listed most recently created first, each with its number, promoted or beta, creation date and number of active customers **[A5] [A16] [D16]**.
- **AC-2.6** (FR-06) Given a package with no version, when its page is opened, then it says that there are no versions.
- **AC-2.7** (FR-07) Given customers with the package installed in any org, when its page is opened, then each of those customers is listed once, with whether it is active and which versions it runs in production orgs and in sandbox orgs.
- **AC-2.8** (FR-07) Given a customer with the package only in sandbox orgs, when the package page is opened, then it is listed and shown as not active **[D3]**.
- **AC-2.9** (FR-07) Given a customer with production orgs on two versions and a sandbox org on a third, when the package page is opened, then its single entry shows it as active, with the two versions as production and the third as sandbox.
- **AC-2.10** (FR-07) Given no org has a current installation of the package, when its page is opened, then it says that no customer or org has it installed.
- **AC-2.11** (FR-17) Given an org with no known customer **[A14]** has the package installed, when its page is opened, then the org is listed with its org details and "Customer unknown" as its customer, shown as active by default **[D18]**, and is added to no customer count.
- **AC-2.12** (FR-17) Given a version installed in a production org with no known customer, when the package page is opened, then the version list shows, for that version, the number of production orgs with an unknown customer.
- **AC-2.13** (FR-19) Given a deleted version, or a deleted package, when the package page is opened, then the version stays in the version list, or the package page opens, highlighted as deleted and with all its other information as for any other **[D13]**.
- **AC-2.14** (FR-20) Given the customer information of the package cannot be shown, when its page is opened, then it says that it is not available, and shows neither zero active customers nor an empty customer list.
- **AC-2.15** (NFR-01) Given the [test conditions and data](idea.md#how-we-will-know-it-is-achieved) of the MVP acceptance test, when the user is asked Q2, then they answer it correctly in under 1 minute, from this page or from the overview (US-01) **[D6]**.

Definition of Done:

- [ ] All [common acceptance criteria](#common-acceptance-criteria) are met
- [ ] Reviewed, tested and documented

### Scope / Details (How)

- **Functional notes:** the customization of the package detail page, reached from the overview, the Packages tab and links in other detail pages **[D14]**. The lists of versions and customers are left to UX design.
- **Data involved:** package name, namespace, description and deleted state. Versions with number, creation date of the version, promoted or beta and deleted state. Current installations with their org details, org type and customer, where known.
- **Dependencies:** US-01, for the standard page and its links. DEP-01 to DEP-03.
- **Out of scope:** customizing the version page (US-03), the dependencies page (US-04), the version tree (US-05), a view of one customer across packages (FR-26), search and filters by customer or org (FR-28), and any change to packages, licences or orgs (FR-21, FR-22).

## US-03: Versions and who runs them

**Priority:** 3. **Depends on:** US-01, US-02. **Requirements:** FR-06, FR-08, FR-09, FR-10, FR-17 to FR-20, NFR-01 to NFR-09.

### Context (Why)

As a Package Owner, I want to find any version and see its details and the customers and orgs running it, so that I know who is affected when I handle a support case or plan an upgrade **[A2]**.

Parent Epic: the MVP implementation Epic, not created yet. This is the third level of the [proposed solution](idea.md#proposed-solution). Customers and orgs form a single list **[D10]**.

### Acceptance Criteria / Definition of Done (What)

Reaching a version:

- **AC-3.1** (FR-06) Given a version listed on a package page, when the user selects it, then its version page opens. The same page opens from the overview, from the Versions tab and from the tree, customized as in the criteria below.
- **AC-3.2** (FR-08, Should) Given packages with versions, when the user opens the Versions tab, then it lists the versions of all packages, each with its package, number, promoted or beta and creation date, and each opens its version page.
- **AC-3.3** (FR-08, Should) Given the version list, when the user narrows it to one package, then only that package's versions are listed, or the list says that there are none.
- **AC-3.4** (FR-08, FR-19, Should) Given a deleted version, when the version list is opened, then the version is listed like any other, highlighted as deleted **[D13]**.

Version details:

- **AC-3.5** (FR-09) Given a version, when its page is opened, then it shows the package, full version number, version name, promoted or beta, creation date of the version, branch and commit when there is one, and number of active customers **[A5] [A16] [D16]**.
- **AC-3.6** (FR-09) Given a version with no branch or commit, when its page is opened, then the other details are shown and no branch or commit value appears.

Customers and orgs:

- **AC-3.7** (FR-10) Given orgs running a version, when its page is opened, then a single list has one row for each org with the customer, org name, org ID, org type, org status and whether the customer is active on this version.
- **AC-3.8** (FR-10) Given a customer with two production orgs on the version, when its page is opened, then the list has two rows for it, both active, and the customer counts once in the number of active customers **[D10] [A5]**.
- **AC-3.9** (FR-10) Given a customer that runs this version only in sandbox orgs, even if it runs another version in production, when the version page is opened, then its rows show it as not active on this version and it is not counted.
- **AC-3.10** (FR-10) Given a customer that runs the version in a production org and a sandbox org, when its page is opened, then both rows show it as active on this version.
- **AC-3.11** (FR-10) Given no org runs the version, when its page is opened, then it says so.
- **AC-3.12** (FR-17) Given an org with no known customer **[A14]** runs the version, when its page is opened, then its row shows the org details and "Customer unknown", it is added to no customer count, and the number of production orgs with an unknown customer is shown with the number of active customers. The row shows the customer as active by default **[D18]**.
- **AC-3.13** (FR-19) Given a deleted version, when its page is opened by any route, then it opens highlighted as deleted and with all its other information as for any other version **[D13]**.
- **AC-3.14** (FR-20) Given the orgs running a version cannot be shown, when its page is opened, then it says that they are not available, and does not say that no org runs it or show zero active customers.
- **AC-3.15** (FR-20) Given a value of a version or an org is missing, such as the version name or an org status, when the version page is opened, then it says that the value is not available.
- **AC-3.16** (NFR-01) Given the [test conditions and data](idea.md#how-we-will-know-it-is-achieved) of the MVP acceptance test, when the user is asked Q3, then they answer it correctly in under 1 minute **[D6]**.

Definition of Done:

- [ ] All [common acceptance criteria](#common-acceptance-criteria) are met
- [ ] Reviewed, tested and documented

### Scope / Details (How)

- **Functional notes:** the version list, which is the Versions tab, and the customization of the version detail page, reached from the overview, the tabs and links in other detail pages **[D14]**. The list of orgs is left to UX design.
- **Data involved:** package, full version number, version name, promoted or beta, creation date of the version, branch, commit and deleted state. Current installations with org name, org ID, org type, org status and customer, where known.
- **Dependencies:** US-01 and US-02, for the standard page and its links. DEP-01 to DEP-03.
- **Out of scope:** the dependencies page and its link on the version page (US-04), the immediate ancestor and the version tree (US-05), a view of one customer across packages (FR-26), search and filters by customer, org or version number (FR-28), and push upgrades or licence management (FR-21, FR-22).

## US-04: Version dependencies

**Priority:** 4. **Depends on:** US-03. **Requirements:** FR-11, FR-12, FR-13, FR-18 to FR-20, NFR-01 to NFR-09.

### Context (Why)

As a Package Owner, I want to see which package versions a version depends on, so that I know which packages it needs in order to be installed.

Parent Epic: the MVP implementation Epic, not created yet. The dependency view is part of the MVP **[D5]** and, with US-05, answers Q4. It is a page of its own that opens in two ways **[D15]**.

### Acceptance Criteria / Definition of Done (What)

Opening the dependencies page:

- **AC-4.1** (FR-11) Given the KYP application, when the user opens the Dependencies tab, then the page opens with no package chosen, and says that a package has to be chosen.
- **AC-4.2** (FR-12) Given the page opened from the tab, when the user chooses a package with a promoted version, then the page loads the diagram of its latest promoted version and says which version it is, even if a beta version is newer **[A13] [A18]**.
- **AC-4.3** (FR-12) Given a package with beta versions and no promoted version, when the user chooses it, then the page loads the diagram of its latest beta version and says which version it is.
- **AC-4.4** (FR-12) Given a package with no version, when the user chooses it, then the page says that there is no version to show dependencies for.
- **AC-4.5** (FR-11) Given the page of a version, when the user selects the link to the dependencies on it, then the dependencies page opens with that package and that version already filled in and the diagram loaded **[D15]**.
- **AC-4.6** (FR-11) Given the dependencies page, when the user chooses another package or version, then the page loads the diagram of that version.

The diagram:

- **AC-4.7** (FR-11) Given a version with declared dependencies, when its diagram is loaded, then it shows the version and each package version it depends on, each with its package name and version number **[A19]**.
- **AC-4.8** (FR-11) Given version A declares a dependency on version B, B declares one on version C and A does not declare C, when the diagram of A is loaded, then it shows B and not C **[A19]**.
- **AC-4.9** (FR-11) Given a version with no declared dependency, when its diagram is loaded, then the page says that there are no dependencies.
- **AC-4.10** (FR-20) Given the dependencies of a version cannot be shown, when the page is opened, then it says that they are not available, and does not say that there are none.
- **AC-4.11** (FR-13) Given a version that depends on a package that is not one of the partner's own, including when that is its only dependency, when its diagram is loaded, then it shows that dependency, marked as external, with whatever identifies it.
- **AC-4.12** (FR-13, FR-20) Given an external dependency with no package name or version number held, when the diagram is shown, then the dependency appears with what does identify it and says that the rest is not available.
- **AC-4.13** (FR-19) Given a deleted version, or a dependency on a deleted version, when the diagram is loaded, then the deleted version appears in it like any other, highlighted as deleted **[D13]**.
- **AC-4.14** (FR-12, FR-19) Given the most recently created promoted version is deleted, when the user chooses its package, then the page loads that version, highlighted as deleted, as the latest promoted version.

Success measure:

- **AC-4.15** (NFR-01) Given the [test conditions and data](idea.md#how-we-will-know-it-is-achieved) of the MVP acceptance test, when the user is asked Q4, then the packages they name as dependencies of the version are correct **[D6]**. The time limit applies to the whole question and is checked by AC-5.10.

Definition of Done:

- [ ] All [common acceptance criteria](#common-acceptance-criteria) are met
- [ ] Reviewed, tested and documented

### Scope / Details (How)

- **Functional notes:** the dependencies page, with its tab and its link on the version page, which is the only change US-04 makes to that page **[D15]**. Its layout is left to UX design. The information is loaded in the application.
- **Data involved:** the declared dependencies of each version, with package name, version number, deleted state and whether the package is one of the partner's own. Whatever identifies an external dependency.
- **Dependencies:** US-03, for the version page that holds the link. DEP-01 to DEP-03.
- **Out of scope:** working out indirect dependencies **[A19]**, combining the dependencies of several versions **[A18]**, and showing which packages depend on a given package (FR-27).

## US-05: Version hierarchy

**Priority:** 5. **Depends on:** US-03, and US-04 to test the whole of Q4. **Requirements:** FR-14, FR-15, FR-16, FR-18 to FR-20, NFR-01 to NFR-09.

### Context (Why)

As a Package Owner, I want to see how the versions of a package descend from one another, so that I know which earlier version any version comes from.

Parent Epic: the MVP implementation Epic, not created yet. The version hierarchy tree is part of the MVP **[D5]** and, with US-04, answers Q4.

### Acceptance Criteria / Definition of Done (What)

The tree:

- **AC-5.1** (FR-14) Given a package whose versions are linked by ancestry, when the user opens its tree, then every version, deleted ones included, is linked to its immediate ancestor, promoted and beta versions are told apart, and deleted versions are highlighted as deleted **[D13]**.
- **AC-5.2** (FR-14) Given a package with two versions that have no ancestor, when its tree is opened, then each is shown as a root.
- **AC-5.3** (FR-14) Given two versions with the same immediate ancestor, when the tree is opened, then both are linked to it.
- **AC-5.4** (FR-14) Given a package with no version, when its tree is opened, then it says that there are no versions.
- **AC-5.5** (FR-20) Given the ancestor of a version cannot be shown, when the tree or the version page is opened, then KYP says that it is not available, and does not present the version as having no ancestor.

On the version page:

- **AC-5.6** (FR-15, FR-19) Given a version with an immediate ancestor, when its page is opened, then it names that ancestor, highlighted as deleted if it is **[D13]**.
- **AC-5.7** (FR-15) Given a version with no ancestor, when its page is opened, then it says that it has none.
- **AC-5.8** (FR-15) Given the page of a version, deleted or not, when the user goes to the tree from it, then the tree of its package opens with that version highlighted.
- **AC-5.9** (FR-16, Should) Given a version in the tree, when the user selects it, then its version page opens.

Success measure:

- **AC-5.10** (NFR-01) Given the [test conditions and data](idea.md#how-we-will-know-it-is-achieved) of the MVP acceptance test and US-04 delivered, when the user is asked Q4, then they name the ancestor and the dependencies correctly in under 1 minute **[D6]**.

Definition of Done:

- [ ] All [common acceptance criteria](#common-acceptance-criteria) are met
- [ ] Reviewed, tested and documented

### Scope / Details (How)

- **Functional notes:** one tree for each package, reached at least from the version page. Its layout is left to UX design.
- **Data involved:** each version of a package with its number, promoted or beta, deleted state and immediate ancestor. A deleted version is processed like any other **[D13]**.
- **Dependencies:** US-03, for the version page. US-04 for AC-5.10. DEP-01 to DEP-03.
- **Out of scope:** creating or changing versions or their ancestry **[D5]**.

## Traceability

Every requirement inside the MVP is covered. FR-21 to FR-29 are outside the MVP and have no story.

| Requirement | Priority | Stories and criteria |
|---|---|---|
| FR-01 | Must | US-01: AC-1.1 to AC-1.3 |
| FR-02 | Must | US-01: AC-1.4 to AC-1.7 |
| FR-03 | Must | US-01: AC-1.8 to AC-1.14 |
| FR-04 | Must | US-01: AC-1.17 to AC-1.20 |
| FR-05 | Must | US-02: AC-2.1 to AC-2.4 |
| FR-06 | Must | US-02: AC-2.5, AC-2.6. US-03: AC-3.1 |
| FR-07 | Must | US-02: AC-2.7 to AC-2.10 |
| FR-08 | Should | US-03: AC-3.2 to AC-3.4 |
| FR-09 | Must | US-03: AC-3.5, AC-3.6 |
| FR-10 | Must | US-03: AC-3.7 to AC-3.11 |
| FR-11 | Must | US-04: AC-4.1, AC-4.5 to AC-4.9 |
| FR-12 | Must | US-04: AC-4.2 to AC-4.4, AC-4.14 |
| FR-13 | Must | US-04: AC-4.11, AC-4.12 |
| FR-14 | Must | US-05: AC-5.1 to AC-5.4 |
| FR-15 | Must | US-05: AC-5.6 to AC-5.8 |
| FR-16 | Should | US-05: AC-5.9 |
| FR-17 | Must | US-01: AC-1.15. US-02: AC-2.11, AC-2.12. US-03: AC-3.12 |
| FR-18 | Must | All stories: C-5 |
| FR-19 | Must | All stories: C-6. AC-1.7, AC-1.19, AC-2.3, AC-2.13, AC-3.4, AC-3.13, AC-4.13, AC-4.14, AC-5.1, AC-5.6 |
| FR-20 | Must | All stories: C-4. AC-1.16, AC-2.4, AC-2.14, AC-3.14, AC-3.15, AC-4.10, AC-4.12, AC-5.5 |
| NFR-01 | Must | Q1: AC-1.21. Q2: AC-1.22, AC-2.15. Q3: AC-3.16. Q4: AC-4.15, AC-5.10 |
| NFR-02 | Must | All stories: C-1 |
| NFR-03 | Must | All stories: C-2 |
| NFR-04 | Must | All stories: C-3 |
| NFR-05 | Should | All stories: C-8 |
| NFR-06 | Should | All stories: C-7 |
| NFR-07 | Must | All stories: C-9 |
| NFR-08 | Must | All stories: C-10 |
| NFR-09 | Must | All stories: C-11 |

## Edge-case test data

The [acceptance test data](idea.md#how-we-will-know-it-is-achieved) does not exercise FR-13 or FR-17 to FR-20, nor several of the edge cases above. These cases need their own test data, which can be kept apart so that it does not change the acceptance test.

| Case | Criteria |
|---|---|
| No package at all | AC-1.3 |
| A package of another type | AC-1.2 |
| A package with no version, and one with beta versions only | AC-1.6, AC-1.14, AC-2.6, AC-4.3, AC-4.4, AC-5.4 |
| A patch created after a newer version | AC-1.5 |
| A customer with sandbox orgs only | AC-1.12, AC-2.8, AC-3.9 |
| A production org with no known customer, and one with an unknown customer in a sandbox | AC-1.15, AC-2.11, AC-2.12, AC-3.12 |
| An installation that is no longer current | C-5 |
| A deleted package, deleted versions (none has a current installation), a version whose ancestor is deleted and a dependency on a deleted version | C-6, AC-1.7, AC-1.19, AC-2.3, AC-2.13, AC-3.4, AC-3.13, AC-4.13, AC-4.14, AC-5.1, AC-5.6 |
| Missing values, such as a description, version name, org status, dependency or ancestor | C-4, AC-2.4, AC-3.15, AC-4.12, AC-5.5 |
| A user who cannot see customer information, and a user with no access | AC-1.16, AC-2.14, AC-3.14, C-10 |
| An external dependency, and an indirect dependency | AC-4.8, AC-4.11, AC-4.12 |
| A package with two roots and a version with two descendants | AC-5.2, AC-5.3 |
| A patch created after a newer version, with the version creation dates different from the dates of the records | AC-1.4, AC-1.5, AC-2.5 |

## INVEST check

The check is the assessment of the Product Owner agent. "Partly" and "Not shown" are the weak points.

| Criterion | US-01 | US-02 | US-03 | US-04 | US-05 |
|---|---|---|---|---|---|
| Independent | Yes | Partly: needs US-01 | Partly: needs US-01 and US-02 | Partly: needs US-03 | Partly: needs US-03, and US-04 for Q4 |
| Negotiable | Yes | Yes | Yes | Yes | Yes |
| Valuable | Yes: Q1, Q2 | Yes: Q2, versions and customers | Yes: Q3 | Yes: half of Q4 | Yes: half of Q4 |
| Estimable | Not shown | Not shown | Not shown | Not shown | Not shown |
| Small | Not shown | Not shown | Not shown | Not shown | Not shown |
| Testable | Yes | Yes | Yes | Yes | Yes |

- **Independent:** the table is about building the stories. No story can be closed in full until the MVP acceptance test has measured its timed criteria.
- **Negotiable:** the stories say what the user sees and leave layout and technology open.
- **Estimable and small:** there is no data model or technical design, and estimation is out of scope. US-01 and US-03 are the most likely to be too large, as they carry the most criteria. They cannot be split without exceeding five stories. Moving the Should requirements out first (R-06 in the [PRD](prd.md#risks)) would reduce US-03 (FR-08), but removes no functional requirement from US-01.
- **Testable:** every criterion is written to be tested. Testing C-3 when not everything fits needs a limit that is not defined yet, and C-11 has to be checked by reviewing what the delivered product sends out. The timed criteria wait for the MVP acceptance test.

## Questions and answers

The questions that the first version of these stories left open, answered on 2026-12-02 by the human Product Owner, Jesús Manuel Cantero. The answers are product decisions, recorded in the [PRD](prd.md#product-decisions).

| ID | Question | Answer | Applied in |
|---|---|---|---|
| OQ-1 | Does a deleted version that still has current installations appear in the overview chart and in the package's total, and does its customer show as active? What happens when its package is deleted too? | A version with a current installation cannot be deleted. A deleted record is processed like any other, so a deleted package needs no special rule **[D13]** | C-6, AC-1.8, AC-2.3, AC-2.13 |
| OQ-2 | How does the tree show a version whose ancestor is deleted, and where does the page of a deleted version lead? | Deleting is logical, never physical. A deleted record is highlighted as deleted and processed like any other, so it stays in the tree and its page leads to the tree **[D13]** | AC-5.1, AC-5.6, AC-5.8 |
| OQ-3 | For an org with an unknown customer, what is shown as whether the customer is active? | Active by default **[D18]** | AC-2.11, AC-3.12 |
| OQ-4 | Does a dependency on a deleted version appear in the diagram, and is it marked as deleted? | Yes **[D13]** | AC-4.13 |
| OQ-5 | Which version is the latest, and how are versions ordered, when creation dates are equal or missing? | The creation date is when the version was created, not when its record was created, and it cannot be the same for two versions **[D16]** | DEP-01, AC-1.4, AC-2.5, AC-3.5 |
| OQ-6 | Is the proposed priority order, US-01 to US-05, right? | Yes | Priority and dependencies |

Other answers of the same day, applied in the stories: every package and version shown links to its standard Salesforce detail page, reached too from the tabs of the application, with customization left to the story of each page **[D14]**. The dependencies page opens from its tab and from a link on the version page **[D15]**. The stories are revisited once the technical design is confirmed **[D17]**.

Points read from the answers, for the Product Owner to confirm:

- The links of the overview cover packages and versions, the elements with a detail page in the MVP. Customers and orgs have none (FR-26).
- From the Dependencies tab the package is empty, and the latest promoted version is loaded once the package is chosen. The user can then change the package or version (AC-4.6).
- "Active by default" applies to an unknown customer whatever the type of its org, and the org still adds to no customer count.
- Whether a package can be deleted while its versions are installed is not needed by the stories: a deleted package is processed like any other.
