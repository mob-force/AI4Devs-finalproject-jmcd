> Detalla en esta sección los prompts principales utilizados durante la creación del proyecto, que justifiquen el uso de asistentes de código en todas las fases del ciclo de vida del desarrollo. Esperamos un máximo de 3 por sección, principalmente los de creación inicial o  los de corrección o adición de funcionalidades que consideres más relevantes.
Puedes añadir adicionalmente la conversación completa como link o archivo adjunto si así lo consideras


## Índice

1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 1. Descripción general del producto

**Prompt 1:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-11-26-product-idea.md))

```text
@"product-owner (agent)" implement the KYP-8 

<pasted_content>
The project should implement a tool build within Salesforce to have:
- Summary information of packages created in the org in the more visual way possible
  - Number of packages
  - Active customers per versions in package
  - Latest version created per package
- List of package and package details including related versions or subscribed customers
  - View of the package dependency
- List of versions and version details including related customers and orgs by version
  - View of the hierarchy tree of the versions
</pasted_content>
```

**Prompt 2:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-11-26-product-idea.md))

> Nota: los ADR 0006 y 0007 que menciona este prompt se eliminaron en KYP-15 y sus decisiones están en [docs/product/idea.md](docs/product/idea.md). Hoy el número 0006 identifica otro ADR.

```text
<pasted_content>
1. Should KYP replace Package Visualizer, complement it, or do something else? It should be an alternative in the market, free as the Package Visualizer but with a better UX
2. Is an active customer one with the package installed in at least one production org? That's the definition
3. Is 4 of 4 questions, each under 1 minute, the right target? Yeah, make things easy for a user is the main goal of KYP
4. Is KYP view-only, excluding push upgrades, licence management, usage analytics and other package types? In the MVP phase yes
5. Is "the org" your Dev Hub, and is the License Management App in the same org? Yeah, that's the assumption. Future technical definition can cover other escnearios, but to simplify the MVP that's the assumption
6. Must the dependency view and version tree be in the MVP? Yeah, makes things easy and visual for user, what is one of the goals
7. Should "latest version created" include betas (F3)? Yeah, both should be displayed, latest promoted version and latest beta version
8. Which role at the ISV partner is the main user? Package Owner
9. Do you adopt ADR 0006 and ADR 0007? ADR 0007 is marked Proposed. Both needs to be adopted


Apply the required changes, commit the changes and push it to github
</pasted_content>
```

**Prompt 3:**

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

**Prompt 1:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-12-01-architecture-diagram.md))

```text
@"aaf-author (agent)" pick up the ticket KYP-17, create it commit branch, implement what´s required in the ticket and create a PR
```

**Prompt 2:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-12-01-architecture-diagram.md))

```text
For the open questions of the document docs/architecture/tdd/0001-mvp-architecture.md in the branch docs/KYP-17-architecture-diagram these are the answers
Q-1    What volumes must be supported (A21)? Dozen of packages with no more than 20 version each with 100 customers and 300 orgs.
Q-2    Which org does KYP run in, and how is it installed (D7)? KYP will run in customer orgs installed via 2GP package
Q-3    FR-09 asks for the commit. Is the tag an acceptable source, or may the commit stay empty (RK-1)? How commit will be fill in will be decided later in future phases of the project
Q-4    Is access to all KYP data or none enough (ADR 0014)? For the MVP it's
Q-5    Is an indented tree readable enough for long ancestry chains (ADR 0012)? It's for now, if during development and testing it's not enough alterantive option can be considered
Q-6    OQ-1 to OQ-5 of the user stories are still open and decide rules in the Domain classes. Those questions are answered in the open questions section of the branch of the user stories
```

**Prompt 3:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-12-01-architecture-diagram.md))

```text
Review docs/architecture/tdd/0001-mvp-architecture.md and answer in the format your instructions require.
```

### **2.2. Descripción de componentes principales:**

**Prompt 1:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-11-28-aaf-agents.md))

```text
In the patterns on architectural principles include:
- the use of singleton in services, selectors and triggerHandler
- use the newinstance patter for UOW 
- Triggerhandler needs to be disable by custom settings
- Unit test will requier mocks to only test the responsability of each level
Update any other document related 
```

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.4. Infraestructura y despliegue**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.5. Seguridad**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.6. Tests**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 3. Modelo de Datos

**Prompt 1:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-12-01-architecture-diagram.md))

```text
@"aaf-author (agent)" pick up the ticket KYP-18, create it commit branch, implement what´s required in the ticket and create a PR
```

**Prompt 2:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-12-01-architecture-diagram.md))

```text
For the open questions of the document docs/architecture/tdd/0002-data-model.md in the branch docs/KYP-18-data-model these are the answers
Q-1    Is the version tag an acceptable source of the commit (TDD 0001, Q-3 and RK-1)?    Yes; empty when the tag holds none
Q-2    Who is the customer when the licences of an org for a package name different accounts?    Unknown (L-6)
Q-3    Is a dependency on a partner's own package that KYP does not load, such as a first-generation one, marked as external?    Yes. An own version that should be loaded and is not stays "not known" (ADR 0017)
Q-4    Is it right that an org with no type is not counted and makes counts incomplete?    Yes
Q-5    What volumes must be supported (A21)?    Those of TDD 0001
Q-6    OQ-1 to OQ-4: deleted versions in counts, tree and diagram, and unknown customers as active    The model holds the data for either answer
Q-7    OQ-5: order of versions with equal or missing dates    Not a possible scenario

If the ADR of the branch are not changed as part of those questions changed to adopted. Any reference a proposed document that are now adopted on the main branch need to be changed
```

---

### 4. Especificación de la API

**Prompt 1:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-12-01-architecture-diagram.md))

```text
@"aaf-author (agent)" pick up the ticket KYP-19, create it commit branch, implement what´s required in the ticket and create a PR
```

**Prompt 2:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-12-01-architecture-diagram.md))

```text
Review docs/architecture/tdd/0003-api-specification.md and answer in the format your instructions require.
```

**Prompt 3:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-12-01-architecture-diagram.md))

```text
In the document docs/architecture/tdd/0003-api-specification.md solve the following questions
(Q-1 to Q-8 of its open questions table: deleted versions with current installations, deleted package, page of a deleted record, deleted ancestor and tree, unknown customer active, dependency on a deleted version, equal or missing creation dates, volumes of TDD 0001)
```

---

### 5. Historias de Usuario

**Prompt 1:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-11-29-mvp-user-stories.md))

```text
pick up the ticket KYP-10, move it to in-progress, create a branch and implement it
```


**Prompt 2:**

Claude Code, Claude Sonnet 5.5 ([sesión completa](prompts/2026-12-02-user-stories-answers.md))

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

---

### 6. Tickets de Trabajo

**Prompt 1:**

Claude Code, Claude Sonnet 5.5 (sesión de KYP-48, [PR #23](https://github.com/mob-force/AI4Devs-finalproject-jmcd/pull/23))

```text
Using docs/product/user-stories.md create an epice per each story and using all the architecture docs and adr add the tasks of each epic splitted by backend, frontend and data model, only when it's possible
```

Resultado: las épicas KYP-24 a KYP-28 y sus tareas KYP-29 a KYP-47.

---

### 7. Pull Requests

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**
