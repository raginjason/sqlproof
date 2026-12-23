# Spec format

This file is the only definition of spec syntax. Examples in other documents use only the fields listed here.

> Nothing is implemented. Every field is marked `proposed` unless a decision has been made. Adding or changing a field needs an issue and a decision first. Syntax for later milestones (decision tables, laws between two systems, rules split into proven and stated parts) is kept in [issue 4](https://github.com/raginjason/sqlproof/issues/4) until its milestone.

## Decided

| Decision | Meaning |
| --- | --- |
| Contracts are ODCS files | The loader reads real [Open Data Contract Standard](https://bitol-io.github.io/open-data-contract-standard/latest/) files for data at rest. |
| Flow claims are separate | They live in their own file and may link to the contract they describe. They are not stored inside the ODCS file. |
| Three claim forms | Values and conditions are SQL expressions. Patterns and laws are a closed vocabulary. Row and existence rules use a formal field with a description. |
| No queries in the spec | SQL in the spec is limited to expressions and predicates. No joins, grouping or subqueries. |
| No aggregate metric definitions | Totals are stated as conservation laws. |
| Unknown carries a reason | `unsupported` or `missing assumption`. Only the facts listed in [concepts.md](concepts.md#4-verdicts) can produce the second. |

## Contracts: ODCS and the shorthand

The loader reads ODCS. Examples in these docs use a shorter form so they fit on a page. The shorthand is for reading only, and no tool accepts it.

| Shorthand | ODCS |
| --- | --- |
| dataset name | `schema[].name` |
| `primary_key: [a, b]` | `primaryKey: true` and `primaryKeyPosition` on each property |
| `columns.<name>.type` | `logicalType` and `physicalType` on the property |
| `columns.<name>.nullable: false` | `required: true` |
| `columns.<name>.nullable: true` | `required: false`, written out |
| `nullable` absent | `required` absent. The spec is silent. |
| `columns.<name>.values` | A quality rule listing valid values. The exact ODCS form is to be confirmed. |
| `foreign_keys` | `relationships` with `type: foreignKey`, on the property or the schema |

**A key is unique and never null.** ODCS allows `primaryKey: true` with `required: false`. The loader treats every primary key column as non-null and reports a contract that says otherwise.

The same contract in both forms:

```yaml
order_lines:
  primary_key: [order_id, line_number]
  columns:
    customer_id: {nullable: false}
  foreign_keys:
    - {columns: [customer_id], references: customers}
```

```yaml
apiVersion: v3.1.0
kind: DataContract
id: order-lines
version: 1.0.0
status: active
schema:
  - name: order_lines
    properties:
      - name: order_id
        logicalType: integer
        primaryKey: true
        primaryKeyPosition: 1
      - name: line_number
        logicalType: integer
        primaryKey: true
        primaryKeyPosition: 2
      - name: customer_id
        logicalType: integer
        required: true
        relationships:
          - type: foreignKey
            to: customers.customer_id
```

## Fields

### Flow claims on a dataset

| Field | Shape | Status |
| --- | --- | --- |
| `contract` | id of the ODCS contract this dataset is described by. Optional link. | proposed |
| `pattern` | one of `transaction_fact`, `scd2`, `dedupe_latest`, `periodic_snapshot` | proposed |
| `from` | source dataset name. Unqualified column names in `values`, `excluding` and `laws` resolve against it. | proposed. Source binding is an open question. |
| `grain` | list of columns | proposed |
| `excluding` | SQL predicate over source rows that are deliberately left out. Applies to the pattern's row conservation and to every conservation law on the dataset. | proposed |
| `natural_key`, `track` | for `scd2`: key columns, and columns whose change starts a new version | proposed |
| `valid_from`, `valid_to` | for `scd2`: the columns holding the validity interval | proposed |
| `deletes` | for `scd2`: `never` or `as_versions`. Absent means the source may delete, so gaps and keys with no current row are allowed. | proposed |
| `dimensions.<name>.dataset` | the dataset the dimension refers to | proposed |
| `dimensions.<name>.as_of` | column giving the lookup time, or `now`. Needs an `scd2` dataset. | proposed |
| `dimensions.<name>.when_missing` | `unknown_member` or `fail` | proposed |
| `values.<column>` | SQL expression over the source row with the same key | proposed |
| `measures.<column>.additive` | list of dimensions the measure may be summed across. Summing across a dimension not listed is Unknown (missing assumption). | proposed |
| `measures.<column>.across_time` | `last`, `first` or `none`: which value stands for a period when a date dimension is not in `additive`. Declaring it together with a date dimension in `additive` is an error. | proposed |
| `speculative` | boolean, on a column no consumer uses yet | proposed |
| `id` | optional short identifier, on any claim | proposed |

### Laws

Each entry in `laws` is a map with one of these keys.

| Key | Other fields | Status |
| --- | --- | --- |
| `conserves` | `sum(<column>)` or `row_count`, with `by` (list of columns) | proposed |
| `stable` | `final_after` (interval after which a row is final) and `restated_by` (list from `late_rows`, `source_corrections`) | proposed |
| `idempotent` | `true`. Meaningful for stateful loads only. | proposed |
| `derivable_from` | dataset name | proposed |

### Rules

| Field | Shape | Status |
| --- | --- | --- |
| `id` | short identifier | proposed |
| `description` | one sentence. Not read by the checker. | proposed |
| `applies_to` | dataset the rule is about. Not `on`, which YAML 1.1 parsers read as a boolean. | proposed |
| `check` | SQL predicate that must hold for every row | proposed |
| `exists` | `<dataset> on <columns>`: every row of the `applies_to` dataset has a match | proposed. The syntax for existence rules is an open question. |
| `status` | `required` or `incidental` | proposed |
| `on_violation` | `halt`, `quarantine` or `flag`. Run-time response for a required rule. Defaults to `halt`. | proposed |
| `exceptions` | list of exceptions | proposed |

### Exceptions

| Field | Shape | Status |
| --- | --- | --- |
| `id` | short identifier, for example `segments-gap-2024` | proposed |
| `scope` | `{where: <SQL predicate>}` or `{keys: <reference to a key list>}` | proposed |
| `reason` | text. Not read by the checker. | proposed |
| `resolution` | `undecided`, `will_fix`, `wont_fix` or `resolved` | proposed |
| `resolved_at` | timestamp | proposed |
| `retired_at` | timestamp. A retired exception is ignored by the checker and kept so links resolve. | proposed |
| `replay_only` | boolean. The exception applies only to source data as of before `resolved_at`. | proposed |
| `baseline` | `{captured: <timestamp>, count: <number>, keys: <reference>}`. `keys` is what closure is checked against, and is required when the scope is a predicate. With a key-list scope, the scope is the baseline. `count` is for display. | proposed |
| `on_match` | `{unknown_member: <dimension>}`, `{exclude: true}` or `{flag: <column>}` | proposed |
| `synthetic_rows` | `{tagged_with, cardinality, values}` on the dataset where handling inserts rows | proposed |

### Provenance, on any rule, law, exception or value

None of these are read by the checker.

| Field | Shape | Status |
| --- | --- | --- |
| `because` | text | proposed |
| `decided_by`, `decided_on` | person, date | proposed |
| `record` | reference to a decision record | proposed |
| `cases` | list of case ids | proposed |

### Referring to a claim

Cases, the trust ledger and change-impact lists need to name a claim. A claim with an `id` is named by it. Otherwise it is named by its path: the dataset, then the field.

| Claim | Reference |
| --- | --- |
| A rule or exception | its `id`, for example `customer-has-segment` |
| A grain | `fact_order_line.grain` |
| A value rule | `fact_order_line.values.net_amount` |
| A law | `fact_order_line.conserves(row_count)` |
| A pattern obligation | `fact_order_line.pattern` |

Proposed.

### Lineage lock

Generated by the tool, then approved. Not written by hand.

| Field | Shape | Status |
| --- | --- | --- |
| `<dataset>.<column>` | list of `<source dataset>.<column>`, or the word `constant` | proposed |

### Case records

Semantics are in [cases.md](cases.md). "Governed" means stored under the same access controls as the source data. For an observed case, the free-text fields must not contain names, keys or amounts.

| Field | Shape | Observed case stored in | Status |
| --- | --- | --- | --- |
| `id` | `C-` plus a number | version control | proposed |
| `kind` | `observed` or `synthetic` | version control | proposed |
| `title`, `shows`, `expects` | one sentence each | version control | proposed |
| `triage` | `unclassified`, `lifted`, `example_only` or `runtime_only` | version control | proposed |
| `state` | `current`, `historical` or `retired` | version control | proposed |
| `links` | list of `{claim: <reference>, role: <role>}` with role `supports`, `inside`, `boundary` or `refuted` | version control | proposed |
| `retired.reason` | `not_an_anomaly`, `rule_changed`, `duplicate` or `superseded` | version control | proposed |
| `modeled_on` | case id. Synthetic only. | version control | proposed |
| `data` | location of the snapshot | version control holds the location, governed storage holds the snapshot | proposed |
| `captured` | date | governed | proposed |
| `found_by` | `{where: <SQL predicate>, matches_at_capture: <number>}` | governed | proposed |
| `about` | `{<dataset>: {<key column>: <value>}}` | governed | proposed |
| `source_changed` | `{at, detected, how}` with `how` one of `update`, `backfill`, `correction`, `deletion`, `expiry` | governed | proposed |

A synthetic case is stored entirely in version control.

## Examples

### A fact with a dimension

```yaml
fact_order_line:
  contract: order-lines
  pattern: transaction_fact
  from: order_lines
  grain: [order_id, line_number]
  excluding: status = 'void'
  dimensions:
    customer: {dataset: customers, when_missing: unknown_member}
  values:
    net_amount: gross_amount - discount_amount - refund_amount
  laws:
    - conserves: sum(gross_amount)
      by: [order_date]
```

### A rule with an exception

The full example is in [workflow.md](workflow.md#worked-example-a-known-anomaly).

### Lineage lock

```yaml
fact_order_line:
  order_id:      [order_lines.order_id]
  country_code:  [customers.country_code]
  net_amount:    [order_lines.gross_amount, order_lines.discount_amount, order_lines.refund_amount]
  load_batch_id: constant
```

## Readable by a generator

The spec doubles as input for a test data generator: valid rows from contracts, data that breaks exactly one assumption, and rows inside and just outside an exception's scope. That needs scopes as predicates, stated value domains, named assumptions and time bounds as numbers, which the checker needs anyway. Building a generator is outside the core tool.
