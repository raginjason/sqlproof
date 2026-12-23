# The iteration cycle

How a project that uses sqlproof moves from day to day: the three loops every project runs, then how those loops play out in a brownfield rewrite and in greenfield feature development. [workflow.md](workflow.md) goes deeper on where a spec comes from.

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

## Moving up and down the ladder

The three loops describe who owns each kind of change. A second view of the same activity is how much data it runs on: proofs with no data, then single cases, all cases assembled, filtered production data and full production volume. A user climbs when a rung is green and comes back down when a rung finds something. Every finding on a high rung is reduced to a case or a rule on a low one before climbing again.

See [validation-ladder.md](validation-ladder.md).

## How a spec matures

What is not specified passes through. The checker accepts any behavior the spec is silent about, so a spec starts thin and grows by objection. The more a pipeline is exercised, the more of it gets specified.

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

## Brownfield: rewriting an existing system

The old system exists, runs and is the only full record of what "correct" has meant. The aim is a new implementation whose behavior is pinned by a spec instead of by the old code.

```text
  harvest evidence  ->  draft spec  ->  implement  ->  check  ->  compare with old
        ^                                                              |
        |                                                              v
        +--------------------  classify each difference  <-------------+
```

| Step | What happens | Who |
| --- | --- | --- |
| 1. Harvest | Collect what is known: edge cases with expected outputs, existing reports, old SQL, tribal rules. Import the cases with identities. See [cases.md](cases.md). | Engineer, with agents reading the old code |
| 2. Draft the spec | Write endpoint contracts. Lift edge cases into rules. Record stated truths together with their known exceptions. Start with the claims people care most about. | Spec owner |
| 3. Falsify | Run each rule against history. Counterexamples refine the rule or reveal an exception nobody mentioned. See [anomaly-to-spec.md](anomaly-to-spec.md). | Agent, reviewed by the spec owner |
| 4. Implement | Write the new SQL in whatever shape suits the new platform. It does not have to resemble the old code. | Engineer or agent |
| 5. Check | Inner loop until every stated claim is Proven. | Engineer or agent |
| 6. Compare | Run old and new on the same data and diff the results. | Automated |
| 7. Classify | Sort every difference into one of three piles (below). | Agent proposes, a person confirms |
| 8. Repeat | Until the remaining differences are all recorded as intentional. | |
| 9. Cut over | Freeze reference inputs and outputs. Assemble all cases into one end-to-end dataset as the standing reference. The spec becomes the authority. | |

The three piles for a difference:

| Pile | Meaning | Result |
| --- | --- | --- |
| Old system was wrong | A bug the rewrite should not reproduce. | Recorded as an intentional change. |
| Data did something unexpected | A fact about the sources nobody had written down. | A new assumption or a named exception. |
| New SQL is wrong | And every proof passed. | The spec had a hole. Add the missing rule, then fix the SQL. |

The third pile is the important one. In a brownfield rewrite the old system exercises the pipeline for you. Every difference that slips past the proofs marks something that was unspecified and passed through. Comparing against the old system is how the spec gets filled in quickly, before cutover removes the reference.

What changes at cutover:

- Before, the old system is the reference and the spec is a hypothesis about it.
- After, the spec is the reference. New work follows the greenfield loop.

See [workflow.md](workflow.md) for more on lifting edge cases, reverse engineering a mart and what to capture before decommissioning.

## Greenfield: developing a new feature

There is no old system to compare against. The spec is built from intent, and the only reference is people's judgment.

```text
  state the outcome  ->  thin spec  ->  implement  ->  check  ->  show the result
         ^                                                             |
         |                                                             v
         +----------------  each objection becomes a rule  <-----------+
```

| Step | What happens | Who |
| --- | --- | --- |
| 1. State the outcome | Describe the report or table wanted. A sentence is enough to start. | Product or domain engineer |
| 2. Thin spec | Write the output's grain and the few claims that are already certain. Reference existing source contracts, or write minimal ones. | Spec owner |
| 3. Implement | Write SQL that produces the output. | Engineer or agent |
| 4. Check | The checker returns verdicts. Early on, expect Unknown with a list of missing assumptions. | Automated |
| 5. Answer the questions | Each Unknown is a requirements question: "Is this key unique?" "May a NULL status drop the row?" Answers go into the spec. | Spec owner |
| 6. Show the result | Put real output in front of the people who asked for it. | Engineer |
| 7. Collect objections | "Cancelled orders should not count." Each objection becomes a rule. | Spec owner |
| 8. Repeat | Until the claims are Proven and nobody objects. | |
| 9. Ship | With the assumption list wired into run-time checks. | |

Two things are different from brownfield:

- **Nothing fills the spec in for you.** Without an old system, the pipeline is exercised only by the checker's questions, by reviewers and later by production. Expect the spec to be thinner at launch and to keep growing afterwards.
- **Beware of patterns in the data.** With no reference, it is tempting to promote whatever the data happens to show into a rule. Keep required rules for things the business says must hold, and treat observed regularities as incidental until someone confirms them.

Adding a feature to an existing, specified pipeline is the same loop with one extra step at the start: write the spec diff first. The checker reports which existing proofs the change breaks, and that list scopes the work before any SQL is written.

## Brownfield and greenfield side by side

| | Brownfield rewrite | Greenfield feature |
| --- | --- | --- |
| Reference for "correct" | The old system, until cutover | People's judgment |
| Spec starts from | Edge cases, reports, old behavior | A stated outcome |
| What exercises the pipeline | Comparison with the old system, history | Checker questions, reviewers, production |
| Main risk | Copying the old system's bugs into the spec | Promoting accidents in the data to rules |
| Spec at launch | Fairly full | Thin, and expected to grow |
| Ends when | Differences are all intentional | Claims are proven and nobody objects |

In both, what is not specified passes through, and the spec grows as the pipeline is exercised.

## What this replaces

| Without sqlproof | With sqlproof |
| --- | --- |
| Review the SQL diff by eye | Review the spec diff. The checker reviews the SQL. |
| Tests on data that exists | Proofs for all data that meets the assumptions |
| "It passed, ship it" | "It is proven, given these assumptions, which we test every run" |
| A production surprise becomes a patch | A production surprise becomes a spec line and a patch |
| Refactors are risky | Refactors are free if the proofs still hold |
