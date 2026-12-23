# Concepts

This document defines the ideas the rest of the project builds on. The examples use a generic order and ledger domain.

## Contents

1. [Spec, SQL and checker](#1-spec-sql-and-checker)
2. [Two layers: design time and run time](#2-two-layers-design-time-and-run-time)
3. [Assumptions and guarantees](#3-assumptions-and-guarantees)
4. [Verdicts](#4-verdicts)
5. [Properties, not reference queries](#5-properties-not-reference-queries)
6. [Patterns](#6-patterns)
7. [Laws](#7-laws)
8. [Required, incidental and excepted rules](#8-required-incidental-and-excepted-rules)
9. [Proven and stated rules](#9-proven-and-stated-rules)
10. [Reconciliation and open items](#10-reconciliation-and-open-items)
11. [The trust ledger](#11-the-trust-ledger)
12. [Glossary](#12-glossary)

## 1. Spec, SQL and checker

### Data at rest and data in flow

A data contract describes a dataset **at rest**: its columns, types, keys and quality rules. It is a statement about one table at one moment.

sqlproof is about data **in flow**: what a transformation does on the way from one dataset to another. Flow claims relate an output to its inputs. Examples are that every source row is accounted for, that a measure is derived in a stated way, that a late record does not change a final row, and that a missing record gets declared handling.

| | At rest | In flow |
| --- | --- | --- |
| Describes | A dataset | A transformation between datasets |
| Typical statement | "`order_id` is unique" | "No order is lost or counted twice between source and fact" |
| Expressed in | A data contract | Patterns, laws, measure definitions, exceptions |
| Verified by | Constraints and data tests | Proof against the SQL |

The spec contains both. Contracts are the fixed points, and the flow claims connect them. Nailing down the flow is the purpose of the tool.

### The three parts

sqlproof does not generate SQL. It anchors what the SQL must be by stating requirements concretely and proving the SQL meets them.

- **Spec:** what must be true about the data. It is written and approved by people.
- **SQL:** the implementation. It can be written by an engineer or an agent, in any structure.
- **Checker:** a deterministic program that decides whether the SQL satisfies the spec. It contains no machine learning and gives the same answer every time.

How the flow is expressed in SQL is up to the engineer or agent. The spec states what must hold, and the implementor chooses the form.

### What is not specified passes through

The working stance is: **if you don't specify it, you don't get to have an expectation.** The checker guards what the spec says and nothing else. Behavior the spec is silent about is accepted without comment.

This is a deliberate default, with two consequences:

- **A spec can start small.** One grain and one law is a valid spec. Nothing forces full coverage before the tool is useful.
- **A spec grows with use.** The more a pipeline is exercised, the more is specified. New requirements, real data and people reading the output all surface behavior nobody had decided on. Each surprise becomes a new line in the spec, so the same surprise cannot happen twice.

The amount of spec on a pipeline is therefore a rough measure of how much scrutiny it has had. A thin spec does not mean the pipeline is wrong. It means little has been claimed about it yet.

## 2. Two layers: design time and run time

| Layer | Question | Reads data? |
| --- | --- | --- |
| Design time | Is the pipeline's logic correct, given what we assume about its inputs? | No |
| Run time | Did today's inputs meet those assumptions? | Yes |

The design-time layer is this project. The run-time layer sits beside it and is driven by the checker's output.

On a platform with enforced constraints, many assumptions are already guaranteed by the database. On a data lake with few or no enforced constraints, the assumption list is in effect the constraint system: the checker reports the smallest set of facts the pipeline depends on, and the run-time layer enforces only those.

## 3. Assumptions and guarantees

Every proof has the form:

> If the inputs satisfy **A**, the output satisfies **G**.

- **Assumptions (A)** are facts about source data that the checker takes from the source contracts: keys, non-null columns, foreign keys, value ranges.
- **Guarantees (G)** are what the output contract promises: grain, conservation, measure definitions.

The checker proves the implication and emits the assumptions it used. For example, proving that a join neither drops nor duplicates rows relies on three facts:

- The foreign key column is never null.
- Every foreign key value exists in the referenced table.
- The referenced key is unique.

Those three go on the assumption list. If a duplicate key appears at run time, the proof does not apply to the affected rows, and you know exactly which guarantee is at risk.

## 4. Verdicts

| Verdict | Meaning | What to do |
| --- | --- | --- |
| Proven | True for all data meeting the assumptions. | Nothing. |
| Disproven | False. A counterexample row is returned. | Fix the SQL, or fix the spec if the counterexample is legitimate. |
| Unknown | The checker cannot follow the SQL. | Rewrite in a supported form, teach the checker, or record the claim as tested only. |

Two rules about verdicts:

- **Fail safe.** Anything the checker has not been explicitly taught is Unknown, never Proven. A false Proven is the worst bug this tool can have.
- **Unknown is informative.** It often means an assumption nobody wrote down. A "keep the latest row" written as a self-join is only correct if two versions never share a timestamp.

## 5. Properties, not reference queries

The spec states properties. It does not contain a reference implementation.

This is what leaves the implementation open. Proving that two arbitrary queries are equivalent is undecidable in general. Checking a specific property of one query is far more tractable.

Three kinds of property cover most transformation logic:

| Kind | Example |
| --- | --- |
| Structural | One row per `(order_id, line_number)`. Row count matches the source. `customer_key` is never null. |
| Row-level | `net_amount` equals `gross_amount - discount_amount` for the source row with the same key. |
| Aggregate | `sum(net_amount)` by day equals the source total by day. |

Consequences:

- **Expression rewrites pass.** The checker traces each output column back to an expression over source columns and asks a solver whether it equals the spec's expression. Commutativity, reordered `CASE` branches and refactored arithmetic all pass.
- **Pipeline shape is free.** Intermediate models are substitution. One model or five gives the same result.
- **Only endpoints need contracts.** Sources and final outputs must have them. Intermediates may carry contracts as lemmas, which makes failures more local, but they are optional.

[implementation-freedom.md](implementation-freedom.md) works through this with `a + b` against `b + a` and with a multi-model example.

Value-level specs can be written as SQL expressions or as decision tables. Both reduce to the same internal form. SQL in the spec is limited to expressions and filter conditions. A full query with joins and grouping in the spec would dictate the implementation again.

## 6. Patterns

A pattern is a named kind of table that carries a bundle of proof obligations. Declaring the pattern replaces writing the obligations out.

| Pattern | Obligations it implies |
| --- | --- |
| `transaction_fact` | Declared grain is a key. Rows are conserved from the source event. |
| `scd2` dimension | No overlapping validity intervals per key. No gaps. Exactly one current row. A new version only when a tracked column changes. |
| `as_of` lookup | Each fact row resolves to exactly one dimension version at the stated time. |
| `dedupe_latest` | One row per key, chosen by a declared total order. |
| `periodic_snapshot` | One row per key per period. Semi-additive measures are not summed across time. |

The vocabulary is meant to stay small and closed. It is dimensional modeling terminology that many data teams already use, which is why it reads as a higher-level language without becoming a new one.

## 7. Laws

A law is an invariant that relates whole datasets. Laws say a lot in one line and do not dictate implementation.

| Law | Statement |
| --- | --- |
| Conservation | A total in the output equals the same total in the source, by a stated grouping. |
| Idempotence | Running the transformation twice gives the same output. |
| Stability | New source rows never change output rows that were already final. |
| Partition independence | Processing one day alone gives the same rows as processing it within a month. |
| Derivability | A report can be computed from the mart alone, without reading sources. |
| Additivity safety | A measure is never aggregated across a dimension it is not additive over. |

Laws that relate two independent systems do not belong inside either dataset's contract. They live in their own file that references both. See [spec-format.md](spec-format.md).

### Checks on the spec itself

Because the spec is formal, the checker can also reason about it directly:

- **Consistency:** can all rules hold at once? If not, which pair conflicts?
- **Definition agreement:** do two reports define the same named measure identically? If not, here is the row where they differ.
- **Ambiguity:** when a stated sentence has two readings, here is an input that separates them.
- **Change impact:** which downstream proofs stop holding under a proposed spec change?

None of these are properties of a table. See [beyond-constraints.md](beyond-constraints.md) for how these and the laws above differ from table constraints.

## 8. Required, incidental and excepted rules

Rules mined from data or collected from people fall into three classes.

| Class | Meaning | Enforcement |
| --- | --- | --- |
| Required | True because the business says so. | Blocks the build and the run. |
| Incidental | True so far, with no reason it must stay true. | Monitored. Alerts, never blocks. |
| Required with exception | A required rule with a named, bounded deviation. | Blocks outside the exception scope. |

**Exceptions** deserve the most attention. Teams are often told something as truth when the data does not support it: "every customer has a segment" turns out to mean "except for a past period when an upstream job failed and the gap was never backfilled, and may or may not be." The mistake is to weaken the rule to "most customers have a segment". Instead, keep intent and reality separate:

- The **rule** states what should be true.
- The **exception** records where reality deviates, with a scope, a reason and declared handling.

An exception is safe when it is:

- **Bounded:** the scope is a fixed predicate or key list.
- **Closed:** a violation outside the scope still blocks, and the count inside the scope may fall but never rise.
- **Handled:** it declares what happens to matching rows, such as assignment to an unknown member.
- **Traceable:** it records who said so and why.

[anomaly-to-spec.md](anomaly-to-spec.md) walks through the full procedure for one anomaly, from tribal knowledge to a closed exception.

Exceptions shape the design. Once a rule is not universal, an inner join that assumes it would drop rows, the conservation proof fails, and the implementation is pushed toward a left join with explicit handling. The handling should remain correct whether or not the exception is ever resolved.

Where handling inserts rows that did not come from the source, the spec states what is allowed, not how it is done: synthetic rows may exist only inside the exception's scope, each is tagged with the exception, and there is exactly one per missing key.

## 9. Proven and stated rules

Some business rules cannot be reduced to properties. The shortest spec is the procedure itself, such as an allocation algorithm with rounding and a tie-break.

Such a rule is split:

- **Proven** properties box the answer in: the parts sum to the total, nothing is negative, each part is within a cent of pro rata.
- A **stated** procedure covers what is left: a plain sentence, an owner and a set of test cases. It is recorded as tested, not proven.

In practice the stated part usually shrinks to a tie-break. Drafting proven properties from a stated sentence is a good job for a language model, provided the drafts are checked against the test cases and history and a person approves them. When a sentence is ambiguous, a solver can find an input where the two readings differ, which gives the rule's owner one concrete case to decide.

## 10. Reconciliation and open items

When two systems record the same events, they will disagree at times. Normal disagreement and error are separated by time.

- **Normal:** the mismatch heals within a declared window. One side is late and catches up.
- **Error:** the mismatch persists past the window.

At run time this is an open items list, as in accounting: everything that does not match yet, with its age. Young items are normal. Old items are violations for someone to investigate. A violation that is later understood becomes a named exception with a scope and a resolution.

The design holds as long as the mart never assumes the two sides agree.

Combining both layers, every row in an output is in one of three states:

| State | Meaning |
| --- | --- |
| Proven | The proofs apply and the assumptions held for this row. |
| Excepted | The row falls in a named exception and received its declared handling. |
| Open | An assumption is unmet or a reconciliation has not settled yet. |

## 11. The trust ledger

A spec can only be an authority if its gaps are visible. The trust ledger lists everything that is relied on but not proved:

- SQL the checker could not follow (Unknown verdicts that were accepted).
- Rules covered only by tests (stated rules).
- User-defined and non-deterministic functions.
- Named exceptions.
- Orchestration assumptions, such as each intermediate being rebuilt from current upstream data.
- The checker's own model of the SQL dialect.
- The execution engine.

The ledger shows where bugs can still hide. Shrinking it over time is the roadmap.

## 12. Glossary

| Term | Definition |
| --- | --- |
| Assumption | A fact about input data that a proof relies on. |
| Assumption list | The checker's output of assumptions not enforced by the platform. |
| Contract | A description of one dataset: schema, keys, relationships, rules. |
| Exception | A named, bounded deviation from a required rule. |
| Flow claim | A statement relating a transformation's output to its inputs. |
| Grain | The set of columns that identifies one row. |
| Guarantee | A property the output contract promises. |
| Incidental rule | A regularity observed in data that the business does not require. |
| Law | An invariant relating whole datasets. |
| Lemma | A contract on an intermediate dataset, used as a stepping stone in a proof. |
| Open item | A row or pair of rows whose reconciliation has not settled. |
| Pattern | A named kind of table with built-in proof obligations. |
| Spec | Contracts, laws, exceptions and stated rules together. |
| Stated rule | A rule recorded as a sentence with tests, not proved. |
| Trust ledger | The list of everything relied on but not proved. |
| Verdict | Proven, Disproven or Unknown. |
