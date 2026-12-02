# Session 2026-12-01: architecture diagram and components (KYP-17)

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
