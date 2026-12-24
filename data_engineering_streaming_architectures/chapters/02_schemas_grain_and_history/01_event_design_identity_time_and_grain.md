## Event Design: Identity, Time, and Grain

### Advance Organizer

**Where you are:** Chapter 2 is about the shape of stored data and how it keeps history. This first unit covers the earliest design choice in a pipeline: **what one record means**. A pipeline is the chain of programs that moves data from where it is created to where it is used.

**Refreshers:**

- **Tables and keys (ch00.it02):** a table holds typed rows, and a primary key is a value that picks out exactly one row.
- **Instants and zones (ch00.it11):** a UTC instant names one moment worldwide, a time zone turns it into local clock time, and a device's clock can be wrong.
- **Idempotence (ch01.it03):** an operation is idempotent when doing it again leaves the same result as doing it once.

**Problem solved:** a shop owner will ask questions next month that nobody has thought of yet. Your records must keep enough detail to answer them.

---

> [!question] Entry Prediction  
> An online shop keeps one row per item in each customer's cart, and updates it in place. After Ana has finished shopping, her cart reads:
>
| customer | product | quantity |
| --- | --- | --- |
| Ana | mug | 3 |
>
> Which can you answer from this row alone?
>
> 1. How many mugs are in the cart now?
> 2. Did Ana add a coffee filter and then remove it?
> 3. Did she add all 3 mugs at once?
>
> Commit to an answer before opening.

> [!check]- Answer & Why  
> **Only question 1.** An update replaces the old value, so the row records *where the cart ended up*, not *how it got there*. A removed filter leaves no row, and "3" looks the same whether it arrived in one step or three.

---

### Concrete-to-Abstract Model

#### The concrete case

Here is Ana's visit, written down as it happens. Nothing is ever overwritten.

| event | time (UTC) | what happened | cart afterwards |
| --- | --- | --- | --- |
| e1 | 10:00 | mug +1 | mug 1 |
| e2 | 10:02 | mug +2 | mug 3 |
| e3 | 10:03 | filter +1 | mug 3, filter 1 |
| e4 | 10:07 | filter −1 | mug 3, filter 0 |

The middle columns and the last column are two different kinds of record:

- An **event record** says that *something happened at a moment*. You append it and do not edit it. A correction is a new event.
- A **current-state record** says *how a thing is now*. You update it in place.

You can rebuild the current state by replaying the events. This short program does that. `seen` is a collection of the IDs already processed, and `cart.get(p, 0)` means "the quantity so far, or 0 if there is none".

```python
cart = {}
seen = set()
for e in events:
    if e["event_id"] in seen:   # a repeat delivery: skip it
        continue
    seen.add(e["event_id"])
    p = e["product"]
    cart[p] = cart.get(p, 0) + e["qty_change"]
```

Replaying e1 to e4 gives `{"mug": 3, "filter": 0}`. If e2 is delivered twice, the ID check skips the second copy. Without that check, the cart would show 5 mugs.

#### The structure

```mermaid
flowchart LR
    A["Something happens<br/>(Ana adds a mug)"] -->|append once| L["Event log<br/>e1, e2, e3, e4"]
    L -->|replay| S["Current state<br/>mug 3, filter 0"]
    S -. "history cannot be<br/>rebuilt from state" .-x L
```

#### The invariant

An **invariant** is a statement that stays true however the system runs.

> **Complete events can rebuild current state. Current state cannot rebuild the events.**

To see why the second half holds, compare two visits:

- **Visit A:** add 3 mugs.
- **Visit B:** add 1 mug, add 2 mugs, add a filter, remove the filter.

Both end with 3 mugs and no filter. Given only that ending, no program can tell which visit happened.

The first half has conditions: every relevant change was captured, none has been deleted, repeats are removed, and the replay logic is deterministic.

---

### The Three Decisions: Identity, Time, Grain

A **schema** is the list of fields a record has, with the type of each. Before writing one for events, make three decisions.

#### 1. Grain: what does one record stand for?

The **grain** is the meaning of one record, stated in one sentence:

> *One record per* **[occurrence]** *of* **[thing]**.

A shop sale can be recorded at several grains:

```mermaid
flowchart TD
    L["One record per product line on a receipt<br/>answers: which products sell"] -->|add up| R["One record per receipt<br/>answers: how big is a typical purchase"]
    R -->|add up| D["One record per day<br/>answers: how much did we sell each day"]
```

The arrows point one way. Adding up fine records to get coarser ones is called **rolling up**. You cannot reliably split a total back into its parts.

#### 2. Identity: which occurrence is this?

Each event gets a **stable event ID**. The source creates it once, when the thing happens, and reuses it on every resend. The source is the device or program where the event starts.

The grain tells you what gets an ID. At line grain, each receipt line has its own.

#### 3. Time: when did it happen?

The **event-time field** holds the moment the thing happened, as recorded at the source. Call it `occurred_at` and store a UTC instant.

This is different from **arrival time** (`received_at`), when your system got the record. A device that loses its network can deliver a sale hours after it happened. Keep both.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a coffee shop

**Shop description:** *A coffee shop in Chicago sells drinks and pastries at two tills (cash registers). A receipt can hold several products. A till sometimes loses its network and sends sales later. The owner wants sales per local day, best-selling products, and the busiest hour.*

**Step 1: Find what happens.** A product gets sold as part of a receipt. *Why:* events are built around happenings, so look for the verb first.

**Step 2: State the grain.** *"One record per product line on a completed receipt."* *Why:* "best-selling products" needs product detail. Receipt totals would lose it.

**Step 3: Choose identity.** The till creates an `event_id` for each line when the sale completes, and saves it for resends. `(receipt_id, line_number)` should also be unique, which checks that the data really matches the grain.

**Step 4: Choose time.** `occurred_at` is when payment completed. `received_at` is added by the server on arrival. *Why:* the owner's "day" and "hour" are about when customers bought.

**Step 5: Capture the detail that could change later.** Store the price charged, in whole cents. *Why:* the menu price may change next week, and old sales must keep the old price.

**Step 6: Write the schema** (PostgreSQL). `timestamptz` stores an instant, and `NOT NULL` means the value is required.

```sql
CREATE TABLE sale_line_events (
    event_id         text        PRIMARY KEY,
    receipt_id       text        NOT NULL,
    line_number      integer     NOT NULL,
    till_id          text        NOT NULL,
    product_id       text        NOT NULL,
    quantity         integer     NOT NULL,
    unit_price_cents integer     NOT NULL,
    occurred_at      timestamptz NOT NULL,
    received_at      timestamptz NOT NULL,
    UNIQUE (receipt_id, line_number)
);
```

**Step 7: Make loading safe to repeat.** The last line below says to skip the insert if this `event_id` is already stored.

```sql
INSERT INTO sale_line_events
VALUES ('t1-a', 'T1-0481', 1, 'T1', 'latte', 2, 450,
        '2026-03-04T01:30:00Z', '2026-03-04T01:30:02Z')
ON CONFLICT (event_id) DO NOTHING;
```

The `Z` means UTC. IDs such as `t1-a` are shortened for reading. Real ones are long generated values that are practically never repeated.

If the till publishes through a Kafka topic, the same event travels as serialized text such as JSON. `received_at` is added when it arrives.

#### Trace: why the time fields matter

Three lines have been loaded. Till 2 was offline overnight.

| event | receipt, line | product × qty @ cents | `occurred_at` (UTC) | Chicago time | `received_at` (UTC) |
| --- | --- | --- | --- | --- | --- |
| t1-a | T1-0481, 1 | latte × 2 @ 450 | Mar 4, 01:30 | **Mar 3**, 19:30 | Mar 4, 01:30 |
| t1-b | T1-0481, 2 | muffin × 1 @ 300 | Mar 4, 01:30 | **Mar 3**, 19:30 | Mar 4, 01:30 |
| t2-c | T2-0112, 1 | latte × 1 @ 450 | Mar 4, 02:05 | **Mar 3**, 20:05 | **Mar 4, 14:00** |

The correct query converts event time to the shop's local time, then keeps only the date (`::date`):

```sql
SELECT (occurred_at AT TIME ZONE 'America/Chicago')::date AS local_day,
       SUM(quantity * unit_price_cents) AS sales_cents
FROM sale_line_events
GROUP BY local_day;
```

| Which date you group by | Mar 3 sales | Mar 4 sales | Verdict |
| --- | --- | --- | --- |
| Local date of `occurred_at` | 1650 | none | Correct |
| UTC date of `occurred_at` | none | 1650 | Wrong day |
| Local date of `received_at` | 1200 | 450 | Splits one evening |

A till with a wrong clock produces a wrong `occurred_at`. An event that "happened" after it was received is a warning sign of clock skew, and keeping both fields lets you spot it.

> [!question] Faded Example: a bike rental counter  
> *Customers check bikes out and return them later. One customer may take several bikes under one rental. The owner wants average time out per bike, most-used bikes, and how often a bike comes back damaged.*
>
> The event types are `bike_checked_out` and `bike_returned`. Fill in the blanks.
>
> 1. **Grain:** "One record per ______ of ______."
> 2. **Fields:** `event_id`, `event_type`, `rental_id`, `______`, `condition` (on returns), `______`, `received_at`.
> 3. **Resend:** the counter times out and sends a return again. It must reuse ______.

> [!check]- Answer & Why
>
> 1. **One record per handover of one bike** (a checkout or a return). Two bikes taken together make two records, because each bike can come back at a different time.
> 2. **`bike_id`** and **`occurred_at`**. Without `bike_id`, you cannot count use or damage per bike. Without `occurred_at`, you cannot measure time out.
> 3. **The same `event_id`**, so the repeat is recognized and skipped.
>
> To compute time out, match each checkout to its return on **both** `rental_id` and `bike_id`. Matching on `rental_id` alone turns a two-bike rental into 2 × 2 = 4 rows, which is join fan-out.

#### Misconception 1: "An event should hold only the entity's latest state"

An **entity** is the thing being tracked, such as a cart or a bike. A record holding only its latest state is a current-state record. Visits A and B showed the cost: different histories collapse into the same row.

Current state is still useful. "What is in the cart now?" is best answered from it. The safe design *derives* that state from events instead of keeping it as the only copy.

#### Misconception 2: "Grain can be decided after the data is loaded"

Suppose you stored only receipt T1-0481's total, 1200. Was it two lattes and a muffin (900 + 300)? Or four muffins (4 × 300)? The data cannot say. **The finest grain you have is fixed when the data is captured.**

Leaving grain unstated also invites mixing. Suppose each line row also carries `receipt_total_cents`:

| receipt | line | receipt_total_cents |
| --- | --- | --- |
| T1-0481 | 1 | 1200 |
| T1-0481 | 2 | 1200 |
| T2-0112 | 1 | 450 |

Summing that column gives 2850, but real sales are 1650. A receipt-grain value was copied onto line-grain rows, so it was counted once per line.

#### Boundary conditions

- **Rolling up works downstream of detail only.** Detail never captured cannot be recovered from this data. Another system might hold it, but this dataset does not.
- **Captured detail can still be lost.** Retention can delete old events. Key-based log compaction on `receipt_id` could discard earlier lines of a receipt, keeping only the latest record for that key.
- **Finer is not free.** It means more records to store and process. Choose the finest grain that matches a real occurrence you may need to ask about.
- **Event time is not perfect ordering.** Two devices' clocks can disagree, so a slightly earlier `occurred_at` does not prove that one event came first.

---

### Exit Check (Production & Transfer)

Write your answers before opening either key.

> [!question] Exit A: explain the cause
>
> 1. A colleague says, "Load daily totals per product now. We'll choose a finer grain later if we need it." What goes wrong?
> 2. Another says, "Skip event IDs. Treat records with the same product, price, and minute as duplicates." Give one case this gets wrong, and explain the fix.

> [!check]- Answer & Why
>
> 1. Choosing daily totals **is** choosing the grain. The individual sales, hours, and receipts were never stored, so later work cannot split the totals to get them. If the original events are still kept somewhere else, you could rebuild from those, but not from the totals.
> 2. Two customers can each buy a latte at the same price in the same minute. These are two real occurrences, and the rule deletes one. A stable ID set at the source separates them (two IDs), while a resend of one sale carries the same ID and is skipped. Matching content does not prove the same occurrence.

> [!question] Exit B: design from a new description  
> *A phone repair shop opens a job when a customer drops off a phone. A technician adds parts to the job and sometimes removes one after a wrong diagnosis. The customer pays at pickup. The counter tablet is sometimes offline. The owner asks: Which parts get added and then removed? Which part is used most? How long from drop-off to payment? What is revenue per local day?*
>
> Unaided, write (1) the grain in one sentence, (2) a schema with types, and (3) one sentence each on identity and time.

> [!check]- Answer & Why  
> **Grain:** "One record per single thing that happens to a repair job: opening it, adding one part, removing one part, or paying for it."
>
> 
>
```sql
CREATE TABLE repair_job_events (
    event_id     text        PRIMARY KEY,
    job_id       text        NOT NULL,
    event_type   text        NOT NULL,
    part_id      text,          -- empty for opening and payment
    amount_cents integer,       -- filled on payment only
    occurred_at  timestamptz NOT NULL,
    received_at  timestamptz NOT NULL
);
```
>
> **Identity:** the tablet creates `event_id` once per happening and reuses it on resend.
>
> **Time:** `occurred_at` is when the action was taken, stored as an instant and converted to the shop's zone for daily revenue.
>
> **Check your design:**
>
| Requirement | Why it is needed |
| --- | --- |
| Removal is its own event, not a deleted row | Otherwise removed parts vanish |
| One part per part event (or an explicit `quantity`) | Needed to count part use |
| Opening and payment are both recorded with event time | Needed to measure drop-off to payment |
| Payment amount appears once, not on every part event | Prevents double counting |
| Separate `received_at` | Keeps offline delay visible without moving the sale's day |
>
> Separate tables for job, part, and payment events are also a sound answer, **if** you state a grain for each one.

**Exit gate:** you pass when your grain sentence is unambiguous, all four owner questions can be answered from your fields, and a resent event cannot be counted twice. If one fails, revisit that decision and try again with a shop of your own, such as a laundromat.

---

### Retention Anchors

**Core primitives**

- **Event record:** something that happened at a moment. Append it.
- **Current-state record:** how a thing is now. Update it.
- **Grain:** "One record per [occurrence] of [thing]."
- **Stable event ID:** which occurrence this is.
- **Event-time field:** when it happened, which is not when it arrived.

**Causal edges**

- Complete events → replay → current state
- Overwrite in place → earlier values lost → history questions unanswerable
- Stable ID + deduplication → resends do no extra harm
- Grain stated → you know what a count or a sum means
- Mixed grains in one column → repeated values → inflated sums

**Boundary conditions**

- Fine detail can be rolled up later, but detail never captured cannot be recovered from this data.
- Replay is only as complete as the events you captured and still keep.
- Event time is only as accurate as the source clock.

**Design order to remember:** happening → grain → identity → time → remaining fields.
