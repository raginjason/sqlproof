# Glossary

Each term has one meaning, and the docs use it consistently.

**Maintaining this file:** when a change introduces, renames or retires a term, update this file in the same change. If two documents use a word differently, this file decides.

## Core

| Term | Definition |
| --- | --- |
| Spec | Everything that states what must be true: contracts, flow claims, exceptions and stated rules. Owned by people. |
| Claim | One checkable statement in the spec. |
| Implementation | The pipeline code that produces the tables, in any technology. |
| Checker | The deterministic program that decides whether an implementation satisfies the spec. Static: it runs nothing and reads no data. |
| Implementor | Whoever writes the implementation. An engineer or an agent. |
| Spec owner | Whoever writes and approves the spec, and accepts Unknown verdicts. |
| Data at rest | A dataset as it sits. Described by a contract. |
| Data in flow | What a transformation does between datasets. Described by flow claims. |
| Contract | A description of one dataset at rest: schema, keys, relationships, rules. |
| Flow claim | A claim relating a transformation's output to its inputs. |
| Claim reader | The component that parses the spec. |
| Implementation reader | The component that turns an implementation into the checker's internal form. One per technology. Needed only for proofs and the lineage lock. |
| Check query | A query generated from a claim that tests it against output tables. |

## Proof

| Term | Definition |
| --- | --- |
| Assumption | A fact about input data that a proof uses. |
| Guarantee | A property the output is promised to have. |
| Assumption list | The assumptions the proofs used that the platform does not enforce. Not claimed to be minimal. |
| Verdict | Proven, Disproven or Unknown. |
| Proven | Holds for all data that meets the listed assumptions. |
| Disproven | Does not hold, and declaring a missing fact would not change that. Comes with a counterexample. |
| Unknown | No claim either way. Carries a reason: `unsupported` or `missing assumption`. |
| Missing assumption | The reason for an Unknown that would become Proven if a named fact, on which the spec is silent, were declared. |
| Unsupported | The reason for an Unknown where the checker cannot follow the implementation. |
| Tested | The standing of a claim that holds on everything that was run but is not proven. |
| Counterexample | Concrete rows, built without reading data, that break a claim. |
| Fail safe | Anything not explicitly modeled is Unknown, never Proven. |

## Flow vocabulary

| Term | Definition |
| --- | --- |
| Grain | The set of columns that identifies one row. |
| Pattern | A named kind of table with built-in proof obligations. |
| Law | An invariant relating whole datasets. |
| Conservation | A law that a total or row count in the output equals the same quantity in the source, with any exclusion stated. |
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
| Required rule | A rule that is true because the business says so. Violations follow its declared policy. |
| Incidental rule | A regularity observed in data that the business does not require. Monitored only. |
| Policy | The declared response to a violation at run time: halt, quarantine or flag. |
| Exception | A named, bounded, closed deviation from a required rule, with declared handling. |
| Scope | The fixed predicate or key list that says which rows an exception covers. |
| Baseline | The set of violating keys recorded when an exception was written. |
| Closed | Of an exception: violations outside the scope still count, and the violating keys inside it are a subset of the baseline. |
| Handling | What happens to rows that match an exception. |
| Resolved | Of an exception: the source data was backfilled or corrected. |
| Retired | Of an exception: no longer applied by the checker, and kept so links resolve. Of a case: withdrawn for a reason other than the source changing. |
| Synthetic row | A row inserted by exception handling that did not come from a source. Different from a synthetic case. |
| Stated rule | A rule recorded as a sentence with cases, because it cannot be reduced to provable properties. |
| Anomaly | A known deviation in real data. |

## Anchoring

| Term | Definition |
| --- | --- |
| Partial by design | The principle that the spec is a set of anchors, not a complete description. |
| Anchored | Held by a proof, the lineage lock or a case. |
| Lineage lock | The approved record of which source columns feed each output column. A review aid, not a guarantee. |

## Cases

| Term | Definition |
| --- | --- |
| Case | A recorded piece of data with an expected output and links to the claims it bears on. |
| Observed case | A case captured from real data. Keeps its real keys. |
| Synthetic case | A case that was constructed. Keyed from a reserved range. |
| Normal case | A case of an ordinary record behaving as expected. |
| Snapshot | The frozen input rows and expected output of a case. |
| Triage | What the spec did with a case: unclassified, lifted, example only or policy. |
| State | Whether a case is still live: current, historical or retired. |
| Historical | Of an observed case: the source no longer matches its snapshot. |
| Drift | An observed case no longer matching its source. |
| Reserved key range | Keys set aside for synthetic data. |
| Background data | Ordinary generated rows that surround cases in an assembled dataset. |
| Assembly | Combining all cases with background data and running the pipeline end to end. |

## Process

| Term | Definition |
| --- | --- |
| Inner loop | The implementor changing the implementation against a fixed spec. |
| Middle loop | The spec owner changing the spec. |
| Outer loop | Real data testing the assumptions. |
| Merge gate | The conditions for merging a change. Defined in [workflow.md](workflow.md#the-merge-gate). |
| Validation ladder | The five rungs a pipeline is validated on, from proofs with no data to full production. |
| Rung | One step of the validation ladder. |
| Filtered production | Production rows selected by the predicates of observed cases: all matches for exceptions and boundaries, a capped sample for normal cases. |
| Brownfield | Reworking an existing system. |
| Greenfield | Building something new. |
| Intentional change | A recorded difference from an old system that a rewrite makes on purpose. |
| Open item | A pair of records between two systems that has not settled. |
| Trust ledger | The list of everything relied on but not proved. |
