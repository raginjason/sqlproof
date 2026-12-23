# Concepts

The ideas the project is built on. Examples use a generic order and ledger domain. Syntax in examples is defined in [spec-format.md](spec-format.md), and terms in [glossary.md](glossary.md).

## Contents

1. [At rest and in flow](#1-at-rest-and-in-flow)
2. [Spec, implementation and checker](#2-spec-implementation-and-checker)
3. [Assumptions and guarantees](#3-assumptions-and-guarantees)
4. [Verdicts](#4-verdicts)
5. [Properties, not reference queries](#5-properties-not-reference-queries)
6. [Claims and implementations](#6-claims-and-implementations)
7. [Patterns and laws](#7-patterns-and-laws)
8. [What a table constraint cannot say](#8-what-a-table-constraint-cannot-say)
9. [Required rules, incidental rules and exceptions](#9-required-rules-incidental-rules-and-exceptions)
10. [Stated rules](#10-stated-rules)
11. [Partial by design](#11-partial-by-design)
12. [Reconciliation between systems](#12-reconciliation-between-systems)
13. [The trust ledger](#13-the-trust-ledger)

## 1. At rest and in flow

| | At rest | In flow |
| --- | --- | --- |
| Describes | A dataset | A transformation between datasets |
| Typical statement | "`order_id` is unique" | "No order line is lost or counted twice between source and fact" |
| Expressed in | A data contract | Patterns, laws, value rules, exceptions |
| Verified by | Constraints and data tests | Proof against the implementation |

A spec contains both. Contracts are the fixed points, and flow claims connect them. Pinning down the flow is the purpose of the tool.

## 2. Spec, implementation and checker

- **Spec:** what must be true. Written and approved by people.
- **Implementation:** the pipeline. Written by an engineer or an agent, in any structure and any technology.
- **Checker:** a deterministic program that decides whether the implementation satisfies the spec. No machine learning. The same answer every time.

A **claim** is one checkable statement in the spec. Claims come in three forms:

| Form | Written as | Examples |
| --- | --- | --- |
| Value rules, scopes, filters | SQL expressions | `gross_amount - discount_amount`, `status = 'void'` |
| Patterns and laws | A small closed vocabulary with a defined grammar | `pattern: scd2`, `conserves: sum(gross_amount)` |
| Row and existence rules | A formal field, with a sentence kept as its description | `exists: customer_segments on customer_id` |

So SQL is the language for values and conditions, and the rest is a fixed vocabulary. Nothing in a spec is free prose except descriptions and stated rules ([section 10](#10-stated-rules)).

**What is not specified passes through.** The checker judges only what the spec states. If you don't specify it, you don't get to have an expectation. A spec can start with one grain and one law, and it grows as the pipeline is exercised: each surprise in review or production becomes a new claim.

## 3. Assumptions and guarantees

Every proof has the form: if the inputs satisfy **A**, the output satisfies **G**.

- **Assumptions** are facts about source data taken from the source contracts: keys, non-null columns, foreign keys, value domains.
- **Guarantees** are what the output is promised to have: grain, conservation, value definitions.

The checker proves the implication and emits the **assumption list**: the facts its proofs used that the platform does not enforce. Proving that a join neither drops nor duplicates rows uses three:

- The foreign key column is never null.
- Every foreign key value exists in the referenced table.
- The referenced key is unique.

The list is the facts the proofs used. It is not claimed to be minimal, since a different proof might need fewer.

**A failed assumption voids the guarantee for the whole output.** The proof says nothing once A is false, and one duplicate key can change every aggregate its rows feed. Saying which output rows are unaffected needs a further result, row-level provenance, which is an [open question](roadmap.md#open-questions).

On a platform that enforces few constraints, the assumption list does the job of a constraint system for the facts the pipeline depends on.

## 4. Verdicts

| Verdict | When |
| --- | --- |
| Proven | The claim follows from the declared facts. |
| Unknown, `missing assumption` | The claim would follow if one more fact were declared, and the spec is silent on that fact. The verdict names the fact and shows what goes wrong without it. |
| Unknown, `unsupported` | The checker cannot follow the implementation. |
| Disproven | A counterexample exists, and declaring a missing fact would not remove it: either the spec already declares the opposite, or the fault is in the implementation's logic. |

One claim, `total = a + b`, against `SELECT a + COALESCE(b, 0) AS total FROM t`, under three contracts:

| Contract says about `t.b` | Verdict |
| --- | --- |
| Not nullable | Proven. Assumption used: `t.b` is never null. |
| Nothing | Unknown, missing assumption: would be proven if `t.b` is never null. Example of the problem: `{a: 1, b: NULL}`. |
| Nullable | Disproven. Counterexample `{a: 1, b: NULL}`: the spec gives NULL, the implementation gives 1. |

Two rules:

- **Fail safe.** Anything not explicitly modeled is Unknown, never Proven. A false Proven is the worst bug the tool can have.
- **Unknown is a requirements question.** A missing assumption goes to the person who knows whether it is true.

## 5. Properties, not reference queries

The spec states properties. It contains no reference implementation. That is what leaves the implementation open: proving two arbitrary queries equivalent is undecidable in general, while checking a stated property of one query is tractable.

| Kind | Example |
| --- | --- |
| Structural | One row per `(order_id, line_number)`. Row count matches the source. |
| Row-level value | `net_amount` equals `gross_amount - discount_amount - refund_amount` for the source row with the same key. |
| Law between datasets | `sum(gross_amount)` by day equals the source total by day. |

The spec does not hold aggregate metric definitions. Sums are covered by conservation laws, and other report measures by cases and stated rules. Defining business metrics is a semantic layer's job.

### What this allows

Spec, with `order_lines` keyed on `(order_id, line_number)` and its amount columns declared not null:

```yaml
fact_order_line:
  from: order_lines
  grain: [order_id, line_number]
  values:
    net_amount: gross_amount - discount_amount - refund_amount
  laws:
    - conserves: sum(gross_amount)
      by: [order_date]
```

**Version A.** One query: `SELECT ..., gross_amount - discount_amount - refund_amount AS net_amount FROM order_lines`.

**Version B.** Two staging models projected from `order_lines`, one computing `discount_amount + refund_amount AS deductions`, joined back on the full key, with `-d.deductions + l.gross_amount AS net_amount`.

**Version C.** An optimization: deductions are summed per order, then joined on `order_id` alone.

```text
A  grain        PROVEN
   net_amount   PROVEN
   conserves    PROVEN
   assumptions: order_lines (order_id, line_number) is unique

B  grain        PROVEN
   net_amount   PROVEN
   conserves    UNKNOWN (unsupported)
     no rule shows that every key in stg_lines exists in stg_deductions
   assumptions: as A, plus order_id and line_number are never null

C  grain        PROVEN
   net_amount   DISPROVEN
     counterexample: an order with two lines, deductions 3.00 and 2.00;
     each line has 5.00 subtracted
   conserves    UNKNOWN (unsupported), as B
```

A and B look nothing alike and agree wherever the checker can follow both. B's Unknown is the checker being incomplete: a person can see that both staging models are unfiltered projections of one table, and the first rule set cannot. That is the fail-safe rule working. C looks reasonable and is wrong, and the implementor gets the counterexample back.

`a + b` against `b + a` is the same mechanism at its smallest: the checker traces a column back to an expression over source columns and asks a solver whether it can differ from the spec's. Regrouping is not always safe, since `(a + b) + c` can differ from `a + (b + c)` for floating-point columns, so the checker must model column types and return Unknown where it cannot show a rewrite is exact.

### What an implementor may and may not change

Free: expression form, query structure, the number and names of intermediate steps, join order, performance rewrites, the technique used for a pattern, materialization, and the implementation technology.

Off limits to whoever writes the implementation:

- The spec, including assumptions and exceptions.
- The lineage lock.
- Case snapshots and expected outputs.
- Tests attached to stated rules.
- The checker and its configuration.

An agent that can edit any of these can pass without fixing anything. Enforcement needs a mechanism, for example code owners on those paths plus a CI check that fails when one change touches both the implementation and any of them without the spec owner's approval.

## 6. Claims and implementations

Claims use SQL for values and conditions. The implementation does not have to be SQL.

| Reader | Reads | Needed for |
| --- | --- | --- |
| Claim reader | The spec | Everything. Always present. |
| Implementation reader | The pipeline's code or plan. One per technology. | Proofs and the lineage lock only. |

Both produce the same internal form, so the rules are written once. Proofs need a reader for the implementation's technology. Everything else runs the real implementation and checks the tables that land, using check queries generated from the claims.

If no reader exists for a technology, every proof returns Unknown (unsupported), and each claim stands as **tested** on what was run, not proven. The spec, cases and exceptions carry over unchanged. The trust ledger records which claims are proven and which are only tested. [architecture.md](architecture.md#reading-implementations) lists how each technology could be read.

## 7. Patterns and laws

A **pattern** is a named kind of table with built-in proof obligations.

| Pattern | Obligations |
| --- | --- |
| `transaction_fact` | The declared grain is a key. Rows are conserved from the source. |
| `scd2` | No overlapping validity intervals per key. No gaps between versions. Exactly one current row. A new version only when a tracked column changes. |
| `as_of` lookup | Each fact row resolves to exactly one dimension version at the stated time. That needs no overlap and coverage: some version is valid at that time, including before a key's first recorded version. |
| `dedupe_latest` | One row per key, chosen by a declared total order. |
| `periodic_snapshot` | One row per key per period. |

A **law** is an invariant relating whole datasets.

| Law | Statement |
| --- | --- |
| Conservation | A total or row count in the output equals the same quantity in the source, by a stated grouping, with any exclusion stated. |
| Stability | Output rows that are final do not change when new source rows arrive. Usually met with an `as_of` lookup, though that alone is not enough: a corrected dimension interval or a late source row can still restate history. The spec has to say when a row becomes final and which source changes may restate it. |
| Idempotence | Running a load twice gives the same output. This has content only for stateful loads (merge, append, incremental). A plain deterministic query is always idempotent. |
| Additivity safety | A measure is not aggregated across a dimension it is not additive over. |
| Derivability | A report can be computed from the mart alone. |

Both vocabularies are meant to stay small and closed.

## 8. What a table constraint cannot say

Keys, foreign keys and not-null are the checker's inputs. Its outputs are statements about a transformation:

1. Nothing was lost or double counted between source and output.
2. A measure is not aggregated across a dimension it is not additive over.
3. Final rows are not changed by reruns or late data.
4. Each fact row resolves to exactly one version of a dimension.
5. Two differently written expressions always give the same value.
6. A decision table has no overlapping branches, and here is what falls to the default.
7. Two reports define a shared quantity identically, or here is the row where they differ.
8. A rule holds except for a named case that must not grow, including when the missing data is in another table, and every downstream model handles it. A `CHECK` can carve out a window for one row. It cannot say the rest.
9. Two systems may disagree, within stated orderings and a settling window.
10. A proposed spec change breaks exactly these downstream proofs.

The first milestone proves grain, fan-out, row conservation and nullability. That is the part nearest to constraint reasoning, and it comes first because the rest depends on it.

## 9. Required rules, incidental rules and exceptions

| Class | Meaning | Enforcement |
| --- | --- | --- |
| Required | True because the business says so. | Violations follow the rule's declared policy: halt, quarantine or flag. |
| Incidental | True so far, with no reason it must stay true. | Monitored. Never blocks. |
| Required with an exception | A required rule with a named deviation. | Enforced outside the exception. |

People are often told something as truth when the data does not support it: "every customer has a segment", except for a period when an upstream job failed and the gap was never backfilled. Weakening the rule to "most customers" loses the intent. Instead:

- The **rule** states what should be true.
- The **exception** records where reality deviates: a scope, a reason and declared handling.

An exception is valid when it is:

- **Bounded.** The scope is a fixed predicate or key list.
- **Closed.** A violation outside the scope still counts. Inside the scope, the violating keys must be a subset of the keys recorded at baseline. A count alone is not enough, since repairs and new breaks can cancel out.
- **Handled.** It declares what happens to matching rows.
- **Traceable.** It records who said so and why.

Exceptions shape the implementation. Once a rule is not universal, an inner join that relied on it drops rows, the conservation proof fails, and the implementation needs explicit handling. Where handling inserts rows that did not come from a source, the spec states what is allowed: synthetic rows exist only for that exception, are tagged with it, and are one per missing key.

An exception that no longer applies is retired, not deleted, so that links from cases keep resolving. [workflow.md](workflow.md#worked-example-a-known-anomaly) walks one anomaly from tribal knowledge to a closed exception.

## 10. Stated rules

Some business rules cannot be reduced to properties. The shortest statement is the procedure, such as an allocation with rounding.

Such a rule is split:

- **Proven** properties bound the answer: the parts sum to the total, nothing is negative, every part except the remainder part is within a cent of pro rata. The total then fixes the remainder part.
- A **stated** procedure covers what is left, here the rounding direction and which part takes the remainder. It is a sentence, an owner and a set of cases, and it is recorded as tested, not proven.

A language model can draft proven properties from a stated sentence, provided the drafts are checked against cases and history and a person approves them. Where a sentence has two readings, a solver can find an input that separates them.

## 11. Partial by design

The spec is not a complete description of a transformation. Stating where every column comes from would make it a source-to-target mapping, which carries the same information as the implementation.

That leaves a gap. A column whose contract says "not null, one of these codes" is satisfied by a constant. Three instruments share the work of closing it:

| Instrument | Holds | Limits |
| --- | --- | --- |
| Proofs | A few claims, for all data. Worth writing when one line of spec constrains many lines of implementation. | Not worth it for plain columns. |
| Lineage lock | Which source columns feed each output column. Generated by the tool, approved by a person, then reviewed only when it changes. | A review aid, not a guarantee. It catches careless source changes. It records neither filters nor join keys, an expression can read the right column and ignore it, and choosing the other side of an equi-join changes lineage without changing values. |
| Cases | Exact values across every column, for a few recorded inputs. See [cases.md](cases.md). | Only what was recorded. An implementation can be fitted to them. |

Cases are what catch a wrong first implementation of a plain column. The lineage lock catches later drift. Anything none of the three holds is unanchored, which is allowed and should be a choice.

## 12. Reconciliation between systems

When two systems record the same events, they disagree at times. A law between them states how records link, which orderings are legal, how long a mismatch may last, and which system wins for each attribute.

Time separates normal disagreement from error. A mismatch that heals within the settling window is normal. One that persists is a violation. At run time this is an open items list: everything unmatched, with its age. A violation that is later understood becomes a named exception.

The mart must never assume the two sides agree.

Labelling each output row as proven, excepted or open is a goal that depends on row-level provenance, including through aggregation. It is an [open question](roadmap.md#open-questions).

## 13. The trust ledger

A spec can only be an authority if its gaps are visible. The trust ledger lists what is relied on but not proved:

- Unknown verdicts that were accepted, with who accepted them.
- Claims that are tested but not proven.
- Stated rules.
- Exceptions.
- User-defined and non-deterministic functions.
- Orchestration assumptions, such as each intermediate being rebuilt from current upstream data.
- The checker's model of the dialect, and the execution engine.

Shrinking the ledger over time is the roadmap.
