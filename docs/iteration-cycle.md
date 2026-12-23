# The iteration cycle

How a project that uses sqlproof moves from day to day. [workflow.md](workflow.md) covers where a spec comes from. This document covers what happens once there is one.

## Three loops

A project runs three loops at different speeds. Each has a different owner.

| Loop | Speed | Owner | Changes | Fixed during the loop |
| --- | --- | --- | --- | --- |
| Inner: implementation | Minutes | Implementor (engineer or agent) | SQL | The spec |
| Middle: specification | Days | Spec owner | The spec | Intent |
| Outer: reality | Every run | Run-time layer and whoever is on call | Assumptions, exceptions | Nothing. Data does what it does. |

```text
            outer loop: reality
   +-----------------------------------------+
   |                                         |
   |        middle loop: specification       |
   |    +-------------------------------+    |
   |    |                               |    |
   |    |   inner loop: implementation  |    |
   |    |   +-----------------------+   |    |
   |    |   |  write SQL -> check   |   |    |
   |    |   |      ^          |     |   |    |
   |    |   |      +-- retry -+     |   |    |
   |    |   +-----------------------+   |    |
   |    |     unknown or gap -> ask     |    |
   |    +-------------------------------+    |
   |      run -> assumption fails -> learn   |
   +-----------------------------------------+
```

## Inner loop: implementation

The spec is fixed. The implementor is free.

1. Write or rewrite SQL.
2. Run the checker.
3. Read the verdicts.
4. Repeat until every claim is Proven or deliberately accepted.

| Verdict | Next step |
| --- | --- |
| Proven | Done. Merge when everything is proven. |
| Disproven | Read the counterexample. Fix the SQL and try again. |
| Unknown | Rewrite in a form the checker follows, or escalate to the middle loop. |

The strictness of the spec is what makes this loop loose. Nothing about how the SQL is written needs approval, because what it must achieve is pinned exactly.

This loop is safe to hand to an agent. It can restructure, optimize and retry as often as it likes, because it cannot edit the spec and it cannot merge a Disproven result. See [implementation-freedom.md](implementation-freedom.md).

An implementor leaves the inner loop in two ways: everything is proven, or it has a question the spec does not answer.

## Middle loop: specification

Questions from the inner loop land here. Each is a requirements question aimed at a person.

| What came up | Typical question | Outcome |
| --- | --- | --- |
| A counterexample that looks legitimate | "A NULL status drops the row. Should it?" | Tighten the source contract, or change the law. |
| Unknown for lack of an assumption | "Nothing says this key is unique. Is it?" | Add an assumption, to be checked at run time. |
| Unknown for unsupported SQL | "The checker cannot follow this." | Rewrite, extend the checker, or accept as tested only and record it on the trust ledger. |
| Someone objects to the output | "Cancelled orders should not count." | Add a rule. |
| Two rules cannot both hold | "These conflict. Which is right?" | A decision, recorded with its reason. |

Every spec change is a diff with a review. The checker then lists which existing proofs stop holding. That list is the work order for the next pass through the inner loop.

Spec changes come in two kinds:

- **Strengthening** adds a guarantee or removes an assumption. Existing SQL may no longer pass.
- **Weakening** removes a guarantee or adds an assumption or exception. Existing SQL still passes, but downstream consumers that relied on the old guarantee may not.

Both directions are computed by the checker, not judged by eye.

## Outer loop: reality

Each run tests the assumption list against real data.

| What happened | Outcome |
| --- | --- |
| All assumptions held | The proofs apply to this run. |
| An assumption failed for some rows | The affected guarantees are named. The declared policy applies: halt, quarantine or flag. |
| A reconciliation item aged past its window | A violation to investigate. |
| A violation is understood and bounded | It becomes a named exception, through the middle loop. |
| A violation shows the assumption was wrong | The assumption is weakened, through the middle loop. Proofs that depended on it break and go back to the inner loop. |

The outer loop is how the spec stays honest. Nothing discovered in production is fixed with a patch alone. It also becomes a line in the spec.

## How a spec matures

A spec starts thin and grows by objection.

| Stage | Spec contains | Checker mostly says |
| --- | --- | --- |
| First day | Endpoint contracts and a grain | Unknown, with a list of missing assumptions |
| First weeks | Assumptions, measures, a few laws | Proven and Disproven. Unknowns shrink. |
| Steady state | Patterns, laws, named exceptions, stated rules | Proven, with a stable assumption list |
| Under change | A spec diff | The exact proofs that break |

Early Unknown verdicts are useful. Each one names something nobody has decided yet.

## A worked cycle

1. **Spec, first draft.** `fact_order_line` has grain `(order_id, line_number)` and conserves `sum(gross_amount)` by day.
2. **Inner loop.** An agent writes a join to `customers`. Verdict: Unknown. "Nothing declares `customers.customer_id` as a key, so fan-out cannot be ruled out."
3. **Middle loop.** The spec owner confirms it is a key and adds it to the source contract.
4. **Inner loop.** Grain is now Proven, with `customers.customer_id is unique` on the assumption list. Conservation is Disproven: `status <> 'void'` drops rows with a NULL status.
5. **Middle loop.** Should NULL status rows count? The owner says status is never null. That becomes an assumption.
6. **Inner loop.** Everything is Proven. Merge.
7. **Outer loop, weeks later.** A run finds NULL statuses from one upstream source during a single week. The conservation guarantee is flagged for those rows.
8. **Middle loop.** The cause is a known upstream incident that will not be backfilled. It becomes a named exception with a scope and handling.
9. **Inner loop.** The exception requires handling the SQL does not have. The checker says so. The agent adds it, and everything is Proven again.

At no point did anyone review the SQL line by line. People decided what should be true. The checker decided whether it was.

## What this replaces

| Without sqlproof | With sqlproof |
| --- | --- |
| Review the SQL diff by eye | Review the spec diff. The checker reviews the SQL. |
| Tests on data that exists | Proofs for all data that meets the assumptions |
| "It passed, ship it" | "It is proven, given these assumptions, which we test every run" |
| A production surprise becomes a patch | A production surprise becomes a spec line and a patch |
| Refactors are risky | Refactors are free if the proofs still hold |
