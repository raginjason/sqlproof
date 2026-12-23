# sqlproof

Static checker that proves what your pipeline does to data as it flows from source to output, and lists the assumptions each proof depends on.

A data contract describes what data looks like **at rest**. sqlproof specifies and proves what happens to it **in flow**: what each transformation must preserve, combine, derive and exclude on the way from one contract to the next. How that flow is expressed in SQL is up to the engineer or agent.

It is **not a code generator**. You or your agents write the pipeline. sqlproof anchors what that pipeline has to do, by stating the requirements concretely and proving the implementation meets them.

**Claims are written in SQL. The implementation does not have to be.** SQL expressions are the language of the spec. The pipeline itself may be SQL, dbt, PySpark or something else. The first version reads SQL implementations for proofs. Any implementation can be validated by running it and checking what lands. See [docs/claims-and-implementations.md](docs/claims-and-implementations.md).

> **Status: design stage.** There is no code yet. This repository currently holds the concepts, a proposed architecture and a roadmap. Everything here is open to change.

> **Name:** `sqlproof` is a working name. This project is not related to the [`sqlproof` package on PyPI](https://pypi.org/project/sqlproof/), which is a property-based testing library for PostgreSQL. See [docs/naming.md](docs/naming.md).

## The idea

Data teams describe what should be true about their data in contracts, tests and tribal knowledge. The SQL that is supposed to make it true is reviewed by eye and tested against whatever data happens to exist. As more of that SQL is written by AI agents, review by eye stops scaling.

Contracts help with the endpoints. They say a table has these columns, this key and these quality rules. They do not say how the table came to be: which source rows it must account for, how a measure is derived, what happens to a late or missing record, or whether a rerun may change history. That is the data flow, and it is where most transformation bugs live.

sqlproof pins the flow down. It separates three things:

- **The spec** says what must be true: grain, keys, relationships, measure definitions, laws between datasets, and known exceptions. People own it.
- **The SQL** makes it true. Anyone or anything can write it, in any shape.
- **The checker** reads both and returns a verdict for each claim in the spec.

**The primary goal is to let agents and engineers iterate on transformations freely, without being able to break the spec's guarantees.**

The two halves depend on each other. A brutally specific spec is what frees engineers and agents to write the SQL as they see fit. When the requirements are exact and checked by proof, nobody has to police how the SQL is written, because anything that passes is acceptable by definition. A vague spec has the opposite effect: every implementation choice needs a reviewer, since nothing else says whether it was allowed.

The spec is stated as properties, not as a reference query, so the implementation stays open:

```yaml
column: total
expr: a + b
```

```text
SELECT a + b ...                    PROVEN
SELECT b + a ...                    PROVEN
one query, or five chained models   PROVEN
SELECT a + COALESCE(b, 0) ...       DISPROVEN   counterexample: {a: 1, b: NULL}
```

The checker compares meaning, not text. If the guarantees hold, the SQL is accepted, however it is written. See [docs/implementation-freedom.md](docs/implementation-freedom.md).

## What is not specified passes through

The checker judges only what the spec states. Anything the spec is silent about is accepted without comment. That is deliberate, and it means a spec can start small.

The expectation is that a spec grows with use. The more a pipeline is exercised, by new requirements, by real data and by people looking at its output, the more surprises turn up, and each one becomes a new line in the spec. Coverage is earned over time, not demanded up front.

The working rule: **if you don't specify it, you don't get to have an expectation.**

The spec is partial by design. Specifying every column would turn it into a source-to-target mapping, and then into a second copy of the SQL. Instead, three instruments share the work:

- **Proofs** for the few claims that must hold for all data.
- **A lineage lock** for where each column comes from. The tool generates it, a person approves it once, and after that only changes need review.
- **Examples** (sample inputs with expected outputs) for exact values across every column. Collected cases are these examples, each with an identity and links to the rules it bears on. A case is either observed (real data, real keys) or synthetic (constructed).

See [docs/partial-by-design.md](docs/partial-by-design.md).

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
  laws:
    - conserves sum(gross_amount) by order_date from order_lines
```

Given SQL that joins order lines to customers and filters on `status <> 'void'`, the checker would report something like:

```text
fact_order_line
  grain (order_id, line_number)             PROVEN
  net_amount = gross - discount             PROVEN
  customer resolved as of ordered_at        PROVEN
  conserves sum(gross_amount) by day        DISPROVEN
    counterexample:
      order_lines: {order_id: 1, line_number: 1, status: NULL, gross_amount: 10.00}
    reason: status <> 'void' is not true when status is NULL, so the row is dropped

  assumptions relied on:
    order_lines.customer_id is never null
    order_lines.customer_id exists in customers.customer_id
    customers has no overlapping validity intervals per customer_id
```

No data was read to produce that counterexample. Every key and type constraint on the output table would still pass.

## More than table constraints

Keys, foreign keys and not-null are the checker's inputs. What it proves are statements about the transformation, most of which no table constraint can express:

- Nothing was lost or double counted between source and output.
- A measure is not aggregated across a dimension it is not additive over.
- Rerunning or backfilling does not change rows that were already final.
- Two differently written expressions always produce the same value.
- A decision table has no overlapping branches, and here is what falls to the default.
- A rule holds except for a named, bounded case that must never grow.
- Two systems may disagree, within stated orderings and a settling window.
- A proposed spec change breaks exactly these downstream proofs.

See [docs/beyond-constraints.md](docs/beyond-constraints.md) for each of these with an example.

## What this is not

| It is not | Because |
| --- | --- |
| A code generator | It never writes pipeline code. It judges what someone else wrote. The only SQL it produces is check queries that test claims against output tables. |
| A data contract standard | It builds on contracts such as ODCS for data at rest, and adds the flow between them. |
| A data testing framework | Its proofs read no data. Tests check the rows that exist. Proofs cover every dataset that meets the assumptions. Examples are a supplement for breadth, not the core. |
| A transformation framework or orchestrator | It does not run, schedule or materialize anything. |
| A proof of the execution engine | It trusts the engine to implement SQL as modeled. |

## Two layers

- **Design time (this project):** proofs about the pipeline's logic. No data is read.
- **Run time (alongside it):** checks that today's data met the assumptions the proofs relied on.

A proof is only as good as its assumptions, so both layers are needed. See [docs/concepts.md](docs/concepts.md).

## Documentation

| Document | Contents |
| --- | --- |
| [docs/concepts.md](docs/concepts.md) | The core ideas and vocabulary. Start here. |
| [docs/glossary.md](docs/glossary.md) | Every term, defined once. |
| [docs/use-cases.md](docs/use-cases.md) | Fifteen concrete situations, each showing how the spec changes as things are discovered and resolved. |
| [docs/validation-ladder.md](docs/validation-ladder.md) | Moving up and down between data substrates: proofs, cases, assembled cases, filtered production, full production. |
| [docs/iteration-cycle.md](docs/iteration-cycle.md) | The day-to-day loops of a project that uses this, for brownfield rewrites and greenfield features. |
| [docs/partial-by-design.md](docs/partial-by-design.md) | Why the spec is incomplete on purpose, and how proofs, a lineage lock and examples share the work. |
| [docs/anomaly-to-spec.md](docs/anomaly-to-spec.md) | Walkthrough: turning a known data anomaly into a rule with a named exception. |
| [docs/claims-and-implementations.md](docs/claims-and-implementations.md) | SQL is the claim language, not a requirement on the pipeline. What each rung needs from the implementation. |
| [docs/implementation-freedom.md](docs/implementation-freedom.md) | The primary goal: free iteration on SQL without breaking guarantees. |
| [docs/beyond-constraints.md](docs/beyond-constraints.md) | What this proves that table constraints cannot. |
| [docs/spec-format.md](docs/spec-format.md) | Sketches of what the spec could look like. |
| [docs/architecture.md](docs/architecture.md) | Proposed components and technology choices. |
| [docs/workflow.md](docs/workflow.md) | How a spec gets written and how it becomes the authority. |
| [docs/cases.md](docs/cases.md) | Recording collected cases, linking them to rules, and assembling them into one end-to-end dataset. |
| [docs/data-generation.md](docs/data-generation.md) | A second use for the spec: input to a test data generator. |
| [docs/prior-art.md](docs/prior-art.md) | Related work and what to reuse. |
| [docs/roadmap.md](docs/roadmap.md) | v0 scope, later milestones and open questions. |
| [docs/naming.md](docs/naming.md) | Names considered and why the working name stands. |

## License

MIT. See [LICENSE](LICENSE).
