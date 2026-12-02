# Session 2026-12-01: architecture (KYP-17) and data model (KYP-18)

## Prompt 1

- Tool: Claude Code
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)

```text
@"aaf-author (agent)" pick up the ticket KYP-17, create it commit branch, implement what´s required in the ticket and create a PR
```

## Prompt 2

- Tool: Claude Code
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)

```text
For the open questions of the document docs/architecture/tdd/0001-mvp-architecture.md in the branch docs/KYP-17-architecture-diagram these are the answers
Q-1    What volumes must be supported (A21)? Dozen of packages with no more than 20 version each with 100 customers and 300 orgs.
Q-2    Which org does KYP run in, and how is it installed (D7)? KYP will run in customer orgs installed via 2GP package
Q-3    FR-09 asks for the commit. Is the tag an acceptable source, or may the commit stay empty (RK-1)? How commit will be fill in will be decided later in future phases of the project
Q-4    Is access to all KYP data or none enough (ADR 0014)? For the MVP it's
Q-5    Is an indented tree readable enough for long ancestry chains (ADR 0012)? It's for now, if during development and testing it's not enough alterantive option can be considered
Q-6    OQ-1 to OQ-5 of the user stories are still open and decide rules in the Domain classes. Those questions are answered in the open questions section of the branch of the user stories
```

## Prompt 3

- Tool: Claude Code
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)

```text
@"aaf-author (agent)" pick up the ticket KYP-18, create it commit branch, implement what´s required in the ticket and create a PR
```

## Prompt 4

- Tool: Claude Code
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)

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

## Prompt 5

- Tool: Claude Code
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)

```text
@"aaf-author (agent)" pick up the ticket KYP-19, create it commit branch, implement what´s required in the ticket and create a PR
```

## Prompt 6

- Tool: Claude Code
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)

```text
Review docs/architecture/tdd/0001-mvp-architecture.md and answer in the format your instructions require.
```

## Prompt 7

- Tool: Claude Code
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)

```text
Review docs/architecture/tdd/0003-api-specification.md and answer in the format your instructions require.
```

## Prompt 8

- Tool: Claude Code
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)

```text
for the branch docs/KYP-19-api-specification update the adr numbers as given branch mergin they could be out of date
```

## Prompt 9

- Tool: Claude Code
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)

```text
In the document docs/architecture/tdd/0003-api-specification.md solve the following questions
(Q-1 to Q-8 of its open questions table: deleted versions with current installations, deleted package, page of a deleted record, deleted ancestor and tree, unknown customer active, dependency on a deleted version, equal or missing creation dates, volumes of TDD 0001)
```
