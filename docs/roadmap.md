# Roadmap

Keep it small. Proving arbitrary pipelines correct is too much. The first version proves a handful of structural properties on one real pipeline.

## Milestones, in order

### v0: structural checker

Proves four properties for one fact table and two dimensions, on SQL implementations.

| Property | Meaning |
| --- | --- |
| Grain | The declared key is a key of the output. |
| No fan-out | No join multiplies rows. |
| Row conservation | Output row count equals the source row count. |
| Non-null propagation | Columns declared non-null cannot be null. |

**Verdicts in v0:** Proven, Unknown (with a reason), and Disproven with three simple counterexamples built from the property system: a duplicate key, a missing parent row, and a NULL in a nullable column.

**Includes:** a spec loader for columns, nullability, keys, foreign keys and grain; a SQL reader for `SELECT`, `WHERE`, inner and left equi-joins, `GROUP BY` and common table expressions; the assumption list; property-based tests that attack the checker.

**Excludes:** value proofs, laws other than row conservation, window functions, SCD2, incremental logic, exceptions, cases, and any implementation other than SQL.

**Exit test:** on one real pipeline, does it report an assumption or a failure that existing tests missed?

### v0.5: the first things a constraint cannot say

- Conservation of a sum, with solver-built counterexamples.
- Additivity safety.
- One value proof, to exercise the solver path end to end.
- The lineage lock.

**Exit test:** does it find a real defect in a real pipeline that passes its existing constraints and tests?

### v1: cases and the upper rungs

- Case format and runner (rung 1).
- Check query writer, which the upper rungs need to evaluate claims.
- Assembly of all cases (rung 2).
- Filtered production runs (rung 3).

After this milestone all three instruments exist: proofs, the lineage lock and cases.

### v2: exceptions and time

- Exceptions with key-based closure, handling and synthetic rows.
- Patterns: `scd2`, `as_of`, `dedupe_latest`, snapshots.
- Stability, including a definition of when a row is final.
- Value checker for decision tables and `CASE` logic generally.

### v3: between systems, and the spec as authority

- Laws between two systems, with settling windows and open items.
- Spec-level checks: consistency between rules, change impact, derivability.
- The trust ledger as a generated report.
- More implementation readers: dbt, then the Spark plan.

### Much later, if ever

Proof of the inference rules in a proof assistant, or a certificate checker.

## Which milestone each worked example needs

| Example in [workflow.md](workflow.md) | Needs |
| --- | --- |
| Gating a change (duplicate-key fan-out) | v0 |
| An upstream change (nullable foreign key) | v0, plus `when_missing` from v2 for the fix |
| A new report from a thin spec | v0 for grain, v0.5 for the conservation of a sum |
| Rewriting an existing system | v1 |
| A known anomaly | v2 |

## Kill criteria

Not yet decided. The roadmap needs a statement of what result would end the project. Candidates:

- The v0 exit test fails on two real pipelines.
- Most claims on a real pipeline come back Unknown.
- Writing and maintaining the spec costs more than reviewing the implementation did.

## Known hard parts

- NULLs in join keys and three-valued logic.
- Duplicates and bag semantics.
- Temporal joins against SCD2 dimensions.
- Incremental and merge logic.
- Late-arriving data.
- Modeling what each dialect function does.

## Open questions

**Decisions wanted**

- **Existence rule syntax.** `exists: customer_segments on customer_id` is a placeholder.
- **Source binding.** How a value rule or law names its source table: a `from` on the dataset, a `from` per claim, or qualified column names.
- **Kill criteria.** See above.
- **Aggregate measures.** The spec currently holds none, to stay out of semantic-layer territory. Revisit if conservation laws, cases and stated rules prove too weak for reports.

**Design**

- **Row-level provenance.** A failed assumption voids a guarantee for the whole output. Saying which rows are unaffected, and labelling rows proven, excepted or open, needs each output row traced to the input rows it depends on.
- **State through aggregation.** How one excepted or open input row affects an aggregated output row.
- **Lineage through equi-joins.** After `l.customer_id = c.customer_id`, both columns hold the same value with different lineage. Should the lock treat them as equal?
- **Where flow claims are stored.** ODCS `customProperties` or a sidecar file.
- **Where case data lives.** Observed cases are real rows.
- **Reserved key ranges.** A convention for synthetic keys across integer, string and composite keys.
- **Built-in sanity rules.** Should the checker reject constant columns or always-empty outputs with no spec at all? Undecided.
- **Anchoring report.** Should the checker break the implementation in small ways and report what nothing notices?
- **Reading non-SQL implementations.** Is building a plan against empty tables reliable enough?
- **Reuse.** How much of the existing grain-checking work can be used directly. See [prior-art.md](prior-art.md).
- **Name.** Tracked in [issue 3](https://github.com/raginjason/sqlproof/issues/3).

## Non-goals

- Proving arbitrary queries equivalent.
- Verifying the execution engine.
- Replacing run-time data tests.
- Judging whether a spec is correct or a design is good.
- Generating pipeline code in any language. Check queries are the only SQL the tool writes.
- A complete specification of any transformation, or a source-to-target mapping.
- A semantic layer or metric registry.
- A new data contract standard.
- Being a data generator. The spec should be readable by one.
