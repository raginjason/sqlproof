# Working in this repository

sqlproof is a design-stage project: a static checker that proves SQL transformations satisfy their data contracts. There is no code yet.

## Read first

1. `README.md` for the idea.
2. `docs/concepts.md` for the vocabulary. Use these terms consistently.
3. `docs/implementation-freedom.md` for the primary goal: free iteration on SQL without breaking the spec's guarantees.
4. `docs/beyond-constraints.md` for what the project is aiming at beyond key and constraint checking.
5. `docs/roadmap.md` for what v0 includes and excludes.

## Ground rules

- **Stay inside v0 scope** unless an issue says otherwise. The scope is deliberately small.
- **Fail safe.** Anything the checker has not been explicitly taught returns Unknown, never Proven.
- **Keep the rule list short and reviewable.** Every inference rule needs a test that tries to break it.
- **Do not grow the spec vocabulary casually.** New patterns, laws or syntax need an issue and a decision first.
- **Keep examples generic.** This repository is public. Use the order and ledger domain from the docs. Do not add details from any real company's systems or data.

## Process

- Work is tracked in GitHub Issues.
- If an issue is unclear, ask for clarification instead of guessing.
- Every pull request closes its issue with `Closes #N` in the description.
