## Chapter 2 Synthesis: Doubled Revenue: Retries and Idempotent Sinks

### Cross-Unit Mental Model Map

Read it from top to bottom. A failure creates doubt, doubt forces a choice, and choosing to retry means the sink must cope with repeats.

```mermaid
flowchart TD
    A["Crash, timeout or lost reply"] --> B["Ambiguity: did the write happen?"]
    B -->|"Give up"| C["At-most-once: possible loss"]
    B -->|"Retry"| D["At-least-once: possible repeats"]
    D --> E{"What does the sink do with a repeat?"}
    E -->|"Appends or increments again"| F["Inflated revenue"]
    E -->|"Recognises it"| G["Stable identity from fixed source facts"]
    G --> H["Unique constraint enforced by the database"]
    H --> I["Upsert that assigns current state"]
    H --> J["Ledger plus increment in one transaction"]
    I --> K["Can an older message arrive late?"]
    K --> L["Version guard, with tombstones for deletes"]
    L --> M["Progress saved with the data, or after it"]
    J --> M
    M --> N{"Any effect outside this database?"}
    N -->|"Yes"| O["Receiver must deduplicate, or accept missing or repeating"]
    N -->|"No"| P["Effectively-once inside this boundary"]
    O -->|"Every effect protected"| Q["Effectively-once end to end"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| At-most-once vs at-least-once | Losing a record is acceptable and repeating it is not | Losing a record is unacceptable and repeats can be absorbed | Sales vanish, or totals inflate |
| Append vs upsert | Each distinct event is history, protected from repeats by a unique event ID | One row holds the current state of one business key | Repeated rows, or history overwritten |
| Assignment vs increment | The message carries the full current value | The message carries a change, and a ledger guards it | A replay adds the amount again |
| Business key vs event ID | You ask which *thing* this is | You ask which *occurrence* this is | Separate events merge, or one thing gets many rows |
| Plain upsert vs version-guarded upsert | Repeats arrive but order cannot change the result | An older message can arrive after a newer one | Old state overwrites new state |
| Hard delete vs tombstone | No older message or replay can ever return | Old messages may still arrive | A deleted row comes back |
| One transaction vs ordered commits | Data and bookmark share a database | They do not: write data idempotently, then move the bookmark | Bookmark first can silently lose rows |
| Upsert vs deduplication ledger | Assigning state to a key | Applying a non-repeatable change once per event | An "upsert" that adds still double counts |
| Transaction vs idempotency | You need all-or-nothing within one attempt | You need repeated attempts to leave the same result | Each attempt is complete, but applied twice |

### Interleaved Practice Set

Try each one before opening the answer. The problems deliberately mix units.

> [!question] Problem 1: The upsert that still doubled  
> A job keeps one row per `(store, day)`, enforced by a unique constraint, and writes each batch with:
>
> 
>
```sql
INSERT INTO daily_revenue (store, day, total)
VALUES (:store, :day, :batch_total)
ON CONFLICT (store, day)
DO UPDATE SET total = daily_revenue.total + excluded.total;
```
>
> The bookmark is committed separately, after the data. Three batches for one store and day total 100, 250 and 150. The job finishes batch 1 and its bookmark. It commits batch 2's total, then crashes before moving the bookmark. It restarts and runs to the end.
>
> What total is stored, what is the true total, and what would you change?

> [!check]- Answer & Why
>
| Step | Stored total |
| --- | --- |
| Batch 1 commits, bookmark = 1 | 100 |
| Batch 2 commits, then crash | 350 |
| Restart: batch 2 again | 600 |
| Batch 3 | 750 |
>
> The stored total is **750** and the true total is **500**, so the excess is 250, which is exactly batch 2.
>
> The constraint correctly keeps one row, but the update is an increment, so it is not idempotent. An unchanged row count would hide this.
>
> Committing the total and bookmark in one transaction closes this crash path. It does not stop the same payments from being delivered twice by an earlier step. For that, either:
>
> - record each payment ID in a unique ledger, in the same transaction, and add only the amounts of newly recorded payments, or
> - store payments by ID and calculate the daily total from them.

> [!question] Problem 2: The order that came back  
> Messages carry the full row and a per-order version. They arrive in this order:
>
> 1. version 1: create, amount 40
> 2. version 3: delete
> 3. version 2: update, amount 60
> 4. version 1: redelivered
>
> Sink A uses a version-guarded upsert but **physically removes** the row on delete. Sink B uses the same guard and stores a tombstone. What does each hold at the end?

> [!check]- Answer & Why
>
| Message | Sink A | Sink B |
| --- | --- | --- |
| v1 create | 40, v1 | 40, v1 |
| v3 delete | no row | deleted, v3 |
| v2 update | **60, v2** (inserted again) | deleted, v3 (rejected) |
| v1 again | 60, v2 (rejected) | deleted, v3 (rejected) |
>
> Sink A reports 60 in revenue for an order that no longer exists. The guard only works when there is a stored row to compare against.
>
> Sink B keeps the version 3 tombstone, so both older messages lose. Revenue queries must still exclude tombstoned rows, for example with `WHERE NOT is_deleted`.

> [!question] Problem 3: Two identical coffees  
> A customer makes two real purchases of 150 each. The source gives them payment IDs 501 and 502. Both are loaded, the reply is lost, and both are sent again. The sink has a unique constraint on `event_id` and ignores conflicts.
>
> What total results from each recipe?
>
> - (a) `hash(customer_id, amount, processed_at)`, where `processed_at` is set on each attempt
> - (b) `hash(customer_id, amount)`
> - (c) `hash(source_label, payment_id)`

> [!check]- Answer & Why  
> The true total is 300. Assume `processed_at` differs for every row and attempt.
>
| Recipe | Rows kept | Total | Failure |
| --- | --- | --- | --- |
| (a) | 4 | 600 | A replay looks like a new event |
| (b) | 1 | 150 | Two real events merge |
| (c) | 2 | 300 | Correct, if payment IDs are never changed or reused |
>
> The unique constraint works as written in all three cases. It can only be as good as the identity it guards.

> [!question] Problem 4: The receipt that timed out  
> For each payment, a job updates a database and asks an email service to send a receipt. The email request times out. A colleague suggests: "Commit the event ID to the ledger first. Then a retry can never send a second receipt."
>
> Is the email known to have failed? What is wrong with the suggestion?

> [!check]- Answer & Why  
> The email is **not** known to have failed. It may never have arrived, may still be in progress or may already have been sent.
>
> If the ledger commits first and the job crashes before sending, the retry sees the event as done and the receipt is never sent. That gives at-most-once email. Sending first and recording afterwards allows a duplicate instead.
>
> A stronger design:
>
> 1. In one transaction, record the event ID, apply the database change and save "receipt pending".
> 2. Send the email with an idempotency key made from the event ID.
> 3. Mark it sent after the service confirms.
> 4. Retry anything still pending with the same key.
>
> This works only if the email service deduplicates on that key, for long enough to cover your retries. If it does not, you must choose between possibly missing and possibly repeating a receipt.

### Novel Transfer Challenge

> [!question] The electric vehicle charging network  
> Chargers report charging sessions to your pipeline and resend each message until they get an OK.
>
> - Each message has `charger_id`, `session_no`, `seq` (rising within a session), `status` and `kwh_so_far`.
> - `session_no` starts again at 1 after a factory reset.
> - A later message can mark a session as void.
> - Your sessions table and your reading bookmark live in **different** systems.
> - When a session completes, an outside payment provider charges the driver.
>
> For one session, these arrive: `seq 1` (5 kWh), `seq 3` (20 kWh, completed), `seq 2` (12 kWh), `seq 3` again.
>
> 1. What energy total does a pipeline report if it adds every `kwh_so_far`?
> 2. Design the identity, write rule, commit order and charging step.
> 3. Later, you fix a unit conversion bug and replay the same messages. What happens under your guard?

> [!check]- Answer & Why  
> **1. The naive total.** 5 + 20 + 12 + 20 = **57 kWh**, but the session used **20 kWh**. The field is a running total, so adding it is wrong even without the resend.
>
> **2. A workable design.**
>
> *Identity.* `(charger_id, session_no)` is not enough because a reset reuses numbers. Have the charger create a session ID once, when the session starts, save it and send it on every message. A reset counter recorded at the charger, combined with the other two fields, also works. An ID made by the pipeline on each attempt does not. The message identity is session ID plus `seq`.
>
> *Write rule.* Keep one row per session, enforced by a unique constraint. Assign `kwh_so_far` and `status`, and only when the incoming `seq` is higher. The arrivals then leave 5, 20, 20 and 20 kWh. A void is stored as a higher-`seq` tombstone.
>
> *Commit order.* Commit the session row first, then send the OK and move the bookmark. A crash in between causes a reread, which the guard absorbs. Moving either one early risks losing the message.
>
> *Charging.* A database transaction cannot cover the provider's charge. Save "charge pending" with the completed session, call the provider with a key based on the session ID, then mark it charged. Retries reuse the key. Confirm that the provider deduplicates and how long it remembers keys. A refund for a session voided after charging is a separate outside effect and needs its own key.
>
> **3. Reprocessing.** The corrected rows have the same `seq` as the stored ones, so a strict "higher `seq`" guard **rejects all the fixes**. Add a transformation version and accept a row when the pair `(seq, code_version)` is higher, comparing `seq` first. Alternatively, rebuild into a new table and switch over after checking it.
>
> Keep replay from triggering new charges. If a corrected amount differs from what was billed, handle that as a deliberate adjustment with its own stable key.
>
> **The audit habit:** for every arrow, ask what happens if it fires twice, late or again next month.
