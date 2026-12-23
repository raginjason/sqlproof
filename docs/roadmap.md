# Roadmap

## Guiding constraint

Keep it small. Proving arbitrary SQL correct is too much. The first version proves a handful of structural properties on one real pipeline. If it catches something tests did not, continue.

## v0: structural checker

**Goal:** prove four properties for one fact table and two dimensions.

| Property | Meaning |
| --- | --- |
| Grain | The declared key is a key of the output. |
| No fan-out | No join multiplies rows. |
| Row conservation | Output row count equals the source row count. |
| Non-null propagation | Columns declared non-null cannot be null. |

**Deliverables:**

- A spec loader for a minimal contract: columns, nullability, primary key, foreign keys, grain.
- A SQL frontend for `SELECT`, `WHERE`, inner and left equi-joins, `GROUP BY` and common table expressions.
- The structural checker with a short, reviewed rule list.
- Output: verdicts and the assumption list.
- Property-based tests that attack the checker.

**Out of scope for v0:**

- Implementations other than SQL. Claims are SQL in every version.
- Value-level proofs.
- Window functions.
- SCD2 and temporal joins.
- Incremental and merge logic.
- Exceptions and laws.
- Any run-time component.

**Exit test:** run it on one real pipeline. Does it report an assumption or a failure that existing tests missed?

## v0.5: the first things a constraint cannot say

v0 on its own is close to constraint reasoning. This milestone follows immediately, and it is the first real test of the idea. See [beyond-constraints.md](beyond-constraints.md).

| Capability | Why it is first |
| --- | --- |
| Conservation law with counterexamples | Catches rows dropped by filters and NULL logic. The counterexample is built without data. |
| Additivity safety | Catches semi-additive measures summed across time. Needs only the v0 property system. |
| One value proof | An expression in SQL proven equal to its spec expression, to exercise the solver path end to end. |
| Lineage lock | Cheap, since the frontend already resolves lineage. Closes the gap where a column passes its contract but comes from nowhere. |

**Exit test:** does it find a real defect in a real pipeline that passes all of its existing constraints and tests?

## Later milestones

| Milestone | Adds |
| --- | --- |
| Stability and idempotence | Proof that reruns and late data do not change final rows. As-of resolution against SCD2. |
| Spec-level checks | Consistency between rules, definition agreement across reports, change impact. |
| Value checker | SMT-backed proofs for expressions, `CASE` logic and decision tables. Counterexamples as rows. |
| Exceptions | Named, bounded exceptions on rules, with closed-scope checking and declared handling. |
| Patterns | `scd2`, `as_of`, `dedupe_latest`, snapshots, with their built-in obligations. |
| Laws | Conservation, idempotence, stability, derivability. Cross-dataset laws file. |
| Run-time handoff | A defined format for the assumption list that a run-time tool can execute. |
| Reconciliation | Settling windows and open items for laws between systems. |
| Case format and runner | Cases with identities, links, triage and state. Replay each case, and report orphan cases, ungrounded rules and unwitnessed exceptions. |
| Synthetic cases | Constructed counterparts to observed cases, keyed from a reserved range, optionally modeled on an observed case. |
| Filtered production runs | Select production rows using the cases' predicates and run the pipeline on that subset, as the rung between assembled cases and full volume. |
| End-to-end assembly | Union observed cases, synthetic cases and generated background into one dataset, run the whole pipeline and validate, including a no-interference check. |
| Generator-readable spec | Tighten the format so a test data generator can read contracts, assumptions, exceptions and laws. |
| Trust ledger | Generated report of everything relied on but not proved. |
| Check query writer | Turn claims into queries that test them against output tables, so the upper rungs work for any implementation technology. |
| More implementation readers | dbt through compiled SQL. PySpark and Scala through the Spark plan. Declarative frameworks where the plan is exposed. |
| Soundness | Proof of the inference rules in a proof assistant, or a certificate checker. |

## Known hard parts

- NULLs in join keys and three-valued logic.
- Duplicates and bag semantics.
- Temporal joins against SCD2 dimensions.
- Incremental and merge logic.
- Late-arriving data.
- Modeling what each dialect function actually does.

## Open questions

- **Extension placement.** Should dataset-level extensions live in ODCS `customProperties` or in a sidecar file?
- **Laws file format.** What is the minimal vocabulary for cross-dataset laws?
- **Reuse.** How much of the existing grain-checking work can be reused directly?
- **Vocabulary limit.** Where is the line between a pattern worth adding and a rule that should stay stated?
- **Run-time target.** Which run-time tool should consume the assumption list first?
- **Where case data lives.** Observed cases are real rows. Should snapshots sit in version control, or in a governed schema on the data platform with only metadata in version control?
- **Reserved key ranges.** What is a workable convention for synthetic keys that can never collide with real ones, across integer, string and composite keys?
- **Built-in sanity rules.** Should the checker reject constant columns or always-empty outputs with no spec at all? Undecided. See [partial-by-design.md](partial-by-design.md#open-questions).
- **Anchoring report.** Should the checker break the SQL in small ways and report what nothing notices?
- **Reading non-SQL implementations.** Is building a plan against empty tables reliable enough to prove things about PySpark and Scala jobs? What does each declarative framework expose?
- **Name.** `sqlproof` collides with an existing PyPI package. See [naming.md](naming.md).
- **Earlier doubts.** This idea was considered earlier in 2026 and set aside. The reason was not recorded. If it resurfaces, write it down here.

## Non-goals

- Proving arbitrary SQL equivalent to other SQL.
- Verifying the execution engine.
- Replacing run-time data tests.
- Judging whether a spec is correct or a design is good.
- Generating pipeline code in any language. Implementors write it. The checker judges it. This is a deliberate boundary, not a missing feature. Check queries that test claims are the only SQL the tool writes.
- A complete specification of any transformation. The spec is partial by design.
- Source-to-target mapping. Lineage is generated and approved, not written.
- Being a data generator. The spec should be readable by one.
- Defining a new data contract standard. Contracts describe data at rest and already have one.
