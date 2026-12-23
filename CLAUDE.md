# Working in this repository

sqlproof is a design-stage project: a static checker that proves what a pipeline does to data in flow, between data contracts that describe it at rest. Claims are written in SQL. The implementation may be SQL or another technology. It is not a code generator. There is no code yet.

## Read first

1. `README.md` for the idea.
2. `docs/concepts.md` for the ideas, and `docs/glossary.md` for the vocabulary. Use these terms consistently.
3. `docs/implementation-freedom.md` for the primary goal: free iteration on SQL without breaking the spec's guarantees.
4. `docs/use-cases.md`, `docs/iteration-cycle.md` and `docs/validation-ladder.md` for how the tool is meant to be used, and how a spec changes over time.
5. `docs/beyond-constraints.md` for what the project is aiming at beyond key and constraint checking.
6. `docs/roadmap.md` for what v0 includes and excludes.

## Ground rules

- **Stay inside v0 scope** unless an issue says otherwise. The scope is deliberately small.
- **Fail safe.** Anything the checker has not been explicitly taught returns Unknown, never Proven.
- **Keep the rule list short and reviewable.** Every inference rule needs a test that tries to break it.
- **Maintain the glossary.** When a change introduces, renames or retires a term, update `docs/glossary.md` in the same change. If two documents disagree on a word, the glossary decides.
- **Do not grow the spec vocabulary casually.** New patterns, laws or syntax need an issue and a decision first.
- **The spec is partial by design.** Do not push it toward a complete description or a source-to-target mapping. See `docs/partial-by-design.md`.
- **No pipeline code generation.** The tool judges an implementation. It never writes or rewrites one, in any language. The only SQL it may produce is check queries that test claims against output tables.
- **Claims are SQL, implementations are not assumed to be.** Keep the checker's rules independent of the implementation technology. See `docs/claims-and-implementations.md`.
- **Keep examples generic.** This repository is public. Use the order and ledger domain from the docs. Do not add details from any real company's systems or data. Only synthetic cases belong here, never observed ones.

## Process

- Work is tracked in GitHub Issues.
- If an issue is unclear, ask for clarification instead of guessing.
- Every pull request closes its issue with `Closes #N` in the description.
