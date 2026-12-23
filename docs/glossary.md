# Glossary

The project's vocabulary in one place. Each term has one meaning, and the docs use it consistently.

**Maintaining this file:** when a document introduces, renames or retires a term, update this glossary in the same change. If two documents use a word differently, this file decides.

## Core

| Term | Definition |
| --- | --- |
| Spec | Everything that states what must be true: contracts, flow claims, exceptions and stated rules. Owned by people. |
| Checker | The deterministic program that decides whether an implementation satisfies the spec. |
| Implementor | Whoever writes the implementation. An engineer or an agent. |
| Spec owner | Whoever writes and approves the spec. |
| Claim | One statement in the spec that can be checked: a rule, a law, a measure definition, an exception's terms. |
| Claim language | SQL. The language claims are written in. Separate from the implementation's language. |
| Implementation | The pipeline code that produces the tables, in any technology. |
| Claim reader | The component that parses the SQL in the spec. Always present. |
| Implementation reader | The component that turns an implementation into the checker's internal form. One per technology. Needed only for proofs. |
| Check query | A query generated from a claim that tests it against output tables. Used on the upper rungs. |
| Data at rest | A dataset as it sits: columns, types, keys, quality rules. Described by a contract. |
| Data in flow | What a transformation does between datasets. Described by flow claims. |
| Contract | A description of one dataset at rest: schema, keys, relationships, rules. |
| Flow claim | A statement relating a transformation's output to its inputs. Patterns, laws and measure definitions are flow claims. |
| Partial by design | The principle that the spec is a set of anchors, not a complete description of a transformation. |

## Proof

| Term | Definition |
| --- | --- |
| Assumption | A fact about input data that a proof relies on. |
| Guarantee | A property the output is promised to have. |
| Assumption list | The checker's output of assumptions that the platform does not enforce. The run-time layer tests these. |
| Verdict | The checker's answer for one claim: Proven, Disproven or Unknown. |
| Proven | Holds for all data that meets the listed assumptions. |
| Disproven | Does not hold. Comes with a counterexample. |
| Unknown | The checker cannot follow the implementation and makes no claim. |
| Tested | The standing of a claim that holds on everything that was run but is not proven, for example when no reader exists for the implementation. |
| Counterexample | A concrete row or set of rows, constructed without reading data, that breaks a claim. |
| Fail safe | The rule that anything not explicitly modeled is Unknown, never Proven. |
| Lemma | A contract on an intermediate dataset, used as a stepping stone in a proof. Optional. |

## Flow vocabulary

| Term | Definition |
| --- | --- |
| Grain | The set of columns that identifies one row. |
| Pattern | A named kind of table that carries built-in proof obligations, such as a transaction fact or an SCD2 dimension. |
| Law | An invariant relating whole datasets, such as conservation or idempotence. |
| Conservation | A law that a total or a row count in the output equals the same quantity in the source. |
| Stability | A law that new source rows never change output rows that were already final. |
| Idempotence | A law that running a transformation twice gives the same output. |
| Derivability | A law that a report can be computed from the mart alone. |
| Additivity safety | A law that a measure is never aggregated across a dimension it is not additive over. |
| Settling window | The time within which a disagreement between two systems is normal. Past it, the disagreement is an error. |
| Decision table | A value rule written as rows of conditions and results. Equivalent to a `CASE` expression. |

## Rules and their status

| Term | Definition |
| --- | --- |
| Required rule | A rule that is true because the business says so. Blocks when violated. |
| Incidental rule | A regularity observed in data that the business does not require. Monitored, never blocking. |
| Exception | A named, bounded, closed deviation from a required rule, with declared handling. |
| Scope | The fixed predicate or key list that says which rows an exception covers. |
| Closed | Of an exception: violations outside the scope still block, and the count inside may fall but never rise. |
| Handling | What happens to rows that match an exception, such as assignment to an unknown member. |
| Synthetic row | A row inserted by exception handling that did not come from a source. Not to be confused with a synthetic case. |
| Stated rule | A rule recorded as a sentence with tests, because it cannot be reduced to provable properties. |
| Anomaly | A known deviation in real data. Becomes an exception once it is bounded, stopped and handled. |

## Anchoring

| Term | Definition |
| --- | --- |
| Anchored | Held in place by a proof, the lineage lock or a case. |
| Unanchored | Held by none of them. Allowed, and meant to be a choice. |
| Lineage lock | The approved record of which source columns feed each output column. Generated by the tool, reviewed by a person. |
| Example | A sample input with its expected output. Every case is an example. |

## Cases

| Term | Definition |
| --- | --- |
| Case | A recorded piece of data with an identity, an expected output and links to the rules it bears on. Either observed or synthetic. |
| Observed case | A case captured from real data. Keeps its real keys. Evidence that reality does this. |
| Synthetic case | A case that was constructed, by hand or by a generator. Keyed from a reserved range when created. Shows what the pipeline does with data of this shape. |
| Modeled on | The link from a synthetic case to the observed case it imitates. |
| Snapshot | The frozen input rows and expected output of a case. |
| Found by | The predicate that located an observed case in real data. Provenance, not the case itself. |
| Drift | An observed case no longer matching the source it was captured from, because the data was updated, repaired, deleted or expired. |
| Triage | What the spec did with a case: unclassified, lifted, example only or policy. |
| State | Whether a case is still live: current, historical or retired. |
| Historical | The state of an observed case whose source no longer matches its snapshot. Neutral: it applies to normal cases and anomalies alike, and the case remains a valid example. |
| Normal case | A case showing an ordinary record behaving as expected. Has only `supports` links. |
| Exception case | A case with an `inside` link to an exception. |
| Resolved | Said of an anomaly or exception, not of a case: the source data was backfilled or corrected. |
| Retired | The state of a case withdrawn for a reason other than the source changing. |
| Source change time | When the source data behind an observed case changed. Recorded separately from when the change was detected. |
| Resolution time | When the source data behind an exception was repaired. |
| Reserved key range | Keys set aside for synthetic data, which real keys never use. |
| Background data | Ordinary generated rows that surround cases in an assembled dataset. |
| Assembly | Combining all cases with background data into one dataset and running the pipeline end to end. |
| No interference | The check that a case gives the same result in an assembled run as it does alone. |
| Link role | How a case bears on a rule: `supports`, `inside`, `boundary` or `refuted`. |

## Run time

| Term | Definition |
| --- | --- |
| Run-time layer | Whatever tests the assumption list against real data on each run. Sits beside the checker. |
| Open item | A row or pair of rows whose reconciliation has not settled yet. |
| Row state | The standing of an output row after both layers: proven, excepted or open. |
| Policy | The declared response when an assumption fails at run time: halt, quarantine or flag. |

## Process

| Term | Definition |
| --- | --- |
| Validation ladder | The sequence of data substrates a pipeline is validated on, from proofs with no data up to full production volume. |
| Rung | One step of the validation ladder. Numbered 0 to 4. |
| Data substrate | The data a validation run stands on. The only thing that differs between rungs. |
| Filtered production data | Real production rows selected by the predicates of all observed cases, plus the rows they depend on. Every real instance of every known behavior. |
| Finding | Something a rung discovers that the rungs below it did not. |
| Reduce | To shrink a finding to the smallest set of rows that shows it, so it can become a case. |
| Inner loop | The implementor writing SQL against a fixed spec. Minutes. |
| Middle loop | The spec owner changing the spec. Days. |
| Outer loop | Real data testing the assumptions. Every run. |
| Brownfield | Reworking an existing system, with the old one as a reference until cutover. |
| Greenfield | Building something new, with people's judgment as the only reference. |
| Oracle | An existing system used as the reference for correct output during a migration. |
| Cutover | The point at which the spec replaces the old system as the authority. |
| Intentional change | A recorded difference from the old system that the rewrite makes on purpose, usually a bug not carried over. |
| Speculative column | A mart column kept on purpose although no report uses it yet. |
| Trust ledger | The list of everything relied on but not proved. |
