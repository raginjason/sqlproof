# The validation ladder

A pipeline is validated on several data substrates, from no data at all up to full production volume. Each one is a rung on a ladder: slower and more realistic than the rung below. A user does not climb once and stop. They move up when a rung is green and come back down when a rung finds something, over and over.

The **data substrate** is the data a validation run stands on. It is the only thing that differs between rungs. The spec, the SQL and the checks are the same all the way up.

This document describes the rungs, what each can find, and the rule for moving between them.

## The rungs

```text
  rung 4   full production volume        slowest, most realistic
  rung 3   filtered production data
  rung 2   all cases assembled
  rung 1   cases, one at a time
  rung 0   proofs, no data               fastest, covers all data in principle
```

| Rung | Data substrate | What runs | Typical time |
| --- | --- | --- | --- |
| 0. Proofs | None | The checker, against the spec | Seconds |
| 1. Cases | Each case alone | Replay: input to expected output | Seconds to minutes |
| 2. Assembled cases | Every case together, with background rows | The whole pipeline end to end, laws, no-interference check | Minutes |
| 3. Filtered production | Real production rows selected by the cases' predicates, with the rows they depend on | The whole pipeline, laws, assumption checks, comparison with the old system if there is one | Minutes to hours |
| 4. Full production | Everything | The same, at volume | Hours |

Rung 3 deserves a definition. Each observed case records the predicate that found it. Run all of those predicates against production and take every row they select, plus the related rows needed to process them. A case is one example of a behavior. Filtered production is every real instance of every known behavior, and nothing else.

## Claims are SQL, execution is not

Claims in the spec are written in SQL. That does not mean any rung executes SQL, or that the pipeline is SQL.

- **Rung 0** reads the implementation and reasons about it. It needs a reader for whatever technology the implementation uses.
- **Rungs 1 to 4** run the real implementation, whatever it is, and check the tables that land. Claims are evaluated as check queries against those tables.

So a pipeline written in PySpark or a declarative framework climbs the same ladder with the same spec. If there is no reader for it yet, rung 0 returns Unknown and the claims are tested on the upper rungs without being proven. See [claims-and-implementations.md](claims-and-implementations.md).

## What each rung can find

| Rung | Finds | Cannot find |
| --- | --- | --- |
| 0. Proofs | Logic errors that hold for any data: fan-out, dropped rows, wrong derivations, missing handling | Anything the spec does not state. Whether assumptions are true. |
| 1. Cases | Wrong values in specific known situations. Plain columns that are wrong. | Situations nobody collected. |
| 2. Assembled cases | Cases interfering with each other. Totals that do not reconcile. | Variation within a behavior beyond the one example. |
| 3. Filtered production | A known behavior that has more variety than its case showed. A scope that is too narrow or too wide. Assumptions that fail on real rows. | Behaviors with no case, and so no predicate. |
| 4. Full production | Behaviors nobody knew about. Assumptions that fail rarely. Problems that only appear at volume. | Nothing further. This is reality. |

Each rung catches what the one below could not see. That is why a green rung raises confidence, and why it is not the end.

## Moving up and down

```text
        green                 green                 green                 green
   0 ---------->  1 ---------->  2 ---------->  3 ---------->  4
   ^              ^              ^              |              |
   |              |              |    finding   |    finding   |
   +--------------+--------------+<-------------+<-------------+
        every finding comes back down as a case, a rule or a fix
```

**Going up.** When a rung is green, run the next one.

**Coming down.** When a rung finds something, do not fix it there. Bring it down:

1. **Reduce it.** Find the smallest set of rows that shows the problem.
2. **Record it.** That set becomes a new observed case, or a correction to an existing one.
3. **Classify it.** Decide what kind of finding it is (see the next section).
4. **Fix it at the lowest rung that can express it.** A spec change at rung 0, a case at rung 1.
5. **Go green from the bottom.** Rerun rung 0, then rung 1, and climb again.

The rule is that every finding on a high rung leaves something behind on a low one. Otherwise the same problem can only ever be caught by the slow, expensive run, and the next rewrite will hit it again.

## What a finding means

A failure on a higher rung, when the lower rungs were green, is always one of these.

| Cause | Example | What changes |
| --- | --- | --- |
| The SQL is wrong, and nothing specified caught it | A column is wrong for a row shape no case covers | Add a case, and a rule if one generalizes. Then fix the SQL. |
| A case was too narrow | The case showed one missing segment row. Production has customers with two conflicting ones. | Adjust the case or add a sibling. Widen or split the rule. |
| A case was wrong | The expected output was confirmed against a misunderstanding. | Correct the expected output. Check the rules it supported. |
| An exception's scope was wrong | Rows outside the scope show the same anomaly. | Tighten or widen the scope, or record a second exception. |
| An assumption was false | A key declared unique has duplicates in production. | Weaken the assumption. Proofs that relied on it break and return to rung 0. |
| A new behavior | Something nobody had seen. | A new case, then triage as usual. |
| The old system was wrong | In a rewrite, the difference is the old system's bug. | Record an intentional change. Nothing else moves. |
| The checker was wrong | A claim was Proven and real data breaks it with every assumption met. | A bug in the tool. The most serious kind. Fix the rule and add a test that attacks it. |

Most findings at rung 3 are the second and fourth kind: the cases need adjusting. Most findings at rung 4 are new behaviors and false assumptions.

## A walk up and down the ladder

**Start at the bottom, from real data.**

1. Look at real data. Pull out the records that behave in a novel way.
2. Turn each into an observed case with an expected output.
3. Write the first rules and build the pipeline.
4. Run rungs 0 and 1. Some claims are Disproven and some cases fail.
5. Change the pipeline until both are green.

**Rung 2.** Assemble all the cases and run end to end. Two cases interfere: a deduplication step picks across customers. Reduce it to a two-row case, add a rule that the dedupe is per customer, fix the SQL, and go green from rung 0 upward.

**Rung 3.** Run on filtered production. The case for "customer with no segment row" passes, but 300 real customers selected by the same predicate have a segment row with a null segment code, which the case never showed.

- Come down. Capture one as a new observed case.
- The exception's handling covered a missing row, not a null code. Adjust the rule and the exception.
- Rung 0 now reports that the handling does not cover the new condition. Fix the SQL.
- Green at 0, 1, 2. Run rung 3 again. Green.

Had rung 3 passed first time, nothing would change, and there would be more reason to believe the cases represent their behaviors.

**Rung 4.** Run on everything. A key assumed unique has eleven duplicates, all from one source system.

- Come down. Capture a duplicate pair as a case.
- Classify: it is bounded and explained, so it becomes a named exception with a tie-break.
- Rung 0 reports which guarantees depended on uniqueness. Fix the SQL for those.
- Green at 0 through 3. Run rung 4 again.

**And then it continues.** Production keeps running. Each scheduled run is rung 4, and each assumption failure sends something back down.

## Why not start at the top

It is tempting to run on full production first and fix what breaks.

- **It is slow.** A loop measured in hours gets a few iterations a day. A loop measured in seconds gets hundreds.
- **Failures are hard to read.** A wrong total at volume says something is wrong, not what.
- **Nothing is kept.** A fix made against a full run leaves no case and no rule behind.
- **Agents need the fast loop.** An implementor iterating on SQL has to be able to try, fail and retry cheaply.

The ladder puts the cheap, precise checks first and saves the expensive, realistic ones for confirming.

## Why not stop at the bottom

Proofs cover all data, so why run anything else?

- **Proofs cover what was specified.** The spec is partial by design. What it does not state passes through.
- **Proofs are conditional.** They hold where the assumptions hold. Only real data shows whether they do.
- **Cases are examples.** One case stands for a behavior that may have more variety than the example.

The upper rungs are how unspecified behavior and false assumptions get discovered. The lower rungs are where those discoveries are kept.

## What stays in sync

After each trip down and back up, these agree with each other:

| Artifact | Updated when |
| --- | --- |
| Spec | A rule, assumption or exception was added or changed. |
| Cases | A finding was reduced to a case, or a case was corrected. |
| Lineage lock | A column's sources changed. |
| SQL | Always last, and only until the rungs are green again. |
| Assumption list | Regenerated from the proofs. |

The order matters. The spec and the cases change first, by a person's decision. The SQL changes after, to satisfy them.

## Relation to the three loops

[iteration-cycle.md](iteration-cycle.md) describes three loops by who owns them. The ladder describes the same activity by data substrate.

| Loop | Rungs it uses |
| --- | --- |
| Inner: implementation | 0 and 1, constantly. 2 before merging. |
| Middle: specification | Triggered by findings on any rung. Changes land at 0 and 1. |
| Outer: reality | 3 and 4. |
