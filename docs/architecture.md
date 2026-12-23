# Proposed architecture

> A proposal. Nothing is built.

## Overview

```text
  spec                                 implementation
    |                           (SQL first; others later)
    v                                        |
  claim reader                     implementation reader
    |                                        |
    +----------------> IR <------------------+
                        |
          +-------------+-------------+
          |                           |
  structural checker             value checker
          |                           |
          +-------------+-------------+
                        |
   verdicts, counterexamples, assumption list, lineage
```

What is and is not part of the checker is stated in the [README](../README.md#what-is-in-scope).

## Components

| Component | Job |
| --- | --- |
| Claim reader | Reads ODCS contracts and the flow claims file. |
| Implementation reader | Turns an implementation into the IR. One per technology. |
| IR | A small relational algebra: project, filter, key-join, group-by, union, a few window forms. Internal only. |
| Structural checker | Propagates properties through each operator and compares the result with the declared output. |
| Value checker | Translates column expressions and spec expressions to solver terms and asks whether they can differ. |
| Reporter | Emits verdicts, counterexamples as ordinary rows, the assumption list and derived lineage. |
| Check query writer (optional) | Turns the assumption list into queries against source tables, and claims into queries against output tables. |
| Case runner (optional) | Runs a case's input through the real implementation and compares with the expected output. |

## The property system

Each relation in the IR carries its columns and nullability, candidate keys, functional dependencies, foreign keys with the relation each one points at, and measure additivity.

| Operator | Rule | From |
| --- | --- | --- |
| Projection | Conserves rows. A key survives only if all of its columns are kept. A foreign key survives only if all of its columns are kept. | v0 |
| Filter | Preserves keys. Invalidates every foreign key that points at the filtered relation, since it may no longer contain every referenced key. | v0 |
| Group by G | G becomes the key. | v0 |
| Inner or left join to the right side's key | Cannot fan out. The left side's keys survive. This does not hold for right or full joins, which add rows with NULL left keys. | v0 |
| Inner join on a foreign key | Conserves the left side's rows when all of these hold: the join condition is exactly the foreign key equality, on all of its columns, with no other predicate; the foreign key columns are never null; and the right side still contains every key of the referenced table. | v0 |
| Left join to the right side's key | Conserves the left side's rows. | v0 |
| Nullability | A column is never null if its source column is never null and it is not on the nullable side of an outer join. A left join makes every right-side column nullable. | v0 |
| Filter matching `excluding` | A filter that removes exactly the rows the dataset's `excluding` names conserves the rest. Showing "exactly" compares two predicates, which needs the value checker. | v0.5 |
| Conservation of a sum | If rows are conserved and the summed column is passed through unchanged, its sum is conserved under any grouping by passed-through columns. | v0.5 |

This is key and functional dependency inference. It needs no proof assistant. The rule set starts small, so it is incomplete: some true claims come back Unknown.

The first two adversarial tests to write. Each returns fewer rows than `order_lines` has, and a rule that missed the difference would report conservation, which is a false Proven.

```sql
-- 1. The right side was filtered first. The foreign key points at customers, not at x.
WITH x AS (SELECT * FROM customers WHERE region = 'EU')
SELECT ... FROM order_lines l JOIN x USING (customer_id)

-- 2. The filter is inside the join condition.
SELECT ... FROM order_lines l
JOIN customers c ON l.customer_id = c.customer_id AND c.region = 'EU'
```

## Counterexamples

The first version builds three simple kinds directly from the property system: a duplicate key, a missing parent row, and a NULL in a column the spec declares nullable. The solver adds value-level counterexamples later.

## Verification layers

| Layer | Proves | Technique |
| --- | --- | --- |
| 1 | Shape: grain, fan-out, row conservation, nullability | Key and dependency inference |
| 2 | Values: arithmetic, `CASE` logic, decision tables | SMT solver |
| 3 | That layer 1's rules are sound | Proof assistant, much later if ever |

Layer 3 would prove each inference rule against a formal semantics of the IR, not of all SQL. A certificate design is an alternative: the tool writes out its reasoning, and a very small verified checker validates the steps.

## Technology choices

| Choice | Reason |
| --- | --- |
| Python | Fastest way to test the idea. |
| [SQLGlot](https://github.com/tobymao/sqlglot) | Parses many dialects, resolves columns and traces lineage. Unknown functions parse as generic calls, so the checker can return Unknown instead of failing. |
| [Z3](https://github.com/Z3Prover/z3) | SMT solver with Python bindings. It supports a resource limit, which keeps answers repeatable, and it can answer "unknown". |
| ODCS YAML | Existing standard for contracts. |

Users never see the solver. A port to Rust is plausible once the rules settle.

## Reading implementations

| Technology | Route to the IR | Status |
| --- | --- | --- |
| SQL | Parse the text. | First version. The supported subset is listed in the [roadmap](roadmap.md#v0-structural-checker). |
| dbt | Compile to SQL, then parse. | Later. Python models are a separate case. |
| PySpark, Spark in Scala | Build the plan against empty tables without touching data, then read the plan. | Sketch. Not strictly static. |
| Declarative pipeline frameworks | Read the SQL or plan behind each table definition, if exposed. | Open. |

User-defined functions and code that collects data and then branches on it defeat plan reading. Each route needs checking against the platform.

## Check queries

The writer produces two kinds of query.

**Assumption checks** run against source tables on every production run. They are the simplest to generate: a uniqueness check for a key, a null check, an anti-join for a foreign key, a membership check for a value domain.

**Claim checks** run against the tables that land, on the upper rungs of the [validation ladder](workflow.md#the-validation-ladder), whatever built those tables. No single query is enough. A value check covers matched rows only and returns zero on an empty table, so it must run together with the grain, key and conservation checks.

```sql
-- value: net_amount is derived correctly on matched rows
SELECT COUNT(*) AS violations
FROM fact_order_line f
JOIN order_lines s USING (order_id, line_number)
WHERE f.net_amount IS DISTINCT FROM
      s.gross_amount - s.discount_amount - s.refund_amount

-- keys: present on one side only (run in both directions)
SELECT order_id, line_number FROM order_lines WHERE status IS DISTINCT FROM 'void'
EXCEPT
SELECT order_id, line_number FROM fact_order_line

-- conservation: totals agree by day
SELECT order_date FROM (
  SELECT order_date, SUM(gross_amount) AS total, 'src' AS side
  FROM order_lines WHERE status IS DISTINCT FROM 'void' GROUP BY order_date
  UNION ALL
  SELECT order_date, SUM(gross_amount), 'out' FROM fact_order_line GROUP BY order_date
) t GROUP BY order_date
HAVING COUNT(*) <> 2 OR COUNT(total) = 1 OR MIN(total) <> MAX(total)
```

`COUNT(total) = 1` catches a total that is NULL on one side, which `MIN` and `MAX` would ignore.

**A platform risk.** On Databricks, a key declared with `RELY` lets the optimizer assume uniqueness, and the documentation says that [relying on a constraint that is not satisfied can lead to incorrect query results](https://docs.databricks.com/aws/en/sql/user/queries/query-optimization-constraints). A uniqueness check on such a table may pass when the key is broken. Run the check before `RELY` is applied, or on a copy without it.

## Soundness strategy

- **Short rule list.** Each rule is small enough to review.
- **Attack the checker.** Generate data that satisfies the assumptions, run the real implementation on the real engine, and look for any Proven claim that breaks.
- **Model the dialect explicitly.** The parser gives the shape of a query. What a function does with NULL, implicit casts and three-valued logic must be taught to the checker and tested against the engine.
- **Test proven claims too.** The validation ladder runs every claim against real tables, which checks the engine and the dialect model.

What the checker trusts is listed once, in [concepts.md](concepts.md#13-what-is-trusted).
