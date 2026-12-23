# Beyond table constraints

A fair first reaction to sqlproof is: "primary keys, foreign keys and not-null, declared in YAML. Isn't that just table constraints, expressed worse?"

Constraints are the starting point. They are what the checker assumes about its inputs. What the checker proves is a different kind of statement, and most of it cannot be written as a constraint on any table.

## The difference in one table

| | Table constraint | sqlproof claim |
| --- | --- | --- |
| About | One table's contents | A transformation: how outputs relate to inputs |
| Checked | When data is written | Before any data exists |
| Covers | The rows that arrived | Every dataset that meets the assumptions |
| On failure | Rejects a row | Returns a counterexample and names the broken guarantee |
| Exceptions | None. A constraint holds or it is dropped. | Named, bounded and closed |
| Across systems | Not expressible | Laws with orderings and settling windows |
| Across time | Not expressible | Stability, idempotence, as-of resolution |
| Role in sqlproof | Input (assumption) | Output (guarantee) |

## Ten things a constraint cannot say

### 1. Nothing was lost or double counted on the way

A unique key on the output says the output has no duplicates. It says nothing about whether every source row made it, or whether a total survived.

```yaml
law: conserves sum(amount) by order_date from orders
```

```sql
SELECT order_date, SUM(amount) AS amount
FROM orders
WHERE status <> 'void'
GROUP BY order_date
```

The spec allows no exclusion, so the filter already breaks conservation. The checker picks the least obvious witness:

```text
conserves sum(amount) by order_date    DISPROVEN
  counterexample:
    orders: {order_id: 1, order_date: 2026-01-01, status: NULL, amount: 10.00}
  reason: status <> 'void' is not true when status is NULL, so the row is dropped
```

No data was read. The counterexample was constructed from the logic alone. Every output table constraint would still pass.

### 2. A measure is being aggregated in a way it does not support

```yaml
measures:
  balance: {additive: [account], non_additive: [snapshot_date]}
```

A query that sums `balance` across a month of daily snapshots satisfies every key and type constraint and produces a number thirty times too large. The checker rejects it because the aggregation crosses a dimension the measure is not additive over.

### 3. Rerunning or backfilling does not change history

```yaml
laws:
  - idempotent
  - stable: rows with order_date before the run window do not change
```

A fact that looks up the customer's current region, instead of the region as of the order, passes every constraint today and silently rewrites last year's numbers when a customer moves. Stability is a property of the transformation as a function of time. The checker disproves it by showing that a later change to `customers` alters an already-final output row.

### 4. Each fact row resolves to exactly one version of a dimension

An SCD2 table can carry a constraint that intervals do not overlap. Whether a particular join uses those intervals correctly is a property of the query. `as_of: ordered_at` obliges the SQL to resolve one version per fact row, and the checker verifies the join predicate achieves that, including at interval boundaries.

### 5. Two implementations mean the same thing

```yaml
expr: gross_amount - discount_amount - refund_amount
```

The implementor may write `gross_amount - (discount_amount + refund_amount)`, split it across two models, or wrap it in a `CASE`. A solver decides whether the result can ever differ from the spec. If it can, for example when `refund_amount` is NULL and only one version coalesces it, the checker returns the row.

### 6. A decision is complete and unambiguous

For a decision table or `CASE` expression, the checker reports:

- Branches that overlap, so the result depends on order.
- Branches that can never be reached.
- Exactly which inputs fall through to the default, which is usually the NULL case nobody considered.

### 7. Two reports agree on a definition

When two reports both define "net revenue", the checker either proves the definitions equal or returns the single row where they disagree. That row is what a product owner needs in order to decide which is right. The same technique resolves an ambiguous sentence in a stated rule: find the input where two readings differ and ask.

### 8. A rule is true except for a known, bounded case

A database constraint has no way to say "always, except this window, and the gap must never grow." An exception does:

- Outside its scope, a violation blocks.
- Inside its scope, the count may fall but never rise.
- Matching rows get declared handling, and the checker verifies that synthetic rows exist only for that exception, are tagged, and are one per missing key.

### 9. Two systems disagree in an acceptable way

```yaml
law: order-ledger-reconciliation
orderings: [order_closed before ledger_posted, ledger_posted before order_closed]
settles_within: 3 days
on_disagreement: {amount: ledger wins, status: orders wins}
```

This states which orderings are legal, how long a mismatch may last before it is an error, and which system is the authority for each attribute. The checker verifies the SQL honors the precedence rules and never assumes the two sides match.

### 10. Everything downstream can still be built

- **Derivability:** every report can be computed from the mart alone.
- **Change impact:** given a proposed spec change, the checker lists exactly which downstream proofs stop holding. Compatibility is computed, not judged.
- **Consistency:** the checker can ask whether all rules can hold at once, and report the pair that cannot.

## What the checker does with constraints

Even for plain keys and foreign keys, the checker does something a constraint system does not:

- **Minimal assumptions.** It reports which source constraints the pipeline depends on. A lake may have hundreds of plausible constraints and enforce none. The assumption list is the small set that matters.
- **Blast radius.** For each assumption, it knows which guarantees depend on it. When a run-time check fails, the affected guarantees are named.
- **Propagation.** It derives the output's properties from the inputs through joins, filters and aggregations. The output contract is inferred and compared with the declared one, instead of being asserted and hoped for.

## Honest scope note

The first milestone proves grain, fan-out, row conservation and nullability. That is the part closest to constraint reasoning, and it is first because everything else depends on it. If the project stopped there it would be a modest tool. The reason to build it is the list above. The [roadmap](roadmap.md) puts the first of these directly after v0.
