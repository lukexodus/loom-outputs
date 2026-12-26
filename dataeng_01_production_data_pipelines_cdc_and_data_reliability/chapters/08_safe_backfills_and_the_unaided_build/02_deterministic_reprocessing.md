## Deterministic Reprocessing

### Advance Organizer

You are in Chapter 8, on safe backfills. Three earlier ideas carry into this unit:

- **ch08.it01, The Backfill That Rewrote History:** re-running old dates can silently change numbers that people have already reported.
- **ch07.it06, Turn Raw Changes into Clean Tables:** clean tables are rebuilt from raw change rows, keeping the latest version of each key with a fixed tie-break.
- **ch04.it02, A Durable Partitioned Log:** each message in a log has a partition and an offset (its numbered position), and consumers can read from a chosen offset.

**The problem.** You will often need to **reprocess** data, which means running a transformation again over data you have already handled. A **transformation** is code that turns input rows into output rows. You might reprocess to fix a bug, restore a damaged table or build a new ML feature.

A transformation is **deterministic** when the same inputs give the same output every time. The hard part is knowing what "the same inputs" includes. This unit gives you a method: **list everything the code reads, then fix each item.**

---

> [!question] Entry Prediction  
> On 4 March, your job reports revenue for 3 March as **385.00 USD**:
>
| Order | Amount | Status on 4 March |
| --- | --- | --- |
| O1 | 100 EUR | paid |
| O2 | 200 EUR | paid |
| O3 | 50 EUR | paid |
>
> The exchange rate was 1.10 USD per EUR.
>
> By 20 March, O2 has been refunded, O3 has been deleted from the database, and the rate table now says 1.20.
>
> On 20 March you run **the same, unchanged script** for 3 March against the live database. It adds up paid orders from that day and applies the rate in the rate table. What number comes out? Write it down before opening the answer.

> [!check]- Answer & Why  
> **120.00 USD.** Only O1 is still a paid order, and $100 \times 1.20 = 120$.
>
> The code did not change, but two things it *reads* did: the order rows and the exchange rate. Unchanged code does not guarantee an unchanged result.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. Change one input at a time

The script has two kinds of data input. Hold each one still, or let it move:

| Order data | Exchange rate | Result (USD) |
| --- | --- | --- |
| Live (20 March) | Live (1.20) | 120.00 |
| As on 4 March | Live (1.20) | 420.00 |
| Live (20 March) | As on 3 March (1.10) | 110.00 |
| **As on 4 March** | **As on 3 March (1.10)** | **385.00** |

Only the last row reproduces the report. Fixing one input is not enough, because any input left free can still move the answer.

#### Step 2: Representational. Where "as on 4 March" lives

The live database has forgotten the old states. Your captured changes have not. Here is partition 0 of the orders topic:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 230" width="100%" role="img" aria-label="Pinned range on a log partition. Offsets 40 to 43 are inside the pinned range; offsets 44 and 45 arrived later. Retention removes the oldest offsets first.">  
<rect x="0" y="0" width="720" height="230" fill="`#ffffff`" />  
<text x="360" y="24" text-anchor="middle" font-family="sans-serif" font-size="16" font-weight="bold" fill="`#111827`">Pinned range on partition 0 (svg_diagram)</text>  
<path d="M60 85 V70 H475 V85" fill="none" stroke="`#1d4ed8`" stroke-width="2" />  
<text x="267" y="60" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#1d4ed8`">pinned [40, 44): read by the 4 March run</text>  
<path d="M480 85 V70 H685 V85" fill="none" stroke="`#6b7280`" stroke-width="2" />  
<text x="582" y="60" text-anchor="middle" font-family="sans-serif" font-size="14" fill="`#4b5563`">arrived later</text>  
<g fill="`#dbeafe`" stroke="`#1d4ed8`"><rect x="60" y="90" width="100" height="72" /><rect x="165" y="90" width="100" height="72" /><rect x="270" y="90" width="100" height="72" /><rect x="375" y="90" width="100" height="72" /></g>  
<g fill="`#f3f4f6`" stroke="`#6b7280`"><rect x="480" y="90" width="100" height="72" /><rect x="585" y="90" width="100" height="72" /></g>  
<g font-family="sans-serif" font-size="13" text-anchor="middle" fill="`#111827`">  
<text x="110" y="110" font-weight="bold">offset 40</text><text x="110" y="131">O1 insert</text><text x="110" y="150">100, paid</text>  
<text x="215" y="110" font-weight="bold">offset 41</text><text x="215" y="131">O2 insert</text><text x="215" y="150">200, paid</text>  
<text x="320" y="110" font-weight="bold">offset 42</text><text x="320" y="131">O3 insert</text><text x="320" y="150">50, paid</text>  
<text x="425" y="110" font-weight="bold">offset 43</text><text x="425" y="131">O2 insert</text><text x="425" y="150">duplicate</text>  
<text x="530" y="110" font-weight="bold">offset 44</text><text x="530" y="131">O2 update</text><text x="530" y="150">refunded</text>  
<text x="635" y="110" font-weight="bold">offset 45</text><text x="635" y="131">O3 delete</text><text x="635" y="150">removed</text>  
</g>  
<path d="M60 188 H330" stroke="`#b91c1c`" stroke-width="2" />  
<path d="M330 182 L344 188 L330 194 Z" fill="`#b91c1c`" />  
<text x="60" y="215" font-family="sans-serif" font-size="13" fill="`#b91c1c`">Retention removes the oldest offsets first</text>  
</svg>

The first new idea is the **pinned input range**: an exact start and end position, written down, for every partition the job reads. Here it is $[40, 44)$, which includes offsets 40 to 43 and excludes 44.

#### Step 3: Abstract. Name all the inputs

The exchange rate is **reference data**: lookup information that the job joins to its main rows. The rules (which statuses count, when a day starts, how to round) live in the code and its settings.

This gives the second new idea, **pinned code and as-of reference data**:

- **Pinned code** means one exact saved version of the logic and settings. A version-control *commit ID* is a label naming such a saved copy. (This is unrelated to a database `COMMIT`.)
- **As-of reference data** means using the value that applied at the relevant business time, read from a saved copy of the history that nobody edits.

The third idea, **output depends only on declared inputs**, ties them together:

$$
\text{output} = f(\text{input range},\ \text{code},\ \text{reference data})
$$

Here $f$ is your transformation. A **declared** input is one you have written down and fixed. A **hidden** input is anything else the code reads.

```mermaid
flowchart LR
    R["Pinned input range<br/>partition 0, offsets [40, 44)"] --> T["Transformation"]
    C["Pinned code and settings<br/>commit 9f2c1ab, reader schema 17"] --> T
    A["As-of reference data<br/>saved copy of rate history"] --> T
    T --> O["Revenue for 3 March<br/>385.00 USD"]
    H["Hidden inputs<br/>clock, live tables, arrival order, old target value"] -. "remove or declare each one" .-> T
```

---

### First-Principles Mechanism & Misconceptions

#### Why fixing all inputs fixes the output

Follow the code one step at a time. Suppose every step reads only declared inputs or results from earlier steps, and no step depends on chance or timing.

The first step gets the same values on every run, so it produces the same result. The second step therefore also gets the same values. This continues to the last line, so the output is the same.

One hidden input breaks the chain. To find hidden inputs, read your code and stop at every point where a value enters:

| Hidden input | How it changes the answer | Repair |
| --- | --- | --- |
| Live source table | Rows are updated or deleted | Read a pinned range of captured changes |
| End position "latest" | More messages arrive | Record a numeric end offset |
| `now()` | "Last 30 days" moves | Pass `as_of` as a parameter |
| Current exchange rate | The rate is overwritten | As-of join on a saved history copy |
| Arrival or row order | Ties pick different winners | Sort by source position, then a unique tie-break |
| Binary floating-point sums | Addition order can change the last digits | Use exact decimal numbers |
| Existing target value | `total = total + x` grows on each run | Assign or overwrite the result |
| "Latest" schema or library | Decoding or behavior changes | Record the schema ID and library versions |

A schema registry's compatibility check answers "can this reader decode that writer's data?" It does **not** answer "will the revenue come out the same?" The reader schema, including its defaults, is therefore part of the pinned code. Keep decoding strict, so that drift it cannot handle stops the run.

#### Choosing the range correctly

A pinned range needs three properties:

1. **Fixed by position.** "All events dated 3 March" is not pinned, because a late event can arrive next week.
2. **Complete at the start.** It must include the history needed for every key in the output. Otherwise, start from a saved snapshot with a known handoff position and replay the changes after it.
3. **Already stored at the end.** `end` must not pass the contiguous completed prefix, the point up to which every change is safely stored.

#### Worked example: a reproducible revenue job

**Step 1. Write a run record before computing.** This is a small file that names every declared input.

```json
{
  "input": [{"topic": "shop.orders", "partition": 0, "start": 40, "end": 44}],
  "input_sha256": "<hash of the four rows, in offset order>",
  "code_commit": "9f2c1ab",
  "reader_schema_id": 17,
  "fx_history_copy": "fx-2026-03-04",
  "day": "2026-03-03"
}
```

*Why:* you cannot pin later what you never recorded. The offsets say which positions to read, and the hash lets you confirm that their contents are unchanged.

**Step 2. Read only that range from bronze**, the immutable raw layer. A unique constraint on (topic, partition, offset) stops a retry from adding the same log position twice.

```python
events = [e for e in bronze
          if e["partition"] == 0 and 40 <= e["offset"] < 44]
```

*Why:* messages added after offset 43 cannot enter the result.

**Step 3. Make the computation depend only on its arguments.** Python's `Decimal` type does exact base-10 arithmetic.

```python
from decimal import Decimal

def daily_revenue(events, rates, day):
    latest = {}
    for e in sorted(events, key=lambda e: (e["lsn"], e["offset"])):
        latest[e["order_id"]] = e          # later position wins

    total = Decimal("0")
    for e in latest.values():
        if e["op"] == "delete" or e["status"] != "paid":
            continue
        if e["created_at"][:10] != day:    # timestamps are UTC text
            continue
        matches = [r for r in rates
                   if r["currency"] == e["currency"]
                   and r["valid_from"] <= day < r["valid_to"]]
        if len(matches) != 1:
            raise ValueError("need exactly one rate")
        total += Decimal(e["amount"]) * Decimal(matches[0]["rate"])
    return total.quantize(Decimal("0.01"))
```

*Why each choice:*

- Sorting by (LSN, offset) removes dependence on the order of the Python list. The duplicate O2 replaces an identical O2, so it adds nothing.
- `rates` and `day` arrive as arguments. The function reads no clock and no live table.
- A missing or overlapping rate raises an error instead of producing a plausible wrong total.

The result is $110 + 220 + 55 = 385.00$.

**Step 4. Write by replacing the result for that day.**

```sql
INSERT INTO daily_revenue (day, revenue_usd) VALUES (:day, :revenue)
ON CONFLICT (day) DO UPDATE SET revenue_usd = excluded.revenue_usd;
```

*Why:* a deterministic calculation can still be written twice. With `day` as a unique key, the second write leaves one row with the same value.

**Step 5. Test by disturbing the surroundings.** Shuffle the input list, change the live tables and run on a later date. The output must stay the same. Running twice in quick succession is a weak test, since hidden inputs may not have changed yet.

#### Faded example: your turn

> [!question] Complete the input audit  
> This job builds an ML feature:
>
> 
>
```sql
INSERT INTO customer_features (customer_id, spend_30d, tier)
SELECT o.customer_id, SUM(o.amount), c.tier
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
WHERE o.created_at >= now() - INTERVAL '30 days'
GROUP BY o.customer_id, c.tier;
```
>
> The first repair is done for you: replace live `orders` with `orders_rebuilt`, a table built from a pinned range. Find the other problems and repair each one.

> [!check]- Answer & Why
>
> 
>
```sql
BEGIN;
DELETE FROM customer_features WHERE as_of = :as_of;
INSERT INTO customer_features (customer_id, as_of, spend_30d, tier)
SELECT o.customer_id, :as_of, SUM(o.amount), c.tier
FROM orders_rebuilt o
JOIN tier_history_copy c
  ON c.customer_id = o.customer_id
 AND c.valid_from <= :as_of AND :as_of < c.valid_to
WHERE o.created_at >= :as_of - INTERVAL '30 days'
  AND o.created_at <  :as_of
GROUP BY o.customer_id, c.tier;
COMMIT;
```
>
> - **`now()`** was a hidden input. `:as_of` is now declared.
> - **No upper time bound** let orders after `as_of` into the feature, which is future-data leakage.
> - **Live `customers.tier`** gave past rows today's tier. The saved history copy gives the tier valid at `as_of`.
> - **Plain `INSERT`** added rows on every retry. Replacing the `as_of` window in one transaction also removes customers who no longer belong in it.
> - **Code** must still be recorded by commit ID. SQL text alone does not do that.

---

#### Misconception 1: "Re-querying the live source reproduces history"

> [!question] Predict  
> A colleague says: "Every row has `updated_at`. To rebuild 3 March, I'll select rows where `updated_at` falls on 3 March." On 20 March, which of O2 and O3 will the query return?

> [!check]- Answer & Why  
> **Refute:** neither one. O2's `updated_at` moved to the refund date. O3 was hard deleted, so no row remains to match.
>
> **Why:** an ordinary table holds current state. An update replaces the earlier values and a delete removes the row. A timestamp filter cannot recover either. For the same reason, polling `updated_at` does not safely capture deletes.
>
> **Repair:** rebuild from captured changes, which record the insert, the update and the delete as separate events. This only works for history you captured.

#### Misconception 2: "The log always retains everything a replay needs"

> [!question] Predict  
> The orders topic keeps messages for 7 days. On 20 March, you ask to replay offsets $[40, 44)$, written on 3 March. What can you rely on?

> [!check]- Answer & Why  
> **Refute:** you cannot rely on those messages being there. They are past the retention limit and eligible for deletion. (Apache Kafka's default time limit is 7 days.)
>
> A log can also be set to keep only the newest message per key, called **compaction**, which discards earlier states.
>
> **Why:** *durable* means stored safely according to the log's rules. It does not mean stored forever.
>
> **Repair:**
>
> - Copy raw changes to bronze before retention removes them, and keep them as long as you may need to replay.
> - Before reading, check that the source still covers the whole range. If it does not, stop. Some clients can jump to another offset when the requested one is gone (in Kafka, controlled by `auto.offset.reset`).
> - A fresh snapshot gives current state. It cannot recreate the missing past states.

---

### Contrasting Cases

| Case | What is fixed or changed | 3 March result | Verdict |
| --- | --- | --- | --- |
| **A. Reproduce** | Range $[40,44)$, original code and rates | 385.00 | Same declared inputs, same output |
| **B. Restate** | Range extended to $[40,46)$ | 110.00 | Deterministic, but answers "what do we know now?" |
| **C. Fix a bug** | Same range and rates, new code commit | May differ | Deterministic; the difference comes from the declared code change |
| **D. Non-example** | Live tables | 120.00 today | Cannot be reproduced reliably |
| **E. Non-example** | A, but the output is appended on each run | Two rows of 385.00 | Calculation repeats; the sink does not |

Three lessons follow from this table:

- **A and B are both valid.** Decide which question you are answering. Publishing B over A changes reported history, so it must be deliberate.
- **D passes a row-count check.** The report has one row for 3 March before and after, while its value falls from 385.00 to 120.00. Compare values or checksums, not only counts.
- **E shows that replay does not give exactly-once effects by itself.** Without an idempotent sink, a dashboard that sums both rows shows 770.00.

Determinism also does not prove correctness. A buggy rule run on pinned inputs returns the same wrong answer every time. That repeatability helps you isolate the bug, but quality checks are still needed.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why pinning the input range and code may still leave a job non-deterministic. Name three possible causes.

> [!check]- Answer & Why  
> The output is fixed only when **every** value the code reads is fixed. Possible causes include current reference data, the clock, random values, arbitrary tie-breaking, floating-point addition order, an external service and the target's existing value. Each can change between runs while the range and code stay the same.

> [!question] 2. Discrimination  
> Which job or jobs can be reprocessed deterministically? Assume that everything not mentioned is pinned.
>
> - **A:** At launch, it looks up the latest stored offset, records that number and reads up to it. Re-runs use the recorded number.
> - **B:** It reads every bronze row whose order date is 3 March, with no offset bound.
> - **C:** It calls a live exchange-rate service.
> - **D:** It picks the latest row per order by LSN only, and two *different* rows can share an LSN.

> [!check]- Answer & Why  
> **Only A.** "Latest" is used once to choose a number, and that number becomes the declared input.
>
> B can gain late rows. C depends on what the service returns at run time. D has no rule for which tied row wins; adding a tie-break that reflects their true order repairs it.

> [!question] 3. Novel transfer  
> A job rebuilds a product search index. It reads the current `products` table, splits descriptions into pieces using an unpinned library, sends them to the embedding model named `latest` and appends the vectors. Redesign it so that a rebuild can be repeated.

> [!check]- Answer & Why
>
> - **Data:** read a pinned range of captured product changes (plus a saved starting snapshot if needed), including deletes, so removed products do not return.
> - **Code:** record the commit ID, splitting settings and library versions.
> - **Model:** record an exact model version, since the model determines the output.
> - **Write:** replace all pieces for each product, and remove pieces for deleted products, so retries leave no extras.
> - **Meaning of "same":** some models may return slightly different numbers on different hardware or software. If exact vectors matter, save them. Otherwise, define an allowed tolerance. If the model version is withdrawn, saved vectors are what lets you restore the original index.

> [!question] 4. Spiral link: bronze, silver and gold  
> You found a bug in the code that builds silver. A colleague wants to repair gold by re-running the gold job on today's silver table. What is wrong, and where should you start?

> [!check]- Answer & Why  
> Today's silver table already contains the bug's effects. It is an output of the faulty code, so reusing it carries the error into gold.
>
> Start from a pinned range in **bronze**, rebuild silver with corrected, pinned code, then rebuild gold. Check the results before publishing. Bronze preserves what arrived, while silver and gold reflect decisions made by code.

---

### Retention Anchors

**Primitives**

- **Pinned input range:** recorded start and end positions for each partition.
- **Pinned code and as-of reference data:** exact logic and settings, plus the values that applied at the business time, from an unchanging copy.
- **Output depends only on declared inputs:** every value the code reads is written down and fixed.

**Causal edges**

- Hidden input changes → output can change without any code change.
- All inputs fixed and no chance or timing effects → same output.
- Deterministic calculation + idempotent write → safe to re-run.
- Raw history removed → that replay is no longer possible from that source.

**Refuted misconceptions**

- "The live source can reproduce history." It holds current state.
- "The log keeps whatever I need." It keeps what its retention settings preserve.
- "The row count matches, so the replay is right." Values can differ while counts agree.

**One question to carry into any backfill:** *What does this code read, and can each of those things change?*
