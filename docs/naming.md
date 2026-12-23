# Naming

`sqlproof` is a working name, chosen to get the repository started. It is good enough for private use and installs from a Git URL. It cannot be published to PyPI, because that name belongs to an unrelated project.

## What "SQL" means in the name

SQL is the language the claims are written in. It is not a requirement on the pipeline, which may be SQL, dbt, PySpark or something else. A final name that does not suggest "SQL pipelines only" would be an improvement. See [claims-and-implementations.md](claims-and-implementations.md).

## The collision

[`sqlproof` on PyPI](https://pypi.org/project/sqlproof/) is a property-based testing library for PostgreSQL. It is active and sits close enough to this idea to confuse people. If both packages are installed in one environment, they would also clash on the import name.

## What a final name needs

- A proof or evidence flavor.
- No implication that the pipeline must be written in SQL.
- It works in a sentence an engineer would say: "did it pass X?", "X rejected the PR."
- Searchable, so not a plain adjective.
- No legal or compliance connotation.
- Not cute, and not grander than a SQL checker deserves.
- Free on PyPI and not already used by a project in the same space.

## Candidates checked

Checked on 2026-12-23 against PyPI package names and GitHub repository names only. Domains and trademarks were not checked.

### Free on both

| Name | Note |
| --- | --- |
| `sqllemma` | Fits the design, but "lemma" needs explaining. |
| `sqlentail` | Accurate, but obscure. |
| `sqlproven` | Close to the existing `sqlproof`. |
| `sqltheorem` | Clear, a little grand. |
| `sqlwarrant` | Evidence flavor. |
| `martproof` | Narrow if the tool goes beyond marts. |
| `grainproof` | Names only the first feature. |
| `sqlqed` | QED is already a SQL research prover. |
| `lawfulsql` | Rejected. "Not lawful" would raise compliance alarms. |
| `truetospec` | Rejected. Clunky in a sentence. |
| `sqlcharter`, `sqlsignoff` | Product-side angle. |

### Ruled out

| Name | Reason |
| --- | --- |
| RattleSQL | Leans on another project's name. |
| Proviso | Taken on PyPI. |
| Verdict, `sqlverdict` | Taken on PyPI. |
| Witness, `sqlwitness` | Existing supply chain tool, and a SQL equivalence project named SQLWitness. |
| Lemma | Taken on PyPI. |
| `tospec` | Free on PyPI, but a GitHub project has nearly the same pitch. |
| Signoff | Crowded on GitHub. |
| SpecProof | Several projects in the same neighborhood. |
| Arbiter | Taken on PyPI, and a similar merge-gating project exists. |
| Sequitur | Too cute. |
| Euclid | Too ambitious for a SQL checker. |
| Sound, Airtight | Too generic to search for. |
| Anything with "Defender" | Reads as Microsoft. |
| `sqlspec` | Means the SQL standard, and is taken. |

### Not yet checked

Bulwark, Backstop, Spec guard, Codd, Caveat, Footnote, Inevitable.
