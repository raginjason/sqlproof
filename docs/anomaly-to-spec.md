# Turning a data anomaly into spec

Every long-lived dataset has anomalies that people know about and work around. They are usually stated as a truth with a hidden asterisk: "every customer has a segment", except for the ones who don't, for reasons somebody remembers.

This document walks one such anomaly from tribal knowledge into the spec. The concepts are defined in [concepts.md](concepts.md#8-required-incidental-and-excepted-rules). This is the procedure.

## The starting point

What people say:

> Every customer has a row in `customer_segments`.

What is also true, and rarely said:

> Except for customers created during a period when an upstream job failed. The gap was never backfilled. It may be one day, or it may not.

## Step 1: write the rule as intended

Start with the truth as stated, with no asterisk.

```yaml
rule: every customer has a row in customer_segments
status: required
```

Do not soften it to "most customers". The rule records intent. The deviation is recorded separately.

## Step 2: falsify it against history

Run the rule over all available data and collect the counterexamples.

```text
rule: every customer has a row in customer_segments
  violations: 4,812 of 2,310,455 customers
```

## Step 3: profile the counterexamples

The shape of the violations says what kind of thing this is.

```text
  by created_at month:
    2024-03   2,907
    2024-04   1,905
    other         0
  by source system:
    web       4,812
    other         0
```

| Shape | Likely meaning | Next step |
| --- | --- | --- |
| Clustered in a window or a source | A past incident. | Find the story. Candidate for an exception. |
| Scattered thinly everywhere | The rule is not really true. | Rewrite the rule. |
| Clustered and still growing | An ongoing defect. | Not an exception. Fix it or weaken the assumption. |
| A handful of unrelated rows | Individual bad records. | Key-list exception, or fix at the source. |

Here the violations are tightly clustered and have stopped. That is an incident.

## Step 4: get the story

Ask whoever remembers. Record the answer, because the spec is where it will live once they have moved on.

- What happened?
- When did it start and stop?
- Was it ever repaired, fully or partly?
- Will it be?

## Step 5: choose the scope

The scope must be bounded and stable. There are two ways to write it.

| Scope type | Example | Good when | Risk |
| --- | --- | --- | --- |
| Predicate | `created_at in [2024-03-04, 2024-04-19)` and `source = 'web'` | The incident has clean edges on an immutable attribute. | Too wide: it also excuses future violations that match. |
| Key list | A frozen list of 4,812 customer ids | The affected set is irregular. | Needs storing and versioning. |

Prefer the tightest scope that explains every violation. A predicate on a mutable column is unsafe, because rows can drift in and out of the exception.

## Step 6: write the exception

```yaml
rule: every customer has a row in customer_segments
status: required
exceptions:
  - id: segments-gap-2024
    scope:
      where: created_at >= '2024-03-04' and created_at < '2024-04-19' and source = 'web'
    reason: upstream segmentation job failed and was not backfilled
    resolution: undecided          # undecided, will_fix, wont_fix or resolved
    resolved_at:                   # filled in if the gap is ever repaired
    baseline_count: 4812
    on_match: assign unknown segment
    recorded_by: <person>
    evidence: <ticket or decision record>
```

## Step 7: check that the exception is closed

Re-run the rule with the exception applied.

```text
rule: every customer has a row in customer_segments
  violations outside any exception:   0
  violations inside segments-gap-2024: 4,812   (baseline 4,812)
```

| Result | Meaning |
| --- | --- |
| Zero outside the scope | The exception explains everything. Continue. |
| Some outside the scope | The scope is wrong, or there is a second anomaly. Go back to step 3 with the remainder. |
| Fewer inside than violations found | The scope is too narrow. |
| Scope matches far more rows than violations | The scope is too wide. Tighten it. |

## Step 8: decide the handling at each layer

An exception on a source has to turn into something concrete downstream.

| Layer | What the spec says |
| --- | --- |
| Source | The rule holds outside `segments-gap-2024`. |
| Intermediate | Every customer has a segment row, with no exception. Synthetic rows are allowed only for `segments-gap-2024`, tagged with it, one per missing customer. |
| Mart and reports | Every fact resolves to a segment. Rows that came through the exception are identifiable. |

```yaml
dataset: int_customer_segments
rules:
  - every customer has a segment row
  - synthetic_rows:
      allowed_for: segments-gap-2024
      tagged_with: exception_id
      cardinality: one per missing customer
      values: {segment: unknown}
```

The spec says what is allowed. It does not say how to produce it. A `UNION ALL` of real and synthetic rows, a left join with `COALESCE`, or a dedicated patch model are all acceptable if the proofs hold.

## Step 9: let the checker push on the SQL

Once the rule is no longer universal at the source, SQL that assumed it stops passing.

```text
fact_order_line
  conserves row count from order_lines        DISPROVEN
    counterexample:
      customers:         {customer_id: 7, created_at: 2024-03-10, source: web}
      customer_segments: (no row for customer_id 7)
      order_lines:       {order_id: 1, line_number: 1, customer_id: 7}
    reason: inner join to customer_segments drops the line
```

After the implementor adds handling:

```text
int_customer_segments
  every customer has a segment row            PROVEN
  synthetic rows only within segments-gap-2024 PROVEN
  synthetic rows tagged with exception_id     PROVEN
  one synthetic row per missing customer      PROVEN

fact_order_line
  conserves row count from order_lines        PROVEN
```

This is the point of putting the anomaly in the spec. Before, the workaround lived in one query, and the next rewrite could lose it without anyone noticing. Now any implementation that forgets it fails.

## Step 10: what run time checks from now on

The exception generates its own run-time checks.

| Check | On failure |
| --- | --- |
| No violations outside the scope | Blocks. This is a new problem. |
| Violations inside the scope do not exceed the baseline | Blocks. The gap must never grow. |
| Synthetic row count equals the count of missing customers | Blocks. |
| Violations inside the scope fell | Informational. Someone is repairing it. |

## Step 11: plan for both endings

The handling should be correct whether or not the gap is ever repaired.

| What happens | What to do |
| --- | --- |
| Never repaired | Nothing. The exception is permanent and documented. |
| Fully backfilled | The inside count reaches zero. Record `resolved_at`. Delete the exception, or keep it bounded to source data as of before that time if history is still replayed. The rule becomes universal. The checker reports the handling as unreachable, and it can be removed. Observed cases inside it become `resolved_at_source`, and synthetic cases modeled on them are kept with inverted expectations. See [cases.md](cases.md#when-the-source-data-changes). |
| Partly backfilled | The baseline falls. Narrow the scope if the remainder has clean edges. |
| The gap reappears elsewhere | That is a violation outside the scope. Start again at step 3. Do not widen the old exception to cover it. |

## Other kinds of anomaly

The same procedure applies when the anomaly is not missing rows.

| Anomaly | Rule that is broken | Typical handling |
| --- | --- | --- |
| Missing rows | Existence | Synthetic rows or an unknown member. |
| Duplicate rows in a window | Uniqueness | A declared tie-break within the scope. |
| Wrong values in a window | A value or range rule | A correction table keyed on the affected rows, or flagged pass-through. |
| Two systems disagree for a period | A reconciliation law | Declare which system wins inside the scope. |
| Records that arrived late or out of order | An ordering or stability law | A restatement policy scoped to the period. |

## When it is not an exception

| If the anomaly is | It is |
| --- | --- |
| Bounded, stopped and explained | An exception. |
| Bounded and stopped, cause unknown | An exception with `reason: unknown`. Still better than silence. |
| Still happening | A defect to fix, or an assumption that was wrong and must be weakened. |
| Everywhere, at a low rate | A rule that was never true. Rewrite it. |
| Not yet understood | An open violation. Keep it visible until it is classified. |

An exception is a claim that the deviation is known, contained and handled. If any of those three is missing, it is not one yet.
