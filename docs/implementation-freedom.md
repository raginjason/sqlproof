# Implementation freedom

A primary goal of sqlproof is to let agents and engineers iterate on data transformations freely, without being able to break the spec's guarantees.

The spec fixes what must be true of the result. How that flow is expressed is up to the engineer or agent. Any implementation that the checker can prove against the guarantees is accepted, and two accepted implementations never need to be compared with each other.

The freedom extends to technology. Claims are written in SQL, but the implementation can be SQL, dbt, PySpark or anything else that produces the tables. See [claims-and-implementations.md](claims-and-implementations.md). The examples below use SQL implementations because that is what the first version can prove.

## Strictness buys the freedom

The freedom comes from the spec being brutally specific. The two are one trade:

- **People are strict about the outcome.** The spec says exactly what must be true: the grain, how each measure is derived, what must be conserved, which exceptions exist and how each is handled. It leaves no claim to interpretation.
- **Implementors are free about the method.** Because the outcome is pinned and checked by proof, the method needs no approval. Structure, style, decomposition and optimization are the implementor's call.

A loose spec inverts this. If nothing states exactly what must hold, every implementation choice might matter, so each one has to be reviewed by a person who carries the real requirements in their head. Rules about how to write the SQL pile up as a stand-in for knowing what it must do. Agents make that worse, because they produce more SQL than anyone can read.

So the effort moves. Less goes into reviewing SQL. More goes into saying precisely what is required. That effort is spent once per requirement, and it keeps paying for every rewrite afterwards.

## The smallest example

Spec:

```yaml
column: total
expr: a + b
```

Four implementations:

```sql
-- 1. As written
SELECT a + b AS total FROM t

-- 2. Reordered
SELECT b + a AS total FROM t

-- 3. Renamed and split across a CTE
WITH x AS (SELECT b AS first, a AS second FROM t)
SELECT first + second AS total FROM x

-- 4. Defensive
SELECT a + COALESCE(b, 0) AS total FROM t
```

Verdicts:

```text
1  total = a + b    PROVEN
2  total = a + b    PROVEN
3  total = a + b    PROVEN
4  total = a + b    DISPROVEN
     counterexample: {a: 1, b: NULL}
     spec gives NULL, implementation gives 1
```

The checker does not compare text. It traces `total` back to an expression over source columns and asks a solver whether that expression can ever differ from the spec's. For 1 to 3 it cannot. For 4 it can, and the solver returns the row.

Implementation 4 also shows why assumptions matter. If the source contract declares `b` as never null, the counterexample is impossible, and the verdict becomes:

```text
4  total = a + b    PROVEN
     assumption relied on: t.b is never null
```

So the same SQL is accepted or rejected depending on what the spec says about the inputs, and the checker reports which assumption made the difference.

## A realistic example

Spec:

```yaml
fact_order_line:
  grain: [order_id, line_number]
  measures:
    net_amount:
      expr: gross_amount - discount_amount - refund_amount
  laws:
    - conserves sum(gross_amount) by order_date from order_lines
```

**Version A.** One query.

```sql
SELECT order_id, line_number, order_date, gross_amount,
       gross_amount - discount_amount - refund_amount AS net_amount
FROM order_lines
```

**Version B.** An agent restructures for readability: three models and a rearranged expression.

```sql
-- stg_deductions
SELECT order_id, line_number,
       discount_amount + refund_amount AS deductions
FROM order_lines

-- stg_lines
SELECT order_id, line_number, order_date, gross_amount
FROM order_lines

-- fact_order_line
SELECT l.order_id, l.line_number, l.order_date, l.gross_amount,
       -d.deductions + l.gross_amount AS net_amount
FROM stg_lines l
JOIN stg_deductions d
  ON l.order_id = d.order_id AND l.line_number = d.line_number
```

**Version C.** An agent optimizes by pre-aggregating refunds from a separate table.

```sql
-- stg_refunds
SELECT order_id, SUM(refund_amount) AS refund_amount
FROM refunds
GROUP BY order_id

-- fact_order_line
SELECT l.order_id, l.line_number, l.order_date, l.gross_amount,
       l.gross_amount - l.discount_amount - r.refund_amount AS net_amount
FROM order_lines l
JOIN stg_refunds r ON l.order_id = r.order_id
```

Verdicts:

```text
A  grain                         PROVEN
   net_amount                    PROVEN
   conserves sum(gross_amount)   PROVEN

B  grain                         PROVEN
   net_amount                    PROVEN
   conserves sum(gross_amount)   PROVEN

C  grain                         PROVEN
   net_amount                    DISPROVEN
     counterexample: an order with two lines and one refund of 5.00
     the full refund is subtracted from both lines
   conserves sum(gross_amount)   DISPROVEN
     counterexample: an order with no rows in refunds
     the inner join drops its lines
```

A and B look nothing alike and both pass. The join in B is on the full key of both sides, so the checker proves it neither drops nor duplicates rows, and the solver proves the rearranged expression equal to the spec's.

C looks like a reasonable optimization and breaks two guarantees. The agent gets both counterexamples back and can try again. No reviewer had to spot either problem.

## What an implementor may change freely

Anything that leaves every guarantee provable:

- Expression form: reordering, factoring, `CASE` in place of nested `IF`.
- Query structure: subqueries, CTEs, or separate models.
- The number of intermediate steps and what they are called.
- Join order.
- Pre-aggregation and other performance rewrites.
- The technique for a given pattern, such as `GROUP BY` or a window function for "latest row per key".
- Materialization choices.

## What an implementor may not do

- Change a guarantee, an assumption or an exception. Those belong to the spec, and the spec is off limits to whoever writes the SQL.
- Add an assumption to make a proof go through. That is a spec change and needs the same review.
- Ship SQL whose verdict is Disproven.

Unknown is the third case. If the checker cannot follow an implementation, it makes no claim. The implementor can rewrite in a form the checker understands, or the claim can be accepted as tested only and recorded on the trust ledger.

## The loop this enables

```text
  spec (owned by people)
          |
          v
  agent writes or rewrites SQL  <-----------+
          |                                 |
          v                                 |
      checker                               |
          |                                 |
   +------+----------+-----------+          |
   |                 |           |          |
 PROVEN          DISPROVEN    UNKNOWN       |
   |           counterexample  reason       |
   v                 |           |          |
 merge               +-----------+----------+
```

The writer does not have to be trusted, as long as the judge is sound and the writer cannot edit the spec. That is what makes free iteration safe.

## Two limits worth knowing

**Numeric types.** `a + b = b + a` holds for exact and floating-point types alike. Regrouping does not: `(a + b) + c` can differ from `a + (b + c)` for floating-point columns, and decimal arithmetic can differ in precision and overflow. The checker has to model the column types, and it must return Unknown where it cannot show the rewrite is exact.

**Silence in the spec.** What is not specified passes through. Two implementations that both pass can still differ wherever the spec says nothing, such as the order of rows or the value of an unspecified column. If a difference matters, it belongs in the spec, and the expectation is that such lines accumulate as the pipeline is exercised. Plain columns are held by the lineage lock and by examples, not by proofs. See [partial-by-design.md](partial-by-design.md).
