# Cases

A case is a concrete piece of data that taught someone something: an edge case, an anomaly, a boundary, or an ordinary example of the normal path. Many projects collect these long before they have a spec.

This document describes how cases are recorded, how they link to rules, and how a whole collection can be assembled into one dataset to validate a pipeline end to end.

> The format below is a sketch. Nothing here is implemented.

## Why cases get identities

Without links, the cases are a pile of data and the rules are a list of claims. Nobody can say which cases a rule came from, which rule a case is evidence for, or what a rule change puts at risk.

Giving each case an identity and a few links turns the collection into the evidence base for the spec. Cases are also the examples in the three-instrument split described in [partial-by-design.md](partial-by-design.md), so this adds no new kind of artifact.

## What a case holds

```yaml
id: C-0142
title: Customer created during the segmentation outage
shows: customer exists with no segment row
expects: order lines kept, segment = unknown
status: lifted

data: cases/C-0142/            # frozen input rows and expected output
captured: 2026-11-03

found_by:
  where: customers.created_at >= '2024-03-04' and no segment row
  matches_at_capture: 4812

subject:
  customers: [customer_id]     # the entity this case is about

links:
  - {exception: segments-gap-2024, role: inside}
  - {law: conserves row count, role: supports}
```

| Field | Purpose |
| --- | --- |
| `shows`, `expects` | One sentence each, in plain words. What the data does and what should come out. |
| `data` | The frozen snapshot: minimal input rows across tables, and the expected output rows. |
| `found_by` | The predicate that located the case in real data. Provenance, not the case itself. |
| `subject` | Which entity the case is about, by key. Needed to combine cases safely. |
| `links` | The rules, laws and exceptions this case bears on. |
| `status` | Where the case is in triage. |

## Data and predicate: both, with different jobs

The snapshot is the case. The predicate records where it came from.

| | Snapshot (`data`) | Predicate (`found_by`) |
| --- | --- | --- |
| Stable when the source changes | Yes | No. A backfill makes it return nothing. |
| Survives retention and archiving | Yes | No |
| Runs with no production access | Yes | No |
| Holds the confirmed expected output | Yes | No |
| Shows how common the case is | No | Yes. Run it and count. |
| Shows whether the anomaly still exists | No | Yes. Zero means repaired. Growth means it is live. |
| Finds fresh instances | No | Yes |

If the two ever disagree, the snapshot wins.

Guidelines:

- **Store a predicate, not a whole query.** "Which rows" is the useful part. For a case inside an exception, the predicate is the exception's scope, so link to it instead of repeating it.
- **Keep snapshots minimal.** Only the few rows that show the behavior, and only the columns that matter.
- **Treat snapshots as sensitive.** Real rows need identifiers masked or replaced, and belong in a private project. A public repository should hold only synthetic cases. Where a real row cannot be kept, the predicate plus a generated equivalent is the fallback.

## Links and roles

A link says how a case bears on a rule, law or exception.

| Role | Meaning |
| --- | --- |
| `supports` | The rule holds here. This case is part of why it is believed. |
| `inside` | The case falls within a named exception. |
| `boundary` | The case sits at the edge of a scope or a decision branch. |
| `refuted` | The case disproved an earlier version of a rule. |

Links are stored on the case only. The reverse index, from each rule to its cases, is generated, so the two directions cannot drift apart.

## Status

| Status | Meaning |
| --- | --- |
| `unclassified` | Imported, not yet triaged. A valid state. |
| `lifted` | Generalized into a rule, law or exception. |
| `example_only` | Kept as an example. No general rule was found. |
| `policy` | Turned into a run-time policy for bad source data. |
| `retired` | No longer relevant. Kept for history. |

An existing collection can be imported as `unclassified` and linked gradually.

## What the links let the tool check

| Check | Catches |
| --- | --- |
| Scope agreement | A case marked `inside` an exception that does not match its scope, or an unmarked case that falls inside one. |
| Rule agreement | A rule that does not hold on the data of a case that claims to support it. |
| Replay | SQL that does not turn the case's input into its expected output. |
| Orphan cases | Cases linked to nothing: a hole in the spec. |
| Ungrounded rules | Rules with no cases: asserted without evidence. |
| Unwitnessed exceptions | Exceptions with no case inside them: never exercised. |
| Change impact | Editing a rule lists the cases that motivated it. |

The ratio is informative too. An exception with thirty cases is well understood. An exception with one case may be that case restated.

Cases also connect onward. A case links to a rule, and the rule links to the decision record that settled it, so any line of the spec can be traced back to the data that prompted it.

## Assembling every case into one dataset

Replaying cases one at a time checks each in isolation. A stronger test builds all of them into a single dataset, runs the whole pipeline once from sources to reports, and validates everything together.

```text
  all cases  --+
               +-->  assemble  -->  one dataset  -->  run pipeline end to end  -->  validate
  background --+
  (generated from the spec)
```

This is a data generation task. The generator reads the cases and the spec and produces one coherent world.

### What assembly has to solve

| Problem | Example | Approach |
| --- | --- | --- |
| Key collisions | Two cases both use `customer_id = 7`. | Re-key each case into its own id range. The `subject` field says which keys to remap. |
| Referential closure | A case has an order line but not its customer. | Each snapshot carries the rows it depends on, or the generator supplies them from the spec. |
| Conflicting facts | One case says customer 7 has a segment, another says it does not. | Resolved by re-keying. If the same real entity is meant, the cases must be merged by hand. |
| Meaningful values | A date that places a row inside an exception's scope. | Remap identities only. Leave values that rules depend on untouched. |
| Realistic surroundings | Twenty edge cases and nothing else is not a realistic table. | Generate ordinary background rows from the spec, in separate id ranges. |
| Expected outputs | Expected rows refer to the old keys. | Apply the same remapping to the expected output. |

Re-keying is safe only if the case says which columns are identities and which carry meaning. That is the reason for `subject`.

### What gets validated

| Check | Meaning |
| --- | --- |
| Every case's expected rows appear in the output | Each case still behaves correctly inside the full run. |
| Every law holds over the whole dataset | Conservation, grain and the rest, across cases and background together. |
| Run-time checks fire for exactly the right rows | Cases that violate an assumption are flagged. Nothing else is. |
| Row states match the case labels | Cases inside an exception come out as excepted. Unsettled ones come out as open. |
| Aggregates reconcile | Report totals equal the sum of what the cases and the background should contribute. |
| No interference | Each case gives the same result in the full run as it did alone. |

The last check is worth singling out. If a case passes alone and fails in combination, rows are interacting in a way nobody specified: a window function that spans entities, a deduplication that picks across cases, a join that matches more than intended. That is a real finding about the pipeline, and it is one that per-case replay can never produce.

### What this is good for

- **A regression suite for the whole pipeline,** rebuilt whenever a case is added.
- **A test of reports, not only tables.** Cases reach the final outputs through every intermediate step.
- **A rehearsal for cutover.** After the old system is gone, the assembled dataset is the standing end-to-end reference.
- **A check on the run-time layer.** It shows that the right alarms fire for the right rows.
- **A shared environment.** Development and demos get a dataset in which every known edge case is present and labeled.

### Limits

- **It is still a test.** It covers the cases that were collected, plus background. Proofs are what cover all data.
- **Background can mask problems.** Keep it plain, and keep its id ranges separate from the cases.
- **Scale effects are out of reach.** A few thousand rows will not show what a billion do.
