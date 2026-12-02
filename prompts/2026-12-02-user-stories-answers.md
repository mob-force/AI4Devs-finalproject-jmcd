# Session 2026-12-02: answers to the user stories open questions (KYP-10)

## Prompt 1

- Tool: Claude Code
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)

```text
Apply the following changes to the user stories and the replies for the open questions:

- Due the way Salesforce works the OverView of all stories should suppport the opening of the link of all the elements with their own detail page, but without any customization. View customization of each element of the page should be own by the story created for that.
- The mention of delete elements in the app should be consider as logical deletion, not phisical. No elements should be remove from the the database, they shouyld be flagged as deleted
- Detailed pages should be accesses  from the links in the overview page an other detail page but also for the tab of the Salesforce application
- The application would be a Salesforce application that would be the first point of secuirze the access to the application
- Dependencies page should be open in two ways
  - From the tab in the app menu: empty package and laterst promoted version. The information is loaded in the app 
  - From a dedicated link in the detail package version: package and version are fill in and the information is loaded in the app
- Revist user stories once the technical design has bee confirmed
- Open questions:
  - A deleted version that still has current installations stays on its package and version pages. Does it appear in the overview chart, and does a customer whose only production installation is on it count in the package's total, and show as active on the package page? [D3] counts it as installed, while FR-19 leaves deleted versions out of counts. What happens when its package is deleted too?
    - Packate version cannot be deleted if it has current installation
  - How does the tree show a version whose immediate ancestor is deleted, which has an ancestor and so is not a root? What does its version page name? Where does the version page of a deleted version lead, as FR-15 asks for the tree with it highlighted and FR-19 leaves it out of the tree? 
    - Phisical deletion is not allowed. Logic deletion records should be highlighted as deleted, but they should process as any other record
  - For an org with an unknown customer, what is shown as whether the customer is active?
    - unknown customers are active by default
  - Does a dependency on a deleted version appear in the diagram, and is it marked as deleted? FR-19 does not mention diagrams
    - Yes
  - Which version is the latest, and in which order are versions listed, when creation dates are equal or missing? [A13]
    - Creation date should be the one when the version was created and not wehn the record was crated. That date cannot be the same
  - Is the proposed priority order, US-01 to US-05, right?
    - Yes
```
