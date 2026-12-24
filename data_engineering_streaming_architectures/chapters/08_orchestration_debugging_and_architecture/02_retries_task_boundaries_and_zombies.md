## Retries, Task Boundaries, and Zombies

### Advance Organizer

**Goal.** You will split a pipeline into tasks so that any task can die and run again without damaging data. You will also stop an old, slow copy of a task from overwriting the work of its replacement.

**What you already know, and will use here**

| Prerequisite | One-line refresher |
| --- | --- |
| Orchestration DAGs and data intervals | The orchestrator (the program that schedules your tasks) runs them in dependency order and tells each run which time slice it owns. |
| Atomic publish | Readers see either the complete new output or none of it. |
| Compare-and-swap | A write succeeds only if the stored value is still the one you expect. |
| Partial failure and timeouts | When a reply never arrives, you cannot tell whether the work happened. |

**When this procedure applies.** Use it whenever a program may be re-run automatically and it changes something that outlives it, such as a table, a file, or a message to another system.

> [!question] Entry Prediction  
> This task is configured with 3 retries and no waiting between them. `daily_sales` has no uniqueness constraint.
>
> 
>
```text
task daily_report
  1. total the orders from the last 24 hours, per store
  2. INSERT the totals into daily_sales      (commits immediately)
  3. email "report is ready"
```
>
> The orders are: store A 40, store A 60, store B 25. The **worker** (the process running the task) dies after step 2 and before step 3. The retry succeeds and sees the same three orders.
>
> What total does `SUM(revenue)` on `daily_sales` show? How many emails are sent?

> [!check]- Answer & Why  
> **The total is 250, although the true total is 125.** One email is sent.
>
> The first attempt's INSERT had already committed. The orchestrator only knows that the task did not report success, so it runs the whole task again, and step 2 appends a second copy.
>
> There is a second, quieter flaw. "The last 24 hours" is measured from the moment the attempt runs, so a later retry can read a different set of orders.
>
> **Misconception to drop:** "Adding retries makes a pipeline reliable." A retry only *repeats* work. Whether repeating is harmless depends on how the task is written.

---

### Conceptual Why + Worked Example

We fix the script in three moves: **wait sensibly, choose safe boundaries, then block late writers.**

#### Move 1: Retry with backoff

**Retry with backoff** means running a failed task again after a wait that grows with each failure.

The wait before retry number $n$ is:

$$
w_n = \min(C,\; b \times f^{\,n-1})
$$

Here $b$ is the first wait, $f$ is the growth factor (multiplied in once more for each further retry), and $C$ is the cap, the longest wait allowed.

**Concrete trace.** The database is down for the first 100 seconds, and each attempt made during the outage fails instantly.

| Policy | Attempts happen at (seconds) | Result |
| --- | --- | --- |
| Retry every 1 s, 3 retries | 0, 1, 2, 3 | All four fail |
| Backoff with $b=30$, $f=2$, 3 retries | 0, 30, 90, 210 | The attempt at 210 succeeds |

**Why this works.** A short outage needs time to end. Rapid retries also add requests to a system that may already be failing because it has too many. When many tasks fail together, add **jitter**, a small random extra wait, so they do not all return at the same instant.

**What to retry**

| Error | Kind | Action |
| --- | --- | --- |
| Connection refused, timeout | Often temporary | Retry with backoff |
| Column does not exist, permission denied | Will fail the same way again | Fail at once and tell a person |

A timeout is worth retrying, but it is also ambiguous: the work may already have happened. That is why Move 2 is required.

#### Move 2: Draw rerunnable task boundaries

A **task boundary** is where one task ends and the next begins. It decides what gets redone after a failure.

A boundary is **rerunnable** when the task can die at any point, start again from the top, and leave the same final result as one clean run. Check three things:

1. **Fixed input.** The task reads the slice named by the run (23 December, UTC), never "the last 24 hours".
2. **Replaceable output.** The task writes to a place determined by that slice, and replaces what is there.
3. **All-or-nothing effect.** The change becomes visible in one atomic step.

An email cannot be rolled back by a database transaction. So it gets its own task, placed last.

```mermaid
flowchart LR
    S[("orders<br/>slice: 23 Dec UTC")] --> P["Task 1: publish_sales<br/>replace that day in one transaction"]
    P --> T[("daily_sales")]
    P -->|"runs only after success"| N["Task 2: notify<br/>same key on every attempt"]
    N --> E["Email provider"]
```

The `notify` task sends the key `daily-report:2026-12-23`. This is a stable ID, and a provider that supports such keys ignores a second request carrying it.

**Crash-point check of the new design**

| Task dies | What the rerun does | Final state |
| --- | --- | --- |
| `publish_sales`, before commit | The database rolled back, so it writes normally | Correct |
| `publish_sales`, after commit but before reporting success | Deletes that day and inserts it again | Correct, no duplicates |
| `notify`, after sending but before reporting success | Sends again with the same key | One email, *if the provider deduplicates* |

#### Move 3: Block the zombie

The orchestrator usually judges that a task is alive by its **heartbeat**, a periodic "still here" signal. If heartbeats stop, it marks the attempt dead and starts another.

But silence is not proof of death. The worker may be frozen, or only cut off from the orchestrator. A **zombie** is an attempt that has been declared dead but can still write.

**Misconception to drop:** "A task marked dead has definitely stopped writing." The mark is a record in the orchestrator. It does not by itself reach into the database and stop anything.

**Concrete damage**, using Task 1 without protection:

| Time (24 Dec, UTC) | Event | B in `daily_sales` |
| --- | --- | --- |
| 00:05 | Attempt 1 reads A = 100, B = 25, then freezes | none |
| 00:08 | A late order (store B, 30, placed on 23 Dec) reaches the source | none |
| 00:10 | Orchestrator marks attempt 1 dead | none |
| 00:12 | Attempt 2 reads and publishes B = 55 | 55 |
| 00:16 | Attempt 1 wakes and publishes its old totals | **25 (wrong)** |

Both attempts replaced the day cleanly, and the result is still wrong. Rerunning safely *one after another* does not protect against an older attempt landing *after* a newer one.

#### The fix: a fencing token

A **fencing token** is a number that only goes up. Each attempt claims a new one, and the storage system refuses writes from any attempt holding an older number. It is compare-and-swap applied to "am I still the newest writer?"

We keep the numbers in Postgres, the same database that holds the output:

```sql
CREATE TABLE write_fence (
  resource      TEXT PRIMARY KEY,   -- what is being protected
  highest_token BIGINT NOT NULL     -- newest claim so far
);

-- claim: take the next number and record it, in one atomic statement
INSERT INTO write_fence (resource, highest_token)
VALUES ('daily_sales/2026-12-23', 1)
ON CONFLICT (resource)
DO UPDATE SET highest_token = write_fence.highest_token + 1
RETURNING highest_token;            -- hands the new number to the caller
```

The task then follows this order (read the code; you need not memorize it):

```python
def publish_sales(conn, day):     # conn commits each statement unless inside a transaction block
    resource = f"daily_sales/{day}"
    token = claim_token(conn, resource)      # 1. claim BEFORE reading (runs the SQL above)
    totals = read_totals(conn, day)          # 2. read the day's slice; may stall here

    with conn.transaction():                 # 3. check and write commit together
        gate = conn.execute(
            "UPDATE write_fence SET highest_token = highest_token "
            "WHERE resource = %s AND highest_token = %s",
            (resource, token))
        if gate.rowcount == 0:               # someone newer has claimed
            raise RuntimeError("stale attempt")   # the error rolls everything back
        conn.execute("DELETE FROM daily_sales WHERE sales_day = %s", (day,))
        for store_id, revenue in totals:
            conn.execute("INSERT INTO daily_sales VALUES (%s, %s, %s)",
                         (day, store_id, revenue))
```

**Why each step matters**

- **Claim first.** The newest attempt then announces itself before it does any slow work, and it reads its input after claiming.
- **The gate is an UPDATE.** It changes no value, but it locks the fence row until commit. A newer claim cannot slip in between the check and the write.
- **Zero rows means stop.** The database does not raise an error for an UPDATE that matches nothing, so the code must check the count.

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant A as Attempt 1
    participant B as Attempt 2
    participant DB as Postgres
    O->>A: start
    A->>DB: claim
    DB-->>A: token 1
    A->>DB: read orders
    Note over A: freezes, heartbeats stop
    Note over O: marks attempt 1 dead
    O->>B: start retry
    B->>DB: claim
    DB-->>B: token 2
    B->>DB: read orders, late order included
    B->>DB: publish with token 2
    DB-->>B: committed, store B = 55
    Note over A: wakes up
    A->>DB: publish with token 1
    DB-->>A: 0 rows matched, rolled back
```

**Check every timing**

| Zombie tries to publish | Newest token then | Outcome |
| --- | --- | --- |
| Before attempt 2 claims | 1 | Accepted, and attempt 2 later replaces it |
| After the claim, before attempt 2 publishes | 2 | Rejected |
| After attempt 2 publishes | 2 | Rejected |

---

### Faded Example

A new job combines one hour of click files into a single file. Files live in **object storage** (a store of whole, named files), which in this setup knows nothing about tokens. Readers find the current file through a Postgres row, not by listing the folder.

> [!question] Fill the four blanks
>
> 
>
```sql
-- table hour_pointer(hour TEXT PRIMARY KEY, highest_token BIGINT, file_path TEXT)

-- Step 1: claim
INSERT INTO hour_pointer (hour, highest_token) VALUES (:hour, 1)
ON CONFLICT (hour)
DO UPDATE SET highest_token = ____(1)____
RETURNING highest_token;
```
>
> 
>
```python
# Step 2: write the combined file
path = f"clicks/hour={hour}/____(2)____.parquet"
```
>
> 
>
```sql
-- Step 3: publish
UPDATE hour_pointer SET file_path = :path
WHERE hour = :hour AND ____(3)____;
```
>
> Step 4: if the UPDATE changed 0 rows, the task must ____(4)____.
>
> Then explain: why is this safe although object storage never checks a token?

> [!check]- Answer & Why
>
> 1. `hour_pointer.highest_token + 1`. The database increments and records the number atomically, so two claims cannot get the same one.
> 2. `attempt-{token}`. Each attempt writes its own file, so a zombie cannot overwrite a newer attempt's file.
> 3. `highest_token = :token`. This is the fence: only the newest claimant may move the pointer.
> 4. Fail this attempt. It must not claim a fresh token and try the publish again, because that would let old data pose as new. The unused file is removed later by orphan cleanup.
>
> **Why it is safe:** the only shared, visible change is the pointer, and Postgres guards it. The zombie can still create a file, but no reader is directed to it.

---

### Boundary Conditions & Failure Modes

**The central limit: fencing works only if the system receiving the write enforces the token.** A task that merely *carries* a number, or writes it into a log, is not protected.

| Situation | What breaks | What to do |
| --- | --- | --- |
| Fixed file path in a store that does not check tokens | Zombie overwrites the file | Write per-attempt files and publish through a guarded pointer |
| External API such as email or payments | It never sees your fence | Use a stable idempotency key, and state any remaining risk |
| Check the token, then write in a separate step | A newer claim can arrive between the two | Put check and write in one atomic operation |
| One write path skips the gate | That path is unprotected | Gate every write to the protected resource |
| Attempt freezes *inside* the publish transaction | It holds the lock, so the newer claim waits | Have the database end idle transactions after a time limit (in Postgres, `idle_in_transaction_session_timeout`) |
| Task depends on the current time or random values | A rerun can produce different output | Pass these in as fixed run parameters |

**Look-alikes that are not enough**

- **Delete-and-insert alone.** In Postgres at its default isolation level, two overlapping runs can both insert: the second DELETE does not see the rows the first one just added. A primary key turns this into an error, and the gate makes the runs take turns.
- **Iceberg's optimistic concurrency.** The catalog rejects a commit built on an outdated table version. But a zombie that re-reads the current version and retries its commit can still succeed. The catalog compares table versions, not which attempt is newest.
- **Stacked retries.** If your database client tries 3 times and the orchestrator runs the task 4 times, one failing call can be sent 12 times.

**When to split a task, and when not to.** Split at an external action, or after an expensive step whose saved output a rerun can reuse. Do *not* split two writes that must appear together. Keep them in one transaction.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the nightly billing task  
> One task, `bill_customers(day)`, does three things with 5 immediate retries:
>
> - (a) INSERTs one row per customer into a Postgres `ledger` table
> - (b) uploads those rows to the fixed path `exports/day=D/ledger.csv`, which finance opens directly
> - (c) asks a payment company to charge each customer (its API accepts an optional idempotency key)
>
> 1. Using $b=10$ s, $f=3$, $C=300$ s, list the five waits. If an outage lasts 6 minutes and attempts fail instantly, which attempt first succeeds?
> 2. Redraw the task boundaries and say what makes each one rerunnable.
> 3. Where do you enforce a fencing token, and what can it not protect?

> [!check]- Answer & Why  
> **1.** The waits are 10, 30, 90, 270, and 300 s (the fifth would be 810, so the cap applies). Attempts happen at 0, 10, 40, 130, and 400 s. The outage ends at 360 s, so the **fifth attempt** (fourth retry) succeeds.
>
> **2.** Use three tasks.
>
> - `write_ledger`: reads the day's fixed slice, then deletes and inserts that day in one transaction. An upsert keyed on `(day, customer_id)` also works if the set of customers cannot shrink between runs.
> - `export_ledger`: reads the committed ledger rows. A rerun rebuilds the same file and replaces it.
> - `charge`: runs last, reads amounts from the committed ledger, and sends the key `charge:D:customer_id`.
>
> The key must be **identical across attempts**. Putting the attempt number or token in it would make every retry look like a new charge. Also check how long the provider remembers keys, because a rerun after that window can charge again.
>
> **3.**
>
> - Ledger: gate inside the same transaction as the write.
> - Export: a fixed path that checks no token cannot be fenced. Write per-attempt files, guard a pointer in Postgres, and have finance follow the pointer.
> - Charges: the payment company does not check your token. The key prevents a second charge, but it does not ensure that the request arriving first carries the newest amount. If the ledger changed between attempts, a zombie could charge the old amount. This is a remaining risk to state, not one the fence removes.

> [!question] Problem 2 (transfer): no orchestrator this time  
> Consumer A in a Kafka consumer group reads order-status events and upserts the latest status into Postgres by `order_id`. A freezes while holding the event "paid". A rebalance gives its partition to consumer B, which processes "paid" and then "shipped". A wakes and finishes its pending database write.
>
> What goes wrong, why does the upsert not prevent it, and how do you fence it?

> [!check]- Answer & Why  
> **What goes wrong:** the order moves backwards from "shipped" to "paid". A is a zombie: the group gave up on it, but its database connection can still write.
>
> **Why the upsert is not enough:** it prevents duplicate rows, but it happily replaces a newer value with an older one. Kafka may reject A's later offset commit, but that does not undo or block a separate Postgres write.
>
> **Fence:** keep one token row per partition in Postgres. When a consumer is assigned a partition, it claims a new token before reading. Each batch runs the gate and the upserts in one transaction. If the gate matches 0 rows, roll back and stop working on that partition.
>
> **A valid alternative:** store each row's source offset and update only when the incoming offset is greater. This works because all events for one order stay in one partition, where offsets only increase (assuming the partition count has not changed). Here too, the database enforces the rule.

---

### Retention Anchors

**Decision triggers**

| When you see... | Ask or do... |
| --- | --- |
| `retries = N` | "What happens if each step runs twice?" |
| `now()` inside a task | Replace it with the run's data interval |
| A database write and an external call in one task | Split them, external action last |
| "The old attempt was marked dead" | "What actually stops it from writing?" |
| A proposed fencing token | "Which system rejects the old number?" |

**Invariants**

- A rerunnable task has a fixed input, a replaceable output, and an all-or-nothing effect.
- The fence check and the protected write happen in **one atomic step**.
- A fencing token **changes** with every attempt. An idempotency key **stays the same** across attempts.

**Error traps**

- Retries repeat work. They do not make it safe.
- "Dead" is the orchestrator's judgment, not proof that writing has stopped.
- Safe to rerun is not the same as safe against a late writer.
