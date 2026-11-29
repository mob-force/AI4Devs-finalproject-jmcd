# Know Your Package (KYP): user stories for the MVP

- **Ticket:** KYP-10 (Epic KYP-7, Product Documentation)
- **Based on:** [the PRD](prd.md), which holds the requirements (**FR** and **NFR**), and [the product idea](idea.md), which holds the terms, the reference questions (**Q1** to **Q4**) and the acceptance test.
- **Status:** proposal. The priority order has not been confirmed, and the [open questions](#open-questions) leave some cases without an acceptance criterion.
- **Markers:** **[D…]** is a product decision and **[A…]** an assumption, both defined in the [idea](idea.md) or the [PRD](prd.md#assumptions). The assumptions listed there are validated by the criteria of the human Product Owner **[D11]**, not tested. **OQ** marks an open question.

## Stories at a glance

| Priority | Story | Feature | Reference questions | Depends on |
|---|---|---|---|---|
| 1 | [US-01: Overview of all packages](#us-01-overview-of-all-packages) | F1 | Q1, Q2 | No other story |
| 2 | [US-02: Package page](#us-02-package-page) | F2 | Q2 | US-01 |
| 3 | [US-03: Versions and who runs them](#us-03-versions-and-who-runs-them) | F3 | Q3 | US-01, US-02 |
| 4 | [US-04: Version dependencies](#us-04-version-dependencies) | F4 | Q4 (dependencies) | US-02, US-03 |
| 5 | [US-05: Version hierarchy](#us-05-version-hierarchy) | F5 | Q4 (ancestor) | US-03. US-04 to test the whole of Q4 |

## Priority and dependencies

Priority is the proposed delivery order. All five stories are needed: each holds Must requirements, and success means answering 4 of the 4 reference questions **[D6]**.

- **US-01 first:** it gives a useful picture on its own, answering Q1 and showing active customers per version.
- **US-02 and US-03 next:** they add the package and version pages, which the later stories build on. US-03 answers Q3.
- **US-04 and US-05 last:** each answers one half of Q4. Neither needs the other to be built. Only the timed test of the whole of Q4 needs both.
- **Links between pages** are delivered by the story that delivers the page they open, so no story waits for a later one to be built. For this reason FR-04 is split between US-02 and US-03, and the version links of FR-06 are in US-03.
- **Timed criteria:** the NFR-01 criteria are measured in the MVP acceptance test **[D6]**, once all five stories are delivered.

Dependencies outside the stories, from the [PRD](prd.md#dependencies-and-risks):

| ID | Dependency | Needed by |
|---|---|---|
| DEP-01 | The data model holds all the information the stories show **[D12]** | All stories |
| DEP-02 | The test data is loaded by hand **[D12] [A12]**, including the [edge-case test data](#edge-case-test-data) | All stories |
| DEP-03 | The user has been given access to KYP (NFR-08) | All stories |

The points the PRD lists in [Before the scope is closed](prd.md#before-the-scope-is-closed) are still to be settled.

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
| C-6 | FR-19 | Given a deleted version with no current installation, or a deleted package none of whose versions has a current installation, when a view is opened, then it is left out of every list, count, tree and "latest" |
| C-7 | NFR-06 (Should) | Given a view with a chart or diagram, when it is opened, then every element is labelled with text. In every view, promoted or beta, production or sandbox and deleted are never shown by colour alone |
| C-8 | NFR-05 (Should) | Given the acceptance test data, when a view is opened, then it shows its content within 10 seconds **[A21]** |
| C-9 | NFR-07 | Given a user of any view, when they use it, then no KYP feature lets them create, change or delete package, version, customer or licence information, or start an operation in a subscriber org, and viewing changes none of it **[D5]**. Loading data by hand is not one of these features **[D12]** |
| C-10 | NFR-08 | Given a user to whom the partner has not granted access, when they try to open a view by any route, then they see no KYP information |
| C-11 | NFR-09 | Given any use of a view, when its information is retrieved and shown, then no customer, org or licence information is sent outside the partner's Salesforce orgs **[A22]** |

## US-01: Overview of all packages

**Priority:** 1. **Depends on:** no other story. **Requirements:** FR-01, FR-02, FR-03, FR-17 to FR-20, NFR-01 to NFR-09.

### Context (Why)

As a Package Owner, I want an overview of all my 2GP managed packages with their latest versions and their active customers per version, so that I can see at a glance what we have built and who is running it.

Parent Epic: the MVP implementation Epic, not created yet. This is the first level of the [proposed solution](idea.md#proposed-solution) and addresses the scattered and hard to read information (P1, P2) **[A1] [A2]**.

### Acceptance Criteria / Definition of Done (What)

Packages and latest versions:

- **AC-1.1** (FR-01) Given KYP holds several 2GP managed packages, when the user opens the overview, then it shows how many there are and lists each one by name and namespace.
- **AC-1.2** (FR-01) Given KYP also holds information about a package of another type, when the user opens the overview, then that package is neither counted nor listed.
- **AC-1.3** (FR-01) Given there is no 2GP managed package, when the user opens the overview, then it shows 0 and says that there are none.
- **AC-1.4** (FR-02) Given a package with several promoted and several beta versions, when the user opens the overview, then it shows, for that package, the number and creation date of the most recently created promoted version and of the most recently created beta version **[A13]**.
- **AC-1.5** (FR-02) Given a patch of an older version was created after a newer version of the same kind, when the user opens the overview, then the patch is shown as the latest of that kind **[A13]**.
- **AC-1.6** (FR-02) Given a package that lacks a promoted version, a beta version or both, when the user opens the overview, then it says that there is no version of each missing kind.
- **AC-1.7** (FR-02, FR-19) Given the most recently created version of a kind is deleted, even if it still has current installations, when the user opens the overview, then the latest of that kind is the most recently created one that is not deleted, or the overview says that there is none.

Active customers:

- **AC-1.8** (FR-03) Given a package with an active customer, when the user opens the overview, then a chart compares by number of active customers all its promoted versions, including those with no active customer, and any other version with a current installation, with the number written for each, and the package's total of distinct active customers is shown. Deleted versions with current installations are covered by OQ-1.
- **AC-1.9** (FR-03) Given a package with beta versions that are not in the chart, when the user opens the overview, then it says how many beta versions are not shown.
- **AC-1.10** (FR-03) Given a customer with two production orgs on the same version, when the user opens the overview, then it counts once on that version and once in the package's total of distinct active customers **[A5]**.
- **AC-1.11** (FR-03) Given a customer with production orgs on two versions of a package, when the user opens the overview, then it counts once on each version and once in the package's total, so the total can be lower than the sum of the versions **[A5]**.
- **AC-1.12** (FR-03) Given a customer with the package only in sandbox orgs, when the user opens the overview, then it is not counted as active **[D3]**.
- **AC-1.13** (FR-03) Given a production org with a current installation, linked to a customer, when the user opens the overview, then that customer is counted whatever the org status or licence status, also when the org is the partner's own **[A16]**.
- **AC-1.14** (FR-03) Given a package with no active customer, including one with no version, when the user opens the overview, then it says that there is no active customer.
- **AC-1.15** (FR-17) Given a version installed in a production org with no known customer **[A14]**, when the user opens the overview, then that org adds nothing to the version's count or the package's total, and the number of production orgs with an unknown customer on that version is shown.
- **AC-1.16** (FR-20) Given the customer information of a package cannot be shown, when the user opens the overview, then it says that active customers are not available, and shows neither 0 nor that there is no active customer.

Success measure:

- **AC-1.17** (NFR-01) Given the [test conditions and data](idea.md#how-we-will-know-it-is-achieved) of the MVP acceptance test, when the user is asked Q1, then they answer it correctly in under 1 minute **[D6]**.
- **AC-1.18** (NFR-01) Given the same conditions, when the user is asked Q2, then they answer it correctly in under 1 minute, from this view or from the package page (US-02) **[D6]**.

Definition of Done:

- [ ] All [common acceptance criteria](#common-acceptance-criteria) are met
- [ ] Reviewed, tested and documented

### Scope / Details (How)

- **Functional notes:** one view covering all packages. Layout and type of chart are left to UX design.
- **Data involved:** package name, namespace and type. Version number, creation date, promoted or beta and deleted state. Current installations with their org, org type (production or sandbox) and customer, where known.
- **Dependencies:** DEP-01 to DEP-03.
- **Out of scope:** opening a package or a version from the overview (US-02, US-03), filling or synchronising data **[D12]**, usage analytics (FR-23) and packages that are not 2GP managed packages (FR-24).

## US-02: Package page

**Priority:** 2. **Depends on:** US-01. **Requirements:** FR-04, FR-05, FR-06, FR-07, FR-17 to FR-20, NFR-01 to NFR-09.

### Context (Why)

As a Package Owner, I want one page for each package with its details, versions and customers, so that I can decide which versions to keep supporting and which customers should upgrade **[A2]**.

Parent Epic: the MVP implementation Epic, not created yet. This is the second level of the [proposed solution](idea.md#proposed-solution). The page lists both versions and customers **[D9]** and answers in customers as well as orgs (P3) **[A3]**.

### Acceptance Criteria / Definition of Done (What)

- **AC-2.1** (FR-04) Given a package on the overview, when the user selects it, then its package page opens.
- **AC-2.2** (FR-05) Given a package, when its page is opened, then it shows the name, namespace, description, number of promoted versions and number of beta versions.
- **AC-2.3** (FR-05, FR-19) Given a package with deleted versions, with or without current installations, when its page is opened, then those versions are not included in the number of promoted or beta versions.
- **AC-2.4** (FR-05, FR-20) Given a package with no description held, when its page is opened, then it says that the description is not available.
- **AC-2.5** (FR-06) Given a package with versions, when its page is opened, then they are listed most recently created first, each with its number, promoted or beta, creation date and number of active customers **[A5] [A16]**.
- **AC-2.6** (FR-06) Given a package with no version, when its page is opened, then it says that there are no versions.
- **AC-2.7** (FR-07) Given customers with the package installed in any org, when its page is opened, then each of those customers is listed once, with whether it is active and which versions it runs in production orgs and in sandbox orgs.
- **AC-2.8** (FR-07) Given a customer with the package only in sandbox orgs, when the package page is opened, then it is listed and shown as not active **[D3]**.
- **AC-2.9** (FR-07) Given a customer with production orgs on two versions and a sandbox org on a third, when the package page is opened, then its single entry shows it as active, with the two versions as production and the third as sandbox.
- **AC-2.10** (FR-07) Given no org has a current installation of the package, when its page is opened, then it says that no customer or org has it installed.
- **AC-2.11** (FR-17) Given an org with no known customer **[A14]** has the package installed, when its page is opened, then the org is listed with its org details and "Customer unknown" as its customer, and is added to no customer count. OQ-3 covers whether it is shown as active.
- **AC-2.12** (FR-17) Given a version installed in a production org with no known customer, when the package page is opened, then the version list shows, for that version, the number of production orgs with an unknown customer.
- **AC-2.13** (FR-19) Given a deleted version that still has current installations, when the package page is opened, then the version stays in the version list and in the entries of the customers running it, marked as deleted.
- **AC-2.14** (FR-20) Given the customer information of the package cannot be shown, when its page is opened, then it says that it is not available, and shows neither zero active customers nor an empty customer list.
- **AC-2.15** (NFR-01) Given the [test conditions and data](idea.md#how-we-will-know-it-is-achieved) of the MVP acceptance test, when the user is asked Q2, then they answer it correctly in under 1 minute, from this page or from the overview (US-01) **[D6]**.

Definition of Done:

- [ ] All [common acceptance criteria](#common-acceptance-criteria) are met
- [ ] Reviewed, tested and documented

### Scope / Details (How)

- **Functional notes:** one page for one package, reached from the overview. Layout is left to UX design.
- **Data involved:** package name, namespace and description. Versions with number, creation date, promoted or beta and deleted state. Current installations with their org details, org type and customer, where known.
- **Dependencies:** US-01, for the link from the overview. DEP-01 to DEP-03.
- **Out of scope:** opening a version from this page (US-03), the dependency diagram on this page (US-04), the version tree (US-05), a view of one customer across packages (FR-26), search and filters by customer or org (FR-28), and any change to packages, licences or orgs (FR-21, FR-22).

## US-03: Versions and who runs them

**Priority:** 3. **Depends on:** US-01, US-02. **Requirements:** FR-04, FR-06, FR-08, FR-09, FR-10, FR-17 to FR-20, NFR-01 to NFR-09.

### Context (Why)

As a Package Owner, I want to find any version and see its details and the customers and orgs running it, so that I know who is affected when I handle a support case or plan an upgrade **[A2]**.

Parent Epic: the MVP implementation Epic, not created yet. This is the third level of the [proposed solution](idea.md#proposed-solution). Customers and orgs form a single list **[D10]**.

### Acceptance Criteria / Definition of Done (What)

Reaching a version:

- **AC-3.1** (FR-04, FR-06) Given a version shown on the overview or listed on a package page, when the user selects it, then its version page opens.
- **AC-3.2** (FR-08, Should) Given packages with versions, when the user opens the version list, then it lists the versions of all packages that are not deleted, each with its package, number, promoted or beta and creation date, and each opens its version page.
- **AC-3.3** (FR-08, Should) Given the version list, when the user narrows it to one package, then only that package's versions are listed, or the list says that there are none.
- **AC-3.4** (FR-08, FR-19, Should) Given a deleted version, even one with current installations, when the version list is opened, then the version is not listed.

Version details:

- **AC-3.5** (FR-09) Given a version, when its page is opened, then it shows the package, full version number, version name, promoted or beta, creation date, branch and commit when there is one, and number of active customers **[A5] [A16]**.
- **AC-3.6** (FR-09) Given a version with no branch or commit, when its page is opened, then the other details are shown and no branch or commit value appears.

Customers and orgs:

- **AC-3.7** (FR-10) Given orgs running a version, when its page is opened, then a single list has one row for each org with the customer, org name, org ID, org type, org status and whether the customer is active on this version.
- **AC-3.8** (FR-10) Given a customer with two production orgs on the version, when its page is opened, then the list has two rows for it, both active, and the customer counts once in the number of active customers **[D10] [A5]**.
- **AC-3.9** (FR-10) Given a customer that runs this version only in sandbox orgs, even if it runs another version in production, when the version page is opened, then its rows show it as not active on this version and it is not counted.
- **AC-3.10** (FR-10) Given a customer that runs the version in a production org and a sandbox org, when its page is opened, then both rows show it as active on this version.
- **AC-3.11** (FR-10) Given no org runs the version, when its page is opened, then it says so.
- **AC-3.12** (FR-17) Given an org with no known customer **[A14]** runs the version, when its page is opened, then its row shows the org details and "Customer unknown", it is added to no customer count, and the number of production orgs with an unknown customer is shown with the number of active customers. OQ-3 covers what the row shows as active.
- **AC-3.13** (FR-19) Given a deleted version that still has current installations, when the user selects it on its package page, then its version page opens, marked as deleted.
- **AC-3.14** (FR-20) Given the orgs running a version cannot be shown, when its page is opened, then it says that they are not available, and does not say that no org runs it or show zero active customers.
- **AC-3.15** (FR-20) Given a value of a version or an org is missing, such as the version name or an org status, when the version page is opened, then it says that the value is not available.
- **AC-3.16** (NFR-01) Given the [test conditions and data](idea.md#how-we-will-know-it-is-achieved) of the MVP acceptance test, when the user is asked Q3, then they answer it correctly in under 1 minute **[D6]**.

Definition of Done:

- [ ] All [common acceptance criteria](#common-acceptance-criteria) are met
- [ ] Reviewed, tested and documented

### Scope / Details (How)

- **Functional notes:** a version list across packages and one page for each version. Layout is left to UX design.
- **Data involved:** package, full version number, version name, promoted or beta, creation date, branch, commit and deleted state. Current installations with org name, org ID, org type, org status and customer, where known.
- **Dependencies:** US-01 and US-02, for the links to the version page. DEP-01 to DEP-03.
- **Out of scope:** the dependency diagram (US-04), the immediate ancestor and the version tree (US-05), a view of one customer across packages (FR-26), search and filters by customer, org or version number (FR-28), and push upgrades or licence management (FR-21, FR-22).

## US-04: Version dependencies

**Priority:** 4. **Depends on:** US-02, US-03. **Requirements:** FR-11, FR-12, FR-13, FR-18 to FR-20, NFR-01 to NFR-09.

### Context (Why)

As a Package Owner, I want to see which package versions a version depends on, so that I know which packages it needs in order to be installed.

Parent Epic: the MVP implementation Epic, not created yet. The dependency view is part of the MVP **[D5]** and, with US-05, answers Q4.

### Acceptance Criteria / Definition of Done (What)

On the version page:

- **AC-4.1** (FR-11) Given a version with declared dependencies, when its page is opened, then a diagram shows the version and each package version it depends on, each with its package name and version number **[A19]**.
- **AC-4.2** (FR-11) Given version A declares a dependency on version B, B declares one on version C and A does not declare C, when the page of A is opened, then its diagram shows B and not C **[A19]**.
- **AC-4.3** (FR-11) Given a version with no declared dependency, when its page is opened, then it says that there are no dependencies.
- **AC-4.4** (FR-20) Given the dependencies of a version cannot be shown, when its page is opened, then it says that they are not available, and does not say that there are none.
- **AC-4.5** (FR-13) Given a version that depends on a package that is not one of the partner's own, including when that is its only dependency, when its page is opened, then the diagram shows that dependency, marked as external, with whatever identifies it.
- **AC-4.6** (FR-13, FR-20) Given an external dependency with no package name or version number held, when the diagram is shown, then the dependency appears with what does identify it and says that the rest is not available.
- **AC-4.7** (FR-19) Given a deleted version that still has current installations, when its page is opened, then it shows its dependency diagram and stays marked as deleted.

On the package page:

- **AC-4.8** (FR-12) Given a package with a promoted version, when its page is opened, then it shows the diagram of the latest promoted version and says which version it is, even if a beta version is newer **[A13] [A18]**.
- **AC-4.9** (FR-12) Given a package with beta versions and no promoted version, when its page is opened, then it shows the diagram of the latest beta version and says which version it is.
- **AC-4.10** (FR-12, FR-19) Given the most recently created promoted version is deleted, when the package page is opened, then the diagram is that of the latest promoted version that is not deleted or, with none, of the latest beta version that is not deleted.
- **AC-4.11** (FR-12) Given a package with no version that is not deleted, when its page is opened, then it says that there is no version to show dependencies for.

Success measure:

- **AC-4.12** (NFR-01) Given the [test conditions and data](idea.md#how-we-will-know-it-is-achieved) of the MVP acceptance test, when the user is asked Q4, then the packages they name as dependencies of the version are correct **[D6]**. The time limit applies to the whole question and is checked by AC-5.10.

Definition of Done:

- [ ] All [common acceptance criteria](#common-acceptance-criteria) are met
- [ ] Reviewed, tested and documented

### Scope / Details (How)

- **Functional notes:** the same diagram appears on the version page and on the package page. Its layout is left to UX design. A dependency on a deleted version is covered by OQ-4.
- **Data involved:** the declared dependencies of each version, with package name, version number and whether the package is one of the partner's own. Whatever identifies an external dependency.
- **Dependencies:** US-02 and US-03, for the pages that hold the diagram. DEP-01 to DEP-03.
- **Out of scope:** working out indirect dependencies **[A19]**, combining the dependencies of several versions or choosing the version on the package page **[A18]**, and showing which packages depend on a given package (FR-27).

## US-05: Version hierarchy

**Priority:** 5. **Depends on:** US-03, and US-04 to test the whole of Q4. **Requirements:** FR-14, FR-15, FR-16, FR-18 to FR-20, NFR-01 to NFR-09.

### Context (Why)

As a Package Owner, I want to see how the versions of a package descend from one another, so that I know which earlier version any version comes from.

Parent Epic: the MVP implementation Epic, not created yet. The version hierarchy tree is part of the MVP **[D5]** and, with US-04, answers Q4.

### Acceptance Criteria / Definition of Done (What)

The tree:

- **AC-5.1** (FR-14) Given a package whose versions are linked by ancestry, when the user opens its tree, then every version that is not deleted is linked to its immediate ancestor, and promoted and beta versions are told apart.
- **AC-5.2** (FR-14) Given a package with two versions that have no ancestor, when its tree is opened, then each is shown as a root.
- **AC-5.3** (FR-14) Given two versions with the same immediate ancestor, when the tree is opened, then both are linked to it.
- **AC-5.4** (FR-14) Given a package with no version, when its tree is opened, then it says that there are no versions.
- **AC-5.5** (FR-20) Given the ancestor of a version cannot be shown, when the tree or the version page is opened, then KYP says that it is not available, and does not present the version as having no ancestor.

On the version page:

- **AC-5.6** (FR-15) Given a version with an immediate ancestor, when its page is opened, then it names that ancestor.
- **AC-5.7** (FR-15) Given a version with no ancestor, when its page is opened, then it says that it has none.
- **AC-5.8** (FR-15) Given the page of a version that is not deleted, when the user goes to the tree from it, then the tree of its package opens with that version highlighted.
- **AC-5.9** (FR-16, Should) Given a version in the tree, when the user selects it, then its version page opens.

Success measure:

- **AC-5.10** (NFR-01) Given the [test conditions and data](idea.md#how-we-will-know-it-is-achieved) of the MVP acceptance test and US-04 delivered, when the user is asked Q4, then they name the ancestor and the dependencies correctly in under 1 minute **[D6]**.

Definition of Done:

- [ ] All [common acceptance criteria](#common-acceptance-criteria) are met
- [ ] Reviewed, tested and documented

### Scope / Details (How)

- **Functional notes:** one tree for each package, reached at least from the version page. Its layout is left to UX design. Cases involving deleted versions are covered by OQ-2.
- **Data involved:** each version of a package with its number, promoted or beta, deleted state and immediate ancestor.
- **Dependencies:** US-03, for the version page. US-04 for AC-5.10. DEP-01 to DEP-03.
- **Out of scope:** creating or changing versions or their ancestry **[D5]**.

## Traceability

Every requirement inside the MVP is covered. FR-21 to FR-29 are outside the MVP and have no story.

| Requirement | Priority | Stories and criteria |
|---|---|---|
| FR-01 | Must | US-01: AC-1.1 to AC-1.3 |
| FR-02 | Must | US-01: AC-1.4 to AC-1.7 |
| FR-03 | Must | US-01: AC-1.8 to AC-1.14 |
| FR-04 | Must | US-02: AC-2.1. US-03: AC-3.1 |
| FR-05 | Must | US-02: AC-2.2 to AC-2.4 |
| FR-06 | Must | US-02: AC-2.5, AC-2.6. US-03: AC-3.1 |
| FR-07 | Must | US-02: AC-2.7 to AC-2.10 |
| FR-08 | Should | US-03: AC-3.2 to AC-3.4 |
| FR-09 | Must | US-03: AC-3.5, AC-3.6 |
| FR-10 | Must | US-03: AC-3.7 to AC-3.11 |
| FR-11 | Must | US-04: AC-4.1 to AC-4.3 |
| FR-12 | Must | US-04: AC-4.8 to AC-4.11 |
| FR-13 | Must | US-04: AC-4.5, AC-4.6 |
| FR-14 | Must | US-05: AC-5.1 to AC-5.4 |
| FR-15 | Must | US-05: AC-5.6 to AC-5.8 |
| FR-16 | Should | US-05: AC-5.9 |
| FR-17 | Must | US-01: AC-1.15. US-02: AC-2.11, AC-2.12. US-03: AC-3.12 |
| FR-18 | Must | All stories: C-5 |
| FR-19 | Must | All stories: C-6. AC-1.7, AC-2.3, AC-2.13, AC-3.4, AC-3.13, AC-4.7, AC-4.10, AC-5.1 |
| FR-20 | Must | All stories: C-4. AC-1.16, AC-2.4, AC-2.14, AC-3.14, AC-3.15, AC-4.4, AC-4.6, AC-5.5 |
| NFR-01 | Must | Q1: AC-1.17. Q2: AC-1.18, AC-2.15. Q3: AC-3.16. Q4: AC-4.12, AC-5.10 |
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
| A package with no version, and one with beta versions only | AC-1.6, AC-1.14, AC-2.6, AC-4.9, AC-4.11, AC-5.4 |
| A patch created after a newer version | AC-1.5 |
| A customer with sandbox orgs only | AC-1.12, AC-2.8, AC-3.9 |
| A production org with no known customer | AC-1.15, AC-2.11, AC-2.12, AC-3.12 |
| An installation that is no longer current | C-5 |
| A deleted package, and deleted versions with and without current installations | C-6, AC-1.7, AC-2.3, AC-2.13, AC-3.4, AC-3.13, AC-4.7, AC-4.10 |
| Missing values, such as a description, version name, org status, dependency or ancestor | C-4, AC-2.4, AC-3.15, AC-4.6, AC-5.5 |
| A user who cannot see customer information, and a user with no access | AC-1.16, AC-2.14, AC-3.14, C-10 |
| An external dependency, and an indirect dependency | AC-4.2, AC-4.5, AC-4.6 |
| A package with two roots and a version with two descendants | AC-5.2, AC-5.3 |

## INVEST check

The check is the assessment of the Product Owner agent. "Partly" and "Not shown" are the weak points.

| Criterion | US-01 | US-02 | US-03 | US-04 | US-05 |
|---|---|---|---|---|---|
| Independent | Yes | Partly: needs US-01 | Partly: needs US-01 and US-02 | Partly: needs US-02 and US-03 | Partly: needs US-03, and US-04 for Q4 |
| Negotiable | Yes | Yes | Yes | Yes | Yes |
| Valuable | Yes: Q1, Q2 | Yes: Q2, versions and customers | Yes: Q3 | Yes: half of Q4 | Yes: half of Q4 |
| Estimable | Not shown | Not shown | Not shown | Not shown | Not shown |
| Small | Not shown | Not shown | Not shown | Not shown | Not shown |
| Testable | Partly: OQ-1, OQ-5 | Partly: OQ-1, OQ-3, OQ-5 | Partly: OQ-1, OQ-3 | Partly: OQ-4, OQ-5 | Partly: OQ-2 |

- **Independent:** the table is about building the stories. No story can be closed in full until the MVP acceptance test has measured its timed criteria.
- **Negotiable:** the stories say what the user sees and leave layout and technology open.
- **Estimable and small:** there is no data model or technical design, and estimation is out of scope. US-01 and US-03 are the most likely to be too large, as they carry the most criteria. They cannot be split without exceeding five stories. Moving the Should requirements out first (R-06 in the [PRD](prd.md#risks)) would reduce US-03 (FR-08), but removes no functional requirement from US-01.
- **Testable:** every criterion is written to be tested, except for the cases in the open questions. Testing C-3 when not everything fits needs a limit that is not defined yet, and C-11 has to be checked by reviewing what the delivered product sends out. The timed criteria wait for the MVP acceptance test.

## Open questions

The PRD does not settle these. No criterion decides them.

| ID | Question | Requirements | Stories |
|---|---|---|---|
| OQ-1 | A deleted version that still has current installations stays on its package and version pages. Does it appear in the overview chart, and does a customer whose only production installation is on it count in the package's total, and show as active on the package page? **[D3]** counts it as installed, while FR-19 leaves deleted versions out of counts. What happens when its package is deleted too? | FR-03, FR-07, FR-19 | US-01, US-02, US-03 |
| OQ-2 | How does the tree show a version whose immediate ancestor is deleted, which has an ancestor and so is not a root? What does its version page name? Where does the version page of a deleted version lead, as FR-15 asks for the tree with it highlighted and FR-19 leaves it out of the tree? | FR-14, FR-15, FR-19 | US-05 |
| OQ-3 | For an org with an unknown customer, what is shown as whether the customer is active? | FR-07, FR-10, FR-17 | US-02, US-03 |
| OQ-4 | Does a dependency on a deleted version appear in the diagram, and is it marked as deleted? FR-19 does not mention diagrams | FR-11, FR-12, FR-19 | US-04 |
| OQ-5 | Which version is the latest, and in which order are versions listed, when creation dates are equal or missing? **[A13]** | FR-02, FR-06, FR-12 | US-01, US-02, US-04 |
| OQ-6 | Is the proposed priority order, US-01 to US-05, right? | All | All |
