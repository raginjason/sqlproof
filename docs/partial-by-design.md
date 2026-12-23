# Partial by design

The spec is deliberately incomplete. This document explains why, what goes wrong if that is handled carelessly, and what covers the parts the spec leaves out.

## The problem

Take an output column `country_code`. Its contract says it is never null and must be one of a fixed list of codes. That is a statement about data at rest.

Nothing in that contract stops an implementation from writing:

```sql
SELECT ..., 'US' AS country_code FROM order_lines
```

Every row satisfies the contract. The column is useless. If the spec says nothing else about `country_code`, the checker has nothing to object to, and the SQL ships.

"What is not specified passes through" is the right default, but taken alone it lets this happen.

## Why the answer is not to specify everything

The obvious fix is to state where every column comes from: target A equals source A, target B equals source B. That fails for two reasons.

- **It is a mapping document.** For mechanical columns, the claim "target A equals source A" carries exactly the same information as the SQL that does it. Writing it is double entry.
- **It converges on SQL.** A spec complete enough to determine every column of every table is the transformation, written a second time in a worse language.

Assuming a standard shape, such as "unmentioned columns carry over from the source", does not rescue it either. Aggregates, unions, pivots and consolidations do not have that shape.

So completeness is not a goal. The spec is a set of anchors, not a description of the transformation.

## What is worth a proof

A claim earns a place in the spec when it is much shorter than the SQL it constrains and it survives a rewrite.

| Claim | Spec cost | SQL it holds in place |
| --- | --- | --- |
| One row per order line | One line | Every join in the pipeline |
| Total gross amount is conserved by day | One line | Every filter and join type |
| Customer is resolved as of the order time | One line | The dimension join predicate, wherever it is |
| `country_code` equals `customers.country_code` | One line | One line |

The first three have leverage. The fourth does not. A rule of thumb: if one line of spec holds one line of SQL, leave it out of the proofs.

That still leaves the fourth case uncovered. Two other instruments cover it.

## Three instruments

| Instrument | Covers | Cost | Good at | Bad at |
| --- | --- | --- | --- | --- |
| Proofs | A few properties, for all data | A line of spec each | Depth: grain, conservation, time, exceptions | Breadth across many plain columns |
| Lineage lock | Where every column comes from | One review, then diffs only | Wrong-source and no-source columns | Whether the value is computed correctly |
| Examples | Every column, for a few rows | A row in, a row out | Breadth, and exact values | Anything that must hold for all data |

A column counts as anchored when at least one of these holds it.

### Lineage lock

The checker already works out which source columns feed each output column. It can print that:

```text
fact_order_line
  order_id      <- order_lines.order_id
  country_code  <- customers.country_code
  net_amount    <- order_lines.gross_amount, order_lines.discount_amount
  load_batch_id <- (no source)
```

A person reviews this once. The result is saved alongside the spec, in the way a dependency lockfile is.

From then on:

- A rewrite that keeps the same lineage passes untouched. Only the set of sources feeding each column is locked, not the expression. `a + b` against `b + a`, one model against five, and a reordered join all leave it unchanged.
- A rewrite that changes where a column comes from produces a diff that needs approval. `country_code <- (no source)` or `country_code <- customers.region` cannot slip through.

The source-to-target map exists, but nobody writes it. The tool generates it from the SQL, a person approves it, and after that people only look at changes.

Limits:

- **The first review has to be a real one.** The lock freezes whatever lineage the first implementation had. Reading `country_code <- (no source)` in a short table is far easier than spotting it in SQL, but someone must read it.
- **It locks where, not what.** A column fed from the right sources by the wrong formula passes the lock. Proofs or examples cover the formula.
- **A column that should be constant** is declared so at review. That is a legitimate entry.

### Examples

A sample input with its expected output pins every column at once, with no mapping. Two example rows with different country codes defeat any constant. Examples also confirm the value is right, not only that it comes from the right place.

Examples are the natural home for edge cases that have already been collected with their expected outputs. [cases.md](cases.md) describes how each one is recorded, as an observed or a synthetic case, and linked to the rules it bears on. They are weaker than proofs in one respect: an implementation can be fitted to them. That is why they cover breadth while proofs cover the claims that must hold for all data.

## How the three combine

| Bad implementation | Caught by |
| --- | --- |
| `'US' AS country_code` | Lineage lock (no source). Examples (wrong value). |
| `customers.region AS country_code` | Lineage lock (wrong source). Examples. |
| An inner join that drops orders without a customer | Proof (conservation). |
| A join that duplicates lines | Proof (grain). |
| `gross_amount + discount_amount AS net_amount` | Proof (value). Examples. |
| A dimension read as of now instead of as of the order | Proof (stability). |
| Correct today, rewritten badly next quarter | All three, again, with no extra work. |

## What stays unspecified

Anything none of the three holds is unanchored. That is allowed. "If you don't specify it, you don't get to have an expectation" still applies.

The spec then grows with use: each surprise in review or production becomes a proof, an example or a lineage decision. The aim is that unanchored parts are a choice and not an accident.

## Open questions

- **Built-in sanity rules.** Should the checker reject some SQL with no spec at all, for example an output column that is a constant or an output that is always empty? This would catch careless code for free, but it is an opinion about SQL that the spec did not state. Undecided.
- **Anchoring report.** The checker could deliberately break the SQL in small ways (empty the output, null a column, drop a filter) and report which breaks no proof, lock or example notices. That would make unanchored parts visible without requiring more spec. Worth exploring.
- **Aggregates in the lineage lock.** How much should the lock record for an aggregated column: only the source columns, or also the grouping?
