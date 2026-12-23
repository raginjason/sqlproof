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

The checker is static. It reads the spec and the implementation, never runs anything and never reads data. Two optional parts of the project do touch data or produce queries: the case runner and the check query writer. Running pipelines and checks in production belongs to the platform.

## Components

| Component | Job |
| --- | --- |
| Claim reader | Parses the spec: SQL expressions for values and conditions, and the closed vocabulary for patterns, laws and existence rules. |
| Implementation reader | Turns an implementation into the IR. One per technology. |
| IR | A small relational algebra: project, filter, key-join, group-by, union, a few window forms. Internal only. |
| Structural checker | Propagates properties through each operator and compares the result with the declared output. |
| Value checker | Translates column expressions and spec expressions to solver terms and asks whether they can differ. |
| Reporter | Emits verdicts, counterexamples as ordinary rows, the assumption list and derived lineage. |
| Case runner (optional) | Runs a case's input through the real implementation and compares with the expected output. |
| Check query writer (optional) | Turns claims into queries that test them against output tables. |

## The property system

Each relation in the IR carries its columns and nullability, candidate keys, functional dependencies, foreign keys with the relation each one points at, and measure additivity.

| Operator | Rule |
| --- | --- |
| Filter | Preserves keys. Invalidates every foreign key that points at the filtered relation, since it may no longer contain every referenced key. |
| Group by G | G becomes the key. |
| Join to the right side's key | Cannot fan out. The left side's keys survive. |
| Inner join on a non-null foreign key | Conserves the left side's row count, provided the right side still contains every key of the referenced table. A right side that was filtered or otherwise reduced does not qualify. |

This is key and functional dependency inference. It is decidable and needs no proof assistant. The rule set starts small, so it is incomplete: some true claims come back Unknown.

A filtered right side is the first adversarial test to write:

```sql
WITH x AS (SELECT * FROM customers WHERE region = 'EU')
SELECT ... FROM order_lines l JOIN x USING (customer_id)
```

The foreign key points at `customers`, not at `x`. A rule that ignored that would report conservation here, which is a false Proven.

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
| [Z3](https://github.com/Z3Prover/z3) | SMT solver with Python bindings. It can answer "unknown", which maps to the Unknown verdict. |
| ODCS YAML | Existing standard for contracts. |

Users never see the solver. A port to Rust is plausible once the rules settle.

## Reading implementations

| Technology | Route to the IR | Status |
| --- | --- | --- |
| SQL | Parse the text. | First version. |
| dbt | Compile to SQL, then parse. | Later. Python models are a separate case. |
| PySpark, Spark in Scala | Build the plan against empty tables without touching data, then read the plan. | Sketch. Not strictly static. |
| Declarative pipeline frameworks | Read the SQL or plan behind each table definition, if exposed. | Open. |

User-defined functions and code that collects data and then branches on it defeat plan reading. Each route needs checking against the platform.

## Check queries

On the upper rungs of the [validation ladder](workflow.md#the-validation-ladder), claims are tested against the tables that land, whatever built them. A value rule becomes:

```sql
SELECT COUNT(*) AS violations
FROM fact_order_line f
JOIN order_lines s USING (order_id, line_number)
WHERE f.net_amount IS DISTINCT FROM
      s.gross_amount - s.discount_amount - s.refund_amount
```

This covers matched rows only. It returns zero on an empty fact table, so it must run together with the grain and conservation checks:

```sql
SELECT order_date FROM (
  SELECT order_date, SUM(gross_amount) AS total, 'src' AS side
  FROM order_lines WHERE status IS DISTINCT FROM 'void' GROUP BY order_date
  UNION ALL
  SELECT order_date, SUM(gross_amount), 'out' FROM fact_order_line GROUP BY order_date
) t GROUP BY order_date
HAVING COUNT(*) <> 2 OR MIN(total) <> MAX(total)
```

One platform risk to verify: where a platform lets the optimizer rely on a declared but unenforced key, a query that tests that key's uniqueness may be rewritten on the assumption that it holds. Uniqueness checks should not depend on a key the optimizer has been told to trust.

## Soundness strategy

- **Fail safe.** Anything not modeled is Unknown.
- **Short rule list.** Each rule is small enough to review.
- **Attack the checker.** Generate data that satisfies the assumptions, run the real implementation on the real engine, and look for any Proven claim that breaks.
- **Model the dialect explicitly.** The parser gives the shape of a query. What a function does with NULL, implicit casts and three-valued logic must be taught to the checker and tested against the engine.

## What is trusted

- The engine implements relational semantics as modeled.
- The claim reader and each implementation reader.
- The translation to solver terms.
- The run-time checks on assumptions.
- Orchestration: each intermediate was rebuilt from current upstream data.

## Supported subset

Anything the SQL reader cannot lower is Unknown (unsupported), which is different from wrong. Outside the subset at first: user-defined and non-deterministic functions, window functions without a total order, anti-joins written as self-joins, and incremental or merge logic.
