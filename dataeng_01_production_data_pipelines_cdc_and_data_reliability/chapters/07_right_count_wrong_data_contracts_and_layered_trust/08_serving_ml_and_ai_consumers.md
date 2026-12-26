## Serving ML and AI Consumers

### Advance Organizer

In **One Shop Database, Many Consumers**, one database fed dashboards, ML features and embedding retrieval. You have since built clean, trusted tables. This unit covers two ways trusted tables can still produce wrong results.

| Consumer | Question it asks | Failure in this unit |
| --- | --- | --- |
| A model learning from past orders | "What did we know **back then**?" | It is shown information from the future |
| A shop assistant searching reviews | "What is true **now**?" | It quotes a review that was deleted |

Terms used throughout:

- A **model** is a program that learns a guessing rule from past examples.
- A **feature** is an input to that guess, such as "number of past refunds".
- A **label** is the correct answer for a past example, such as "this order was refunded".
- **Training data** is the table of past examples, each with its features and label.
- **Prediction time** $T$ is the moment the live model has to make its guess.
- An **embedding** is a list of numbers representing the meaning of a piece of text.
- A **retrieval index** stores embeddings and finds the ones closest in meaning to a question.
- A **passage** is a short piece of a longer text, embedded on its own.

```mermaid
flowchart LR
    DB[(Shop database)] --> LOG[Write-ahead log]
    LOG --> CDC[CDC pipeline]
    CDC --> HIST[Feature history<br/>keeps every version]
    CDC --> IDX[Retrieval index<br/>keeps current text only]
    EX[Past orders, each<br/>with its time T] --> JOIN[Point-in-time join]
    HIST --> JOIN
    JOIN --> TRAIN[Training data]
    HIST --> LIVE[Live model reads<br/>newest version]
    IDX --> BOT[Shop assistant]
```

> [!question] Entry Prediction  
> A model guesses, at the moment an order is placed, whether it will be refunded. Ana places order 501 on **March 10**.
>
> - March 1: her account is created, with a refund count of 0.
> - March 8: a payment company refunds one of her older orders.
> - March 12: that March 8 refund finally reaches your pipeline (it arrived late).
> - March 14: order 501 is refunded, and the pipeline records it the same day.
>
> You build training data on April 30. What refund count belongs in the row for order 501: **0, 1 or 2**?

> [!check]- Answer & Why  
> **0.** On March 10 the live system had only heard of a count of 0.
>
> - **2** is today's value. It includes the refund of order 501 itself, which is the answer the model is supposed to guess.
> - **1** is what had really happened by March 10, but nobody in your system knew it until March 12. A live model could not have used it.

---

### Intuition to Formalism (Concreteness Fading)

#### Incident 1: The model that knew the future

The team joined every past order to the **current** customer table. In testing, the model looked excellent. In live use, it was poor. No job failed.

The cause was that testing used rows built the same flawed way. Order 501's refund count already contained order 501's own refund. Live, at checkout, that refund has not happened yet.

This is **future-data leakage**: a training example contains information that was not knowable at its prediction time.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 260" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Timeline for order 501 (svg_diagram)</title>  
<line x1="50" y1="80" x2="705" y2="80" stroke="currentColor" stroke-opacity="0.35" />  
<line x1="50" y1="165" x2="705" y2="165" stroke="currentColor" stroke-opacity="0.35" />  
<line x1="462" y1="35" x2="462" y2="230" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<text x="462" y="22" text-anchor="middle" fill="currentColor" font-weight="bold">T: order 501 placed (Mar 10)</text>  
<text x="10" y="45" fill="currentColor">Happened in the world</text>  
<text x="10" y="145" fill="currentColor">Readable by the live model</text>  
<circle cx="76" cy="165" r="7" fill="`#3a9d6a`" />  
<text x="55" y="190" fill="currentColor">v1: count 0 (Mar 1)</text>  
<circle cx="354" cy="80" r="7" fill="none" stroke="`#d9822b`" stroke-width="2.5" />  
<text x="354" y="66" text-anchor="middle" fill="currentColor">old order refunded (Mar 8)</text>  
<line x1="360" y1="83" x2="518" y2="158" stroke="`#d9822b`" stroke-width="2" stroke-dasharray="4 3" />  
<polygon points="525,162 514,162 518,153" fill="`#d9822b`" />  
<circle cx="532" cy="165" r="7" fill="`#d9534f`" />  
<text x="478" y="190" fill="currentColor">v2: count 1 (Mar 12)</text>  
<circle cx="624" cy="80" r="7" fill="none" stroke="`#d9534f`" stroke-width="2.5" />  
<text x="620" y="66" text-anchor="middle" fill="currentColor">order 501 refunded (Mar 14)</text>  
<line x1="624" y1="88" x2="624" y2="157" stroke="`#d9534f`" stroke-width="2" stroke-dasharray="4 3" />  
<circle cx="624" cy="165" r="7" fill="`#d9534f`" />  
<text x="710" y="212" text-anchor="end" fill="currentColor">v3: count 2 (Mar 14)</text>  
<text x="450" y="245" text-anchor="end" fill="`#3a9d6a`">← knowable at T</text>  
<text x="474" y="245" fill="`#d9534f`">not knowable at T →</text>  
</svg>

*Timeline for order 501 (svg_diagram): only the lower row, left of the dashed line, may feed the features.*

**Worked example: build the row for order 501.** All times are UTC, in 2026.

The pipeline keeps a history table. `available_from` is the moment a version became readable by the live model.

| version | refund_count | available_from |
| --- | --- | --- |
| v1 | 0 | Mar 1 09:00 |
| v2 | 1 | Mar 12 06:00 |
| v3 | 2 | Mar 14 10:05 |

| Step | Action | Why |
| --- | --- | --- |
| 1 | Fix $T$ = Mar 10 14:00 | This is when the live model had to answer |
| 2 | Keep versions with `available_from <= T`: only v1 | Later versions could not have been read |
| 3 | Take the newest remaining version: v1, count **0** | The live model reads the newest value it has |
| 4 | Attach label `was_refunded = yes` | The label is the answer, so it may come from after $T$ |

Doing this for every example is a **point-in-time correct feature join**:

```sql
SELECT order_id, prediction_time, refund_count,
       available_from AS feature_available_from, was_refunded
FROM (
  SELECT e.order_id, e.prediction_time, e.was_refunded,
         h.refund_count, h.available_from,
         ROW_NUMBER() OVER (
           PARTITION BY e.order_id
           ORDER BY h.available_from DESC, h.source_position DESC
         ) AS rn
  FROM order_examples AS e
  LEFT JOIN customer_feature_history AS h
    ON h.customer_id = e.customer_id
   AND h.available_from <= e.prediction_time
) AS ranked
WHERE rn = 1;
```

- The time condition selects only versions that existed for readers at that order's own $T$.
- `ROW_NUMBER` keeps one version per order. Without it, one order fans out into several rows.
- `source_position` breaks ties the same way on every run.
- `LEFT JOIN` keeps orders from customers with no earlier history.

> [!question] Faded example  
> Using the history table above, give the feature value for Ana's order 505 (placed Mar 12 05:00), order 520 (Mar 12 08:00) and order 640 (Apr 2). Then: what goes wrong if the time condition moves from `ON` to `WHERE`?

> [!check]- Answer & Why
>
> - **505 → 0.** v2 became readable at 06:00, one hour after this order.
> - **520 → 1.** v2 was readable and v3 was not.
> - **640 → 2.** All three versions were readable, and v3 is newest.
>
> In `WHERE`, an order with no history has an empty `available_from`, fails the test and vanishes. The left join then behaves like an inner join, and new customers silently disappear from training.

#### Incident 2: The deleted review that kept talking

Ana posted review 88 and accidentally included her phone number. She deleted it. The source row vanished, and the warehouse table removed it correctly. A week later, the shop assistant still quoted her phone number.

The pipeline had copied the review's text into the retrieval index, and nothing told the index to remove it.

The fix is **update and delete propagation to a retrieval index**: every source change that alters or hides text must change the matching index entries.

One review can produce several passages, so each entry needs a predictable ID (`88#0`, `88#1`) and must remember its `review_id`.

**Worked example: follow review 88 through the log.**

| Log position | Change received | Action | Entries for 88 afterwards | Why |
| --- | --- | --- | --- | --- |
| 100 | insert, two passages | write both | `88#0`, `88#1` | New source text |
| 140 | edit, now one passage | **remove all**, write one | `88#0` | Overwriting `#0` alone would leave old `#1` behind |
| 170 | delete | remove all, record (88, 170) | none | The record is a tombstone |
| 140 again | redelivered edit | skip, since 140 ≤ 170 | none | Without the guard, the review would come back |

The same logic in Python. `split`, `embed` and the `index` operations stand for whatever tools you use.

```python
def apply(event, index, positions):
    key = event["review_id"]
    if event["position"] <= positions.get(key, -1):
        return                        # duplicate or older change
    index.remove_all(key)             # every passage of this review
    if event["op"] != "delete" and not event["row"]["is_deleted"]:
        for n, passage in enumerate(split(event["row"]["text"])):
            index.upsert(f"{key}#{n}", embed(passage), passage, key)
    positions[key] = event["position"]  # must be saved durably
```

Order matters for crash safety. Change the index first, save the position second, and commit the consumer offset last. After a crash, the event is delivered again and redoing it gives the same result.

This sketch assumes one worker handles a given review at a time, which partitioning by `review_id` provides.

> [!question] Faded example  
> Review 91 arrives as: insert at position 200 (three passages), then an update at position 230 that sets `is_deleted = true`, then the insert from 200 again. State the index entries for 91 after each.

> [!check]- Answer & Why
>
> 1. **After 200:** `91#0`, `91#1`, `91#2`.
> 2. **After 230:** none. A soft delete arrives as an update, but its meaning is "stop showing this". Treating it as an ordinary edit would embed hidden text again.
> 3. **After the repeated 200:** none. 200 ≤ 230, so it is skipped.

#### The two abstract rules

**Training rule (look back).** For customer $k$ and prediction time $T$, let $a_v$ be the time version $v$ became readable. Choose

$$
v^{*} = \arg\max_{v \,:\, a_v \le T} a_v
$$

In words: among versions readable by $T$, take the newest.

**Index rule (follow the present).** Once the pipeline has applied source position $p$:

$$
\text{entries}_p(k) = \begin{cases} \text{none} & \text{if } k \text{ is deleted or hidden at } p \\ \text{entries built from } k\text{'s text at } p & \text{otherwise} \end{cases}
$$

The second rule is convergence to source state, applied to a new kind of sink.

---

### First-Principles Mechanism & Misconceptions

**Why leakage happens.** A current-state table holds one value per customer, and each update destroys the previous one. Joining last March's order to it silently answers "what is the value now?"

**Why deletes get stuck.** The index is a separate sink holding its own copy. A change to a copy happens only when some step of your pipeline makes it.

> [!question] Predict: misconception 1  
> "The current refund counts passed every quality check this morning. They are the most accurate values we have, so they are fine for building training data." Do you agree? Would a row-count check expose a problem?

> [!check]- Answer & Why  
> **Refute:** the values are accurate about **today** and wrong about March. The leaked table has the same number of rows, the same columns and believable counts. Row counts, column rules and reference checks can all pass.
>
> **Repair:** keep history, join at each example's $T$, carry the feature's time into the output, and run a violation query that must return nothing:
>
> 
>
```sql
SELECT order_id FROM training_set
WHERE feature_available_from > prediction_time;
```
>
> This check has a blind spot. If someone copies current values but writes a false or missing time, it can pass. Review how the time column is produced.

> [!question] Predict: misconception 2  
> "We deleted the row at the source, and our change pipeline is healthy. So its embedding is gone from the search index." What must be true for this to hold?

> [!check]- Answer & Why  
> **Refute:** deleting a source row does not by itself reach a separate index. All of these links must work:
>
> 1. The pipeline **captures** the delete. Log-based CDC can, if the table's deletes are captured. Polling `updated_at` cannot see a hard-deleted row.
> 2. The delete event **identifies** the source key.
> 3. The index step **handles** deletes and removes every passage for that key.
> 4. Older redelivered changes are **blocked** by the saved position.
>
> **Repair:** build all four, then search the index for the deleted text to confirm. Some index products may apply removals with a delay, so check what yours promises.
>
> One exception: if vectors live in the same database as the reviews, and the database is declared to delete them with their parent row, it can do this for you. Verify that declaration exists.

#### Boundary conditions

- **"Knowable" means readable by the live model.** Event time can be much earlier. Arrival in the raw layer can also be slightly earlier, so using it may leak by the length of the pipeline's delay.
- **Record `available_from` once.** A redelivered change must not create another version or change the first recorded time. Count distinct refunds instead of adding 1 per delivery.
- **No history means no reconstruction.** If only full refreshes were kept, overwritten values are gone. Retained raw changes with their original arrival times can rebuild an approximation.
- **Removal is not instant.** The index rule holds after the delete has been applied. Set a freshness objective for deletes and measure the lag.
- **Gaps need cleanup.** After re-snapshotting, also remove index entries for reviews absent from the snapshot.
- **Schema changes still matter.** A renamed `text` column read with silent null substitution could embed empty text. Keep strict decoding and your compatibility gates.
- **The index is not the only copy.** Raw layers and training tables may still hold deleted text. Privacy obligations may require removing it there too.

To audit the index, export its entry list into a table and compare it with the source at a matching source position:

```sql
SELECT i.entry_id
FROM index_entries AS i
LEFT JOIN reviews AS r
  ON r.review_id = i.review_id AND r.is_deleted = FALSE
WHERE r.review_id IS NULL;
```

Any row returned is a ghost. This query does not find **missing** or **outdated** entries. For those, compare in the other direction and compare saved positions.

---

### Contrasting Cases

**Which time rule applies?**

| Case | Correct choice | Deciding reason |
| --- | --- | --- |
| Training a refund model on March orders | Value readable at each order's $T$ | Must imitate what the live model knew |
| Training a delivery-delay model on "open orders in the warehouse" | Count readable at each shipment's $T$ | Same rule, different feature |
| **Non-example:** the live model scoring an order right now | Newest available value | $T$ is now, so the newest value is knowable |
| **Non-example:** `was_refunded` recorded after $T$ | Use it as the label | It is the answer, and is never given to the model as an input |

**Which source changes must reach the index?** Here the index stores only review text and `review_id`.

| Source change | Index action |
| --- | --- |
| Review text edited | Replace all entries for that review |
| Review hard-deleted | Remove all entries |
| Review marked hidden | Remove all entries |
| **Non-example:** internal "staff has read this" flag changes | None, because neither the text nor its visibility changed |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> State the rule for choosing a feature value in a training row. Why is "latest value that **happened** before $T$" not enough?

> [!check]- Answer & Why  
> Take the newest version that was **readable by the live model** at or before $T$. A late event can happen before $T$ and arrive after it. Selecting by event time would give training a fact the live model did not have.

> [!question] 2. Discrimination  
> Each training row has its own $T$. Which of these leak?
>
> 1. Lifetime order count, read from today's customer table.
> 2. Average product rating, computed from reviews readable before $T$. Some were deleted after $T$.
> 3. Refund count filtered by the date the refund happened, ignoring late arrival.
> 4. The refund outcome, used only as the label.

> [!check]- Answer & Why
>
> - **1 leaks:** it includes orders placed after $T$.
> - **2 does not leak:** those reviews were visible at $T$. Whether you are still **allowed** to use deleted reviews is a separate privacy question.
> - **3 leaks** whenever an event happened before $T$ but arrived after it.
> - **4 does not leak:** a label is not an input.

> [!question] 3. Novel transfer: a clinic  
> A model guesses at booking time whether a patient will miss the appointment. Patient P missed one visit on Monday at 17:00. The feature table is loaded nightly, and that load finished Tuesday at 02:00. P books again Monday at 20:00. Does the training row for this booking count Monday's missed visit?

> [!check]- Answer & Why  
> **No.** The miss happened before the booking, but the live model could not read it until Tuesday 02:00. Using it would train on fresher data than the clinic actually provides. If that freshness matters, improve the pipeline, then collect examples under the new timing.

> [!question] 4. Novel transfer: a help center  
> A team's consumer commits its offset, then upserts passages as `article#n` for inserts and updates. It ignores delete events because "upsert keeps the index current". Its index entry count looks normal. Find the faults.

> [!check]- Answer & Why
>
> - **Deletes are ignored,** so deleted articles stay searchable.
> - **Shrinking edits leave surplus passages,** since upsert only touches the IDs it writes. Replace the whole set for the article.
> - **The offset is committed too early,** so a crash can permanently lose a change. Write first, then commit.
> - **There is no position guard,** so a replay can restore old or deleted text.
>
> A normal entry count proves little: ghosts and missing entries can cancel each other out.

> [!question] 5. Spiral link  
> (a) What does this unit's deleted review share with **Deleted at the Source, Alive in the Warehouse**? (b) From **Turn Raw Changes into Clean Tables**, should the training join read the latest-per-key table or the history table?

> [!check]- Answer & Why  
> **(a)** Both are ghosts: a derived copy outlives its source row because the delete was never captured or never applied. Each new sink needs its own delete handling and reconciliation.
>
> **(b)** The **history table**, with intervals based on when versions became readable. Latest-per-key keeps only the present, which is useful for the live model but leaks into past examples.

---

### Retention Anchors

**Primitives**

- **Prediction time $T$:** the moment the guess must be made.
- **Point-in-time join:** for each example, take the newest version readable at its $T$.
- **Leakage:** training sees what the live model could not have known.
- **Delete propagation:** source removals and edits reach every index entry.

**Causal edges**

- Overwritten history → current values in past rows → good test results, poor live results.
- Late arrival → event time differs from knowable time → select by availability.
- Separate index copy → no handling of deletes → deleted text stays searchable.
- Shorter edit plus upsert only → leftover passages → replace the whole set.
- Redelivery without a position guard → deleted text returns.

**Refuted misconceptions**

- "Latest values are fine for training." They answer about now, not about $T$.
- "Deleting the row removes its embedding." A separate index changes only when your pipeline changes it.
- "Healthy row counts mean correct data." Counts can match while values come from the future or deleted text remains.
