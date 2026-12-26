## Incident: Every Row Arrived, Every Price Was Wrong

A shop's checkout code has always written order totals into `orders.amount` as **cents** (hundredths of a dollar), so a $25.00 order is stored as `2500`. On Tuesday a new release starts writing whole dollars, so the same order is stored as `25`. The column, its name and its integer type stay as they were. (The example uses whole-dollar prices.)

Your log-based CDC pipeline copies every change correctly. The dashboard still reads `amount` as cents.

| order_id | Customer paid | `amount` stored | Dashboard shows |
| --- | --- | --- | --- |
| 101 | $25.00 | 25 | $0.25 |
| 102 | $40.00 | 40 | $0.40 |
| 103 | $12.00 | 12 | $0.12 |
| 104 | $80.00 | 80 | $0.80 |
| **Total** | **$157.00** | **157** | **$1.57** |

Other consumers inherit the error. A machine-learning (ML) feature such as "average order value" shrinks a hundredfold, and a support assistant that retrieves order text quotes the wrong price.

### Advance Organizer

So far you have built pipelines that **move data faithfully**: no lost changes, no harmful duplicates, late events handled, schema changes gated. This chapter asks a different question: **if the data arrived, is it right?**

This unit finds the limits of checks you already know. The next one turns expectations about data into runnable queries.

Three refreshers:

- **Invariants:** an incident becomes a statement that must always hold, which you can then test.
- **Idempotent daily aggregator:** rerunning a day overwrites its result with the same answer.
- **Expand, migrate, contract:** add the new form, move consumers to it, then remove the old form.

> [!question] Entry Prediction  
> Your pipeline has five checks. How many fail on Tuesday's orders?
>
> 1. Source row count equals sink row count.
> 2. Every source key appears in the sink exactly once, with no extras.
> 3. The schema registry's compatibility gate.
> 4. Strict decoding, which rejects missing fields and wrong types.
> 5. Every sink value equals the source value.

> [!check]- Answer & Why  
> **None.** The counts are 4 and 4, the keys match, the schema did not change, `25` is a valid integer, and the sink holds exactly what the source holds. The pipeline did its job. What changed is what the number *means*, and none of the five checks has any information about that.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the counting clerk

Picture a clerk receiving two pallets. Both have the same number of sealed boxes with the same labels, so the clerk approves both. One holds coins where the other holds banknotes.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Two identical-looking pallets of sealed boxes. Cutaways show coins in one and banknotes in the other, while a clerk approves both.](Attachments/ch07_it01_v1.jpg)
*The clerk counts and reads labels; neither action looks at what is inside.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

In the analogy, boxes are rows, the outside label is the field name and type, the contents are the meaning, and the clerk is a count check.

**Where the analogy breaks:** opening a box reveals coins or notes. Opening a row reveals only `25`. The unit is not stored inside the value at all.

#### Two words for two kinds of "valid"

- **Structural validity:** the record has the promised *shape*. The right fields are present, with the right types and permitted nulls.
- **Semantic validity** ("semantic" means "about meaning"): each value means what its consumers think it means, and matches the real-world fact.
- **Semantic corruption:** values stop matching that meaning or fact. The dangerous kind stays structurally valid, so nothing crashes.

#### Representational: where the checks look

```mermaid
flowchart LR
    REAL["Real event: customer paid 25 dollars"] --> APP["New checkout code writes dollars"]
    APP -->|"INSERT amount 25"| SRC[("Source: amount 25")]
    SRC -->|"log-based CDC"| SINK[("Sink: amount 25")]
    SINK --> DASH["Dashboard reads 25 as cents"]
    SRC -.-|"count, key and value checks compare these two"| SINK
```

The mistake enters **before** the source table. Every comparison between source and sink happens after it.

#### Worked example: beat one check at a time

The correct source rows, in cents, are 101→2500, 102→4000, 103→1200 and 104→8000. To build a corruption that fools a check, find something the check does not look at and change it.

**Step 1: fool the row count.** A count looks only at *how many*. So drop order 104 and deliver 103 twice into an append-only sink. There are still 4 rows, but the total is $89.00.

**Step 2: fool the key check too.** It looks only at *which keys, how many times*. So keep all four keys and give order 104 the amount `2500`. The total is now $102.00.

**Step 3: fool the value comparison too.** It looks only at *whether sink agrees with source*. So make the source itself wrong: the checkout code writes `25, 40, 12, 80`. The total is $1.57.

This script reproduces the three steps:

```python
def rows(amounts):
    return [{"order_id": i, "amount": a}
            for i, a in zip([101, 102, 103, 104], amounts)]

def count_ok(src, sink):
    return len(src) == len(sink)

def keys_ok(src, sink):
    return (sorted(r["order_id"] for r in src)
            == sorted(r["order_id"] for r in sink))

def types_ok(sink):
    return all(type(r["amount"]) is int for r in sink)

def values_ok(src, sink):
    return src == sink   # same rows, same order

good = rows([2500, 4000, 1200, 8000])
dollars = rows([25, 40, 12, 80])

cases = {
    "step1": (good, [good[0], good[1], good[2], good[2]]),
    "step2": (good, rows([2500, 4000, 1200, 2500])),
    "step3": (dollars, rows([25, 40, 12, 80])),
}
for name, (src, sink) in cases.items():
    print(name, count_ok(src, sink), keys_ok(src, sink),
          types_ok(sink), values_ok(src, sink))
```

| Corruption | Count | Keys | Types | Values match source |
| --- | --- | --- | --- | --- |
| Step 1: lose one, duplicate one | pass | **FAIL** | pass | **FAIL** |
| Step 2: wrong amount in sink | pass | pass | pass | **FAIL** |
| Step 3: wrong unit at source | pass | pass | pass | pass |

#### Faded example: your turn on the last steps

A `created_at` field holds a UTC instant. An order happens at `2026-12-23T18:30:00Z`, which is 02:30 on 24 December in Manila (UTC+8). A new release writes Manila clock time but still marks it as UTC: `2026-12-24T02:30:00Z`.

Done for you: the row count passes because no row was added or removed, and the key check passes because no key changed.

> [!question] Complete the analysis  
> (a) Do the type check and the source-versus-sink comparison pass? (b) Which consumer answer changes, if windows are UTC days?

> [!check]- Answer & Why  
> (a) Both pass. The wrong value is a well-formed timestamp, and the sink copies it exactly.  
> (b) The order moves from the 23 December window to the 24 December window. Both daily totals are wrong, while the two-day total stays right. Even a correct idempotent aggregator reproduces this error on every rerun, because its input is wrong.

#### Abstract: the invariant rule

A **check blind spot** is the set of corruptions that a check cannot tell apart from correct data.

Let $v_C(d)$ be everything about dataset $d$ that the verdict of check $C$ depends on. For a repeatable (deterministic) check:

$$
v_C(d_{\text{good}}) = v_C(d_{\text{bad}}) \;\Rightarrow\; C(d_{\text{good}}) = C(d_{\text{bad}})
$$

In words: **if a corruption changes nothing the check depends on, the check cannot change its answer.**

This gives a three-step recipe for finding a blind spot:

1. Write down what the check depends on.
2. Change something else.
3. Confirm that a consumer's answer changes, so the change matters.

### First-Principles Mechanism & Misconceptions

#### What each check cannot see

| Check | What it depends on | What it catches | What it cannot see |
| --- | --- | --- | --- |
| Row count | Number of rows | Net loss or surplus | Loss and surplus that cancel; any wrong value |
| Key check (completeness, uniqueness) | Keys and how often each appears | Missing, duplicate and ghost rows | Anything in non-key columns |
| Registry compatibility gate | Schema definitions, **no records** | Incompatible shape changes | Any change in how values are filled in |
| Strict decoding and type check | Each record's shape | Missing fields, wrong types | A wrong value of the right type |
| Source-versus-sink values | Agreement between two copies | Damage done by the pipeline | Errors already in the source |
| Table-metadata detection, migration gate | Table definitions | Column changes | A code change that leaves the table alone |

None of these checks is useless. Each guards a real failure. The mistake is reading "passed" as "correct" when it means "no problem *of this kind*".

#### Misconception 1: "Row-count checks downstream will catch corrupted data"

**Predict.** The dashboard table has 4 rows and the source has 4. Is the data verified?

**Refute.** All three worked corruptions had 4 rows. Their totals were $89.00, $102.00 and $1.57 instead of $157.00.

**Repair.** A matching count says only that the number of rows agrees. State it that narrowly, and ask separately about identity, shape, copy accuracy and meaning.

#### Misconception 2: "A schema-compatible change cannot change meaning"

**Predict.** The team documents the new unit in the schema. Will the registry block it?

```json
{"name": "amount", "type": "long", "doc": "order total in cents"}
{"name": "amount", "type": "long", "doc": "order total in dollars"}
```

**Refute.** It passes both backward and forward compatibility. Avro schema resolution matches names and types, and ignores the `doc` text. In Tuesday's incident, not even the `doc` changed.

**Repair.** Compatibility means *old and new schemas can decode each other's records*. It does not mean the decoded values are interpreted correctly. Treat a meaning change as a breaking change: add a new field such as `amount_dollars`, keep the old cents field correct, migrate consumers, then remove it.

A unit in the field name helps people notice, but code can still write dollars into `amount_cents`.

#### Why the data alone may never be enough

Suppose the shop had instead run a real 99%-off sale. Its rows would also read `25, 40, 12, 80`, correctly meaning cents. The two worlds produce **identical data**, so no check that depends only on these rows can separate them. You need knowledge from outside the copied values, such as the intended unit, a customer's receipt or the announced promotion.

This also means **replaying the CDC log repairs nothing**. Rewinding to an earlier position faithfully reapplies the same `25`.

**Boundary condition:** not every change of meaning is silent. If the release had written the text `"25.00"` into a string field, strict decoding would have rejected it. Silence requires the corruption to fit the old shape.

### Contrasting Cases

| Change | Shape changes? | Meaning wrong for consumers? | What happens |
| --- | --- | --- | --- |
| **A.** Cents become dollars for all new orders | No | Yes | Silent semantic corruption |
| **B.** Release goes live mid-day: 101 and 102 in cents, 103 and 104 in dollars | No | For some rows | Silent; total reads $65.92, which may look like a slow day |
| **C.** Status `"shipped"` now means "label printed", not "left the warehouse" | No | Yes | Silent; delivery-time features shift |
| **Non-example 1:** `amount` is renamed to `amount_dollars` | Yes | Would be, if read as cents | Strict decoding fails loudly on the missing `amount` |
| **Non-example 2:** real 99%-off sale | No | No | Unusual but correct data |

Compare A with non-example 1: the business intent is the same, but only the rename disturbs something a check reads. Compare A with non-example 2: the rows are the same, but the real-world facts differ.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a row count cannot detect a unit change.

> [!check]- Answer & Why  
> The verdict depends only on the number of rows. A unit change alters values inside rows and leaves the number unchanged, so the check receives the same input for good and bad data and must return the same answer.

> [!question] 2. Discrimination  
> Which are **structurally valid semantic corruptions**?  
> (a) A `double` field `weight` switches from grams to kilograms.  
> (b) A required field is dropped from new records.  
> (c) A `country` field starts holding the billing country instead of the shipping country that consumers expect.  
> (d) A retried batch appends the same rows again.

> [!check]- Answer & Why  
> **(a) and (c).** Shape and type are intact while meaning changes.  
> (b) is a structural failure, which strict decoding detects.  
> (d) is duplicate delivery into a non-idempotent sink. It damages uniqueness and raises the count, so it is visible without knowing what any value means.

> [!question] 3. Novel transfer: construct the corruption  
> An unseen table is `rides(ride_id, distance_m long, fare_cents long)`. Invent a corruption that passes count, keys, registry, types and source-versus-sink comparison. Name the blind spot.

> [!check]- Answer & Why  
> One answer: a release stores the fare **before** discount, where consumers expect the amount actually charged. Another: `distance_m` receives the straight-line distance instead of the driven distance.  
> A valid answer must (1) keep the rows and keys, (2) keep field names and types, (3) be written at the source, so the copy agrees, and (4) change a consumer's answer. The shared blind spot is that none of the checks knows what the number is supposed to represent.

> [!question] 4. Novel transfer: repair and backfill  
> The bad release ran from commit position `L1` up to, but not including, `L2`. All app servers switched at once at both points. Amounts are set only at insert, and nobody has edited the source rows since. A colleague proposes running `amount = amount * 100 WHERE amount < 100` on the sink. Give two flaws and a safer rebuild.

> [!check]- Answer & Why  
> **Flaw 1:** it guesses the unit from the value. A bad $150 order is stored as `150` and is missed, while a genuine 50-cent order is multiplied.  
> **Flaw 2:** it is not replay safe. Running it twice can multiply a small value twice.  
> **Safer:** rebuild into a separate table from the raw change table. For each key, if its **insert** has a commit position in `[L1, L2)`, its amount is in dollars, so assign `raw amount × 100`, including for later updates that carry that amount. Otherwise assign the raw amount. Apply changes in log order with position guards, so duplicates have no extra effect. Then atomically publish, and recompute the affected daily windows by overwriting them.  
> The stated assumptions matter. With a gradual rollout, old and new servers write during the same position range, so position alone cannot identify the unit. You would need per-row evidence.

> [!question] 5. Spiral link: registry and invariants  
> Would your tiny schema registry have rejected Tuesday's release? Then turn the incident into one invariant.

> [!check]- Answer & Why  
> **No.** The release submitted no schema change, and even resubmitting the same schema would pass, because the registry compares definitions and never reads an amount.  
> Invariant: *for every order, `amount` equals the total charged to the customer, expressed in cents.* It is precise, but testing it needs an independent record of what was charged. Comparing the sink with `orders.amount` only tests faithful copying.

### Retention Anchors

**Primitives**

- **Structural validity:** right shape.
- **Semantic validity:** right meaning and fact.
- **Semantic corruption:** wrong meaning or fact, often inside a right shape.
- **Check blind spot:** corruptions that leave the check's verdict unable to differ.

**Causal edges**

- A check depends on limited information → changes outside that information pass.
- Wrong at the source → faithful CDC copies it → source-versus-sink checks agree.
- Unchanged or compatible schema → records decode → meaning is still unverified.
- Meaning lives outside the value → detecting its change needs outside knowledge.

**Refuted**

- "Equal row counts mean correct data." They mean equal row counts.
- "Compatible means same meaning." It means the records can be decoded across schema versions.
- "Replaying the log fixes bad values." Replay reproduces what the log recorded.
