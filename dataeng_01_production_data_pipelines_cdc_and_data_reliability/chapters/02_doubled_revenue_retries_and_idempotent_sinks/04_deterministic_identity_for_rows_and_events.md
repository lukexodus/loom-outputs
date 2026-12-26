## Deterministic Identity for Rows and Events

### Advance Organizer

**Where you are.** A shop's *transactional* (OLTP) database records payments as they happen. A pipeline copies them to an analytical *sink* that feeds a revenue dashboard and an ML feature such as "amount spent per customer".

**What you already know.**

- **Idempotency:** an operation is idempotent when doing it twice leaves the same result as doing it once, as with assigning a value instead of adding to it.
- **Python, parameters and JSON:** your script can read database rows into dictionaries and turn a list into JSON text in a predictable way.

**The problem.** Monday's true revenue is $21.00. The loader sends a batch, the sink stores it, and the reply saying "stored" is lost. The loader cannot tell what happened, so it sends the batch again. The append-only sink now holds six rows, and the dashboard says **$42.00**.

Retrying was reasonable, because not retrying risks losing sales. What the sink lacks is a way to answer one question: **"Have I seen this event before?"** This unit builds the value that answers it.

> [!question] Entry Prediction  
> Someone proposes a fix: just before writing, the loader gives each row an `event_id = uuid.uuid4()`. (A **UUID** is a long identifier, and `uuid4` generates one at random.) The sink keeps one record per `event_id`.
>
> The loader crashes after the sink stores the three payments. It restarts, **reads the source again**, rebuilds the batch and sends it. What revenue does the dashboard show, and why?

> [!check]- Answer & Why  
> **$42.00.** The restarted loader generates three new random values. The sink compares them with the first three, finds no match and keeps all six records.
>
> The ID described the *loading attempt*. The sink needed an ID that describes the *payment*.

---

### Concrete-to-Abstract Model

#### The concrete case

Here is the source `payments` table. Money is stored in whole cents to keep the arithmetic exact.

| payment_id (primary key) | customer_id | item | amount_cents | paid_at (UTC) |
| --- | --- | --- | --- | --- |
| 501 | 7 | coffee | 450 | 2026-12-21T02:15:00Z |
| 502 | 7 | coffee | 450 | 2026-12-21T02:15:00Z |
| 503 | 9 | beans | 1200 | 2026-12-21T02:16:00Z |

Rows 501 and 502 are **two real purchases**: customer 7 bought a coffee, then another for a friend, within the same recorded minute. Only `payment_id` tells them apart.

#### Two kinds of identity

A **business key** identifies a *thing* the business talks about, such as order 1001 or customer 7. An **event identity** identifies *one occurrence*, one thing that happened at one moment.

One thing can have many events:

| Event record | Order (business key) | What happened |
| --- | --- | --- |
| event 9001 | 1001 | order placed |
| event 9002 | 1001 | order paid |
| event 9003 | 1001 | order refunded |

If you use `1001` as the identity of each event, three events look like one. If you want one record showing the order's *current state*, `1001` is exactly right. So decide first **what one record in the sink stands for**.

A primary key identifies a row *in its table*. In a table where each row records one occurrence, that key can anchor event identity. In a table whose row is updated in place, the key identifies the row, and it stays the same through every change.

#### The structure

```mermaid
flowchart TD
    E["Payment happens once<br/>source stores payment_id 501"]
    E --> A["Attempt 1 reads it"]
    E --> B["Attempt 2 reads it again"]
    A --> D["ID built from source facts: D501"]
    B --> D
    D --> S1["Sink uses key D501 twice<br/>result: 1 record"]
    A --> X["Random ID made while loading: X"]
    B --> Y["Random ID made while loading: Y"]
    X --> S2["Sink sees two different keys<br/>result: 2 records"]
    Y --> S2
```

#### The invariant

A **deterministic event ID** is an ID calculated only from facts that were fixed when the event happened. The same facts always give the same ID.

$$
\text{ID}(a) = \text{ID}(b) \iff a \text{ and } b \text{ are copies of the same event}
$$

Read $\iff$ as "exactly when". It makes two demands:

1. **Stable:** every replay of one event gets the same ID.
2. **Distinct:** two separate events get different IDs.

A recipe that meets only one of these still corrupts data.

#### The tool: a hash function

A **hash function** takes input of any length and returns a fixed-length output called a **digest**. We will use one named SHA-256, whose digest is written as 64 characters (digits and the letters a to f).

- The same input bytes always give the same digest.
- A tiny change to the input gives a completely different-looking digest.
- Two different inputs could in principle share a digest (a **collision**), but for SHA-256 the chance of this happening by accident is negligible.

A hash does **not** create uniqueness. If you feed it identical text for two different coffees, you get identical digests. It only packages your chosen facts into one tidy, fixed-size value. It is also not a way of hiding data: anyone who can guess the input can compute the same digest.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: an ID for one payment

| Step | Decision | Why |
| --- | --- | --- |
| 1. Name the event | "One payment was taken" | It settles what one sink record means. |
| 2. Pick identity facts | Source database, table, `payment_id` | The source assigns the number once and, in this shop, never changes or reuses it. |
| 3. Leave out the rest | No load time, status or descriptive columns | These can differ between attempts or change later. |
| 4. Write the facts unambiguously | A JSON list in a fixed order | Gluing text together is risky: `"1" + "23"` and `"12" + "3"` both give `"123"`. |
| 5. Hash the text | SHA-256 | It gives one fixed-size value. |
| 6. Store by ID | Assign into a dictionary | Assigning to the same key again adds no record. |

```python
import hashlib
import json

def event_id(payment):
    # "shop-db" and "payments" keep payment 501 apart from, say, refund 501
    identity = ["shop-db", "payments", int(payment["payment_id"])]  # int: 501, never "501"
    text = json.dumps(identity, separators=(",", ":"))             # fixed spacing
    return hashlib.sha256(text.encode("utf-8")).hexdigest()        # text -> bytes -> digest

batch = [
    {"payment_id": 501, "customer_id": 7, "item": "coffee",
     "amount_cents": 450, "paid_at": "2026-12-21T02:15:00Z"},
    {"payment_id": 502, "customer_id": 7, "item": "coffee",
     "amount_cents": 450, "paid_at": "2026-12-21T02:15:00Z"},
    {"payment_id": 503, "customer_id": 9, "item": "beans",
     "amount_cents": 1200, "paid_at": "2026-12-21T02:16:00Z"},
]

sink = {}

def load(batch):
    for payment in batch:
        sink[event_id(payment)] = payment   # assignment, not append

load(batch)
load(batch)   # the retry

print(len(sink))                                      # 3
print(sum(p["amount_cents"] for p in sink.values()))  # 2100
```

**Why it works.** The first call creates three keys. The retry computes the same three keys and assigns the same values to them. The two coffees stay separate because 501 and 502 differ. Revenue remains $21.00.

This dictionary is a teaching stand-in that vanishes when the script ends. The next unit builds a database sink that acts on the ID.

> [!question] Faded step: identity for refunds  
> A `refunds` table has `refund_id` (primary key), `payment_id` (foreign key), `amount_cents` and `refunded_at`. One payment can be refunded in two equal parts. Refund IDs are never changed or reused.
>
> Fill in the missing line:
>
> 
>
```python
def refund_event_id(refund):
    identity = [__________________________]
    text = json.dumps(identity, separators=(",", ":"))
    return hashlib.sha256(text.encode("utf-8")).hexdigest()
```

> [!check]- Answer & Why
>
> 
>
```python
identity = ["shop-db", "refunds", int(refund["refund_id"])]
```
>
> - `refund_id` differs between the two partial refunds, so both survive.
> - `payment_id` would merge them, because it names the payment being refunded, not the act of refunding.
> - `"refunds"` prevents refund 501 from sharing an ID with payment 501 if both go to the same sink.

#### Misconception 1: "A random UUID added at load time lets us remove duplicates later"

It does the opposite. Each attempt labels the same payment differently, so the labels carry no evidence that two rows are copies.

Randomness itself is not the fault. If the **source** generates a random UUID once, when the payment happens, and saves it in the row, every later read returns that value. It is then a fine identity. The question is *when the value is fixed*: at the event, or at the attempt.

A related trap is Python's built-in `hash()`. For text, it normally gives different results in different runs of Python, so it cannot recognise a replay after a restart. Use `hashlib`.

#### Misconception 2: "Hashing the row's values is enough to tell events apart"

Suppose the recipe hashes `customer_id`, `item`, `amount_cents` and `paid_at`.

- **It merges real events.** Rows 501 and 502 give identical input, so one coffee disappears.
- **It can split one event.** A repair script resends payment 503 with `paid_at` written as `2026-12-21T02:16:00+00:00`. That is the same instant as the `Z` form, but it is different text, so it gets a different digest.

Now combine the two faults:

| Sink record | Amount |
| --- | --- |
| coffee (501 and 502 merged) | $4.50 |
| beans (original) | $12.00 |
| beans (repair copy) | $12.00 |

The source has **3 rows** and the sink has **3 records**, so a row-count check passes. Revenue is **$28.50** instead of $21.00. Equal counts do not show that the *right* events arrived. Comparing the sets of source keys would reveal that records are wrong, provided the sink keeps `payment_id`.

#### Backfills and changing schemas

A **backfill** re-runs the pipeline over old data to fill or repair history. It must produce the same ID as the original load.

Imagine the source adds a `currency` column with a default value. Old readers may cope with the change perfectly well. But a recipe that hashes the **whole row** now sees different input for every old payment, and the backfill duplicates the history.

The narrow recipe ignores the new column. Protect it with two rules:

- **Treat the recipe as a promise.** Changing the list order, a label such as `"shop-db"`, or a value's type changes the IDs.
- **Fail loudly.** If `payment_id` is renamed, `payment["payment_id"]` raises an error. Do not replace a missing identity field with a default: many different payments could then receive one ID.

#### What an ID cannot do

- **It does not give exactly-once delivery.** Your delivery may still be at-least-once. An append-only sink stores both copies, ID and all. The sink must use the ID in an idempotent operation.
- **It does not reveal hard deletes.** Polling on `updated_at` cannot return a row that no longer exists, so a ghost row can remain in the sink. An ID identifies what arrived; it cannot report what stopped appearing.
- **It does not put late events in order.** A late payment keeps its ID and its event time, `paid_at`. Never add arrival or processing time to the ID.

---

### Exit Check (Production & Transfer)

> [!question] 1. Parcel scans  
> A delivery company's `delivery_scans` table has `scan_id` (primary key, never reused), `parcel_id`, `scan_type` and `scanned_at`. An ML feature counts delivery attempts.
>
> A teammate builds the ID by hashing `[parcel_id, scan_type, scan_date]`.
>
> a) Describe two real events that this merges.  
> b) Write a better identity list.  
> c) Explain why your ID survives a retry, and why the retry can still double the feature.

> [!check]- Answer & Why  
> **a)** A courier goes out with a parcel, nobody is home, and the courier tries again that afternoon. Both "out for delivery" scans have the same parcel, type and date. They merge, and the attempt count is too low.
>
> **b)** `["delivery-db", "delivery_scans", int(scan_id)]`
>
> **c)** A retry rereads the same stored `scan_id`, and the other two labels are fixed, so the hash input and digest are unchanged. The feature still doubles if the sink appends every copy or adds 1 on every arrival. Store by ID with assignment, then calculate the count from the stored records.

> [!question] 2. A row that changes in place  
> A `subscriptions` table has one row per customer subscription. Its `status` column is overwritten: active, cancelled, active, cancelled. A churn model needs **every cancellation**. Can `[subscription_id, status]` identify those events? What would you change?

> [!check]- Answer & Why  
> **No.** The first and second cancellations have the same `subscription_id` and `status`, so two real events share one ID. The subscription ID identifies the row, not each change.
>
> **Change the source:** record every status change as its own row in a history table with a never-reused primary key, written in the same transaction as the status update. Build the event ID from that key. The shared transaction means both writes commit or neither does.
>
> Adding `updated_at` is weaker, because two changes could receive the same timestamp. It also cannot recover an intermediate state that was overwritten before the pipeline polled it.

---

### Retention Anchors

**Core primitives**

- **Business key:** which thing is this about?
- **Event identity:** which occurrence is this?
- **Deterministic event ID:** the same fixed facts give the same ID on every replay.
- **Hash function:** turns input into a fixed-length digest; it cannot add information the input lacks.

**Causal edges**

- ID made per attempt → replay looks new → inflated totals
- ID omits what separates two events → they merge → missing data
- ID includes changeable text or columns → one event splits → duplicates
- Stable ID + idempotent sink → a replay adds no record

**Boundary conditions**

- A source key works only if it is not changed or reused. A database restored from an old backup could hand out the same number again, so check for this.
- Separate databases may each have a payment 501. Give each its own fixed source label.
- If nothing recorded at the source distinguishes two identical events, no hashing recipe can. Fix how the source records them.

**One question to carry forward:** *If I read this event again tomorrow, after a restart and a new column, will I calculate the same ID, and will a genuinely different event still get another one?*
