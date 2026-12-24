# Working in this repository

sqlproof is a design-stage project: a static checker that proves what a pipeline does to data in flow, between data contracts that describe it at rest. It is not a code generator. There is no code yet.

## Read first

1. `README.md` for the idea.
2. `docs/concepts.md` for the ideas, and `docs/glossary.md` for the vocabulary.
3. `docs/spec-format.md` for syntax. It is the only place fields are defined.
4. `docs/workflow.md` for how the tool is used, including the merge gate.
5. `docs/roadmap.md` for milestones, open questions and non-goals.

## Ground rules

- **Stay inside the current milestone** unless an issue says otherwise.
- **Fail safe.** Anything the checker has not been explicitly taught returns Unknown, never Proven.
- **Keep the rule list short and reviewable.** Every inference rule needs a test that tries to break it.
- **State each idea once.** Link to it from elsewhere. Do not restate it. Repetition is how the docs came to contradict themselves.
- **Check every example.** An example that shows Proven must follow from the rules in `docs/architecture.md`, and must list the assumptions it used.
- **Maintain the glossary.** Update `docs/glossary.md` in the same change as any new, renamed or retired term.
- **No new syntax in examples.** A field must be in the tables in `docs/spec-format.md` before any example uses it, and adding one needs an issue and a decision.
- **The spec is partial by design.** Do not push it toward a complete description, a source-to-target mapping or a metric registry.
- **No pipeline code generation.** The only SQL the tool may produce is check queries.
- **Keep the checker's rules independent of the implementation technology.**
- **Keep examples generic.** This repository is public. Use the order and ledger domain. No details from any real company. Only synthetic cases belong here.

## Process

- Work is tracked in GitHub Issues.
- If an issue is unclear, ask for clarification instead of guessing.
- Every pull request closes its issue with `Closes #N` in the description.
