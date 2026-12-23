# sqlproof

Static checker that proves SQL transformations satisfy their data contracts, and lists the assumptions each proof depends on.

> **Status: design stage.** There is no code yet. This repository currently holds the concepts, a proposed architecture and a roadmap. Everything here is open to change.

> **Name:** `sqlproof` is a working name. This project is not related to the [`sqlproof` package on PyPI](https://pypi.org/project/sqlproof/), which is a property-based testing library for PostgreSQL. See [docs/naming.md](docs/naming.md).

## The idea

Data teams describe what should be true about their data in contracts, tests and tribal knowledge. The SQL that is supposed to make it true is reviewed by eye and tested against whatever data happens to exist. As more of that SQL is written by AI agents, review by eye stops scaling.

sqlproof separates three things:

- **The spec** says what must be true: grain, keys, relationships, measure definitions, laws between datasets, and known exceptions. People own it.
- **The SQL** makes it true. Anyone or anything can write it, in any shape.
- **The checker** reads both and returns a verdict for each claim in the spec.

The spec is stated as properties, not as a reference query, so the implementation stays open. `a + b` and `b + a` both pass. One transformation or five chained ones both pass. If the properties hold, the SQL is accepted.

## What the checker returns

For every claim in the spec, one of three verdicts:

| Verdict | Meaning |
| --- | --- |
| **Proven** | Holds for all data that meets the listed assumptions. |
| **Disproven** | Does not hold. The checker returns a concrete row that breaks it. |
| **Unknown** | The checker cannot follow the SQL. It makes no claim either way. |

Alongside the verdicts it returns the **assumption list**: every fact about the source data that a proof relied on and that the platform does not enforce. That list is what a runtime layer has to test against real data on every run.

## A small example

Spec, in outline:

```yaml
fact_order_line:
  pattern: transaction_fact
  grain: [order_id, line_number]
  dimensions:
    customer: {as_of: ordered_at}
  measures:
    net_amount:
      additive: true
      expr: gross_amount - discount_amount
```

Given SQL that joins order lines to customers, the checker would report something like:

```text
fact_order_line
  grain (order_id, line_number)         PROVEN
  row count conserved from source       PROVEN
  net_amount = gross - discount         PROVEN

  assumptions relied on:
    order_lines.customer_id is never null
    order_lines.customer_id exists in customers.customer_id
    customers.customer_id is unique
```

If someone changes the join to a table keyed on `(customer_id, valid_from)`, the grain claim can no longer be proven and the build stops with the reason.

## Two layers

- **Design time (this project):** proofs about the pipeline's logic. No data is read.
- **Run time (alongside it):** checks that today's data met the assumptions the proofs relied on.

A proof is only as good as its assumptions, so both layers are needed. See [docs/concepts.md](docs/concepts.md).

## Documentation

| Document | Contents |
| --- | --- |
| [docs/concepts.md](docs/concepts.md) | The core ideas and vocabulary. Start here. |
| [docs/spec-format.md](docs/spec-format.md) | Sketches of what the spec could look like. |
| [docs/architecture.md](docs/architecture.md) | Proposed components and technology choices. |
| [docs/workflow.md](docs/workflow.md) | How a spec gets written and how it becomes the authority. |
| [docs/prior-art.md](docs/prior-art.md) | Related work and what to reuse. |
| [docs/roadmap.md](docs/roadmap.md) | v0 scope, later milestones and open questions. |
| [docs/naming.md](docs/naming.md) | Names considered and why the working name stands. |

## License

MIT. See [LICENSE](LICENSE).
