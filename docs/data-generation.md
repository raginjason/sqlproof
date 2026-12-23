# The spec as input to a data generator

A second use for the spec, separate from checking SQL: it is a machine-readable description of what valid data looks like and how it behaves, which is exactly what a test data generator needs.

sqlproof does not have to be the generator. The requirement is that the spec is written so that one can read it.

## Who reads the spec

| Reader | Uses it to |
| --- | --- |
| People | Agree on what must be true. |
| The checker | Prove the SQL against it. |
| The run-time layer | Test assumptions against real data. |
| Implementors, including agents | Know what they must not break. |
| A data generator | Produce datasets that satisfy it, or break it in a chosen way. |

## What a generator can derive

| From | A generator can produce |
| --- | --- |
| Dataset contracts | Rows with valid types, keys, nullability and allowed values. |
| Relationships | Child rows that reference real parents, at realistic cardinalities. |
| Assumptions | Datasets that satisfy every assumption a proof relied on. |
| One assumption, negated | A dataset that breaks exactly that assumption and nothing else. |
| Exceptions | Rows inside an exception's scope, and rows just outside it. |
| Laws between systems | Pairs of records that agree, that disagree within the settling window, and that disagree past it. |
| Decision tables | One row per branch, plus rows that fall to the default. |
| Patterns | SCD2 histories with version changes, late-arriving facts, boundary timestamps. |
| Checker counterexamples | The exact rows from a Disproven verdict, as a reusable fixture. |
| Observed cases | Background rows to surround them, and a synthetic case modeled on any of them. The observed cases themselves are used as captured. |

## Assembling all cases end to end

A second generation task starts from the collected cases. Observed cases are real data and keep their real keys. The generator's job is everything around them: ordinary background rows and any synthetic cases, keyed from a reserved range so they cannot collide with real keys. The observed cases and the generated data are then combined by a plain union into one coherent dataset.

The whole pipeline is then run once, from sources to reports, and validated: every case's expected rows are present, every law holds across the combined data, the run-time checks fire for exactly the right rows, and each case gives the same result in the full run as it did alone.

See [cases.md](cases.md#assembling-every-case-into-one-dataset) for what assembly has to solve and what is validated.

## What that is good for

- **Testing pipelines without production data.** Development and CI get realistic, valid inputs with no privacy exposure.
- **Testing the run-time checks.** A dataset that violates one assumption should trip exactly one check. Generating it is the only practical way to confirm that.
- **Attacking the checker.** Generate data that satisfies the assumptions, run the real SQL on the real engine, and look for any Proven claim that fails. This is the soundness strategy in [architecture.md](architecture.md#soundness-strategy).
- **Rehearsing known anomalies.** An exception's scope describes the anomaly precisely enough to recreate it, so the handling can be tested before production data ever hits it.
- **Reproducing incidents.** A violation found at run time can be reduced to a small generated dataset and kept as a regression case.
- **Seeding examples.** Generated inputs can be run through a trusted implementation to draft expected outputs, which a person then confirms.

## What this asks of the spec format

- **Declarative scopes.** Exception scopes and filters are predicates a generator can satisfy or negate, not free text.
- **Explicit value domains.** Allowed values, ranges and formats are stated, so generated values are plausible.
- **Named assumptions.** Each assumption has an identity, so a generator can target one.
- **A reserved key range.** Generated data is keyed correctly when it is created, in a range real keys never use. Nothing is re-keyed later.
- **Time made explicit.** Settling windows, validity intervals and lateness bounds are numbers, not prose.

Stated rules, which are a sentence and a set of tests, are the part a generator cannot use. That is one more reason to keep them few.

## Scope

Building a generator is not part of the core tool. Keeping the spec readable by one is a design constraint on the spec format, and it costs little, because the checker needs the same precision.
