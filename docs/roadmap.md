# Roadmap

Keep it small. The first version proves a handful of structural properties on one real pipeline.

Before writing v0's rules, run the existing grain checkers on that pipeline. They already cover part of v0, and they set the bar for its exit test.

## What each milestone adds beyond existing tools

Two tools, grainguard and sqlsure, already check some of this. Both are described in [prior-art.md](prior-art.md). This table is based on grainguard's README and sqlsure's package page, not their code.

| Milestone | Already covered | New here |
| --- | --- | --- |
| v0 | Grain and fan-out (grainguard, sqlsure) | Row conservation. Counterexamples as concrete rows. The assumption list, with check queries to run against real data. |
| v0.5 | Additivity safety (sqlsure) | Conservation of a sum with a declared exclusion. Value proofs. The lineage lock. |
| v1 | Nothing found | Cases linked to claims, assembly, filtered production runs. |
| v2 | Nothing found | Exceptions with closure. SCD2 and as-of patterns. Stability. |
| v3 | Nothing found | Laws between two systems. Change impact. The trust ledger. |

One difference applies from v0. Both tools check a query against declarations kept in the dbt project. Here the spec is separate from the implementation and owned by someone else, which is what the merge gate and the off-limits list depend on.

v0 is the milestone with the least that is new. If its three additions find nothing on a real pipeline that grainguard misses, that counts against building it. Whether to build v0 or start from one of these tools is a decision listed under [open questions](#open-questions).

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

**Includes:**

- A loader for ODCS contracts (columns, nullability, keys, foreign keys) and a flow claims file with `from`, `grain` and `conserves: row_count`.
- A SQL reader.
- The assumption list, and check queries for it (uniqueness, non-null, foreign key).
- Property-based tests that attack the checker.

**Supported SQL.** This is the only list, and anything not on it is Unknown (unsupported):

- `SELECT` with column references, literals and aliases
- `WHERE`
- Inner and left equi-joins
- `GROUP BY` with `COUNT` and `SUM`
- Common table expressions and subqueries in `FROM`

Not yet: `UNION`, `DISTINCT`, right and full joins, window functions, user-defined and non-deterministic functions, anti-joins written as self-joins, and incremental or merge logic.

**Excludes:** value proofs, sum conservation, laws other than row conservation, patterns, exceptions, cases, and any implementation other than SQL.

**Exit test:** on one real pipeline, it produces a counterexample the team accepts as a real defect, or names an assumption that turns out to be false on real data.

### v0.5: the first things a constraint cannot say

- Conservation of a sum, with `excluding` and solver-built counterexamples.
- Additivity safety.
- One value proof, to exercise the solver path end to end.
- The lineage lock.

**Exit test:** it finds a real defect in a real pipeline that passes its existing constraints and tests.

### v1: cases and the upper rungs

- Case format and runner (rung 1).
- Check queries for claims, which the upper rungs need.
- Assembly of cases (rung 2).
- Filtered production runs (rung 3).

After this milestone all three instruments exist: proofs, the lineage lock and cases. The full merge gate applies from here.

### v2: exceptions and time

- Exceptions with key-based closure, handling and synthetic rows.
- Patterns: `transaction_fact`, `scd2`, `as_of`, `dedupe_latest`, snapshots.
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
| Gating a change (duplicate-key fan-out) | v0, with the pre-v1 merge gate |
| An upstream change (nullable foreign key) | v0 for the verdicts. The `dimensions` declaration is read from v2. |
| A new report from a thin spec | v0 for grain, v0.5 for the sum and `excluding` |
| A known anomaly | v2 |
| Rewriting an existing system | v2 for exceptions, v3 for the check that reports derive from the mart |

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

- **Build v0, or start from an existing tool.** grainguard and sqlsure cover grain and fan-out. The alternative to writing v0 is to adopt one and add row conservation, counterexamples and the assumption list on top. Run both on the v0 pipeline before deciding.
- **Existence rule syntax.** `exists: customer_segments on customer_id` is a placeholder.
- **Source binding.** How a value rule or law names its source table: a `from` on the dataset, a `from` per claim, or qualified column names.
- **Kill criteria.** See above.
- **Aggregate measures.** The spec currently holds none. Revisit if conservation laws, cases and stated rules prove too weak for reports.

**Design**

- **What the platform enforces.** Each fact on the assumption list is marked `enforced` or `to test`. Where that mark comes from is undecided: a platform profile, or a field on the contract.
- **Row-level provenance.** A failed assumption voids a guarantee for the whole output. Saying which rows are unaffected, and labelling rows proven, excepted or open, needs each output row traced to the input rows it depends on.
- **Row status through aggregation.** How one excepted or open input row affects an aggregated output row.
- **Lineage through equi-joins.** After `l.customer_id = c.customer_id`, both columns hold the same value with different lineage. Should the lock treat them as equal?
- **How flow claims link to contracts.** The claims file is separate from the ODCS file. The link is a proposed `contract` field.
- **Valid values in ODCS.** Which ODCS quality rule the loader reads as a column's value domain.
- **Where case data lives.** Observed cases are real rows.
- **Reserved key ranges.** A convention for synthetic keys across integer, string and composite keys.
- **Built-in sanity rules.** Should the checker reject constant columns or always-empty outputs with no spec at all? Undecided.
- **Anchoring report.** Should the checker break the implementation in small ways and report what nothing notices?
- **Reading non-SQL implementations.** Is building a plan against empty tables reliable enough?
- **Syntax for later milestones.** Decision tables, laws between systems and split rules are in [issue 4](https://github.com/raginjason/sqlproof/issues/4).
- **Name.** Tracked in [issue 3](https://github.com/raginjason/sqlproof/issues/3).
