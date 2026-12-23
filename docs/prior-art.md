# Prior art

> This list came out of a short survey in December 2026. It is a starting point, not a literature review. Verify each entry before relying on it.

## Summary

The individual pieces exist. As far as the survey found, nobody has combined them with named exceptions, an assumption list and laws between systems.

| Piece | State |
| --- | --- |
| Static grain and fan-out checking | Exists. Reuse or learn from it. |
| SQL equivalence proving | Exists as research, for subsets of SQL. |
| Data contracts | Standardized in ODCS. |
| Run-time data tests | Widely available. |
| Value-level proofs against a spec | Not found. |
| Named, bounded exceptions | Not found. |
| Assumption list handed to run time | Partly, in one paper. |
| Laws between two systems with a settling window | Not found. |

## The inspiration

**Rattle** is a research-preview programming language from Anthropic, released in December 2026. It resembles Rust and adds formal verification: functions carry `requires` and `ensures` contracts, proofs live in a sibling proof language, and a checker refuses the build if they fail. Its guarantee runs down to machine code.

sqlproof borrows the pattern, not the technology. Rattle targets systems code and is described as unmaintained. The pattern is contracts, plus proofs, plus a checker that decides.

## Formal reasoning about SQL

| Project | What it does | Relevance |
| --- | --- | --- |
| Cosette, HoTTSQL | Formal semantics of a SQL subset in Coq, used to prove query equivalence. | Shows how hard full SQL semantics is. NULLs and duplicates dominate the effort. |
| SPES, VeriEQL, QED | Automated SQL equivalence provers or refuters. | Equivalence is a harder problem than property checking. Useful for techniques. |
| SQLWitness | SQL equivalence refutation across dialects. | Recent and in the same space. |

The lesson from this line of work is to avoid the general equivalence problem. sqlproof checks specific properties of one query at a time.

## Static analysis for data pipelines

| Project | What it does | Relevance |
| --- | --- | --- |
| SQLGlot | SQL parser, transpiler and optimizer with column lineage. | The proposed frontend. |
| SQLMesh | Transformation framework built on SQLGlot with semantic change detection. | Shows what compile-time understanding buys. |
| dbt (contracts, tests, unit tests, Fusion engine) | Run-time tests and growing static analysis. | The incumbent. Tests check data that exists, not all data. |
| grainguard | Static detection of joins that fan out under an aggregate. | The grain piece has been done. Evaluate before writing it again. |
| sqlsure | Deterministic checks on generated SQL, including fan-out double counting. | Same motivation: verify AI-written SQL. |
| "Pipeline Denotational Design" (arXiv 2608.12375) | Settles grain before data is read and emits verification queries for what depends on data. | Close to the assumption list idea. Read first. |

## Contracts and specification

| Project | What it does | Relevance |
| --- | --- | --- |
| ODCS (Open Data Contract Standard) | Vendor-neutral YAML for schema, keys, relationships, quality rules and SLAs. | The base for dataset contracts. |
| DMN | A standard for decision tables. | The table shape is worth borrowing. |
| Semantic layers (MetricFlow, Malloy) | Declare entities and measures, generate SQL. | The "spec owns the SQL" idea, without proofs. |

## Testing

| Project | What it does | Relevance |
| --- | --- | --- |
| sqlproof (PyPI) | Property-based testing for PostgreSQL: generates data, runs queries, shrinks counterexamples. | Not a foundation, since it tests on a different engine and cannot prove. The technique is what sqlproof would use to attack its own checker. Shares this project's working name. |
| Hypothesis | Property-based testing for Python. | Likely tool for generating contract-satisfying inputs. |

## Solvers and proof assistants

| Tool | Role here |
| --- | --- |
| Z3 | SMT solver for value-level claims. |
| Lean 4 | Candidate for proving the checker's rules sound, much later. |

## Platform note

On Databricks, `NOT NULL` and `CHECK` constraints are enforced, while primary and foreign keys are informational. Uniqueness and referential integrity therefore stay on the assumption list. Confirm against current platform documentation.
