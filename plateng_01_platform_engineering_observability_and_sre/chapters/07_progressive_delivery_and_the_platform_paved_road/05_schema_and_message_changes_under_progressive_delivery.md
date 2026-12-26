## Schema and Message Changes Under Progressive Delivery

### Advance Organizer

**Goal.** You will plan a data change that stays safe while a **canary** (the new version, taking a small share of traffic) and a **stable** version (the old one) share one database and one queue.

**Refreshers**

- **Expand, backfill, contract** (ch00.it05): add the new shape, fill it for old data, and only then remove the old shape.
- **Blue-green, canary and feature flags** (ch07.it02): these control which code serves traffic, or which behaviour is switched on.
- **Queue buffering** (ch00.it03): if consumers fall behind, messages pile up and the pressure travels back to producers.

**When this procedure applies:** any release that changes the shape or meaning of data that outlives a single request, such as a stored column or a queued message.

**Words used below**

| Word | Plain meaning |
| --- | --- |
| Row, column | One record in a table, and one named field of every record |
| Empty (`NULL`) | A column that holds no value |
| Transaction | A group of database changes that all happen or none happen |
| Commit | The moment a transaction's changes become permanent |
| Lock | A "do not modify" hold on a row until the transaction finishes |

> [!question] Entry Prediction  
> An order service stores money as a decimal column `total` (for example 12.50). The team wants a whole-number column `total_cents` (1250). Both columns are allowed to be empty. There are 6,000,000 existing orders.
>
> The plan:
>
> 1. Add the column `total_cents`.
> 2. Fill it for every row with one `UPDATE` statement.
> 3. Release a canary at 5% that reads and writes **only** `total_cents`, and sends queue messages containing only `total_cents`.
> 4. If the canary's error ratio rises above stable's, automated rollback removes the canary.
>
> Predict: (a) what goes wrong during step 2, (b) which version shows errors during step 3, and (c) whether rollback restores the service.

> [!check]- Answer & Why  
> **(a)** The single `UPDATE` is one long transaction, so locks pile up until it commits. Customers editing an order that is already locked must wait, then time out, then retry.
>
> **(b)** Both. Stable keeps creating orders with `total_cents` empty, which the canary cannot read. The canary creates orders with `total` empty, which stable cannot read.
>
> **(c)** No. Orders arrive at 20 per second, so a 5% canary writes about 1 per second. In 5 minutes it leaves about 300 orders that stable cannot read.
>
> 
>
```text
L1 10:00:00 deploy version=canary share=5%
L2 10:00:20 api version=canary route=get_order    order_id=6000412 error="total_cents is empty"
L3 10:00:31 api version=canary route=create_order order_id=6001877 outcome=ok
L4 10:00:45 api version=v1     route=get_order    order_id=6001877 error="total is empty"
L5 10:00:46 receipts version=v1 order_id=6001877 attempt=1 error="KeyError: total"
L6 10:05:00 abort: canary errors above stable, canary share=0%
L7 10:12:00 api version=v1     route=get_order    order_id=6001877 error="total is empty"
L8 10:12:00 receipts version=v1 order_id=6001877 attempt=212 error="KeyError: total"
L9 10:12:00 queue=order-events oldest_message_age_s=689
```
>
> The abort worked (L6), yet the same order still fails seven minutes later (L7). The message keeps returning to the queue and crashing the consumer (L8, L9), a self-feeding failure loop. This assumes nothing moves repeatedly failing messages aside.

### Conceptual Why + Worked Example

#### Why code can go back but data does not

Rollback replaces **running code**. It does not rewrite rows or recall messages.

```mermaid
sequenceDiagram
    participant C as Canary
    participant D as Shared table
    participant Q as Shared queue
    participant S as Stable code
    C->>D: Write order with only total_cents
    C->>Q: Send message with only total_cents
    S->>D: Read that order
    D-->>S: total is empty, request fails
    Q-->>S: Deliver that message
    S->>Q: Handler fails, message returns
    Note over C: Rollback removes the canary
    Note over D,Q: The row and the message remain
    S->>D: Read that order again, still fails
```

This gives the first new idea. The **rollback safety window** is the stretch of a migration during which you can return to the previous version and everything still works with the data that now exists.

The rule that keeps the window open:

> Every version that could be running can read everything already stored or queued, including what the other versions write.

"Could be running" includes the version you would roll back to. A canary's traffic share limits which **requests** it serves. It does not limit who later reads its rows, or which consumer receives its messages.

#### Tool 1: Dual write and batched backfill

**Dual write** means new code writes the old and new columns together, in one transaction. Either version can then read the row.

```python
def save_order(order_id, total):          # used by create AND edit
    cents = round(total * 100)
    db.write("orders", id=order_id,
             total=total, total_cents=cents)   # one statement: both or neither
    queue.send({"order_id": order_id,
                "total": total, "total_cents": cents})
```

(Real money code should use an exact decimal type throughout.)

Dual write covers only new and edited rows. A **batched backfill** fills the old rows in small chunks, committing after each one.

Why not one large update? Assume the database changes 5,000 rows per second:

$$
\frac{6{,}000{,}000 \text{ rows}}{5{,}000 \text{ rows/s}} = 1{,}200 \text{ s} = 20 \text{ minutes}
$$

Rows changed early stay locked for nearly all of those 20 minutes. A failure at minute 19 also undoes all the work. With batches of 1,000 rows, each lock lasts about $1{,}000 / 5{,}000 = 0.2$ s. Adding a 0.3 s pause:

$$
6{,}000 \text{ batches} \times 0.5 \text{ s} = 3{,}000 \text{ s} = 50 \text{ minutes}
$$

The job takes longer overall, but a customer's write waits a fraction of a second instead of many minutes.

```python
last_id = load_checkpoint()        # saved progress; 0 on the first run
max_id  = highest_order_id()       # newer rows are already dual-written

while last_id < max_id:
    if p99_ms() > 400 or error_ratio() > 0.01:   # brake: example limits
        sleep(30)
        continue
    run_in_one_transaction("""
        UPDATE orders SET total_cents = ROUND(total * 100)
        WHERE id > :lo AND id <= :lo + 1000
          AND (total_cents IS NULL OR total_cents <> ROUND(total * 100))
    """, lo=last_id)               # commit releases the locks
    last_id += 1000
    save_checkpoint(last_id)       # a crash just before this repeats one batch
    sleep(0.3)
```

The `WHERE` condition selects only missing or wrong values. That makes the job **idempotent** (running it twice does no extra harm) and able to repair stale values.

#### Tool 2: Old and new message formats

A queued message is a frozen copy. It keeps the format of whoever sent it, whatever is deployed now.

| Format | Contents | Consumer c1 (reads `total`) | c2 (reads either) | c3 (reads `total_cents` only) |
| --- | --- | --- | --- | --- |
| Old | `total` | works | works | **fails** |
| Both | `total`, `total_cents` | works, if it ignores extra fields | works | works |
| New | `total_cents` | **fails** | works | works |

So **teach consumers first, then change producers.**

```python
def handle(msg):
    if "total_cents" in msg:               # "both" or "new"
        cents = msg["total_cents"]
    else:                                  # "old": still queued or replayed
        cents = round(msg["total"] * 100)
    send_receipt(msg["order_id"], cents)
```

A **replay** is deliberately processing earlier messages again. It can bring an old format back long after the queue looked empty.

#### The full worked plan

App versions: **v1** reads and writes `total`. **v2** writes both and reads `total`. **v3** writes both and reads `total_cents`. **v4** uses `total_cents` only.

| Step | Do this | Why it is safe | Gate before the next step |
| --- | --- | --- | --- |
| 1. Expand | Add `total_cents`, allowed to be empty | v1 inserts still succeed | v1 error ratio and p99 unchanged |
| 2. Consumer | Roll out c2 | It reads every format | No c1 instances remain |
| 3. Dual write | Canary v2, then 100% | v1 and v2 both read `total` | No v1 instances remain |
| 4. Backfill | Run the batched job | Readers still use `total` | Mismatch count is 0 |
| 5. Read switch | Canary v3, then 100% | v2 and v3 both fill both columns | v3 healthy under real traffic |
| 6. Stop old writes | Let `total` be empty, then canary v4 | v3 reads what v4 writes | v4 stable, no return to v3 wanted |
| 7. Contract | Drop `total`, later replace c2 with c3 | Nothing still needs the old shape | See the checks below |

The mismatch count for step 4 must be zero:

```sql
SELECT COUNT(*) FROM orders
WHERE total_cents IS NULL OR total_cents <> ROUND(total * 100);
```

Before dropping `total`, confirm that no v3 instance, report or script still uses it. Before installing c3, confirm that no old-format message can still arrive from the queue, a set-aside failure store or a replay.

#### How the window moves

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 710 230" role="img" aria-label="Which app versions are safe to run after each migration step" width="100%" font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="8" y="16" font-size="14" font-weight="bold">Rollback safety window (svg_diagram)</text>  
<text x="8" y="52">After step</text>  
<g text-anchor="middle">  
<text x="143" y="42">1 Add</text><text x="143" y="58">column</text>  
<text x="229" y="42">2 New</text><text x="229" y="58">consumer</text>  
<text x="315" y="42">3 Dual</text><text x="315" y="58">write</text>  
<text x="401" y="50">4 Backfill</text>  
<text x="487" y="42">5 Read</text><text x="487" y="58">switch</text>  
<text x="573" y="42">6 Stop old</text><text x="573" y="58">writes</text>  
<text x="659" y="42">7 Drop</text><text x="659" y="58">column</text>  
</g>  
<path d="M100 30V220 M186 30V220 M272 30V220 M358 30V220 M444 30V220 M530 30V220 M616 30V220 M702 30V220" stroke="currentColor" stroke-opacity="0.15" fill="none" />  
<line x1="8" y1="66" x2="702" y2="66" stroke="currentColor" stroke-opacity="0.4" />  
<text x="8" y="93">v1 app</text><text x="8" y="129">v2 app</text><text x="8" y="165">v3 app</text><text x="8" y="201">v4 app</text>  
<g fill="currentColor" fill-opacity="0.15" stroke="currentColor">  
<rect x="104" y="76" width="250" height="26" rx="4" />  
<rect x="276" y="112" width="250" height="26" rx="4" />  
<rect x="448" y="148" width="164" height="26" rx="4" />  
<rect x="534" y="184" width="164" height="26" rx="4" />  
</g>  
<g text-anchor="middle">  
<text x="229" y="93">reads old, writes old</text>  
<text x="401" y="129">reads old, writes both</text>  
<text x="530" y="165">reads new, writes both</text>  
<text x="616" y="201">new only</text>  
</g>  
</svg>

A bar shows where that version is safe to run. The window slides forward, and usually covers **one version back**. After step 5, going from v3 straight to v1 is unsafe: while both run, v1 writes rows that v3 cannot read.

#### What to watch

- Error ratio and p99 split by version, for **stable as well as canary**, because damage can appear on stable.
- Consumer failures labelled by message format (`old`, `both`, `new`), plus oldest-message age.
- Backfill progress, the brake readings and the mismatch count.
- If any of this telemetry is missing, halt.

### Faded Example

A ticket service replaces the text column `priority` (`low`, `normal`, `urgent`) with a number `priority_level` (1, 2, 3). There are 2,400,000 rows. A pager service consumes ticket messages. App a1 reads and writes `priority`.

> [!question] Fill the Blanks
>
> 1. Add `priority_level`. It must be allowed to be ______.
> 2. Before any producer changes, deploy ______.
> 3. Complete the consumer:
>
> 
>
```python
LEVEL = {"low": 1, "normal": 2, "urgent": 3}
def handle(msg):
    if ______:
        level = msg["priority_level"]
    else:
        level = ______
    notify(msg["ticket_id"], level)
```
>
> 4. App a2 writes ______ and reads ______.
> 5. The backfill starts only when ______. Each batch selects rows where ______. With 2,000 rows per batch, 8,000 rows per second and a 0.25 s pause, it takes ______.
> 6. App a3 reads `priority_level` and writes both. If its canary aborts, return to ______.
> 7. Once a4 (new column only) has written rows, the safe rollback target is ______.

> [!check]- Answer & Why
>
> 1. **Empty.** a1 does not know the column exists, so a required value would break its inserts.
> 2. **A consumer that reads both formats.** Messages can reach any consumer instance.
> 3. `"priority_level" in msg`, then `LEVEL[msg["priority"]]`. The fallback handles messages sent before the producer changed.
> 4. Writes **both**, reads **`priority`**. Old rows are not filled yet.
> 5. Starts when **no a1 instance remains**. It selects rows where the level is **empty or disagrees with `priority`**. Each batch takes $2{,}000/8{,}000 = 0.25$ s plus 0.25 s pause, and $1{,}200 \times 0.5 = 600$ s, or **10 minutes**.
> 6. **a2.** It reads `priority`, which a3 still writes.
> 7. **a3.** a2 reads `priority`, which is empty on rows written by a4.

### Boundary Conditions & Failure Modes

**Misconception: "Automated rollback makes every release reversible."** It reverses which code runs. It does not undo rows, messages, sent emails or dropped columns. A blue-green traffic switch has the same limit: it is instant for requests and does nothing to data. Restoring a backup can recover a dropped column, but it may lose writes made after the backup.

**Misconception: "A backfill can run as one large update."** It may finish harmlessly on a tiny test table. On a busy one it holds locks, causes timeouts and invites retry amplification.

**Where the procedure needs more care**

| Situation | What breaks | Response |
| --- | --- | --- |
| Roll back from v2 to v1 after the backfill | v1 writes only `total`, so `total_cents` goes empty or stale | Return to v2 at 100%, reset the checkpoint, rerun and re-verify |
| A forgotten writer, such as an admin script | It updates `total` only | Find every write path, then check mismatches again just before step 5 |
| New values the old shape cannot express, such as a new order status | Dual write cannot fill the old field truthfully | Teach readers first and keep the new value switched off with a flag; the window closes when it is used |
| Consumer rejects unknown fields | The "both" format fails on c1 | Test c1 against it; upgrade consumers first |
| Database write succeeds but queue send fails | Dual write covers two columns, not two systems | Detect and repair this separately; this procedure does not solve it |
| Adding the column locks the whole table | Requests stall at step 1 | Check how your database performs that change and test on realistic data |

Corrupted or unreadable data here is a reliability fault. Who is **permitted** to run migrations is a hardening question for SecEng 04.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A bike rental service stores `location` as text (`"35.6,139.7"`) in a `trips` table with 9,000,000 rows. You must move to two number columns, `lat` and `lng`. A billing service consumes trip messages. The database changes 3,000 rows per second. No batch may hold locks longer than 0.5 s, and each pause equals the batch's run time.
>
> 1. Write the ordered plan: what each version reads and writes, and the gate between steps.
> 2. Give the largest batch size and the total backfill time.
> 3. The read-switch canary aborts. Which version do you return to, and why not the original?

> [!check]- Answer & Why  
> **1. Plan**
>
> - Add `lat` and `lng`, both allowed to be empty.
> - Roll out a billing consumer that reads either format.
> - v2 writes all three columns and both message shapes, and reads `location`. Gate: no v1 remains.
> - Backfill in batches. Gate: zero rows where `lat` or `lng` is empty or disagrees with `location`.
> - v3 writes all three and reads `lat` and `lng`. Gate: healthy on both versions.
> - Allow `location` to be empty, then release v4, which uses only the new fields. Gate: no v1 or v2 consumers or producers can return, and no return to v3 is wanted.
> - Drop `location`. Remove the consumer fallback once no old-format message can arrive.
>
> Text that cannot be split into two valid numbers must be found and resolved before the read switch. The gate exists to catch it.
>
> **2.** The batch is $3{,}000 \times 0.5 = 1{,}500$ rows, giving 6,000 batches. Each takes 1 s including the pause, so the total is 6,000 s, or **100 minutes**.
>
> **3.** Return to **v2**. It reads `location`, which v3 still writes. v1 would write `location` only while v3 instances still read `lat` and `lng`, and it would leave the backfill stale.

> [!question] Transfer: Same Name, New Meaning  
> A video service sends `duration` in seconds. A proposal changes it to milliseconds and keeps the name "so no consumer breaks". The producer will be canaried, with automatic abort on consumer error ratio. The queue keeps messages for 3 days and operators sometimes replay them.
>
> What happens to a 90-second video? Will the abort fire? Design a safe change.

> [!check]- Answer & Why  
> An old consumer reads `90000` as seconds, which is 25 hours. An upgraded consumer reading an old `90` as milliseconds gets 0.09 s. Neither necessarily raises an error. This is a **silent failure**: the error ratio can stay flat, the abort never fires, and wrong results are stored. Rollback would not correct them or the queued messages.
>
> **Safe design:** keep `duration` in seconds and add a new field, `duration_ms`.
>
> 1. Consumers read `duration_ms`, falling back to `duration * 1000`.
> 2. Producers send both.
> 3. Stop sending `duration` only when no consumer that needs it can run, including rollback targets.
> 4. Remove the fallback only when no old-only message can arrive. That means at least 3 days after the last one was sent, with no rollback target that sends the old format and no older copies kept elsewhere for replay.
>
> A changed meaning is a new field. Also compare output values between versions, because error counts alone cannot show wrong answers.

### Retention Anchors

**Decision triggers**

- A release changes stored or queued data: find the rollback safety window for **each step**.
- You are about to stop writing or delete an old shape: you are about to close part of that window.

**Invariants**

- Every version that could run can read everything that could be there.
- Consumers learn a new format before producers send it.
- Backfill after all writers dual write; switch readers after verification.
- Backfill in small, resumable, repeatable batches with a brake.

**Error traps**

- "We can always roll back": code, yes; data, not automatically.
- "The canary is only 5%": its rows and messages can reach everyone.
- "The queue is empty now": replays and set-aside failures may still hold old formats.
- "No errors, so it is correct": a changed meaning can fail silently.
