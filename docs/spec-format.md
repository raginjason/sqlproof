# Spec format sketches

> These are sketches to make the concepts concrete. No syntax here is final, and none of it is implemented.

## Two parts of a spec

- **At rest:** dataset contracts. Use ODCS as is.
- **In flow:** what a transformation must do between contracts. This is the part sqlproof adds: patterns, measure definitions, laws and exceptions.

## Guiding choices

- **Build on ODCS.** The [Open Data Contract Standard](https://bitol-io.github.io/open-data-contract-standard/latest/) already covers schema, primary keys, relationships, library quality rules and SLAs. Use it as is for those.
- **Invent as little as possible.** The new vocabulary is limited to patterns, laws and exceptions.
- **Reuse SQL for values.** Value rules are SQL expressions. There is no new expression language.
- **Keep it small.** The risk is growing the vocabulary until it is a programming language. Rules that do not fit stay as stated rules.

| Need | Where it lives |
| --- | --- |
| Schema, types, nullability | ODCS, unchanged |
| Primary keys, foreign keys | ODCS, unchanged |
| Simple quality rules (nulls, duplicates, row counts) | ODCS library rules |
| Pattern, grain, additivity, SCD type | Extension on the dataset contract |
| Value rules | SQL expressions or decision tables |
| Exceptions | Attached to the rule they qualify |
| Laws across datasets | A separate laws file |
| Irreducible procedures | Stated rules with tests |
| Collected evidence | Cases, linked to the rules they bear on |

Whether dataset-level extensions ride inside ODCS `customProperties` or in a sidecar file is an open question. Cross-dataset laws should not live inside either contract.

## Dataset-level extensions

```yaml
dim_customer:
  pattern: scd2
  source: crm.customers
  natural_key: customer_id
  track: [tier, region]

fact_order_line:
  pattern: transaction_fact
  grain: [order_id, line_number]
  dimensions:
    customer: {as_of: ordered_at}
  measures:
    net_amount:
      additive: true
      expr: gross_amount - discount_amount
```

## A rule with an exception

```yaml
rule: every customer has a row in customer_segments
status: required
exceptions:
  - id: segments-gap
    scope: customers.created_at in [<start>, <end>)
    reason: upstream job failed, never backfilled
    resolution: undecided
    resolved_at:                   # set if the gap is ever repaired
    on_match: assign unknown segment
```

Fields such as `baseline_count`, `recorded_by` and `evidence` are shown in the full walkthrough in [anomaly-to-spec.md](anomaly-to-spec.md).

If the handling inserts synthetic rows in an intermediate layer, state what is allowed there:

```yaml
dataset: int_customer_segments
rules:
  - every customer has a segment row     # no exception at this layer
  - synthetic_rows:
      allowed_for: segments-gap
      tagged_with: exception_id
      cardinality: one per missing customer
```

## Decision tables and SQL snippets

A value rule can be written as a table:

```yaml
column: order_status_group
decide_on: [status, cancelled_at]
rows:
  - when: {status: shipped,   cancelled_at: null}     then: fulfilled
  - when: {status: shipped,   cancelled_at: not null} then: returned
  - when: {status: pending}                           then: open
default: unknown
```

Or as a SQL expression, which reduces to the same thing internally:

```yaml
column: order_status_group
expr: |
  CASE
    WHEN status = 'shipped' AND cancelled_at IS NULL THEN 'fulfilled'
    WHEN status = 'shipped' THEN 'returned'
    WHEN status = 'pending' THEN 'open'
    ELSE 'unknown'
  END
```

The checker can report overlapping branches and exactly which inputs fall to the default. The [DMN](https://www.omg.org/dmn/) decision table shape is worth borrowing from.

Snippets are limited to expressions and filter conditions. Joins and grouping do not belong in the spec.

## Laws across datasets

```yaml
law: order-ledger-reconciliation
between: [orders, ledger_entries]
link: orders.order_id = ledger_entries.reference_id
orderings:
  - order_closed before ledger_posted     # normal
  - ledger_posted before order_closed     # also legal
settles_within: 3 days
on_disagreement:
  amount: ledger wins
  status: orders wins
```

A law of this kind says three things: how records in the two systems link, which orderings are allowed, and which system wins on each attribute when they disagree. `settles_within` is what separates normal lag from an error.

## Proven and stated parts of one rule

```yaml
rule: discount-allocation
applies_to: fact_order_line
status: required

proven:
  - name: lines sum to the order's discount
    law: sum(line.discount) by order_id = order.discount
  - name: nothing negative
    expr: line.discount >= 0
  - name: within a cent of pro rata
    expr: abs(line.discount - order.discount * line.gross / order.gross) < 0.01
    where: not line.takes_remainder
  - name: one remainder line per order
    law: count(line.takes_remainder) by order_id = 1

stated:
  procedure: >
    Split the discount across lines pro rata by gross amount,
    round each down to the cent, and give the leftover cents
    to the first line.
  owner: finance
  tests: golden/discount_allocation/
```

The proven properties force every line's amount except for the rounding direction and which line takes the remainder. Those two details are all the stated sentence carries.

## Lineage lock

Generated by the checker from the SQL, reviewed by a person, and stored beside the spec. It is not written by hand.

```yaml
# lineage.lock.yaml (generated, then approved)
fact_order_line:
  order_id:      [order_lines.order_id]
  country_code:  [customers.country_code]
  net_amount:    [order_lines.gross_amount, order_lines.discount_amount]
  load_batch_id: constant        # declared at review
```

Only the set of source columns is recorded, not the expression. See [partial-by-design.md](partial-by-design.md#lineage-lock).

## Cases

Sample inputs with expected outputs, each with a small metadata file that gives it an identity and links it to rules. The data is files, not spec syntax.

```text
cases/
  C-0001/
    case.yaml            # id, kind, title, triage, state, links, found_by, about
    input/
      order_lines.csv
      customers.csv
    expected/
      fact_order_line.csv
  C-0142/
    ...
```

Each case is marked `kind: observed` or `kind: synthetic`. Observed cases are real data with real keys. Synthetic cases are keyed from a reserved range when they are created.

See [cases.md](cases.md) for the fields, the link roles and the checks the links enable.

## Readable by a generator

The spec should be precise enough for a test data generator to read: scopes as predicates, value domains stated, assumptions named, time bounds as numbers. See [data-generation.md](data-generation.md).

## How these files change

The sketches above are snapshots. [use-cases.md](use-cases.md) shows the same files changing over time as diffs, including several fields that appear only there (`excluding`, `when_missing`, `across_time`, `because`, `intentional_changes`).

## Provenance

Every rule, exception and law should be able to record where it came from: a case identifier, a decision record, a person. This is what makes the spec auditable and lets edge cases trace to the clause they produced.
