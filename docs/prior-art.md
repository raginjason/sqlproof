# Prior art

> From a short survey in December 2026. Entries marked "checked" were looked up. The others were not and should be verified before anyone relies on them.

## What looks new, and what does not

Static grain and fan-out checking exists, including with a mechanized theory. That covers much of v0, so v0 should reuse or learn from it before writing its own rules.

What the survey did not find elsewhere:

- Named, bounded exceptions to required rules.
- Laws between two systems with a settling window.
- Value proofs of an existing implementation against a spec.

## Closest work

| Work | What it does | Relevance |
| --- | --- | --- |
| "Grain Theory: Type-Level Granularity Correctness in Data Pipelines" ([arXiv 2601.00995](https://arxiv.org/abs/2601.00995)). Checked. | A theory of grain with inference rules for relational algebra and an algorithm that checks grain-correctness from the schema alone at design time. Classifies fan traps and wrong-grain aggregation. Mechanized in Lean 4. | Overlaps v0's grain and fan-out work and the "much later" soundness milestone. Read before writing v0's rule list. |
| "Pipeline Denotational Design: Correct-by-Construction Data Pipelines at Zero Cost" ([arXiv 2608.12375](https://arxiv.org/abs/2608.12375)). Checked. | Design-first: pipelines are composed from a typed algebra so that well-typed compositions are grain-correct, checked without data. The remaining data-dependent preconditions are emitted as SQL or PySpark verification queries. | Its verification queries are close to the assumption list. Its position is the opposite of sqlproof's: it constrains how a pipeline is constructed, where sqlproof judges an implementation written freely. |
| grainguard | Static detection of joins that fan out under an aggregate. | Evaluate before writing the same thing. |
| sqlsure | Deterministic checks on generated SQL, including fan-out double counting. | Same motivation: verify AI-written SQL. |

## The inspiration

**Rattle** is a research-preview programming language from Anthropic, released in December 2026. Functions carry `requires` and `ensures` contracts, proofs live in a sibling proof language, and the build fails if they do not check. sqlproof borrows that pattern, not the technology.

## Formal reasoning about SQL

| Project | What it does | Relevance |
| --- | --- | --- |
| Cosette, HoTTSQL | Formal semantics of a SQL subset in Coq, used to prove query equivalence. | Shows how much effort NULLs and duplicates take. |
| SPES, VeriEQL, QED | Automated SQL equivalence provers or refuters. | Equivalence is harder than property checking. Useful for techniques. |
| SQLWitness | SQL equivalence refutation across dialects. | Recent, same space. |

The lesson is to avoid general equivalence and check stated properties of one implementation.

## Tools and standards

| Project | Role here |
| --- | --- |
| SQLGlot | The proposed SQL reader. |
| SQLMesh | Shows what compile-time understanding of SQL buys. |
| dbt | The incumbent. Its tests check data that exists, not all data. |
| ODCS | The base for dataset contracts. |
| DMN | The decision table shape. |
| Semantic layers (MetricFlow, Malloy) | Where business metric definitions belong. sqlproof does not duplicate them. |
| sqlproof on PyPI. Checked. | Property-based testing for PostgreSQL. Unrelated, shares the working name. Its technique is what this project would use to attack its own checker. |
| Hypothesis | Likely tool for generating contract-satisfying inputs. |
| Z3 | SMT solver for value-level claims. |
| Lean 4 | Candidate for proving the rules sound. |

## Platform note

Checked against the [Databricks constraints documentation](https://docs.databricks.com/aws/en/tables/constraints): `NOT NULL` and `CHECK` constraints are enforced. Primary key, foreign key and unique constraints are informational and are not enforced, though the optimizer may use them. Uniqueness and referential integrity therefore stay on the assumption list.
