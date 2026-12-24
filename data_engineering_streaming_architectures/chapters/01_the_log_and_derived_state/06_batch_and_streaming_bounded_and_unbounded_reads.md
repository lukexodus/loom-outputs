## Batch and Streaming: Bounded and Unbounded Reads

### Advance Organizer

This chapter is about one idea: keep a **log**, and calculate results from it. This unit answers the next practical question: **how much of the log do you read, and when do you publish an answer?**

Two refreshers:

- **State is a fold over the log:** start with an empty result and apply records one at a time, in order.
- **A one-partition Kafka topic is a durable log:** it is one ordered list in which each record has an offset, and reading a record does not remove it (retention or compaction can).

By the end you can calculate the same totals in two ways and explain why two reported numbers differ.

> [!question] Entry Prediction  
> A food stall closes at 12:00. A report that reads the whole log at 12:00 says sales were **17**. A program that has been adding up sales all along shows **31** at 12:30. Nobody has edited any record. Which number is wrong?
>
> - (a) 31, because live running totals are only estimates
> - (b) 17, because the report has a bug
> - (c) Possibly neither
> - (d) The two can only be compared if each has its own database

> [!check]- Answer & Why  
> **(c).** A total describes *the records that were read*. If some sales reached the log after 12:00, the report could not include them. Both numbers can be correct answers about different sets of records. You will reproduce this exact 17 and 31 below.

---

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

The stall has two tills (cash registers), A and B. Each sale is sent to a one-partition topic. All sales are made before 12:00, but a till with a weak connection may deliver late.

| Offset | Sale ID | Till | Amount | Reached the log at |
| --- | --- | --- | --- | --- |
| 0 | s1 | A | 5 | 11:10 |
| 1 | s2 | B | 3 | 11:25 |
| 2 | s3 | A | 7 | 11:40 |
| 3 | s2 | B | 3 | 11:41 (retry of the same sale) |
| 4 | s4 | A | 2 | 11:55 |
| 5 | s5 | B | 10 | 12:05 (delayed) |
| 6 | s6 | A | 4 | 12:20 (delayed) |

A **cutoff** is the first offset you do *not* include. Cutoff 5 means offsets 0, 1, 2, 3 and 4.

#### Two ways to read the same log

A **bounded** input has an end that is fixed for this run, so the program can finish. "Read offsets 0 up to cutoff 5" is bounded.

An **unbounded** input has no known end. The program handles what is there and then waits for more. "Read from offset 0 and keep going" is unbounded.

With Kafka's command-line reader, the difference is one option (this needs a running broker with a `sales` topic holding these records):

```bash
# Bounded: stop after 5 records
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic sales --partition 0 --offset 0 --max-messages 5

# Unbounded: keep waiting for new records (Ctrl+C to stop)
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic sales --partition 0 --offset 0
```

The topic is the same in both. **Bounded or unbounded describes what this read asks for.** Processing a bounded input is usually called **batch** processing. Processing an unbounded input as it arrives is called **stream** processing.

#### Worked example 1: full recompute at cutoff 5

A **full recompute** starts from nothing and reads every record before the cutoff. The program keeps a `seen` collection of sale IDs so that a retry is counted only once.

| Offset | Sale ID seen before? | Action | A | B |
| --- | --- | --- | --- | --- |
| start |  | empty state | 0 | 0 |
| 0 (s1) | no | add 5 to A | 5 | 0 |
| 1 (s2) | no | add 3 to B | 5 | 3 |
| 2 (s3) | no | add 7 to A | 12 | 3 |
| 3 (s2) | **yes** | skip | 12 | 3 |
| 4 (s4) | no | add 2 to A | **14** | **3** |

Total at cutoff 5: $14 + 3 = 17$.

The skip at offset 3 matters. Adding `s2` again would report a sale that never happened.

#### Worked example 2: incremental processing

**Incremental processing** means saving your state and, next time, applying only the new records to it. The saved state has three parts:

1. `totals`: the answer so far.
2. `seen`: the sale IDs already counted.
3. `next_offset`: where to resume.

| Run | Offsets read | What happens | Saved totals | Saved `seen` | `next_offset` |
| --- | --- | --- | --- | --- | --- |
| 1 (cutoff 3) | 0, 1, 2 | add s1, s2, s3 | A 12, B 3 | s1, s2, s3 | 3 |
| 2 (cutoff 5) | 3, 4 | skip s2, add s4 | A 14, B 3 | s1 to s4 | 5 |
| 3 (cutoff 7) | 5, 6 | add s5, s6 | A 18, B 13 | s1 to s6 | 7 |

Run 2 reads two records instead of five, yet reaches the same 17. Run 3 reaches $18 + 13 = 31$.

#### Run it

Save this as `totals.py` and run `python3 totals.py`. A `set` is a collection that holds each item once. `log[3:5]` means the items at positions 3 and 4.

```python
log = [                 # list position = offset
    ("s1", "A", 5),
    ("s2", "B", 3),
    ("s3", "A", 7),
    ("s2", "B", 3),     # retry
    ("s4", "A", 2),
    ("s5", "B", 10),    # delayed
    ("s6", "A", 4),     # delayed
]

def apply(record, totals, seen):
    sale_id, till, amount = record
    if sale_id not in seen:
        seen.add(sale_id)
        totals[till] = totals.get(till, 0) + amount   # 0 if till is new

def full_recompute(cutoff):
    totals, seen = {}, set()
    for record in log[:cutoff]:
        apply(record, totals, seen)
    return totals

state = {"totals": {}, "seen": set(), "next_offset": 0}

def incremental(cutoff):
    for record in log[state["next_offset"]:cutoff]:
        apply(record, state["totals"], state["seen"])
        state["next_offset"] += 1
    return state["totals"]

for cutoff in (3, 5, 7):
    print(cutoff, incremental(cutoff), full_recompute(cutoff))
```

Expected output, with incremental first and full recompute second:

```text
3 {'A': 12, 'B': 3} {'A': 12, 'B': 3}
5 {'A': 14, 'B': 3} {'A': 14, 'B': 3}
7 {'A': 18, 'B': 13} {'A': 18, 'B': 13}
```

This script keeps state in memory, so it is lost when the program ends. A real job must store it durably.

#### Faded example

> [!question] Finish the incremental run  
> A different log begins: offset 0 = (t1, A, 8), offset 1 = (t2, B, 4), offset 2 = (t3, A, 1).  
> Saved state: totals A 9, B 4; `seen` = t1, t2, t3; `next_offset` = 3.  
> New records: offset 3 = (t2, B, 4), offset 4 = (t4, B, 6), offset 5 = (t5, A, 2). Run to **cutoff 5**.
>
> - Step 1 (done for you): offset 3 is `t2`, which is in `seen`, so skip it. Totals stay A 9, B 4 and `next_offset` becomes 4.
> - Step 2: process offset 4.
> - Step 3: state the final totals, `seen` and `next_offset`.
> - Step 4: check your result with a full recompute.

> [!check]- Answer & Why  
> **Step 2:** `t4` is new, so add 6 to B, giving B 10.
>
> **Step 3:** A 9, B 10, total 19; `seen` = t1, t2, t3, t4; `next_offset` = 5. Offset 5 is excluded because the cutoff is the first offset *not* read.
>
> **Step 4:** Unique sales before offset 5 are A: $8 + 1 = 9$ and B: $4 + 6 = 10$. They match because the saved state held everything the first three records contributed, including which IDs were counted.

#### The picture

```mermaid
flowchart LR
    L["One log<br/>offsets 0, 1, 2, ..."]
    E["Empty state"] --> F["Full recompute<br/>reads offset 0 to cutoff"]
    S["Saved state<br/>totals, seen, next_offset"] --> I["Incremental run<br/>reads next_offset to cutoff"]
    L --> F
    L --> I
    F --> R1["Totals at cutoff"]
    I --> R2["Totals at cutoff"]
    I -->|"save new state"| S
```

#### The abstract rule

Let $S_c$ be the state (totals and seen IDs) after all records before offset $c$. A full recompute is:

$$
S_c = \text{fold}(\text{apply},\ \text{empty},\ \text{log from } 0 \text{ to before } c)
$$

An incremental run continues from an earlier point $b$:

$$
S_c = \text{fold}(\text{apply},\ S_b,\ \text{log from } b \text{ to before } c)
$$

**Both give the same $S_c$ when they cover the same records, in the same order, with the same deterministic logic, and $S_b$ is complete and correct.** A fold handles one record at a time, so you can pause between any two records and resume later.

#### Latency versus completeness

**Latency** here means how long you wait before an answer is available. **Completeness** means how much of what belongs in the answer is actually in it. For the stall's total sales:

| Publish at | Cutoff | Total | Wait after closing | Share of the amount eventually logged |
| --- | --- | --- | --- | --- |
| 12:00 | 5 | 17 | 0 min | 17/31, about 55% |
| 12:10 | 6 | 27 | 10 min | 27/31, about 87% |
| 12:30 | 7 | 31 | 30 min | 31/31, 100% |

The **latency-completeness trade-off** is this: waiting longer can let more records arrive, but your answer comes later.

The last column is known only in hindsight. At 12:30 the log alone cannot prove that no till is still holding a sale.

You can also publish early and revise: show "17 as of cutoff 5", then 27, then 31. That gives quick answers, but readers must accept that they can change.

---

### First-Principles Mechanism & Misconceptions

#### Why incremental work is possible

The saved state is a **summary of the records already read**, holding everything that future steps need from them. To add the next sale you need the old total and whether its ID was counted. You do not need to reread the old records.

That is also the weak point. If the summary leaves something out, the two methods can disagree.

Suppose run 1 saves totals and `next_offset = 3`, but **not** `seen`. Run 2 starts with an empty `seen`, treats the retry at offset 3 as new, and reports A 14, B 6. The full recompute says A 14, B 3.

#### Misconception 1: "Streaming is approximate; batch is complete"

> [!question] Predict  
> A full recompute and an incremental run both use cutoff 5. What total does each report? Is the full recompute complete?

> [!check]- Answer & Why  
> **Refute:** both report exactly **17**. Incremental work introduced no error. The full recompute is also missing `s5` and `s6`, so it is not complete with respect to the stall's sales.
>
> **Repair:** completeness depends on which records had arrived before the cutoff. Calculation style does not change that. Some streaming systems do use approximate calculations or discard very late records, but those are design choices, not consequences of processing incrementally.

#### Misconception 2: "Batch and streaming need separate sources of truth"

> [!question] Predict  
> You need a live screen of totals and an end-of-day report. Must the tills write to two separate stores, one for each?

> [!check]- Answer & Why  
> **Refute:** no. In `totals.py`, both functions read the same `log`. They differ only in starting state and starting offset.
>
> **Repair:** keep **one log as the source** and treat both outputs as derived state. If tills write separately to two stores, one write can fail or be retried while the other does not. The stores then hold different records, and the results can disagree even with correct code.

#### When the two methods stop agreeing

- **Old records are gone.** Retention can delete them. Compaction keyed by till may remove earlier sales for a till, which would ruin a sum.
- **Logic is not deterministic.** A rule that uses the processor's current clock, a random number, or a price looked up at run time can give a different result on replay.
- **The state is inconsistent.** Save `totals`, `seen` and `next_offset` in one atomic commit so a crash cannot leave only some of them updated.
- **State keeps growing.** On an unbounded input, `seen` gains an entry for every new sale. Forgetting old IDs saves space, but a very late retry could then be counted twice.

#### Diagnosing a gap

```mermaid
flowchart TD
    G["Two totals disagree"] --> Q1{"Same cutoff?"}
    Q1 -->|No| A1["Compare both again at one cutoff"]
    Q1 -->|Yes| Q2{"Same records available?"}
    Q2 -->|No| A2["Check retention, compaction, separate sources"]
    Q2 -->|Yes| Q3{"Same deterministic logic?"}
    Q3 -->|No| A3["Check rules, clocks, randomness, lookups"]
    Q3 -->|Yes| Q4{"Saved state complete and consistent?"}
    Q4 -->|No| A4["Check seen IDs and atomic saving"]
    Q4 -->|Yes| A5["They should match, so look for a code bug"]
    A1 --> Q2
```

---

### Contrasting Cases

"What do I read?" and "Do I reuse saved state?" are **separate choices**.

| Case | Read | Calculation | Why |
| --- | --- | --- | --- |
| Nightly job: notes the current end offset, then reads from 0 to it | Bounded | Full recompute | It has an end and starts empty |
| Every 5 minutes: loads state, reads new records up to a noted end, saves, exits | Bounded | Incremental | It finishes each time but reuses earlier work |
| Always-running consumer that updates totals per record | Unbounded | Incremental | It waits for more and reuses state |
| **Non-example of incremental:** every 10 seconds, rereads from offset 0 to the current end | Bounded | Full recompute | Running often does not make work incremental |

A full recompute needs a fixed end to finish. That is why each recompute in the table is a bounded read.

---

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> Why can an incremental run start in the middle of a log and still match a full recompute? Name what it must save and the conditions for agreement.

> [!check]- Answer & Why  
> A fold processes one record at a time, so it can pause and resume if the saved state holds everything earlier records contribute to later steps. Here that means `totals` and `seen`, plus `next_offset` to say where to resume. Both methods must cover the same records, in the same order, with the same deterministic logic, and the saved parts must be consistent with each other.

> [!question] 2. Discrimination  
> A colleague says: "Our 12:00 report misses delayed sales. If we make it an always-running program, its 12:00 number will be complete." Is this right? What could actually improve completeness?

> [!check]- Answer & Why  
> **No.** At 12:00 an always-running program cannot count a record that has not reached the log. It can include the record as soon as it arrives and publish a revised total. Waiting longer before declaring a result can also improve completeness, at the cost of latency. Fixing the tills' connection could make records arrive sooner.

> [!question] 3. Novel transfer  
> A charity logs donations as (ID, cause, amount):
>
| Offset | Record |
| --- | --- |
| 0 | (d1, books, 20) |
| 1 | (d2, food, 15) |
| 2 | (d3, books, 10) |
| 3 | (d2, food, 15) |
| 4 | (d4, food, 30) |
| 5 | (d5, books, 5) |
>
> A report at cutoff 4 says the total is **45**. A live screen with `next_offset = 6` shows books 35 and food 60, for **95**. Each ID is one real donation. Explain the whole gap of 50.

> [!check]- Answer & Why  
> **Correct at cutoff 4:** books $20 + 10 = 30$, food 15, total **45**. The report is correct for its cutoff.
>
> **Correct at cutoff 6:** books $20 + 10 + 5 = 35$, food $15 + 30 = 45$, total **80**.
>
> **The gap has two causes:**
>
> - $80 - 45 = 35$ comes from offsets 4 and 5, which are past the report's cutoff ($30 + 5$). This is expected.
> - $95 - 80 = 15$ comes from the screen counting `d2` twice. This is a defect, caused by missing or incomplete deduplication.
>
> Comparing both at cutoff 6 removes the first cause and exposes the second.

> [!question] 4. Spiral link: replay and idempotence  
> In the stall example, a job has saved `next_offset = 3`. It processes offsets 3 and 4 and saves `totals` and `seen`, then crashes **before** saving `next_offset = 5`. On restart it replays both records.
>
> - (a) What are the totals after replay?
> - (b) What would they be if the job had never used `seen` at all?
> - (c) Would saving everything atomically remove the need for `seen`?

> [!check]- Answer & Why  
> **(a)** A 14, B 3. Both IDs are already in `seen`, so replaying them changes nothing. The ID check makes applying a sale idempotent.
>
> **(b)** Without `seen`, the totals saved before the crash would already be A 14, B 6. Replay adds 2 to A and 3 to B again, giving **A 16, B 9**.
>
> **(c)** No. An atomic save prevents the state and offset from drifting apart after a crash. It cannot remove the producer's retry, which is a separate record at offset 3. Atomic saving and deduplication solve different problems.

---

### Retention Anchors

**Primitives**

- **Bounded read:** has a fixed end and can finish.
- **Unbounded read:** has no known end and waits for more.
- **Full recompute:** empty state plus all records before the cutoff.
- **Incremental processing:** saved state plus only the new records.
- **Latency-completeness trade-off:** waiting longer may include more, but delays the answer.

**Causal edges**

- State holds what earlier records contribute → processing can resume without rereading them.
- Records arrive after a cutoff → that result does not include them.
- Deduplication IDs are lost → a later retry can be counted twice.
- Same records, order and deterministic logic, with correct saved state → both methods agree.

**Refuted misconceptions**

- "Incremental means approximate." At the same cutoff, correct incremental work gives the exact same result.
- "Batch means complete." It includes only what it read.
- "Two processing styles need two sources." One log can feed both.

**Next:** you will design what each record needs to carry about its identity and timing so that results like these can be interpreted correctly.
