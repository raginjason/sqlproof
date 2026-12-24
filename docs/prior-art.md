# Prior art

> From a short survey in December 2026. Entries marked "checked" were looked up. The others were not and should be verified before anyone relies on them.

## What looks new, and what does not

Static grain and fan-out checking exists, in tools and with a mechanized theory. Existing tools also check measure additivity. Together they cover much of v0 and part of v0.5. The [roadmap](roadmap.md#what-each-milestone-adds-beyond-existing-tools) sets out the overlap milestone by milestone.

Not found in the tools and papers surveyed:

- Row conservation, meaning rows dropped by a join or filter.
- Value rules proven against an existing implementation.
- Named, bounded exceptions to required rules.
- An assumption list to test at run time, produced by an implementation checker.
- Laws between two systems with a settling window.

## Closest work

| Work | What it does | Relevance |
| --- | --- | --- |
| "Grain Theory: Type-Level Granularity Correctness in Data Pipelines" ([arXiv 2601.00995](https://arxiv.org/abs/2601.00995)). Checked. | A theory of grain with inference rules for relational algebra and an algorithm that checks grain-correctness from the schema alone at design time. Classifies fan traps and wrong-grain aggregation. Mechanized in Lean 4. | Overlaps v0's grain and fan-out work and the "much later" soundness milestone. Read before writing v0's rule list. |
| "Pipeline Denotational Design: Correct-by-Construction Data Pipelines at Zero Cost" ([arXiv 2608.12375](https://arxiv.org/abs/2608.12375)). Checked. | Design-first: pipelines are composed from a typed algebra so that well-typed compositions are grain-correct, checked without data. The remaining data-dependent preconditions are emitted as SQL or PySpark verification queries. | Its verification queries are close to the assumption list. Its position is the opposite of sqlproof's: it constrains how a pipeline is constructed, where sqlproof judges an implementation written freely. |
| [grainguard](https://github.com/rohitchaurasia195-web/GRAINGUARD). Checked. | A static checker for SQL and dbt projects. Works out the grain of every table and query and rejects aggregates computed after a join that can duplicate rows. Reports joins as proven safe, fan-out or unknown grain. Needs no database connection. | Covers v0's grain and fan-out, with verdicts close to this project's three. |
| [sqlsure](https://pypi.org/project/sqlsure/). Checked. | Checks a query against declared grain, join relationships and measure additivity, including balances summed across their snapshot dimension. Takes its declarations from dbt tests and tags. Appears to work without reading data. | Covers fan-out and additivity safety, which is a v0.5 item here. |

## The inspiration

**Rattle** is a research-preview programming language from Anthropic, released in December 2026. Functions carry `requires` and `ensures` contracts, proofs live in a sibling proof language, and the build fails if they do not check. sqlproof borrows that pattern, not the technology.

## Formal reasoning about SQL

| Project | What it does | Relevance |
| --- | --- | --- |
| Cosette, HoTTSQL | Formal semantics of a SQL subset in Coq, used to prove query equivalence. | Shows how much effort NULLs and duplicates take. |
| SPES, VeriEQL, QED | Automated SQL equivalence provers or refuters. | Equivalence is harder than property checking. Useful for techniques. |
| SQLWitness ([arXiv 2610.22442](https://arxiv.org/abs/2610.22442)). Checked. | Refutes the equivalence of two queries across dialects by running generated test data through the database's own engine. | Recent, same space. Its use of the real engine to avoid false counterexamples is relevant to attacking the checker. |

The lesson is to avoid general equivalence and check stated properties of one implementation.

## Tools and standards

| Project | Role here |
| --- | --- |
| SQLGlot | The proposed SQL reader. |
| SQLMesh | Shows what compile-time understanding of SQL buys. |
| dbt | The incumbent. Its tests check data that exists, not all data. |
| ODCS. Checked. | The contract format the loader reads. |
| DMN | The decision table shape. |
| Semantic layers (MetricFlow, Malloy) | Where business metric definitions belong. |
| sqlproof on PyPI. Checked. | Property-based testing for PostgreSQL. Unrelated, shares the working name. |
| Hypothesis | Likely tool for generating contract-satisfying inputs. |
| Z3 | SMT solver for value-level claims. |
| Lean 4 | Candidate for proving the rules sound. |

## Platform note

Checked against the Databricks documentation on [constraints](https://docs.databricks.com/aws/en/tables/constraints) and on [query optimization using constraints](https://docs.databricks.com/aws/en/sql/user/queries/query-optimization-constraints):

- `NOT NULL` and `CHECK` constraints are enforced.
- Primary key, foreign key and unique constraints are informational and are not enforced. Uniqueness and referential integrity therefore stay on the assumption list as `to test`.
- With `RELY` on a primary key, the optimizer rewrites queries on the assumption that the key holds, and relying on a constraint that is not satisfied can lead to incorrect results. See [architecture.md](architecture.md#check-queries) for what that means for uniqueness checks.
