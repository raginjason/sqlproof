# Workflow

How a spec gets written, how it is validated, and how it becomes the authority. This document describes the process around the checker. Most of it is practice, not tooling. For the day-to-day loops once a spec exists, see [iteration-cycle.md](iteration-cycle.md).

## Roles

| Role | Does | Does not |
| --- | --- | --- |
| Spec owner (product or domain engineer) | Writes and approves rules, exceptions and laws. | Need to read solver output or the IR. |
| Implementor (engineer or agent) | Writes SQL in any shape. | Edit the spec or the checker. |
| Checker | Returns verdicts and the assumption list. | Make judgment calls. |
| Run-time layer | Tests assumptions against real data. | Re-test what was proved. |

Agents can draft spec changes. A person approves them, because the spec is what everything else is judged against.

## Writing a spec from edge cases

This is the path for reworking an existing system where edge cases and their expected outputs have already been collected.

1. **Collect** the cases with their expected outputs.
2. **Generalize** each case into a rule.
3. **Validate** the rule set.
4. **Design** against it, rejecting any candidate design that cannot satisfy a rule.

Each case is triaged into one of three roles:

| Role | Example |
| --- | --- |
| Lifted into a property | "An order can be amended" becomes "the key is order id plus version." |
| Kept as a golden test | A specific input and output for logic the property system cannot express. |
| Turned into a run-time policy | Bad source data defines an assumption and what happens on violation. |

Every case should trace to a rule, a test or a policy. A case that maps to nothing is a hole in the spec. [cases.md](cases.md) describes how to record that trace.

### Validating the rules

Generalizing from one example is the risky step, because one example fits many rules.

- **Falsify against history.** Run each rule over all available data. A counterexample means the rule is too broad or there is an edge case nobody collected.
- **Check for contradictions.** Ask the solver whether all rules can hold at once. Two that conflict mean two parts of the old system disagreed, which is a decision to make.
- **Replay the cases.** The rule set must reproduce the expected output of every case it came from.
- **Watch the ratio.** A rule that explains one case is probably the case restated. One that explains ten is a real generalization.

When counterexamples to a stated truth cluster in a time window or a source, there is probably an exception with a story behind it. When they are scattered, the stated truth is wrong. [anomaly-to-spec.md](anomaly-to-spec.md) covers what to do next, step by step.

### Rules drive design

Most edge cases are facts about what source data can do. They become assumptions, and they force design choices:

- "An order can be reversed" forces the grain to include a version, or an accumulating fact.
- "A customer's region can change mid-order" forces an as-of dimension lookup.
- "Events arrive up to three days late" forces a restatement policy.

### Defining normal

Edge cases describe unusual paths. The normal path needs rules too.

- **Normal behavior** is provable. It comes from patterns, measure definitions, laws and report requirements. Candidates can be mined by profiling history for keys, dependencies, ranges and cardinalities.
- **Normal shape** is not provable: volumes, null rates, distributions. It belongs in run-time monitors.

Mined rules must be sorted into required and incidental. Promoting an incidental regularity to a required rule makes the spec reject legitimate data later.

## Reverse engineering a mart

This is the path when sources and reports exist but no mart does.

Sources and reports are the fixed endpoints. A mart design is a set of intermediate contracts chosen so that two things can be proved:

- **Sources to mart:** each mart table satisfies its pattern.
- **Mart to report:** every report is derivable from the mart alone.

Steps:

1. Lower each report's SQL to the IR.
2. Extract what each report requires: grain, measures and how they aggregate, attributes, join paths, and whether dimensions are read as of the event or as of now.
3. Cluster across reports. Measures from the same source at the same grain form a candidate fact. Shared attributes form a candidate conformed dimension.
4. Find the atomic grain from which every report on that process can be rolled up.
5. Check derivability for each report.

Step 3 surfaces conflicts. If two reports compute the same named measure differently, the solver either proves the definitions equal or returns the row where they differ.

Proofs show a mart is sufficient and sound. They do not show it is a good design. Two cheap checks narrow the field:

- No measure is defined twice.
- Every mart column is used by a report or flagged as speculative.

## Migrating with an oracle

While the old system still runs, it is an oracle: run old and new on the same data and compare. Every difference lands in one of three piles.

| Pile | Result |
| --- | --- |
| The old system was wrong | An intentional change, recorded. |
| The data did something unexpected | A new assumption or a named exception. |
| The new SQL is wrong | If every proof passed, the spec was missing a rule. Add it. |

The oracle has limits that the spec does not:

- It inherits the old system's bugs.
- It covers only data that has been seen.
- It gives a pass or fail without a reason.
- It disappears when the old system is decommissioned.

Diff classification is a migration activity and stays outside the core tool. The core provides the places the answers land: exceptions, assumptions and a provenance field on every rule.

### Before decommissioning

Capture what only the old system can provide:

- Frozen input and output pairs for representative periods.
- Reconciliation totals by day and by key dimensions.
- Distribution profiles for the run-time monitors.

## Starting from nothing

The same loop works without an oracle.

1. Start with a rough description of a report.
2. An implementor writes SQL.
3. The checker reports what it cannot prove. "Nothing says customer id is unique, so this total cannot be guaranteed" is a requirements question, aimed at the right person.
4. Someone looks at the output and objects. Each objection becomes a rule.

The spec grows one objection at a time. The limitation is that nothing checks the spec except people's judgment.

## The spec as the authority

During reverse engineering, the reports and the old system are the authority and the spec is a hypothesis. After cutover, that flips.

What makes the spec binding:

- **A merge gate.** No SQL ships unless its proofs pass.
- **Spec-first change.** Every change starts as a spec diff. The checker lists which proofs break, and that list is the work order.
- **Computed compatibility.** A spec change is non-breaking if every downstream proof still holds.
- **No bypassing the mart.** A new report must derive from the mart. If it cannot, that is a mart change request.
- **A visible trust ledger.** See [concepts.md](concepts.md#11-the-trust-ledger).

Decide early who can change the spec and how. Once it is the authority, a spec edit matters more than any SQL change.
