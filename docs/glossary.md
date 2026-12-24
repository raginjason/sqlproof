# Glossary

Project terms with a specific meaning. Ordinary words are not listed.

**Maintaining this file:** when a change introduces, renames or retires a term, update this file in the same change. If two documents use a word differently, this file decides.

## Core

| Term | Definition |
| --- | --- |
| Spec | Everything that states what must be true: contracts, flow claims, exceptions and stated rules. Owned by people. |
| Claim | One checkable statement in the spec. |
| Implementation | The pipeline code that produces the tables, in any technology. |
| Checker | The program that decides whether an implementation satisfies the spec. |
| Spec owner | Whoever writes and approves the spec, and accepts Unknown verdicts. |
| Contract | A description of one dataset at rest, as an ODCS file. |
| Flow claim | A claim relating a transformation's output to its inputs. Kept in a file separate from the contract. |
| Check query | A query generated from an assumption or a claim that tests it against tables. |

## Proof

| Term | Definition |
| --- | --- |
| Assumption | A fact about input data that a proof uses. |
| Assumption list | Every fact the proofs used, each marked `enforced` or `to test`. Not claimed to be minimal. |
| Key | A set of columns that is unique and never null. |
| Proven | Holds for all data that meets the facts the proof used. |
| Disproven | Does not hold. A counterexample satisfies everything the spec declares, and no fact of the kinds that can be a missing assumption would remove it. |
| Unknown | No claim either way. Carries a reason: `unsupported` or `missing assumption`. |
| Missing assumption | The reason for an Unknown that would become Proven if one fact were declared, where the spec is silent and the fact is a column's nullability, a foreign key, a key on a table that declares none, or a measure's additivity across an unlisted dimension. |
| Unsupported | The reason for an Unknown where the checker cannot follow the implementation, or has no rule that decides the claim. |
| Tested | The standing of a claim that holds on everything that was run but is not proven. |
| Counterexample | Concrete rows, built without reading data, that break a claim. |
| Row-level provenance | Tracing each output row to the input rows it depends on. Needed to say which rows a failed assumption affects. Not designed yet. |

## Flow vocabulary

| Term | Definition |
| --- | --- |
| Grain | The set of columns that identifies one row. |
| Pattern | A named kind of table with built-in proof obligations. |
| Law | An invariant relating whole datasets. |
| Conservation | A law that a total or row count in the output equals the same quantity in the source, apart from rows the dataset's `excluding` names. |
| Stability | A law that final rows do not change when new source rows arrive. |
| Final | Of an output row: past the point, declared in the spec, after which only source changes the spec names as restating may change it. |
| Idempotence | A law that running a stateful load twice gives the same output. |
| Derivability | A law that a report can be computed from the mart alone. |
| Additivity safety | A law that a measure is not aggregated across a dimension it is not additive over. |
| Coverage | Of an as-of lookup: some dimension version is valid at the lookup time. |
| Settling window | The time within which a disagreement between two systems is normal. |
| Decision table | A value rule written as rows of conditions and results. |

## Rules

| Term | Definition |
| --- | --- |
| Required rule | A rule that is true because the business says so. Violations follow its `on_violation`. |
| Incidental rule | A regularity observed in data that the business does not require. Monitored only. |
| Exception | A named, bounded, closed deviation from a required rule, with declared handling. |
| Scope | The fixed predicate or key list that says which rows an exception covers. |
| Baseline | The set of violating keys recorded when an exception was written. |
| Closed | Of an exception: violations outside the scope still count, and the violating keys inside it are a subset of the baseline. |
| Handling | What happens to rows that match an exception. |
| Resolved | Of an exception: the source data was backfilled or corrected. |
| Retired | Of an exception: no longer applied by the checker, and kept so links resolve. Of a case: withdrawn for a reason other than the source changing. |
| Synthetic row | A row inserted by exception handling that did not come from a source. Different from a synthetic case. |
| Stated rule | A rule recorded as a sentence with cases, because it cannot be reduced to provable properties. |

## Anchoring

| Term | Definition |
| --- | --- |
| Partial by design | The principle that the spec is a set of anchors, not a complete description. |
| Anchored | Held by a proof, the lineage lock or a case. |
| Unanchored | Held by none of the three. Allowed. |
| Lineage lock | The approved record of which source columns feed each output column. A review aid, not a guarantee. |

## Cases

| Term | Definition |
| --- | --- |
| Case | A recorded piece of data with an expected output and links to the claims it bears on. |
| Observed case | A case captured from real data. Keeps its real keys. |
| Synthetic case | A case that was constructed. Keyed from a reserved range. |
| Boundary case | A case at the edge of an exception's scope or a decision branch. |
| Snapshot | The frozen input rows and expected output of a case. |
| Triage | What the spec did with a case: unclassified, lifted, example only or run-time only. |
| Lifted | Of a case: generalized into a claim. |
| State | Whether a case is still live: current, historical or retired. |
| Historical | Of an observed case: the source no longer matches its snapshot. |
| Drift | An observed case no longer matching its source. |
| Reserved key range | Keys set aside for synthetic data. |
| Assembly | Combining cases with generated background rows and running the pipeline end to end. |

## Process

| Term | Definition |
| --- | --- |
| Merge gate | The conditions for merging a change. Defined in [workflow.md](workflow.md#the-merge-gate). |
| Validation ladder | The five rungs a pipeline is validated on, from proofs with no data to full production. |
| Filtered production | Production rows selected by the predicates of observed cases: all matches for exceptions and boundaries, a capped sample for normal cases. |
| Open item | A pair of records between two systems that has not settled. |
| Trust ledger | The per-project list of what is relied on without proof. |
