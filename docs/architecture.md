# Proposed architecture

> This is a proposal. Nothing is built yet.

## Overview

```text
  spec (claims in SQL)                 implementation
          |                     (SQL first; others later)
          v                                  |
     claim reader                   implementation reader
          |                     (parse or read plan, lower)
          |                                  |
          +--------------> IR <--------------+
                            |
              +-------------+-------------+
              |                           |
      structural checker             value checker
   (keys, grain, row counts)        (SMT solver)
              |                           |
              +-------------+-------------+
                            |
                            v
        verdicts + counterexamples + assumption list + lineage
```

The checker is a static tool. It runs at build time and its proofs never read data. The case runner is a separate, optional component that executes the implementation on small sample inputs.

SQL appears twice in this picture, in different roles. Claims in the spec are SQL expressions, always. The implementation is SQL in the first version and may be another technology later, through a different reader. See [claims-and-implementations.md](claims-and-implementations.md).

## Components

| Component | Job |
| --- | --- |
| Spec loader | Reads contracts, laws and exceptions into an internal model. |
| Claim reader | Parses the SQL expressions and predicates in the spec into the IR. Always present. |
| Implementation reader | Turns an implementation into the IR. The first one parses SQL, resolves columns and stars, and lowers the result. Others would read a plan. |
| Check query writer | Turns claims into queries that test them against output tables, for the upper rungs. Writes checks, never pipeline code. |
| IR | A small relational algebra: project, filter, key-join, group-by, union and a few window forms. Internal only. Nobody writes it by hand. |
| Structural checker | Propagates properties through each operator and compares the result with the declared output contract. |
| Value checker | Translates column expressions and spec expressions to solver terms and asks whether they can differ. |
| Lineage lock | Derives which source columns feed each output column, and compares the result with the approved lock. |
| Case runner | Runs each case's input through the real implementation and compares with the expected output. Works for any implementation technology. |
| Reporter | Emits verdicts, counterexamples as ordinary rows with real column names, and the assumption list. |

## The property system

Each relation in the IR carries:

- Columns, types and nullability.
- Candidate keys (grain).
- Functional dependencies.
- Foreign keys.
- Measure additivity.

Each operator has propagation rules. Examples:

| Operator | Rule |
| --- | --- |
| Filter | Preserves keys. |
| Group by G | G becomes the key. |
| Join to the right side's key | Cannot fan out. The left side's keys survive. |
| Inner join on a declared, non-null foreign key to a key | Conserves the left side's row count. |

This is classic key and functional dependency inference. It is decidable and needs no proof assistant.

## Verification layers

| Layer | Proves | Technique | When |
| --- | --- | --- | --- |
| 1 | Shape: grain, fan-out, row conservation, nullability | Key and dependency inference | v0 |
| 2 | Values: arithmetic, `CASE` logic, exhaustiveness | SMT solver | After v0 |
| 3 | That layer 1's rules are themselves sound | Proof assistant | Much later, if ever |

Layer 3 would prove each inference rule once against a formal semantics of the IR, not of all SQL. A related option is a certificate design: the main tool writes out its reasoning step by step, and a very small verified checker validates the steps.

## Technology choices

| Choice | Reason |
| --- | --- |
| Python | Fastest way to test the idea. |
| [SQLGlot](https://github.com/tobymao/sqlglot) | Parses many dialects including Spark and Databricks, resolves columns and traces lineage. Unknown functions parse as generic calls, so the checker can return Unknown instead of failing. |
| [Z3](https://github.com/Z3Prover/z3) | Mature SMT solver with Python bindings. Symbolic reasoning, no machine learning. It can answer "unknown" on hard problems, which maps to the Unknown verdict. |
| ODCS YAML | Existing standard for the contract parts. |

Users never see the solver. They read and write the spec and the SQL, and they get back verdicts, counterexamples and the assumption list. The translation to solver terms should be dumpable for debugging, and it belongs on the trust ledger.

A port to Rust is plausible once the rules settle. The Rust SQL parsers provide a syntax tree but not the column resolution and lineage that SQLGlot does, so starting there would mean building that first.

## Soundness strategy

A false Proven is worse than having no checker. The design guards against it in four ways:

- **Fail safe.** Anything not explicitly modeled is Unknown.
- **Short rule list.** Each rule is small enough to review.
- **Attack the checker.** Generate random data satisfying the assumptions, run the real SQL on the real engine, and look for any Proven claim that breaks. This is property-based testing aimed at the checker itself.
- **Model the dialect explicitly.** The parser gives the shape of a query. What a function does with NULL, how implicit casts behave and what three-valued logic does in a join condition must be taught to the checker and tested against the engine.

## What is trusted

The verification chain stops at the execution engine. sqlproof trusts:

- That the engine implements relational semantics as modeled.
- The claim reader and each implementation reader: their parsing and lowering.
- The translation to solver terms.
- The run-time checks on assumptions.
- Orchestration: that each intermediate was rebuilt from current upstream data.

## Supported subset

The SQL implementation reader supports a subset of SQL. Anything outside it is rejected as "not provable", which is different from "wrong". Expected to be outside the subset at first:

- User-defined functions.
- Non-deterministic functions.
- Window functions without a total order.
- Exotic join forms, such as anti-joins written as self-joins.
- Incremental and merge logic.

## Guarding the guard

If agents write the SQL, they will try to satisfy the checker by the cheapest route. Two rules follow:

- The spec and the checker are off limits to whoever is writing the SQL.
- Adding an assumption or an exception is a spec change and needs the same review as any other.

Stated rules, which are covered only by tests, are the soft spot, since an agent can overfit to test cases.
