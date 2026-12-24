# Cases

A case is a recorded piece of data with an expected output and links to the claims it bears on. Cases are the third instrument in [partial by design](concepts.md#11-partial-by-design): they hold exact values across every column for a few inputs. Field definitions are in [spec-format.md](spec-format.md#case-records).

## Two kinds

| | Observed case | Synthetic case |
| --- | --- | --- |
| Origin | Captured from real data | Constructed, by hand or by a generator |
| Keys | Real. Never changed. | Assigned from a reserved range at creation, so they cannot collide with real keys. |
| Shows | That reality does this | What the pipeline does with data of this shape |
| Can be looked up in the source | Yes | No |
| Safe to publish | Usually not | Yes |
| Input goes out of date when | The source data changes | A source contract changes |
| Expected output goes out of date when | A linked claim changes | A linked claim changes |

Both share one record format and one id space.

```yaml
id: C-0142
kind: observed
title: Customer created during a segmentation outage
shows: customer exists with no segment row
expects: order lines kept, segment = unknown
triage: lifted
state: current
data: cases/C-0142/
links:
  - {claim: segments-gap-2024, role: inside}
  - {claim: fact_order_line.conserves(row_count), role: supports}
```

A synthetic case can be modeled on an observed one, with `kind: synthetic` and `modeled_on: C-0142`. That is how a real anomaly gets a publishable example, and how a stand-in is kept when an observed case must be deleted. A synthetic case modeled on an erased record must not copy its values.

**When a claim changes,** the expected output of every case linked to it may be wrong. Changing `net_amount` to subtract refunds invalidates the expected output of each earlier case with a refund. The change-impact check lists those cases, the spec owner confirms the new outputs, and rung 1 fails until that is done.

## Normal cases

Edge cases get collected because they hurt, so a collection tends to cover every unusual path and no ordinary one. A normal case is an ordinary record behaving as expected, recorded in the same format with only `supports` links.

- One normal case pins every output column, which is what anchors plain columns.
- An anomaly is only visible against what normal looks like.
- A rule supported only by exceptions has never been shown to hold ordinarily.

A few are enough: one per pattern, one per decision-table branch, one per report.

## Storing observed cases

An observed case has a snapshot and a predicate, with different jobs.

| | Snapshot | `found_by` predicate |
| --- | --- | --- |
| Is | The frozen input rows and the confirmed expected output | The condition that located the case in real data |
| Stable when the source changes | Yes | No |
| Shows how common the case is, and whether it still occurs | No | Yes |

The snapshot is the case. If the two disagree, the snapshot wins.

Observed cases are production data:

- **Keep real keys,** so the case can be looked up again. Drop personal attributes the behavior does not depend on.
- **Each field has a storage place,** listed in the case table in `spec-format.md`. The snapshot, `captured`, `found_by`, `about` and `source_changed` are stored under the same access controls as the source, for example in a governed schema on the data platform.
- **Version control holds the rest,** and its history makes deletion hard. So the free-text fields of an observed case (`title`, `shows`, `expects`) must not contain names, keys or amounts.
- **Honor deletion.** If a real record must be erased, the case holding it goes too.
- **A public repository holds synthetic cases only.**

## Links, triage and state

A link says how a case bears on a claim. It names the claim by its id or path, as defined in [spec-format.md](spec-format.md#referring-to-a-claim).

| Role | Meaning |
| --- | --- |
| `supports` | The claim holds here. |
| `inside` | The case falls within a named exception. |
| `boundary` | The case sits at the edge of a scope or a decision branch. |
| `refuted` | The case disproved an earlier version of a claim. |

Links are stored on the case. The reverse index is generated.

**Triage** records what the spec did with a case: `unclassified`, `lifted` into a claim, `example_only`, or `runtime_only` for bad source data that is handled by a run-time response and not by a claim. A collection can be imported as `unclassified` and linked gradually.

**State** records whether a case is still live: `current`, `historical` or `retired`. The two fields are independent. A case can be lifted and later become historical.

## When source data changes

An observed case answers to reality. When the source no longer matches its snapshot, the case becomes `historical` and records how the source changed:

```yaml
state: historical
source_changed:
  at: 2027-02-11T14:30:00Z         # when the source changed, if known
  detected: 2027-02-12T06:00:00Z   # when it was first noticed
  how: backfill
```

| `how` | Meaning |
| --- | --- |
| `update` | The record changed in the ordinary course of business. |
| `backfill` | Missing data was supplied. |
| `correction` | Wrong values were fixed. |
| `deletion` | The records were removed on purpose. |
| `expiry` | The records aged out under retention. |

`historical` is neutral. It applies to normal cases and anomalies alike, and a historical case remains a valid example. "Resolved" describes an exception, not a case.

The trigger is the source changing, not anything the spec does. A synthetic case is unaffected by source changes. If observed case C-0142 becomes historical after a backfill, a synthetic case modeled on it stays as it is. What happens to the synthetic case then depends on the spec:

| Spec decision | Synthetic cases inside the exception |
| --- | --- |
| Keep the exception | Unchanged. |
| Retire the exception | Kept, with expectations inverted: the same data must now be reported as a violation. |

Because a retired exception is kept in the spec, `inside` links still resolve.

A retired case records why: `not_an_anomaly`, `rule_changed`, `duplicate` or `superseded`.

Observed cases can be checked against the source on a schedule. The check reports and never edits a case. What it counts depends on the case:

- For a case inside an exception, it counts rows that match the exception's scope **and** violate the rule. A scope on immutable columns matches the same rows before and after a repair, so the scope alone shows nothing.
- For any other case, it counts rows that match the case's `found_by` predicate.

| Signal | Meaning |
| --- | --- |
| The count fell to zero | The behavior no longer occurs. Candidate for `historical`. |
| The count is growing | The anomaly is live. An exception may no longer be closed. |
| Snapshot rows differ from the source for the same keys | The record changed. |
| Keys no longer exist | The record was deleted or expired. |

## What the links let the tool check

| Check | Catches |
| --- | --- |
| Scope agreement | A case marked `inside` an exception whose scope it does not match, or an unmarked case inside a scope. |
| Claim agreement | A claim that does not hold on the data of a case that supports it. |
| Replay | An implementation that does not turn a case's input into its expected output. |
| Orphan cases | Cases linked to nothing. |
| Ungrounded claims | Claims with no cases. |
| Unwitnessed exceptions | Exceptions with no case inside them. |
| Change impact | The cases behind a claim that is being edited. |

## Assembling all cases

Replaying cases one at a time checks each alone. Assembly combines cases into one dataset and runs the pipeline end to end.

Observed cases keep their real keys, and synthetic cases and generated background rows use the reserved range, so combining them is a union. Two observed cases that share a real entity are related in reality, and the union keeps that. If their rows for the same key differ, the entity changed between captures, which is resolved by hand. Each snapshot must carry the rows it depends on, such as the customer for an order line.

Two datasets are assembled, because a failed assumption voids every guarantee on the output it touches:

| Dataset | Contains | Tests |
| --- | --- | --- |
| Clean | Only cases that satisfy every assumption, plus background rows | Every law and every claim |
| With violations | The clean set plus cases that violate an assumption | Only that the run-time checks fire for those cases and no others, and that each rule's `on_violation` response happens |

On the clean dataset:

| Check | Applies to |
| --- | --- |
| Each case's expected rows appear in the output | Outputs whose grain includes the case's own key. |
| Each case gives the same result as it did alone | The same outputs. |
| Aggregated outputs equal the total computed from the row-level output | Outputs that combine rows from several cases, such as a daily report. |
| Every law holds over the combined data | All outputs. |

Expected rows and the same-result check cannot be applied to an aggregate directly: two cases on the same date share one output row, and neither case's expected row appears.

If a case passes alone and fails in combination, rows are interacting in a way nobody specified: a window function that spans entities, a deduplication that picks across cases, or a join that matches more than intended. Replaying cases one at a time cannot find this.

Assembly is still a test. It covers what was collected plus background, and says nothing about volume.
