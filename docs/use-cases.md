# Use cases

Concrete situations where sqlproof is meant to help, written from the user's side. Each one says what the situation is, what usually happens today, what the user writes and what they get back.

Most of them also show how the spec changes over time, as a diff. Lines starting with `+` are added and lines starting with `-` are removed. The spec is meant to change this way: in small, reviewable steps, each prompted by something that was discovered, decided or repaired.

> Nothing here is implemented. These describe the intended behavior. The [table at the end](#what-each-use-case-needs) maps each use case to the capability it depends on.

## Contents

1. [Gating agent-written SQL](#1-gating-agent-written-sql)
2. [Refactoring a model without fear](#2-refactoring-a-model-without-fear)
3. [Rewriting an existing system](#3-rewriting-an-existing-system)
4. [Building a new report from a thin spec](#4-building-a-new-report-from-a-thin-spec)
5. [Writing down a known anomaly](#5-writing-down-a-known-anomaly)
6. [Reconciling two systems](#6-reconciling-two-systems)
7. [Seeing what an upstream change breaks](#7-seeing-what-an-upstream-change-breaks)
8. [Deciding what to check at run time](#8-deciding-what-to-check-at-run-time)
9. [Finding two definitions of one metric](#9-finding-two-definitions-of-one-metric)
10. [Designing a mart from the reports it must serve](#10-designing-a-mart-from-the-reports-it-must-serve)
11. [Protecting history from reruns and late data](#11-protecting-history-from-reruns-and-late-data)
12. [Guarding a measure against bad aggregation](#12-guarding-a-measure-against-bad-aggregation)
13. [Answering "can I trust this number?"](#13-answering-can-i-trust-this-number)
14. [Building test data that covers every known case](#14-building-test-data-that-covers-every-known-case)
15. [Keeping knowledge when people move on](#15-keeping-knowledge-when-people-move-on)

## 1. Gating agent-written SQL

**Situation.** Agents write most of the transformation SQL. They produce more than anyone can read, and a plausible-looking query can be wrong in ways a reviewer misses.

**Today.** Someone skims the diff, the tests pass on yesterday's data, and it merges.

**With sqlproof.** The checker runs in CI. A pull request cannot merge while any claim is Disproven. The agent cannot edit the spec.

```text
PR #412  fact_order_line
  grain (order_id, line_number)          PROVEN
  conserves sum(gross_amount) by day     DISPROVEN
    counterexample: order line whose customer has no segment row
    reason: inner join to customer_segments drops the line
```

The agent reads the counterexample, fixes the join and pushes again. A person reviews only if the agent proposes a spec change.

**You write:** the spec, once. **You get:** a judge that does not get tired, and a reason with every rejection.

**How the spec changes.** It does not. The agent changes the SQL until it passes. The only time the spec moves is when the counterexample turns out to be legitimate, and that is a person's decision:

```diff
 fact_order_line:
   grain: [order_id, line_number]
   laws:
-    - conserves sum(gross_amount) by order_date from order_lines
+    - conserves sum(gross_amount) by order_date from order_lines
+      excluding: status = 'void'          # decided: voided lines do not count
```

## 2. Refactoring a model without fear

**Situation.** A model is slow or unreadable. Someone wants to split it into stages, pre-aggregate, or replace a self-join with a window function.

**Today.** The rewrite is compared with the old output on a sample. Differences are argued about. Risky rewrites are avoided, so the model stays bad.

**With sqlproof.** If every claim is still Proven after the rewrite, the rewrite is acceptable. There is nothing to compare, because both versions were judged against the same guarantees.

**You write:** nothing new. **You get:** refactoring as a routine activity. See [implementation-freedom.md](implementation-freedom.md).

**How the spec changes.** It does not, and that is the point. A refactor that needs a spec change is not a refactor. The lineage lock is also untouched, because the same sources feed the same columns.

## 3. Rewriting an existing system

**Situation.** A pipeline is being rebuilt on a new platform or in a new structure. The old one is the only full record of what "correct" means, including behavior nobody remembers deciding.

**Today.** Old and new outputs are diffed until they match. That copies the old system's bugs into the new one, and the definition of correct disappears when the old system is switched off.

**With sqlproof.** Collected cases and stated truths become a spec. The new SQL is proven against it. Old and new are still compared, and every difference is sorted: the old system was wrong, the data did something unexpected, or the spec was missing a rule.

**You write:** contracts, rules, exceptions and cases, growing as the comparison surfaces gaps. **You get:** a definition of correct that outlives the old system. See [iteration-cycle.md](iteration-cycle.md#brownfield-rewriting-an-existing-system).

**How the spec changes.** It grows with each round of comparison. First draft, from what people said:

```yaml
fact_order_line:
  grain: [order_id]
  measures:
    net_amount: {expr: gross_amount - discount_amount}
```

After the first comparison shows orders with several lines, and refunds missing from the new totals:

```diff
 fact_order_line:
-  grain: [order_id]
+  grain: [order_id, line_number]         # case C-0031: orders have many lines
   measures:
-    net_amount: {expr: gross_amount - discount_amount}
+    net_amount: {expr: gross_amount - discount_amount - refund_amount}   # case C-0044
```

After a difference that turns out to be a bug in the old system:

```diff
+intentional_changes:
+  - id: IC-003
+    what: old system double counted lines amended on the same day
+    decided_by: <person>
+    cases: [C-0052]
```

## 4. Building a new report from a thin spec

**Situation.** Product wants a new report and has described it in a sentence. Nobody has written requirements, and nobody will until they see a number they disagree with.

**Today.** An engineer guesses, ships, and learns the requirements from complaints.

**With sqlproof.** Start with the grain and whatever is certain. The checker's Unknown verdicts become the requirements questions:

```text
report_daily_revenue
  one row per (order_date, region)       UNKNOWN
    nothing declares customers.customer_id as a key,
    so fan-out cannot be ruled out
```

"Is customer id unique?" goes to the person who knows. Each objection to the output becomes a rule.

**You write:** a few lines at first. **You get:** requirements gathered by the tool asking pointed questions, and recorded where they are enforced.

**How the spec changes.** Day one:

```yaml
report_daily_revenue:
  grain: [order_date, region]
```

After the checker asks whether customer id is unique, and the owner confirms it:

```diff
 customers:
+  primary_key: [customer_id]
```

After product sees the first output and says cancelled orders should not count:

```diff
 report_daily_revenue:
   grain: [order_date, region]
+  measures:
+    revenue:
+      expr: sum(net_amount)
+      excluding: order_status = 'cancelled'
```

After someone asks why a customer who moved shows up under the new region for old orders:

```diff
 report_daily_revenue:
   grain: [order_date, region]
+  dimensions:
+    customer: {as_of: ordered_at}
```

## 5. Writing down a known anomaly

**Situation.** Everyone knows that some customers have no segment because of an old outage. The workaround lives in one query and in two people's heads.

**Today.** The next rewrite loses the workaround. Reports quietly drop those customers until someone notices.

**With sqlproof.** The rule is written as intended, and the gap becomes a named exception with a scope, a reason and declared handling. Any SQL that forgets the handling fails.

**You write:** one rule and one exception. **You get:** an anomaly that cannot be forgotten, plus run-time checks that it never grows. See [anomaly-to-spec.md](anomaly-to-spec.md).

**How the spec changes.** The rule as people state it:

```yaml
rule: every customer has a row in customer_segments
status: required
```

After history shows 4,812 violations clustered in a six-week window:

```diff
 rule: every customer has a row in customer_segments
 status: required
+exceptions:
+  - id: segments-gap-2024
+    scope:
+      where: created_at >= '2024-03-04' and created_at < '2024-04-19' and source = 'web'
+    reason: upstream segmentation job failed and was not backfilled
+    resolution: undecided
+    baseline_count: 4812
+    on_match: assign unknown segment
```

After the source team commits to a backfill:

```diff
-    resolution: undecided
+    resolution: will_fix
```

Part way through the backfill:

```diff
-    baseline_count: 4812
+    baseline_count: 1905
```

After it completes, if history is still replayed against old source snapshots:

```diff
-    resolution: will_fix
-    baseline_count: 1905
+    resolution: resolved
+    resolved_at: 2027-02-11T14:30:00Z
+    baseline_count: 0
+    applies_to: source data as of before resolved_at
```

Or, if nothing ever reads the old data again, the exception is deleted and the rule is universal:

```diff
 rule: every customer has a row in customer_segments
 status: required
-exceptions:
-  - id: segments-gap-2024
-    ...
```

## 6. Reconciling two systems

**Situation.** An order system and a ledger record the same events. They disagree sometimes: one is late, one is corrected by hand, one was down for an hour.

**Today.** A reconciliation query runs nightly and produces a list nobody can interpret, because normal lag and real errors look the same.

**With sqlproof.** A law states how records link, which orderings are legal, how long a mismatch may last and which system wins for each attribute. The checker verifies the mart never assumes the two agree. At run time, mismatches inside the settling window are open items, and older ones are violations.

**You write:** one law file between the two contracts. **You get:** a clear line between normal disagreement and error.

**How the spec changes.** First version, from what people believe:

```yaml
law: order-ledger-reconciliation
between: [orders, ledger_entries]
link: orders.order_id = ledger_entries.reference_id
orderings:
  - order_closed before ledger_posted
settles_within: 1 day
```

After the open items list shows the ledger sometimes posts first, and that settlement takes up to three days around month end:

```diff
 orderings:
   - order_closed before ledger_posted
+  - ledger_posted before order_closed     # observed, legal
-settles_within: 1 day
+settles_within: 3 days
```

After the first real disagreement on amounts forces a decision:

```diff
+on_disagreement:
+  amount: ledger wins
+  status: orders wins
```

After one system is offline for an hour and its transactions never reach the other:

```diff
+exceptions:
+  - id: ledger-outage-2027-03
+    scope:
+      where: order_closed_at >= '2027-03-09T14:00Z' and order_closed_at < '2027-03-09T15:10Z'
+    reason: ledger unavailable, entries not persisted
+    resolution: will_fix
+    on_match: flag as unreconciled, exclude from settled totals
```

## 7. Seeing what an upstream change breaks

**Situation.** A source team announces that `customer_id` on orders will become nullable next month.

**Today.** Someone greps for the column, guesses which models care, and finds the rest in production.

**With sqlproof.** Change the assumption in the source contract and run the checker.

```text
assumption removed: order_lines.customer_id is never null

  fact_order_line    conserves row count          no longer PROVEN
  fact_order_line    customer resolved as of      no longer PROVEN
  report_by_region   derivable from mart          no longer PROVEN
  17 other claims    unaffected
```

**You write:** a one-line spec change. **You get:** the exact list of affected guarantees before anything ships, which is also the work order.

**How the spec changes.** The announced change, applied to the source contract:

```diff
 order_lines:
   columns:
-    customer_id: {type: bigint, nullable: false}
+    customer_id: {type: bigint, nullable: true}
```

The checker lists what breaks. The owner then decides what a line with no customer should mean, and states it:

```diff
 fact_order_line:
   dimensions:
-    customer: {as_of: ordered_at}
+    customer:
+      as_of: ordered_at
+      when_missing: unknown member         # decided: keep the line
```

The implementor changes the join to match, and the three claims are Proven again.

## 8. Deciding what to check at run time

**Situation.** The platform enforces almost no constraints. There are hundreds of things one could test on every run, and no way to tell which matter.

**Today.** Teams either test very little or accumulate a large, slow suite of checks whose purpose nobody remembers.

**With sqlproof.** The checker emits the assumption list: the facts the proofs relied on and the platform does not enforce. That is the minimal set of run-time checks, and each one names the guarantees that depend on it.

**You write:** nothing extra. **You get:** a short list of checks that each have a stated reason to exist.

**How the list changes.** It is generated, not written, and it moves with the SQL and the platform. Before:

```yaml
# assumptions.generated.yaml
- id: A-01
  assume: order_lines.customer_id is never null
  needed_by: [fact_order_line.row_conservation]
- id: A-02
  assume: customers.customer_id is unique
  needed_by: [fact_order_line.grain, fact_order_line.row_conservation]
```

After the platform starts enforcing `NOT NULL` on that column, and a new join to `products` is added:

```diff
-- id: A-01
-  assume: order_lines.customer_id is never null
-  needed_by: [fact_order_line.row_conservation]
 - id: A-02
   assume: customers.customer_id is unique
   needed_by: [fact_order_line.grain, fact_order_line.row_conservation]
+- id: A-03
+  assume: products.product_id is unique
+  needed_by: [fact_order_line.grain]
```

## 9. Finding two definitions of one metric

**Situation.** Two reports both show "net revenue" and the totals differ slightly. Each team believes theirs is right.

**Today.** Weeks of meetings comparing queries by eye.

**With sqlproof.** The checker compares the two definitions and returns the row where they differ:

```text
net_revenue: report_finance vs report_sales   NOT EQUAL
  differs on: {gross: 100.00, discount: 10.00, refund: NULL}
  finance gives NULL, sales gives 90.00
```

**You write:** the two definitions, which already exist in the reports. **You get:** one concrete row to put in front of whoever decides.

**How the spec changes.** Before, each report carries its own definition:

```yaml
report_finance:
  measures:
    net_revenue: {expr: gross - discount - refund}
report_sales:
  measures:
    net_revenue: {expr: gross - discount - coalesce(refund, 0)}
```

After finance and sales agree that a missing refund means zero:

```diff
+measures:
+  net_revenue:
+    expr: gross - discount - coalesce(refund, 0)
+    decided_by: <person>
+    cases: [C-0101]                       # the row where the two differed
+
 report_finance:
   measures:
-    net_revenue: {expr: gross - discount - refund}
+    net_revenue: {use: net_revenue}
 report_sales:
   measures:
-    net_revenue: {expr: gross - discount - coalesce(refund, 0)}
+    net_revenue: {use: net_revenue}
```

## 10. Designing a mart from the reports it must serve

**Situation.** There are sources and there are reports, with nothing designed in between. A mart is needed.

**Today.** A mart is designed from experience and tested by rebuilding the reports on top of it.

**With sqlproof.** Each report's requirements are extracted: grain, measures, attributes, time semantics. A candidate mart is then checked for two things: each mart table satisfies its pattern, and every report is derivable from the mart alone.

**You write:** mart contracts as the design evolves. **You get:** proof that the design is sufficient, and a list of mart columns no report uses. See [workflow.md](workflow.md#reverse-engineering-a-mart).

**How the spec changes.** First candidate, from the first two reports:

```yaml
fact_orders:
  pattern: transaction_fact
  grain: [order_id]
  measures:
    gross_amount: {additive: true}
```

After a third report needs revenue by product, which cannot be derived from one row per order:

```diff
-fact_orders:
+fact_order_line:
   pattern: transaction_fact
-  grain: [order_id]
+  grain: [order_id, line_number]
   measures:
     gross_amount: {additive: true}
+  dimensions:
+    product: {}
```

After the checker reports a mart column no report uses:

```diff
 fact_order_line:
   columns:
-    warehouse_code: {}
+    warehouse_code: {speculative: true}    # kept on purpose, no consumer yet
```

## 11. Protecting history from reruns and late data

**Situation.** A fact looks up the customer's current region. When a customer moves, last year's regional totals change on the next rebuild.

**Today.** Someone notices a historical report no longer matches an archived copy.

**With sqlproof.** A stability law says final rows do not change. The checker shows that a later update to `customers` alters an already-final output row, and names the join responsible.

**You write:** one law, or an `as_of` on the dimension. **You get:** a guarantee that reruns and backfills leave history alone.

**How the spec changes.**

```diff
 fact_order_line:
   grain: [order_id, line_number]
   dimensions:
-    customer: {}
+    customer: {as_of: ordered_at}
+  laws:
+    - stable: rows with order_date before the run window do not change
```

Later, when finance asks for one report that deliberately shows orders under the customer's current region:

```diff
+report_orders_by_current_region:
+  dimensions:
+    customer: {as_of: now}                 # stated on purpose, not an accident
+  laws:
+    - not stable                           # history is expected to move
```

## 12. Guarding a measure against bad aggregation

**Situation.** A daily balance snapshot is summed across a month in a dashboard query. The number is thirty times too large and looks plausible enough to survive.

**Today.** Caught, if at all, by someone who knows the business.

**With sqlproof.** The measure is declared additive across accounts and not across time. Any SQL that sums it across snapshot dates is rejected.

**You write:** one line on the measure. **You get:** a class of error that cannot be reintroduced.

**How the spec changes.**

```diff
 fact_account_snapshot:
   grain: [account_id, snapshot_date]
   measures:
-    balance: {}
+    balance:
+      additive: [account_id]
+      non_additive: [snapshot_date]
+      across_time: last                    # month-end balance is the last snapshot
```

## 13. Answering "can I trust this number?"

**Situation.** An executive asks whether a figure in a report is reliable. An auditor asks how it was derived.

**Today.** The honest answer is "probably", followed by a week of investigation.

**With sqlproof.** Every row is in one of three states, and the trust ledger lists what was relied on without proof.

```text
report_daily_revenue, 2027-03-14
  proven     99.2% of rows
  excepted    0.7%   (segments-gap-2024)
  open        0.1%   (ledger reconciliation, under 3 days old)
```

**You write:** nothing extra. **You get:** a specific answer, with the exceptions named.

**How the picture changes.** Nothing is written here. The report is generated from the spec and each run, so it moves as exceptions are added and resolved:

```diff
 report_daily_revenue, 2027-03-14
-  proven     99.2% of rows
-  excepted    0.7%   (segments-gap-2024)
+  proven     99.9% of rows
+  excepted    0.0%   (segments-gap-2024 resolved 2027-02-11)
   open        0.1%   (ledger reconciliation, under 3 days old)
```

## 14. Building test data that covers every known case

**Situation.** The team has collected hundreds of real examples over the years. They are tested one at a time, if at all, and development environments use whatever sample of production happens to be around.

**Today.** Edge cases interact in production in ways no test exercised.

**With sqlproof.** Observed cases keep their real keys. A generator adds synthetic cases and ordinary background rows from the spec. Everything is combined into one dataset, the pipeline runs end to end, and each case must give the same result as it did alone.

**You write:** case records with links to rules. **You get:** an end-to-end regression suite, and a finding whenever cases interfere with each other. See [cases.md](cases.md#assembling-every-case-into-one-dataset).

**How a case record changes.** Imported from the existing collection:

```yaml
id: C-0142
kind: observed
title: Customer created during the segmentation outage
triage: unclassified
state: current
data: cases/C-0142/
```

After triage links it to the exception it witnesses:

```diff
-triage: unclassified
+triage: lifted
 state: current
+links:
+  - {exception: segments-gap-2024, role: inside}
+  - {law: conserves row count, role: supports}
```

After a synthetic counterpart is made so the example can be shared:

```yaml
id: C-0318
kind: synthetic
modeled_on: C-0142
triage: example_only
state: current
```

After the source is backfilled, the observed case becomes a record of the past, and the synthetic one is left alone:

```diff
 id: C-0142
 triage: lifted
-state: current
+state: historical
+source_changed:
+  at: 2027-02-11T14:30:00Z
+  detected: 2027-02-12T06:00:00Z
+  how: backfill
```

If the exception is then removed, the synthetic case stays and its expectation flips:

```diff
 id: C-0318
-expects: order lines kept, segment = unknown
+expects: flagged as a violation of "every customer has a segment row"
```

## 15. Keeping knowledge when people move on

**Situation.** One engineer knows why the pipeline does what it does. The reasons are in their head, in old chat threads and in comments that have drifted from the code.

**Today.** When that person leaves, the reasons leave with them. The code remains, with its workarounds unexplained.

**With sqlproof.** Each rule records where it came from, each exception records its story, and each case links to the rule it grounds. The spec is the explanation, and it cannot drift from the SQL because the SQL is checked against it.

**You write:** provenance as you go. **You get:** documentation that is enforced.

**How the spec changes.** A rule as first written:

```yaml
rule: an order line's net amount is never negative
status: required
```

After someone asks why, and the answer is written down while the person who knows is still around:

```diff
 rule: an order line's net amount is never negative
 status: required
+because: refunds above the line total are booked as separate credit notes
+decided_by: <person>
+decided_on: 2027-01-20
+record: <decision record>
+cases: [C-0077, C-0078]
```

## How these fit together

Several of these use cases are steps on one path. A team starts from real data, turns novel records into cases, builds the pipeline and gets it green on proofs and cases. It then runs on filtered production data, then on full volume, coming back down each time something is found. [validation-ladder.md](validation-ladder.md) describes that movement.

## Where it does not help

- **One-off analysis.** A query run once does not justify a spec.
- **Logic that is all procedure.** If the only way to state a rule is the algorithm itself, it stays a stated rule with tests.
- **Fuzzy matching and judgment.** Deciding that two accounts are the same person has no formula.
- **Performance.** The checker says nothing about cost or speed.
- **Whether the spec is right.** It proves the SQL meets the spec. It cannot tell you the spec says what the business meant.
- **Anything outside the supported SQL subset.** Those claims come back Unknown.

## What each use case needs

| Use case | Depends on | Roadmap stage |
| --- | --- | --- |
| 1. Gating agent-written SQL | Structural checker, CI integration | v0 |
| 2. Refactoring | Structural checker, value checker | v0, v0.5 |
| 3. Rewriting an existing system | Cases, exceptions, value checker | Later |
| 4. New report from a thin spec | Structural checker, useful Unknown messages | v0 |
| 5. Known anomaly | Exceptions | Later |
| 6. Reconciling two systems | Laws between datasets, settling windows | Later |
| 7. Upstream change impact | Structural checker, assumption tracking | v0 |
| 8. Run-time checks | Assumption list | v0 |
| 9. Two definitions of one metric | Value checker | v0.5 |
| 10. Mart from reports | Derivability law | Later |
| 11. Protecting history | Stability law, as-of pattern | Later |
| 12. Measure aggregation | Additivity safety | v0.5 |
| 13. Trusting a number | Row states, trust ledger, run-time layer | Later |
| 14. Test data from cases | Case format, assembly, a generator | Later |
| 15. Keeping knowledge | Provenance fields | Any |
