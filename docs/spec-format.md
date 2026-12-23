# Spec format

This file is the only definition of spec syntax. Examples in other documents use only the fields listed here.

> Nothing is implemented. Every field is marked `proposed` unless a decision has been made. Adding or changing a field needs an issue and a decision first.

## Decided

| Decision | Meaning |
| --- | --- |
| Contracts build on ODCS | Schema, keys, relationships and library quality rules use the [Open Data Contract Standard](https://bitol-io.github.io/open-data-contract-standard/latest/) as is. The contract fields below are shorthand for it. |
| Three claim forms | Values and conditions are SQL expressions. Patterns and laws are a closed vocabulary. Row and existence rules use a formal field with a description. |
| No queries in the spec | SQL in the spec is limited to expressions and predicates. No joins, grouping or subqueries. |
| No aggregate metric definitions | Totals are stated as conservation laws. Other report measures are covered by cases and stated rules. |
| Unknown carries a reason | `unsupported` or `missing assumption`. |

Where flow claims are stored, inside ODCS `customProperties` or in a sidecar file, is undecided. Laws between two systems live in their own file either way.

## Fields

### Contract (data at rest)

| Field | Shape | Status |
| --- | --- | --- |
| `primary_key` | list of columns | proposed |
| `columns.<name>.type` | SQL type | proposed |
| `columns.<name>.nullable` | boolean. Absent means the spec is silent. | proposed |
| `columns.<name>.values` | list of allowed values | proposed |
| `foreign_keys` | list of `{columns, references}` | proposed |

### Flow claims on a dataset

| Field | Shape | Status |
| --- | --- | --- |
| `pattern` | one of `transaction_fact`, `scd2`, `dedupe_latest`, `periodic_snapshot` | proposed |
| `from` | source dataset name. Unqualified column names in `values` and `laws` resolve against it. | proposed. Source binding is an open question. |
| `grain` | list of columns | proposed |
| `natural_key`, `track` | for `scd2`: key columns, and columns whose change starts a new version | proposed |
| `dimensions.<name>.as_of` | column giving the lookup time, or `now` | proposed |
| `dimensions.<name>.when_missing` | `unknown_member` or `fail` | proposed |
| `values.<column>` | SQL expression over the source row with the same key | proposed |
| `measures.<column>.additive` | list of dimensions the measure may be summed across | proposed |
| `measures.<column>.non_additive` | list of dimensions it may not be summed across | proposed |
| `measures.<column>.across_time` | `last`, `first` or `none` | proposed |
| `speculative` | boolean, on a column no consumer uses yet | proposed |

### Laws

Each entry in `laws` is a map with one of these keys.

| Key | Other fields | Status |
| --- | --- | --- |
| `conserves` | `sum(<column>)` or `row_count`. With `by` (list of columns) and optional `excluding` (SQL predicate over source rows that are deliberately left out). | proposed |
| `stable` | `final_after` (interval after which a row is final) and `restated_by` (list of source changes allowed to change a final row) | proposed |
| `idempotent` | `true`. Meaningful for stateful loads only. | proposed |
| `derivable_from` | dataset name | proposed |

### Rules

| Field | Shape | Status |
| --- | --- | --- |
| `id` | short identifier | proposed |
| `description` | one sentence. Not parsed. | proposed |
| `on` | dataset the rule is about | proposed |
| `check` | SQL predicate that must hold for every row | proposed |
| `exists` | `<dataset> on <columns>`: every row of `on` has a match | proposed. The syntax for existence rules is an open question. |
| `status` | `required` or `incidental` | proposed |
| `on_violation` | `halt`, `quarantine` or `flag`. Run-time policy for a required rule. | proposed |
| `exceptions` | list of exceptions | proposed |

### Exceptions

| Field | Shape | Status |
| --- | --- | --- |
| `id` | short identifier, for example `segments-gap-2024` | proposed |
| `scope` | `{where: <SQL predicate>}` or `{keys: <reference to a key list>}` | proposed |
| `reason` | text | proposed |
| `resolution` | `undecided`, `will_fix`, `wont_fix` or `resolved` | proposed |
| `resolved_at` | timestamp | proposed |
| `retired_at` | timestamp. A retired exception is ignored by the checker and kept so links resolve. | proposed |
| `baseline` | `{captured: <timestamp>, keys: <reference>, count: <number>}`. `keys` is what closure is checked against. `count` is for display. | proposed |
| `valid_for` | `source data as of before resolved_at`, for an exception kept only for replaying history | proposed |
| `on_match` | handling, for example `assign unknown segment` | proposed |
| `synthetic_rows` | `{tagged_with, cardinality, values}` on the dataset where handling inserts rows | proposed |

### Provenance, on any rule, law, exception or value

| Field | Shape | Status |
| --- | --- | --- |
| `because` | text | proposed |
| `decided_by`, `decided_on` | person, date | proposed |
| `record` | reference to a decision record | proposed |
| `cases` | list of case ids | proposed |

### Case records

Semantics are in [cases.md](cases.md).

| Field | Shape | Status |
| --- | --- | --- |
| `id` | `C-` plus a number | proposed |
| `kind` | `observed` or `synthetic` | proposed |
| `title`, `shows`, `expects` | one sentence each | proposed |
| `triage` | `unclassified`, `lifted`, `example_only` or `policy` | proposed |
| `state` | `current`, `historical` or `retired` | proposed |
| `data` | location of the snapshot | proposed |
| `links` | list of `{<claim kind>: <id>, role: <role>}` with role `supports`, `inside`, `boundary` or `refuted` | proposed |
| `captured` | date. Observed only. | proposed |
| `found_by` | `{where: <SQL predicate>, matches_at_capture: <number>}`. Observed only. Stored with the snapshot. | proposed |
| `about` | `{<dataset>: {<key column>: <value>}}`. Observed only. Stored with the snapshot. | proposed |
| `source_changed` | `{at, detected, how}` with `how` one of `update`, `backfill`, `correction`, `deletion`, `expiry` | proposed |
| `retired.reason` | `not_an_anomaly`, `rule_changed`, `duplicate` or `superseded` | proposed |
| `modeled_on` | case id. Synthetic only. | proposed |

## Examples

### A fact with a dimension

```yaml
order_lines:
  primary_key: [order_id, line_number]
  columns:
    customer_id: {nullable: false}
  foreign_keys:
    - {columns: [customer_id], references: customers}

fact_order_line:
  pattern: transaction_fact
  from: order_lines
  grain: [order_id, line_number]
  dimensions:
    customer: {as_of: ordered_at, when_missing: unknown_member}
  values:
    net_amount: gross_amount - discount_amount - refund_amount
  laws:
    - conserves: sum(gross_amount)
      by: [order_date]
      excluding: status = 'void'
```

### A rule with an exception

```yaml
rules:
  - id: customer-has-segment
    description: every customer has a row in customer_segments
    on: customers
    exists: customer_segments on customer_id
    status: required
    on_violation: halt
    exceptions:
      - id: segments-gap-2024
        scope:
          where: created_at >= '2024-03-04' and created_at < '2024-04-19' and source = 'web'
        reason: upstream segmentation job failed and was not backfilled
        resolution: undecided
        baseline: {captured: 2026-11-03, keys: baselines/segments-gap-2024.keys, count: 4812}
        on_match: assign unknown segment
```

### A decision table

```yaml
column: order_status_group
decide_on: [status, cancelled_at]
rows:
  - {when: {status: shipped, cancelled_at: null}, then: fulfilled}
  - {when: {status: shipped, cancelled_at: not null}, then: returned}
  - {when: {status: pending}, then: open}
default: unknown
```

A decision table and a `CASE` expression reduce to the same internal form. The checker can report overlapping branches and which inputs reach the default.

### A law between two systems

```yaml
law: order-ledger-reconciliation
between: [orders, ledger_entries]
link: orders.order_id = ledger_entries.reference_id
orderings:
  - order_closed before ledger_posted
  - ledger_posted before order_closed
settles_within: 3 days
on_disagreement:
  amount: ledger wins
  status: orders wins
```

`between`, `link`, `orderings`, `settles_within` and `on_disagreement` are all proposed.

### Proven and stated parts of one rule

```yaml
rule: discount-allocation
on: fact_order_line
status: required

proven:
  - {name: lines sum to the order's discount, conserves: sum(discount), by: [order_id]}
  - {name: nothing negative, check: discount >= 0}
  - name: within a cent of pro rata
    check: abs(discount - order_discount * gross / order_gross) < 0.01
    where: not takes_remainder and order_gross <> 0
  - {name: zero-gross orders carry no discount, check: discount = 0, where: order_gross = 0}

stated:
  procedure: >
    Split the discount across lines pro rata by gross amount, round each
    down to the cent, and give the leftover cents to the first line.
  owner: finance
  cases: [C-0201, C-0202]
```

The proven properties bound every line except the remainder line, which the total then fixes. The rounding direction and the choice of remainder line stay stated.

### Lineage lock

Generated by the tool, then approved. Not written by hand.

```yaml
fact_order_line:
  order_id:      [order_lines.order_id]
  country_code:  [customers.country_code]
  net_amount:    [order_lines.gross_amount, order_lines.discount_amount, order_lines.refund_amount]
  load_batch_id: constant
```

## Readable by a generator

The spec doubles as input for a test data generator: valid rows from contracts, data that breaks exactly one assumption, rows inside and just outside an exception's scope, and one row per decision-table branch. That needs scopes as predicates, stated value domains, named assumptions and time bounds as numbers, which the checker needs anyway. Building a generator is outside the core tool.
