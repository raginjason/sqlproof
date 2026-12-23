# sqlproof

Static checker that proves what a data pipeline does to data as it flows from source to output, and lists the facts each proof relied on.

> **Status: design stage.** There is no code yet. This repository holds the concepts, a proposed architecture and a roadmap.

> **Name:** `sqlproof` is a working name. It is unrelated to the [`sqlproof` package on PyPI](https://pypi.org/project/sqlproof/).

## The idea

A data contract describes what data looks like **at rest**: columns, keys, quality rules. It does not say how a table came to be: which source rows it must account for, how a value is derived, what happens to a missing record. That is the data **in flow**.

sqlproof specifies the flow and proves an implementation against it. It separates three things:

- **The spec** says what must be true. People own it.
- **The implementation** makes it true. Anyone or anything can write it, in any shape.
- **The checker** reads both and returns a verdict for each claim.

The goal is to let engineers and agents change a pipeline freely, and to catch any change that breaks the spec. Where a claim is Proven, nobody has to review how the implementation achieves it. Where a claim is Unknown, or the spec is silent, a reviewer, the lineage lock or a case still has to catch mistakes.

## What the checker returns

| Verdict | Meaning |
| --- | --- |
| **Proven** | Holds for all data that meets the facts the proof used. |
| **Disproven** | Does not hold. Comes with a counterexample that the spec allows. |
| **Unknown** | No claim either way. The reason is `unsupported` (the checker cannot follow the implementation, or has no rule that decides the claim) or `missing assumption` (it would be proven if a named fact were declared). |

With the verdicts comes the **assumption list**: every fact about source data that the proofs used, each marked as enforced by the platform or to be tested on every run.

## An example

The syntax is a sketch, defined in [docs/spec-format.md](docs/spec-format.md). The first block is shorthand for an ODCS contract.

```yaml
order_lines:
  primary_key: [order_id, line_number]
  columns:
    status: {nullable: true}

fact_order_line:
  pattern: transaction_fact
  from: order_lines
  grain: [order_id, line_number]
  excluding: status = 'void'
  laws:
    - conserves: sum(gross_amount)
      by: [order_date]
```

An implementation selects from `order_lines` with `WHERE status <> 'void'`. The checker reports:

```text
fact_order_line
  grain (order_id, line_number)               PROVEN
  rows conserved from order_lines             DISPROVEN
  conserves sum(gross_amount) by order_date   DISPROVEN
    counterexample for both:
      order_lines: {order_id: 1, line_number: 1, status: NULL, gross_amount: 10.00}
    reason: status <> 'void' is not true when status is NULL, so the row is
            dropped, and the spec excludes only void rows

  facts used:
    order_lines (order_id, line_number) is a key     to test
```

No data was read. The contract declares `status` nullable, so the counterexample is a legal input. Every constraint on the output table would still pass.

Rewriting the implementation as three chained models, or rearranging the filter, never turns a wrong answer into Proven. It can turn Proven into Unknown, when the checker has no rule for the new shape.

## What this is not

| It is not | Because |
| --- | --- |
| A code generator | It never writes pipeline code. The only SQL it produces is check queries that test assumptions and claims against tables. |
| A data contract standard | It reads ODCS contracts for data at rest and adds the flow between them. |
| A semantic layer or metric registry | It does not define business metrics. |
| A source-to-target mapping tool | Lineage is generated and reviewed, not written. |
| A query equivalence prover | It checks stated properties of one implementation. |
| A replacement for run-time data tests | Its proofs hold only where the assumptions do, and those are tested at run time. |
| A judge of the spec | It cannot tell whether the spec says what the business meant. |
| An orchestrator, test scheduler or data generator | Those belong to the platform or to other tools. |
| A proof of the execution engine | It trusts the engine to behave as modeled. |

## What is in scope

- **The checker** is static. It reads the spec and the implementation. It never runs anything and never reads data.
- **The project** also includes an optional case runner, which runs an implementation on small recorded inputs, and a writer that turns assumptions and claims into check queries.
- **The platform** does everything else: scheduling, production runs, executing the check queries.

## Documentation

| Document | Contents |
| --- | --- |
| [docs/concepts.md](docs/concepts.md) | The core ideas. Start here. |
| [docs/spec-format.md](docs/spec-format.md) | The only definition of spec syntax. |
| [docs/cases.md](docs/cases.md) | Recording observed and synthetic cases and linking them to claims. |
| [docs/workflow.md](docs/workflow.md) | The loops, the merge gate, the validation ladder, and worked examples. |
| [docs/architecture.md](docs/architecture.md) | Components, inference rules, check queries. |
| [docs/roadmap.md](docs/roadmap.md) | Milestones and open questions. |
| [docs/prior-art.md](docs/prior-art.md) | Related work. |
| [docs/glossary.md](docs/glossary.md) | Project terms, defined once. |

## License

MIT. See [LICENSE](LICENSE).
