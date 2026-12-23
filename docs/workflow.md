# Workflow

How a project uses sqlproof: who does what, the loops, the merge gate, the validation ladder, and worked examples for a rewrite, a new feature, a known anomaly and an upstream change.

> Nothing is implemented. These describe intended behavior. Examples show the full design, and [roadmap.md](roadmap.md) says which milestone each part needs.

## Roles

| Role | Does | Does not |
| --- | --- | --- |
| Spec owner | Writes and approves claims, exceptions and cases. Accepts Unknown verdicts. | Read solver output. |
| Implementor (engineer or agent) | Writes the implementation in any shape. | Edit the spec, the lineage lock, cases or the checker. |
| Checker | Returns verdicts and the assumption list. | Make judgment calls. |
| Platform | Runs pipelines and check queries. | Re-test what was proved. |

Agents can draft spec changes. A person approves them.

## Three loops

| Loop | Speed | Owner | Changes |
| --- | --- | --- | --- |
| Inner: implementation | Minutes | Implementor | The implementation, against a fixed spec |
| Middle: specification | Days | Spec owner | The spec, the lineage lock, cases |
| Outer: reality | Every run | Platform and whoever is on call | Nothing directly. It produces findings. |

**Inner.** Write, run the checker, read the verdicts, repeat. Disproven means fix the implementation. Unknown means rewrite in a form the checker follows, or take the question to the spec owner. This loop is safe to hand to an agent because the agent cannot edit what it is judged against.

```text
PR #412  fact_order_line
  grain (order_id, line_number)    DISPROVEN
    counterexample:
      products:    {product_id: 5, valid_from: 2026-01-01}, {product_id: 5, valid_from: 2026-06-01}
      order_lines: {order_id: 1, line_number: 1, product_id: 5}
    output has two rows for (1, 1)
    reason: products is keyed on (product_id, valid_from); the join uses product_id alone
```

**Middle.** Questions from the inner loop and findings from the outer loop land here. "Is this key unique?" "Should void lines count?" Each answer is a reviewed spec change.

**Outer.** Each run tests the assumption list against real data. A failed assumption voids the guarantees that used it, and the rule's declared policy applies. A violation that is understood and bounded becomes an exception. One that shows an assumption was wrong weakens the assumption, and the proofs that used it go back to the inner loop.

## The merge gate

A change may merge when all three hold:

1. No claim is Disproven.
2. Every Unknown has been accepted by the spec owner and is on the trust ledger.
3. Rungs 1 and 2 of the validation ladder are green.

This is the only definition of the gate. An implementation the checker cannot read has every claim Unknown (unsupported). It can still merge under point 2, with its claims recorded as tested.

## Spec changes

Every spec change is a reviewed diff. The checker lists which proofs stop holding, and that list is the work order.

| Change | On an input (assumption) | On an output (guarantee) |
| --- | --- | --- |
| Add a rule | Existing proofs still hold. | Existing implementations may fail. |
| Remove a rule, or add an exception | Existing implementations may fail. | Existing proofs still hold. Consumers may break. |

## The validation ladder

A pipeline is validated on five rungs. Rung 0 reads the implementation and uses no data. Rungs 1 to 4 run the same implementation against the same claims on different data.

| Rung | Data | Finds | Cannot find |
| --- | --- | --- | --- |
| 0. Proofs | None | Errors that hold for any data: fan-out, dropped rows, wrong derivations | Anything the spec does not state. Whether assumptions are true. |
| 1. Cases | Each case alone | Wrong values in known situations, including plain columns | Situations nobody recorded |
| 2. Assembled cases | Every case together, with background rows | Cases interfering. Totals that do not reconcile. | Variety beyond each example |
| 3. Filtered production | A targeted subset of production | A known behavior with more variety than its case. A scope that is wrong. Assumptions false on real rows. | Behaviors with no predicate |
| 4. Full production | Everything | Unknown behaviors. Rare assumption failures. Volume effects. | |

**Filtered production** is built from the predicates of observed cases: every row matched by an exception's scope or a boundary case's predicate, a capped sample for each normal case's predicate, and the rows those depend on. Historical cases have no live rows, so rungs 1 and 2 are all that cover them. Comparing with an old system on this subset needs the old system run on the same subset, since totals will not match otherwise.

**Going up.** When a rung is green, run the next.

**Coming down.** When a rung finds something, do not fix it there:

1. Shrink it to the smallest rows that show it.
2. Record that as a case, or correct an existing case.
3. Classify it.
4. Fix it on the lowest rung that can express it.
5. Go green from rung 0 upward.

A finding on a high rung must leave something on a low one, or only the slow run can catch it again.

| Cause of a finding | What changes |
| --- | --- |
| Implementation wrong, nothing specified caught it | A new case, a claim if one generalizes, then the implementation |
| A case was too narrow, or wrong | The case, and the claims it supports |
| An exception's scope was wrong | The scope, or a second exception |
| An assumption was false | The assumption. Proofs that used it break. |
| A new behavior | A new case, then triage |
| The old system was wrong (in a rewrite) | A recorded intentional change |
| The checker was wrong | A bug in the tool. Fix the rule and add a test that attacks it. |

Starting at rung 4 is slow, hard to read and leaves nothing behind. Stopping at rung 0 misses whatever the spec does not state and whichever assumptions are false.

## Brownfield: rewriting an existing system

The old system is the only full record of what correct has meant.

```text
  harvest  ->  draft spec  ->  implement  ->  check  ->  compare with old
     ^                                                         |
     +---------------  classify each difference  <-------------+
```

1. **Harvest.** Collect cases with expected outputs, existing reports, old code and stated truths. Import the cases as `unclassified`.
2. **Draft.** Write endpoint contracts. Lift cases into claims. Record stated truths together with their exceptions.
3. **Falsify.** Run each rule over history. Counterexamples that cluster in a window or a source point to an exception. Scattered ones mean the rule is wrong. Check that the rules do not contradict each other.
4. **Implement and check.** The new implementation need not resemble the old one.
5. **Compare.** Run old and new on the same data.
6. **Classify each difference** into one of three piles.
7. **Cut over.** Freeze reference inputs and outputs, and capture reconciliation totals and distribution profiles. The assembled cases become the standing reference.

| Pile | Result |
| --- | --- |
| The old system was wrong | An intentional change, recorded |
| The data did something unexpected | A new assumption or an exception |
| The new implementation is wrong, and every proof passed | The spec had a hole. Add the claim, then fix the implementation. |

The spec grows with each round:

```diff
 fact_order_line:
   from: order_lines
-  grain: [order_id]
+  grain: [order_id, line_number]         # case C-0031: orders have many lines
   values:
-    net_amount: gross_amount - discount_amount
+    net_amount: gross_amount - discount_amount - refund_amount   # case C-0044
```

Before cutover the old system is the reference and the spec is a hypothesis about it. After cutover the spec is the reference.

**When there is no mart yet.** Sources and reports are the fixed endpoints, and a mart design is a set of intermediate contracts. Extract what each report needs (grain, quantities, attributes, whether dimensions are read as of the event), cluster those into candidate facts and dimensions, and check two things: each mart table satisfies its pattern, and every report is derivable from the mart. Proofs show a mart is sufficient. They do not show it is a good design.

## Greenfield: a new report from a thin spec

There is no old system. The only reference is people's judgment.

```text
  state the outcome  ->  thin spec  ->  implement  ->  check  ->  show the result
         ^                                                             |
         +----------------  each objection becomes a claim  <----------+
```

Day one:

```yaml
fact_order_line:
  from: order_lines
  grain: [order_id, line_number]
  laws:
    - conserves: sum(gross_amount)
      by: [order_date]
```

The `order_lines` contract already declares `customer_id` as a non-null foreign key to `customers`. An implementor joins `customers` and filters on `status <> 'void'`. The checker returns:

```text
grain       UNKNOWN (missing assumption)
  would be proven if: customers.customer_id is unique
  example of the problem: two customers with customer_id 7
conserves   DISPROVEN
  counterexample: order_lines {status: 'void', gross_amount: 10.00}
  reason: the row is filtered out, and the spec states no exclusion
```

The first is a question for whoever knows the data. The second is a question for product: should void lines count? The answers are spec changes:

```diff
 customers:
+  primary_key: [customer_id]

 order_lines:
   columns:
+    status: {nullable: false}

 fact_order_line:
   laws:
     - conserves: sum(gross_amount)
       by: [order_date]
+      excluding: status = 'void'
```

Now both claims are Proven. The assumption list holds the three facts the join relied on: `order_lines.customer_id` is never null, every value exists in `customers`, and `customers.customer_id` is unique. Later, someone asks why a customer who moved appears under the new region for old orders:

```diff
 fact_order_line:
+  dimensions:
+    customer: {as_of: ordered_at}
```

Two cautions. Nothing fills the spec in for you, so expect it to be thin at launch and to keep growing. And do not promote a pattern in the data to a required rule unless someone confirms the business requires it.

Adding a feature to a specified pipeline is the same loop, starting from a spec diff.

## Worked example: a known anomaly

People say every customer has a segment. Some do not, because of an old outage.

**1. Write the rule as intended.**

```yaml
rules:
  - id: customer-has-segment
    description: every customer has a row in customer_segments
    on: customers
    exists: customer_segments on customer_id
    status: required
```

**2. Falsify it and profile the violations.** 4,812 of 2,310,455 customers violate it, all created in March and April 2024, all from the web source. Clustered and stopped: an incident.

**3. Get the story and choose a scope.** Use a predicate on immutable columns, or a frozen key list. Take the tightest scope that explains every violation.

**4. Write the exception.**

```diff
     status: required
+    exceptions:
+      - id: segments-gap-2024
+        scope:
+          where: created_at >= '2024-03-04' and created_at < '2024-04-19' and source = 'web'
+        reason: upstream segmentation job failed and was not backfilled
+        resolution: undecided
+        baseline: {captured: 2026-11-03, keys: baselines/segments-gap-2024.keys, count: 4812}
+        on_match: assign unknown segment
```

**5. Check that it is closed.**

```text
rule: customer-has-segment
  rows matched by scope:                 61,304
  violations inside segments-gap-2024:    4,812
  violations outside any exception:           0
```

Violations outside the scope mean the scope is wrong or there is a second anomaly. A scope matching far more rows than it has violations is wider than it needs to be.

**6. Declare handling where it happens.** The intermediate layer has no gap: every customer has a segment row, and synthetic rows are allowed only for this exception, tagged with it, one per missing customer.

**7. Let the checker push on the implementation.** The source contract now says a segment row may be missing, so an inner join is Disproven:

```text
fact_order_line
  conserves row_count    DISPROVEN
    counterexample: a customer in scope with no row in customer_segments
    reason: the inner join drops that customer's order lines
```

After handling is added, the claims are Proven. Any later rewrite that forgets the handling fails the same way.

**8. Run-time checks that follow.**

| Check | On failure |
| --- | --- |
| No violations outside the scope | The rule's policy applies. |
| Violating keys inside the scope are a subset of the baseline keys | The rule's policy applies. The gap grew. |

The count is displayed but not relied on: ten repairs and ten new breaks leave it unchanged.

**9. Both endings.**

```diff
-        resolution: undecided
+        resolution: will_fix
```

| What happens | What to do |
| --- | --- |
| Never repaired | Nothing. The exception is permanent. |
| Partly backfilled | Replace the baseline keys with the remaining ones, so repaired customers are protected. |
| Fully backfilled, history still replayed | Set `resolved_at` and `valid_for: source data as of before resolved_at`. Cases inside it are unchanged. |
| Fully backfilled, nothing replayed | Set `retired_at`. The rule is universal again. Observed cases inside it become historical, and synthetic ones get inverted expectations. |
| The gap appears elsewhere | A violation outside the scope. Start again at step 2. |

The same procedure covers duplicates in a window (handled by a declared tie-break), wrong values in a window (a correction table), and two systems disagreeing for a period (a declared winner). Something still happening, or spread thinly everywhere, is a defect or a wrong rule.

## Worked example: an upstream change

A source team announces that `customer_id` on order lines will become nullable.

```diff
 order_lines:
   columns:
-    customer_id: {nullable: false}
+    customer_id: {nullable: true}
```

```text
fact_order_line   conserves row_count    was PROVEN, now DISPROVEN
  counterexample: order_lines {order_id: 1, line_number: 1, customer_id: NULL}
  reason: the inner join to customers drops the row
17 other claims unaffected
```

The owner decides what a line with no customer means:

```diff
   dimensions:
-    customer: {as_of: ordered_at}
+    customer: {as_of: ordered_at, when_missing: unknown_member}
```

The implementor changes the join, and the claim is Proven again. The affected guarantees were known before anything shipped.

## Other uses

- **Refactoring.** If every claim is still Proven, the rewrite is acceptable. Nothing in the spec changes.
- **Choosing run-time checks.** The assumption list is the set of checks, each with the guarantees that depend on it.
- **Two reports that disagree.** The value checker proves two definitions equal or returns the row where they differ.
- **Reconciling two systems.** A law states the legal orderings, the settling window and which system wins.
- **Test data.** Cases and generated background rows assemble into an end-to-end dataset.
- **Keeping knowledge.** Provenance on each claim records why it exists.

It does not help with one-off analysis, logic that is all procedure, fuzzy matching, performance, or whether the spec itself is right.

## The spec as the authority

After cutover, or from the start in greenfield work, the spec is what "correct" means. That holds only if:

- The merge gate is enforced.
- Changes start as spec diffs.
- New reports derive from the mart. If one cannot, that is a mart change request.
- The trust ledger is visible.
- It is settled who may change the spec and how.
