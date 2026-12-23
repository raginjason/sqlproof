# sqlproof

Static checker that proves what a data pipeline does to data as it flows from source to output, and lists the assumptions each proof relied on.

> **Status: design stage.** There is no code yet. This repository holds the concepts, a proposed architecture and a roadmap.

> **Name:** `sqlproof` is a working name. It is unrelated to the [`sqlproof` package on PyPI](https://pypi.org/project/sqlproof/).

## The idea

A data contract describes what data looks like **at rest**: columns, keys, quality rules. It does not say how a table came to be: which source rows it must account for, how a measure is derived, what happens to a missing record. That is the data **in flow**, and it is where most transformation bugs are.

sqlproof specifies the flow and proves an implementation against it. It separates three things:

- **The spec** says what must be true. People own it.
- **The implementation** makes it true. Anyone or anything can write it, in any shape.
- **The checker** reads both and returns a verdict for each claim.

The goal is to let engineers and agents iterate on a pipeline freely without being able to break what the spec guarantees. The spec is exact about what it states and silent about the rest. Where it states something, nobody has to review how the implementation achieves it. Where it is silent, a reviewer, the lineage lock or a case still has to catch mistakes.

sqlproof does not generate pipeline code. It judges what someone else wrote.

## What the checker returns

| Verdict | Meaning |
| --- | --- |
| **Proven** | Holds for all data that meets the listed assumptions. |
| **Disproven** | Does not hold. Comes with a counterexample that the spec allows. |
| **Unknown** | No claim either way. The reason is either `unsupported` (the checker cannot follow the implementation) or `missing assumption` (it would be proven if a named fact were declared). |

With the verdicts comes the **assumption list**: the facts about source data that the proofs used and the platform does not enforce. Those are what has to be tested against real data on every run.

## An example

Spec, in outline. The syntax is a sketch, defined in [docs/spec-format.md](docs/spec-format.md).

```yaml
order_lines:
  primary_key: [order_id, line_number]
  columns:
    status: {nullable: true}

fact_order_line:
  pattern: transaction_fact
  from: order_lines
  grain: [order_id, line_number]
  laws:
    - conserves: sum(gross_amount)
      by: [order_date]
      excluding: status = 'void'
```

An implementation selects from `order_lines` with `WHERE status <> 'void'`. The checker reports:

```text
fact_order_line
  grain (order_id, line_number)               PROVEN
  conserves sum(gross_amount) by order_date   DISPROVEN
    counterexample:
      order_lines: {order_id: 1, line_number: 1, status: NULL, gross_amount: 10.00}
    reason: status <> 'void' is not true when status is NULL, so the row is
            dropped, and the spec excludes only void rows

  assumptions used:
    order_lines (order_id, line_number) is unique
```

No data was read. The contract declares `status` nullable, so the counterexample is a legal input. Every constraint on the output table would still pass.

The same implementation written as one query, as three chained models, or with the filter rearranged gets the same verdicts. The checker compares meaning, not text.

## What this is not

| It is not | Because |
| --- | --- |
| A code generator | It never writes pipeline code. The only SQL it produces is check queries that test claims against output tables. |
| A data contract standard | It builds on contracts such as ODCS for data at rest and adds the flow between them. |
| A semantic layer or metric registry | It does not define business metrics. It checks that a pipeline preserves and derives what the spec says. |
| A source-to-target mapping tool | The spec is partial by design. Lineage is generated and reviewed, not written. |
| An orchestrator or test scheduler | Running pipelines and checks in production belongs to the platform. |
| A proof of the execution engine | It trusts the engine to behave as modeled. |

## What is in scope

- **The checker** is static. It reads the spec and the implementation. It never runs anything and never reads data.
- **The project** also includes an optional case runner, which runs an implementation on small recorded inputs, and a writer that turns claims into check queries.
- **The platform** does everything else: scheduling, production runs, executing the check queries.

## Documentation

| Document | Contents |
| --- | --- |
| [docs/concepts.md](docs/concepts.md) | The core ideas. Start here. |
| [docs/spec-format.md](docs/spec-format.md) | The only definition of spec syntax. Every field, with its status. |
| [docs/cases.md](docs/cases.md) | Recording observed and synthetic cases and linking them to claims. |
| [docs/workflow.md](docs/workflow.md) | How a project uses the tool: the loops, the validation ladder, the merge gate, and worked examples. |
| [docs/architecture.md](docs/architecture.md) | Proposed components, inference rules and soundness strategy. |
| [docs/roadmap.md](docs/roadmap.md) | Milestones, open questions and non-goals. |
| [docs/prior-art.md](docs/prior-art.md) | Related work. |
| [docs/glossary.md](docs/glossary.md) | Every term, defined once. |

## License

MIT. See [LICENSE](LICENSE).
