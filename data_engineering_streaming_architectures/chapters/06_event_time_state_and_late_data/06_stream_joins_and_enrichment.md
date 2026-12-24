## Stream Joins and Enrichment

### Advance Organizer

You already know how to join two complete tables. You also know that an event stream never finishes, and that a watermark estimates how far event time has progressed. This unit combines the two: **how do you join rows when the matching row may not have arrived yet?**

It builds on four earlier ideas:

- **Late data:** an event behind the watermark can be dropped, diverted, or used to correct an earlier result.
- **Stateful processing:** a job remembers things between events (keyed state) and checkpoints that memory together with its input offsets.
- **As-of join:** pick the version of a row that was valid at a given time.
- **Changelogs:** a table can be rebuilt from its log of changes, and log compaction may remove older values for a key.

A common reason to join streams is **enrichment**, which means adding fields to an event from another source, such as adding a fee rate to an order. You will learn three tools:

| Tool | Joins | Example |
| --- | --- | --- |
| Time-bounded stream-stream join | two streams | order with its payment |
| Stream-table join | stream with a table | order with merchant details |
| Versioned lookup | stream with a table's history | order with the fee rate in force then |

> [!question] Entry Prediction  
> The rule is "a payment matches an order if it happens within 10 minutes after it". The job tolerates events arriving up to 3 minutes out of order.
>
> Order B happened at 12:02. A payment for B happened at 12:11, but it reaches the job only after the job has seen an order from 12:19 and a payment from 12:16. Does the job output the pair? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** The times are only 9 minutes apart, so the pair satisfies the matching rule. But the payment arrived too late: by then the watermark is 12:13, and 12:11 is behind it. A stream join has two separate tests: *are the events close enough?* and *did each arrive in time?*

### Intuition to Formalism

#### Concrete: a desk with two trays

Picture a clerk receiving order slips and payment slips in arbitrary order. The clerk keeps two trays: **orders that may still get a payment** and **payments that may still find an order**.

For each new slip, the clerk looks in the *other* tray for the same order ID, staples any valid pair, and files the slip in its *own* tray. Slips that can no longer match anything get thrown out.

This is a **time-bounded stream-stream join**: two streams, matched on a key, with a limit on how far apart their event times may be. The trays are keyed state.

Notation for this unit:

| Symbol | Meaning | Value here |
| --- | --- | --- |
| $o$ | order's event time | varies |
| $p$ | payment's event time | varies |
| $T$ | largest allowed gap | 10 min |
| $b$ | out-of-orderness bound | 3 min |
| $W$ | the join's watermark | computed below |

A pair matches when the order IDs are equal and $0 \le p - o \le T$. Both ends count.

The join watermark takes the slower of the two inputs:

$$
W = \min(\text{newest order time},\ \text{newest payment time}) - b
$$

Our convention: an arriving event is **late** if its event time is **less than** $W$. Late events go to the side output. $W$ is unset until both inputs have delivered something.

```mermaid
flowchart TD
    A["Event arrives on orders or payments"] --> B{"Event time < W ?"}
    B -- "yes: late" --> S["Send to side output"]
    B -- "no: on time" --> C["Look up the same order_id in the OTHER side's state"]
    C --> D["Emit every pair with 0 <= p - o <= 10 min"]
    D --> E["Store this event in its OWN side's state"]
    E --> F["Recompute W"]
    F --> G["Evict orders with o + 10 < W and payments with p < W"]
```

#### Worked example: ten arrivals

Orders are A, B, C, D. Payments are P1 to P6, with their order in brackets. Rows are in **arrival** order. "Held" shows state after eviction.

| # | Arrival (event time) | Emits | $W$ after | Orders held | Payments held |
| --- | --- | --- | --- | --- | --- |
| 1 | Order A (12:00) | none | unset | A | none |
| 2 | P1 [B] (12:03) | none | 11:57 | A | P1 |
| 3 | Order B (12:02) | **(B, P1)** | 11:59 | A, B | P1 |
| 4 | P2 [A] (12:08) | **(A, P2)** | 11:59 | A, B | P1, P2 |
| 5 | Order C (12:14) | none | 12:05 | A, B, C | P2 |
| 6 | P3 [A] (12:09) | **(A, P3)** | 12:06 | A, B, C | P2, P3 |
| 7 | P4 [B] (12:13) | none | 12:10 | A, B, C | P4 |
| 8 | P5 [C] (12:16) | **(C, P5)** | 12:11 | B, C | P4, P5 |
| 9 | Order D (12:19) | none | 12:13 | C, D | P4, P5 |
| 10 | P6 [B] (12:11) | late, side output | 12:13 | C, D | P4, P5 |

#### Why each key step happens

- **Rows 2 and 3:** the payment arrived before its order. That is why *both* sides need state. P1 waits, and order B finds it.
- **Row 5:** $W$ reaches 12:05, so P1 (12:03) is evicted. Its order must have $o \le 12{:}03$, and no on-time order can be that old now.
- **Row 6:** order A now has two output rows. This is join fan-out again. If P3 were a retry carrying the same payment ID as P2, deduplicate first. If it is a real second payment, both rows are correct.
- **Row 7:** P4 is on time and order B is still held, but $12{:}13 - 12{:}02 = 11$ minutes. It fails the **time rule**.
- **Row 8:** order A leaves only now. At row 7, $W$ was exactly 12:10, and a payment at 12:10 would still have been on time and valid.
- **Row 10:** P6 is 9 minutes after order B, but behind $W$. It fails the **lateness test**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 160" role="img" style="max-width:100%;height:auto">  
<title>(svg_diagram) Order B's match interval and three payments for B</title>  
<rect x="112" y="55" width="360" height="30" fill="currentColor" opacity="0.15" />  
<line x1="40" y1="70" x2="580" y2="70" stroke="currentColor" />  
<circle cx="112" cy="70" r="7" fill="currentColor" />  
<circle cx="148" cy="70" r="5" fill="currentColor" />  
<circle cx="436" cy="70" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="508" cy="70" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<g fill="currentColor" font-size="12" text-anchor="middle">  
<text x="100" y="42">order B 12:02</text>  
<text x="292" y="42">times that fit B: 12:02 to 12:12</text>  
<text x="165" y="107">P1 12:03: matched</text>  
<text x="420" y="107">P6 12:11: fits, but late</text>  
<text x="520" y="42">P4 12:13: too far</text>  
<text x="40" y="140">12:00</text>  
<text x="472" y="140">12:12</text>  
<text x="580" y="140">12:15</text>  
</g>  
</svg>

#### Run it yourself

This short program applies the same rules. Times are minutes after 12:00. Save it as `join.py` and run `python3 join.py`.

```python
T, B = 10, 3                      # max gap, out-of-orderness bound
orders, pays = {}, {}             # id -> (order_id, minute)
newest = {"order": None, "pay": None}
W = None

def arrive(side, ident, key, t):
    global W
    if W is not None and t < W:
        print("LATE", ident)
        return
    if side == "order":
        for pid, (k, p) in pays.items():
            if k == key and 0 <= p - t <= T:
                print("emit", ident, pid)
        orders[ident] = (key, t)
    else:
        for oid, (k, o) in orders.items():
            if k == key and 0 <= t - o <= T:
                print("emit", oid, ident)
        pays[ident] = (key, t)
    newest[side] = t if newest[side] is None else max(newest[side], t)
    if None not in newest.values():
        W = min(newest.values()) - B
        for i in [i for i, (_, o) in orders.items() if o + T < W]: del orders[i]
        for i in [i for i, (_, p) in pays.items() if p < W]: del pays[i]

for event in [("order","A","A",0), ("pay","P1","B",3), ("order","B","B",2),
              ("pay","P2","A",8), ("order","C","C",14), ("pay","P3","A",9),
              ("pay","P4","B",13), ("pay","P5","C",16), ("order","D","D",19),
              ("pay","P6","B",11)]:
    arrive(*event)
```

Expected output: `emit B P1`, `emit A P2`, `emit A P3`, `emit C P5`, `LATE P6`.

#### Faded example: you fill the gaps

Same rules ($T = 10$, $b = 3$), with empty state at the start.

| # | Arrival (event time) | Your job |
| --- | --- | --- |
| 1 | Order E (13:00) | given: $W$ unset |
| 2 | P7 [E] (13:09) | given: emits (E, P7), $W$ = 12:57 |
| 3 | Order F (13:15) | find $W$ |
| 4 | P8 [E] (13:07) | late or on time? what is emitted? |
| 5 | P9 [F] (13:20) | what is emitted? what is evicted? |
| 6 | P10 [E] (13:10) | what happens? |

> [!question] Faded Trace  
> Complete rows 3 to 6 before opening the answer.

> [!check]- Answer & Why
>
> - **Row 3:** $W = \min(13{:}15, 13{:}09) - 3 = 13{:}06$. The payment side is slower, so it sets the watermark.
> - **Row 4:** on time, since 13:07 is not less than 13:06. Emits **(E, P8)**, a 7-minute gap. $W$ stays 13:06 because the newest payment is still 13:09.
> - **Row 5:** emits **(F, P9)**. $W = \min(13{:}15, 13{:}20) - 3 = 13{:}12$. Order E is evicted ($13{:}10 < 13{:}12$), as are P7 and P8.
> - **Row 6:** 13:10 is less than 13:12, so P10 is **late** and goes to the side output, even though its gap of exactly 10 minutes satisfies the time rule.

#### The abstract rule

| Stored item | Which future on-time partner could it still match? | Safe to delete when |
| --- | --- | --- |
| Order at $o$ | a payment with $p \le o + T$ | $W > o + T$ |
| Payment at $p$ | an order with $o \le p$ | $W > p$ |

**Invariant:** if two events have the same key, satisfy $0 \le p - o \le T$, and are both on time, the pair is emitted exactly once by this logic. Whichever arrives second finds the first, because the first cannot be evicted while an on-time partner is still possible.

That "exactly once" describes the join logic. Surviving crashes still needs the checkpoint and sink guarantees you learned earlier.

The same watermark also lets a **left** join report unpaid orders: when $W$ passes $o + T$ and no match was found, emit the order with a NULL payment. It means "no on-time payment arrived", not "no payment exists".

### First-Principles Mechanism & Misconceptions

#### Why state must be bounded

A batch join can read both inputs in full. A streaming join cannot, because a partner may not exist yet, so it must remember unmatched *and* matched events. It may forget one only when it can rule out further partners. The time rule limits which partners are valid, and the watermark says which of those can still arrive on time. You need **both**.

Assume 100 orders and 100 payments per second, about 200 bytes each, arriving steadily:

| Design | What is held | Approximate size |
| --- | --- | --- |
| No time rule | every event, forever | orders alone add about 1.7 GB per day |
| Time-bounded, orders | $T + b$ = 13 minutes of orders | 78,000 rows, about 16 MB |
| Time-bounded, payments | $b$ = 3 minutes of payments | 18,000 rows, about 4 MB |

These are raw record sizes and ignore storage overhead.

Two more requirements follow from distribution and crashes:

- **Matching keys must meet.** Key both topics by `order_id`, use the same partition count and hash, and assign matching partition numbers to the same consumer. Otherwise, shuffle by key first.
- **Checkpoint everything together.** Save both sides' state, both input offsets and the watermark progress. If offsets advance but the waiting events are lost, matches silently disappear.

#### Misconception 1

> [!question] Predict  
> "A stream join eventually finds every matching pair, however late the other side arrives." What would the job need to do for this to be true?

> [!check]- Answer & Why  
> **Refute:** P6 matched order B on key and time rule, yet was never joined. Order B had already been evicted.
>
> **Repair:** to promise a match however late, the job could never delete anything, so state would grow without limit. A bounded join promises matches only for on-time pairs. Route late events to a side output and decide whether to correct the result downstream.

#### Boundary conditions

- **One input goes quiet.** The minimum watermark stops advancing, so nothing is evicted and state grows *despite* the time rule. Monitor watermark progress.
- **Events later than the bound.** Whether they match can depend on the order the two inputs happen to be read. A replay may read them differently and produce a different late set.
- **Real engines differ.** We divert strictly behind $W$. Spark Structured Streaming, for instance, guarantees processing of data within the delay, but data beyond it *may or may not* be processed. Check your engine's rule.

#### Stream-table join

Now one side is reference data. In a **stream-table join**, the job holds a table as keyed state, updated from a changelog. Each stream event looks up its key as it is processed. In the form used here, a later table change does not revise rows already emitted.

The simplest version keeps only the **latest value**. Consider merchant M7, whose fee rate changes from 2% to 3% at 12:05. The live job processes each order within seconds. A replay the next day already holds the 3% rate when it reprocesses the old orders.

| Order (amount, event time) | Live, latest value | Replay, latest value | Versioned lookup |
| --- | --- | --- | --- |
| A (500, 12:00) | 10 | 15 | 10 |
| B (200, 12:02) | 4 | 6 | 4 |
| C (300, 12:14) | 9 | 9 | 9 |
| **Total fee** | **23** | **30** | **23** |

#### Versioned lookup

A **versioned lookup** keeps the table's history and selects the version valid at the event's time. It is the as-of join, performed one event at a time.

| merchant_id | valid_from | valid_to | rate |
| --- | --- | --- | --- |
| M7 | 00:00 | 12:05 | 0.02 |
| M7 | 12:05 | NULL (still current) | 0.03 |

The rule is $\text{valid\_from} \le t < \text{valid\_to}$. In Postgres, the batch form is:

```sql
SELECT o.order_id, o.amount * r.rate AS fee
FROM orders o
JOIN fee_rates r
  ON r.merchant_id = o.merchant_id
 AND o.ordered_at >= r.valid_from
 AND (o.ordered_at < r.valid_to OR r.valid_to IS NULL);
```

A replay reproduces the original result only if:

1. **The needed history is kept.** Old versions must survive.
2. **The past is not silently rewritten.** A backdated rate correction should produce a deliberate revised result.
3. **The table input is caught up.** Process an order at time $t$ only after the rate input's watermark is *greater than* $t$. Otherwise the live run can use the old rate while the replay sees the new one.

Condition 3 has a catch: a rarely changing table may stop advancing its watermark. Its producer can send periodic "complete up to this time" messages even when no rate changed.

State stays manageable: once the order stream's watermark reaches a version's `valid_to`, no on-time order needs that version.

#### Misconception 2

> [!question] Predict  
> "Replaying the same orders through the same code gives the same fees, because the input is identical." What input has this overlooked?

> [!check]- Answer & Why  
> **Refute:** the lookup table is also an input. With latest-value lookup, the same three orders gave 23 live and 30 on replay.
>
> **Repair:** look up by event time against retained versions and meet the three conditions above. Alternatively, have the producer record the rate inside each order event, so a replay needs no lookup.

### Contrasting Cases

| Case | Tool | What is held | Why |
| --- | --- | --- | --- |
| Ride request and driver acceptance within 2 minutes | time-bounded stream-stream join | recent events from both sides | both sides are events that wait for partners |
| Sale and the tax rate in force at sale time | versioned lookup | rate versions | history determines the right answer |
| Shipping notice and the customer's *current* phone number | latest-value stream-table join | current number per customer | you want the number that works now |
| **Non-example:** orders and payments joined on ID with no time rule | unbounded stream-stream join | every event | nothing tells the job when it may forget |
| **Non-example:** historical fee calculation using the latest rate | latest-value lookup, wrongly applied | current rate only | replay can change money amounts |

Latest-value lookup is not wrong in itself. It is wrong when the answer must describe **what was true when the event happened**.

### Exit Check

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why can a payment at time $p$ be deleted once $W > p$, while an order at time $o$ must be kept until $W > o + T$?

> [!check]- Answer & Why  
> A payment's partners are orders at or *before* $p$. Future on-time orders have time at least $W$, so once $W > p$ none qualifies. An order's partners are payments up to $T$ *after* it, so the job must wait until on-time payments are past $o + T$. The asymmetry comes from the direction of the rule $0 \le p - o$.

> [!question] 2. Discrimination  
> Pick a tool for each: (a) add the warehouse's *current* contact email to an alert; (b) price a trip using the fare table in force when it started; (c) match a "parcel loaded" event to a "truck departed" event within 5 minutes.

> [!check]- Answer & Why
>
> - (a) **Latest-value stream-table join**, because the alert must reach someone now.
> - (b) **Versioned lookup**, because the fare depends on the trip's event time, including on replay.
> - (c) **Time-bounded stream-stream join**, because both sides are events and either may arrive first.

> [!question] 3. Novel transfer  
> A departure matches a load for the same parcel if it is 0 to 5 minutes after it. The bound is 2 minutes. Arrivals, in order:
>
> 1. Load X (9:00)
> 2. D1 [X] (9:04)
> 3. Load Y (9:10)
> 4. D2 [Y] (9:09)
> 5. D3 [Y] (9:14)
> 6. D4 [X] (9:05)
>
> List the emitted pairs, the side output, the final $W$ and the final state.

> [!check]- Answer & Why
>
> - **Emitted:** (X, D1) and (Y, D3).
> - **D2:** on time, but it is 1 minute *before* load Y, so it breaks the direction rule.
> - **Side output:** D4. Its 5-minute gap is allowed, but 9:05 is behind $W$ = 9:08.
> - **Final $W$:** $\min(9{:}10, 9{:}14) - 2 = 9{:}08$.
> - **State:** load Y, plus departures D2 and D3. Load X was evicted because $9{:}05 < W$. D1 was evicted because $9{:}04 < W$.

> [!question] 4. Spiral link: joins and reconciliation  
> A Postgres time-bounded join runs over all ten events from the worked example after they are stored. How many pairs does it return? Then, if you sum the order amount over the **streaming** join's four rows (A = 500, B = 200, C = 300), what goes wrong?

> [!check]- Answer & Why  
> The batch query returns **five** pairs: the stream's four plus (B, P6). A batch query has all the data and no lateness test. Reconciliation should account for the difference through the late side output, then apply a revised result if the business needs it.
>
> The sum is $200 + 500 + 500 + 300 = 1500$, but the three orders total 1000. Order A appears twice because it has two payments. Aggregate at the order grain, or aggregate payments per order before joining for a report.

> [!question] 5. Spiral link: log compaction  
> The rate changelog is keyed only by `merchant_id`. Each record holds `rate` and `valid_from`. After compaction, you rebuild the lookup table and replay order A. What can happen, and how should the history be keyed?

> [!check]- Answer & Why  
> Compaction may remove the 2% record and keep only the 3% record, valid from 12:05. The versioned lookup for 12:00 then finds nothing, and an inner join **silently drops** order A. Because compaction does not happen instantly, a replay might work one day and fail later.
>
> Key each record by `(merchant_id, valid_from)` so every version has its own key, or keep the full history without compaction. The first choice preserves the latest record for *each version*.

### Retention Anchors

**Primitives**

- Time-bounded stream-stream join: same key, limited event-time gap, state on both sides.
- Stream-table join: each event looks up a table held in state.
- Versioned lookup: the event's time selects the table version.

**Causal edges**

- Time rule + watermark → proof that no on-time partner remains → safe eviction.
- Stalled input → stalled minimum watermark → growing state.
- Latest value + replay → possibly different answers.
- Lost table history → versioned lookup cannot reconstruct the original result.

**Refuted beliefs**

- "The join will find every match eventually." It guarantees only what its time rule and lateness policy allow.
- "Same events mean same results." Lookup data and lateness behaviour are inputs to the result too.
