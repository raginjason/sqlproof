# Cases

A case is a piece of data that teaches something: an edge case, an anomaly, a boundary, or an ordinary example of the normal path. Many projects collect these long before they have a spec.

There are two kinds, and they share one record format:

- An **observed case** was captured from real data. It keeps its real keys and real values.
- A **synthetic case** was constructed, by hand or by a generator. It is keyed from a reserved range when it is created.

See [Observed and synthetic cases](#observed-and-synthetic-cases) for how they differ.

Cases are not only for exceptions. An ordinary record that behaves exactly as expected is a case too, and a collection needs them. See [Normal cases](#normal-cases).

This document describes how cases are recorded, how they link to rules, and how a whole collection can be assembled into one dataset to validate a pipeline end to end.

> The format below is a sketch. Nothing here is implemented.

## Why cases get identities

Without links, the cases are a pile of data and the rules are a list of claims. Nobody can say which cases a rule came from, which rule a case is evidence for, or what a rule change puts at risk.

Giving each case an identity and a few links turns the collection into the evidence base for the spec. Cases are also the examples in the three-instrument split described in [partial-by-design.md](partial-by-design.md), so this adds no new kind of artifact.

## What a case holds

```yaml
id: C-0142
kind: observed
title: Customer created during the segmentation outage
shows: customer exists with no segment row
expects: order lines kept, segment = unknown
triage: lifted
state: current

data: cases/C-0142/            # frozen input rows and expected output
captured: 2026-11-03

found_by:
  where: customers.created_at >= '2024-03-04' and no segment row
  matches_at_capture: 4812

about:
  customers: {customer_id: 88213}   # the real entity this case is about

links:
  - {exception: segments-gap-2024, role: inside}
  - {law: conserves row count, role: supports}
```

| Field | Purpose |
| --- | --- |
| `kind` | `observed` or `synthetic`. |
| `shows`, `expects` | One sentence each, in plain words. What the data does and what should come out. |
| `data` | The frozen snapshot: minimal input rows across tables, and the expected output rows. |
| `found_by` | Observed cases only. The predicate that located the case in real data. Provenance, not the case itself. |
| `about` | Observed cases only. The real entity the case concerns, by its real key. Lets anyone look it up again. |
| `links` | The rules, laws and exceptions this case bears on. |
| `triage` | What the spec did with the case. |
| `state` | Whether the case is still live. |

## Data and predicate: both, with different jobs

This section applies to observed cases. The snapshot is the case. The predicate records where it came from.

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
- **Keep real keys.** The key is the link back to reality. It is what lets an observed case be looked up again, checked against the predicate and trusted. Observed cases are never re-keyed.
- **Drop what the case does not need.** Names, emails and other personal attributes can usually be left out or blanked without weakening the case. Keep the keys and the columns the behavior depends on.
- **Treat snapshots as sensitive.** They are production rows. They belong under the same access controls as the source, which may mean a governed schema on the data platform, with only the metadata file in version control. A public repository holds synthetic cases only.
- **Honor deletion.** If a real record must be erased, the observed case that contains it must go too. A synthetic case modeled on it can take its place.

## Observed and synthetic cases

| | Observed case | Synthetic case |
| --- | --- | --- |
| Origin | Captured from real data | Constructed, by hand or by a generator |
| Keys | Real. Never changed. | Assigned from a reserved range at creation, so they cannot collide with real keys or with each other. |
| Evidence that something happens | Yes | No. It shows what would happen if it did. |
| Can be looked up in the source | Yes, by key or by predicate | No |
| Safe to publish | Usually not | Yes |
| Typical use | Grounding a rule, witnessing an exception | Filling gaps: combinations never observed, boundaries, background volume |
| Recorded with | `found_by`, `captured`, `about` | `generated_by` or `modeled_on` |

Both kinds link to rules with the same roles, share one id space and can be replayed. The difference is what they show. An observed case shows that reality does this. A synthetic case shows what the pipeline does with data of this shape.

A synthetic case can be modeled on an observed one:

```yaml
id: C-0318
kind: synthetic
modeled_on: C-0142
title: Customer with no segment row
data: cases/C-0318/
```

That is the route for publishing an example of a real anomaly, and for keeping a stand-in when the observed case has to be deleted.

Keying is settled when the data is created. Synthetic cases are keyed properly from the outset. Observed cases already are. Nothing is re-keyed afterwards.

## Normal cases

Edge cases get collected because they hurt. Left alone, a collection ends up describing every unusual path and none of the ordinary ones. Normal cases correct that.

A normal case is an ordinary record that behaves as expected. It uses the same format as any other case.

```yaml
id: C-0007
kind: observed
title: Ordinary order line with one customer and one segment
shows: a plain order line
expects: one fact row, all columns populated
triage: example_only
state: current
links:
  - {law: conserves row count, role: supports}
  - {rule: net_amount definition, role: supports}
```

What normal cases are for:

- **Breadth.** One normal case pins every column of the output, which is what anchors the plain columns that are not worth a proof. See [partial-by-design.md](partial-by-design.md).
- **A baseline.** An anomaly is only visible against what normal looks like.
- **Grounding rules.** A rule supported only by exceptions has never been shown to hold in the ordinary case.
- **Assembly.** An end-to-end dataset made only of edge cases is not a realistic test.

Whether a case is normal or exceptional does not need its own field. It follows from the links: a case with an `inside` link is an exception case, and a case with only `supports` links is a normal one.

A few are enough. Aim for one per pattern, one per branch of each decision table and one per report, not one per row shape.

## Links and roles

A link says how a case bears on a rule, law or exception.

| Role | Meaning |
| --- | --- |
| `supports` | The rule holds here. This case is part of why it is believed. |
| `inside` | The case falls within a named exception. |
| `boundary` | The case sits at the edge of a scope or a decision branch. |
| `refuted` | The case disproved an earlier version of a rule. |

Links are stored on the case only. The reverse index, from each rule to its cases, is generated, so the two directions cannot drift apart.

## Triage and state

A case carries two separate fields, because they answer different questions and change independently. A case can be lifted into an exception and, later, become historical.

**Triage** says what the spec did with the case.

| Triage | Meaning |
| --- | --- |
| `unclassified` | Imported, not yet triaged. A valid value. |
| `lifted` | Generalized into a rule, law or exception. |
| `example_only` | Kept as an example. No general rule was found. |
| `policy` | Turned into a run-time policy for bad source data. |

An existing collection can be imported as `unclassified` and linked gradually.

**State** says whether the case is still live.

| State | Meaning |
| --- | --- |
| `current` | Still true. For an observed case, the source still shows it. |
| `historical` | Observed cases only. The source no longer matches the snapshot. The case is a true record of how the data stood when it was captured. |
| `retired` | Withdrawn, for a reason unrelated to the source data changing. |

`historical` is deliberately neutral. It applies to a normal case as readily as to an anomaly, and it does not mean anything was wrong. A historical case is still a valid example: the pipeline must still handle data of that shape.

A historical case records how the source changed:

| `source_changed.how` | Meaning | Typical for |
| --- | --- | --- |
| `update` | The record changed in the ordinary course of business. | Normal cases |
| `backfill` | Missing data was supplied. | Anomalies |
| `correction` | Wrong values were fixed. | Anomalies |
| `deletion` | The records were removed on purpose. The case may have to be deleted too. | Either |
| `expiry` | The records aged out under retention. They are just gone. | Either |

"Resolved" is a word for anomalies, not for cases. A case becomes historical. If the case sat inside an exception and the source was backfilled or corrected, it is the exception that is resolved.

A retired case records why:

| `retired.reason` | Meaning |
| --- | --- |
| `not_an_anomaly` | On investigation, the behavior was expected. |
| `rule_changed` | The business rule changed, so the behavior is now legitimate. |
| `duplicate` | Another case shows the same thing. |
| `superseded` | Replaced by a better case. |

Synthetic cases are `current` or `retired`. They are never `historical`, because they do not depend on the source.

## When the source data changes

An observed case and a synthetic case answer to different things, so they age differently.

| | Observed case | Synthetic case |
| --- | --- | --- |
| Validity depends on | Reality | The spec |
| Goes out of date when | The source data is repaired, corrected or deleted | A rule it links to changes, or a source contract changes |
| Affected by a backfill | Yes | No |

Suppose observed case C-0142 shows a customer with no segment row, and synthetic case C-0318 is modeled on it. Then the gap is backfilled.

**The observed case** no longer matches reality. Its `found_by` predicate returns nothing, and its snapshot differs from the current source. It is not wrong: it is a true record of what the data did when it was captured. Its state becomes `historical`, and the snapshot is kept as the evidence for why a rule or exception was written.

**The synthetic case stays in place.** Nothing about it depended on the source. It keeps exercising the handling for a customer with no segment row, for as long as the spec says that handling should exist. The `modeled_on` link remains as provenance, even if the observed case is later retired or deleted.

The case records when that happened:

```yaml
id: C-0142
kind: observed
triage: lifted
state: historical
source_changed:
  at: 2027-02-11T14:30:00Z         # when the source changed, if known
  detected: 2027-02-12T06:00:00Z   # when the drift check first saw it
  how: backfill                    # update, backfill, correction, deletion or expiry
```

| Field | Meaning |
| --- | --- |
| `source_changed.at` | When the source data changed. Left empty if nobody knows. |
| `source_changed.detected` | When the change was first noticed. Always known. |
| `source_changed.how` | What kind of change it was. |

Both timestamps are in UTC. They are kept apart because they are often different, and the gap matters: between the two, the case was already stale without anyone knowing.

The change time is more than bookkeeping:

- **Replaying history.** A pipeline rerun against source data as it stood before `source_changed.at` still meets the data as the case shows it. The time says which reruns need the handling.
- **Explaining old output.** Reports produced before that time were built on the unrepaired data.
- **Bounding an exception.** If the exception stays, the time can close its scope: the deviation exists only in source data as of before the repair.

What happens next depends on the spec, not on the data:

| Spec decision | Observed case | Synthetic case |
| --- | --- | --- |
| Keep the exception and its handling | `historical`, kept as a record | Unchanged |
| Remove the exception, so the rule is universal again | `historical` | Kept, with its expectation inverted: the same data must now be flagged as a violation |
| Rewrite the rule | Re-triaged against the new rule | Expected output updated, or retired |

The second row is worth noting. When an exception is deleted, the cases that sat inside it become tests that the gap can never quietly reopen.

### Detecting drift

The tool can check observed cases against the source on a schedule and report what it finds. It never changes a case automatically.

| Signal | Meaning |
| --- | --- |
| `found_by` matches fell to zero | The anomaly was repaired. Candidate for `historical`. The check's run time becomes `source_changed.detected`. |
| A normal case's record has ordinary updates | Nothing is wrong. The case becomes `historical` with `how: update`, or is re-captured if a current example is wanted. |
| `found_by` matches are growing | The anomaly is live. For a case inside an exception, the exception is no longer closed. |
| Snapshot rows differ from the source for the same keys | The record was corrected or has changed since capture. |
| Keys in the snapshot no longer exist in the source | The record was deleted or expired. Check which, and whether the case must be deleted too. |

Synthetic cases need no such check. They are rechecked whenever the spec or a source contract changes.

This is the reason to keep both kinds. Observed cases tie the spec to what really happened, and they go stale as reality moves on. Synthetic cases hold the behavior in place regardless.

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

Replaying cases one at a time checks each in isolation. A stronger test combines all of them into a single dataset, runs the whole pipeline once from sources to reports, and validates everything together.

```text
  observed cases (real keys)        --+
                                      +-->  union  -->  one dataset  -->  run pipeline end to end  -->  validate
  synthetic cases and background    --+
  (reserved keys)
```

Because observed cases keep their real keys and synthetic data is keyed from a reserved range, combining them is a union. Nothing is remapped, and expected outputs stay valid as captured.

### What assembly has to solve

| Problem | Example | Approach |
| --- | --- | --- |
| Referential closure | A case has an order line but not its customer. | Capture the rows a case depends on when the case is captured. |
| The same entity in two observed cases | Two cases both include customer 88213. | Identical rows merge. Rows that differ mean the entity changed between captures, which is recorded as history or resolved by hand. |
| Cases captured at different times | A case from last year predates a column added since. | Snapshots are migrated when a source contract changes, as any fixture would be. |
| Realistic surroundings | Twenty edge cases and nothing else is not a realistic table. | Generate ordinary background rows from the spec, in the reserved key range. |
| Collisions with synthetic data | A generated key equals a real one. | Prevented by the reserved range. Checked at assembly. |

Two observed cases that share a real entity are related in reality, and the assembled dataset keeps that relationship. Re-keying would have erased it.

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
- **A shared environment.** Development gets a dataset in which every known edge case is present and labeled. Because it contains real rows, it needs the same access controls as the observed cases. A build from synthetic cases only is the version that can be shared widely.

Assembly is one rung of a larger ladder. Above it are filtered production data and full production volume. See [validation-ladder.md](validation-ladder.md).

### Limits

- **It is still a test.** It covers the cases that were collected, plus background. Proofs are what cover all data.
- **Background can mask problems.** Keep it plain, and keep it in the reserved key range.
- **Scale effects are out of reach.** A few thousand rows will not show what a billion do.
