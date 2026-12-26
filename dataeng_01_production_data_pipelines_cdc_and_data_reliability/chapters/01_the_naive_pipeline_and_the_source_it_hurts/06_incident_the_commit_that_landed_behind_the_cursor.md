## Incident: The Commit That Landed Behind the Cursor

Finance reports a problem. A customer paid $250 for order 101, and the shop's own screen says **paid**. The revenue dashboard still says **pending**.

The poller ran every minute and logged no errors. The source table and the sink table hold the **same number of rows**. Yet one payment never arrived, and it will not arrive on any later poll unless someone changes that order again.

### Advance Organizer

You are still in the **extract** step of the pipeline:

`shop database (source) → poller → analytics table (sink) → dashboard`

Two ideas carry over:

- **Polling with a cursor:** the poller remembers the last `(updated_at, order_id)` it read and asks only for rows that come after it.
- **Two clocks:** the time something happened and the time your pipeline learns of it can differ.

This unit shows how that difference makes a cursor skip rows without any error, what a common patch fixes, and what it leaves broken.

> [!question] Entry Prediction  
> The sink already holds orders 101 and 102, both `pending`. The poller's cursor is `(09:58:00, 101)`. All times are UTC.
>
| Time | What happens |
| --- | --- |
| 10:00:00 | Transaction A starts and marks order 101 `paid`, setting `updated_at = now()` to 10:00:00 |
| 10:00:05 | Transaction B starts and marks order 102 `paid`, setting `updated_at` to 10:00:05 |
| 10:00:06 | B runs `COMMIT` |
| 10:00:10 | The poller runs |
| 10:00:30 | A runs `COMMIT` |
| 10:01:10 | The poller runs again |
>
> What does each poll return? Write your answer before opening the box.

> [!check]- Answer & Why  
> **10:00:10 returns only order 102.** A has not committed, so its change is invisible to everyone else. The cursor moves to `(10:00:05, 102)`.
>
> **10:01:10 returns nothing.** Order 101 is now visible, but its stamp is 10:00:00, which is *earlier* than the cursor. The query asks only for later rows.

### Intuition to Formalism

#### Concrete: two moments, not one

Here is transaction A. `BEGIN` opens a transaction, and `now()` asks PostgreSQL (the database used in this unit) for a time.

```sql
BEGIN;                                    -- 10:00:00
UPDATE orders
SET status = 'paid', updated_at = now()
WHERE order_id = 101;
-- the application waits 30 seconds for the payment provider
COMMIT;                                   -- 10:00:30
```

In PostgreSQL, `now()` returns the time the **transaction started**. The row therefore carries 10:00:00, although nobody else can see it until 10:00:30.

#### Representational: the interleaving

```mermaid
sequenceDiagram
    participant A as Transaction A
    participant DB as Shop database
    participant B as Transaction B
    participant P as Poller
    A->>DB: 10:00:00 update order 101 (stamp 10:00:00)
    B->>DB: 10:00:05 update order 102 (stamp 10:00:05)
    B->>DB: 10:00:06 COMMIT
    P->>DB: 10:00:10 any rows after the cursor?
    DB-->>P: order 102 only
    Note over P: cursor moves to (10:00:05, 102)
    A->>DB: 10:00:30 COMMIT
    P->>DB: 10:01:10 any rows after the cursor?
    DB-->>P: nothing
    Note over DB,P: order 101 is stamped 10:00:00, behind the cursor
```

The same facts, drawn as two orderings. The lines cross: A was stamped first but became visible last.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 310" role="img" font-family="sans-serif" font-size="13">  
<title>Stamp order versus visibility order (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="310" fill="`#ffffff`" />  
<text x="20" y="24" fill="`#111111`" font-weight="bold">Stamp order vs. visibility order (svg_diagram), not to scale</text>  
<text x="20" y="48" fill="`#444444`">Time written into updated_at</text>  
<line x1="40" y1="90" x2="690" y2="90" stroke="`#555555`" stroke-width="1.5" />  
<line x1="40" y1="215" x2="690" y2="215" stroke="`#555555`" stroke-width="1.5" />  
<line x1="100" y1="90" x2="580" y2="215" stroke="`#c0392b`" stroke-width="2.5" />  
<line x1="220" y1="90" x2="260" y2="215" stroke="`#1f5fa8`" stroke-width="2.5" />  
<circle cx="100" cy="90" r="6" fill="`#c0392b`" />  
<circle cx="580" cy="215" r="6" fill="`#c0392b`" />  
<circle cx="220" cy="90" r="6" fill="`#1f5fa8`" />  
<circle cx="260" cy="215" r="6" fill="`#1f5fa8`" />  
<text x="100" y="75" text-anchor="middle" fill="`#c0392b`">A: 10:00:00</text>  
<text x="220" y="75" text-anchor="middle" fill="`#1f5fa8`">B: 10:00:05</text>  
<text x="260" y="238" text-anchor="middle" fill="`#1f5fa8`">B: 10:00:06</text>  
<text x="580" y="238" text-anchor="middle" fill="`#c0392b`">A: 10:00:30</text>  
<line x1="380" y1="185" x2="380" y2="250" stroke="`#111111`" stroke-width="2" stroke-dasharray="5,4" />  
<text x="380" y="268" text-anchor="middle" fill="`#111111`">poll at 10:00:10 sees only B</text>  
<text x="20" y="298" fill="`#444444`">Time the row becomes visible (COMMIT)</text>  
</svg>

#### Abstract: the rule

Three new terms describe what you just saw:

1. **Timestamp assigned before commit:** the value in `updated_at` is chosen while the transaction is still open.
2. **Commit visibility order:** other readers see changes in the order transactions **commit**, which can differ from the order of their stamps.
3. A cursor on `updated_at` therefore **misses a row** when a poll moves the cursor past the row's stamp before the row is visible.

The cursor assumes that nothing new will ever appear behind it. The database makes no such promise.

### First-Principles Mechanism & Misconceptions

#### Why it happens

A column value must be written *before* `COMMIT`, so an ordinary `updated_at` cannot record the moment its row became visible. The gap between the two moments is the **stamp-to-commit delay**, called $D$ below. For order 101, $D = 30$ seconds.

Ordinary events stretch $D$: a slow network call inside a transaction, a large batch update, or a wait on a row lock later in the same transaction.

Nothing here raises an exception. A row count does not help either: order 101 was already in the sink, so both sides count two rows. Only the *contents* differ. Source paid revenue is $290, while the sink shows $40.

> [!question] Misconception 1: "A larger `updated_at` means the row committed later"  
> **Predict:** You see only the final table. Order 101 has stamp 10:00:00 and order 102 has stamp 10:00:05. Which committed first? Would switching to `clock_timestamp()`, which returns the actual time at the moment it is called, fix the problem?

> [!check]- Answer & Why  
> **Refute:** You cannot tell from the stamps. In our trace, 102 committed first although its stamp is larger.
>
> `clock_timestamp()` does not fix it. A transaction can call it and then stay open for another 30 seconds. The delay $D$ may get shorter, but it cannot reach zero.
>
> **Repair:** `updated_at` orders the moments when stamps were taken. It does not order commits. A timestamp set by your application code has the same flaw, and different application servers' clocks may also disagree.

#### The patch: an overlap (lookback) window

An **overlap window**, or **lookback**, makes each polling run start a fixed length $L$ *before* the saved cursor:

$$
\text{start} = \text{saved time} - L
$$

The run returns rows stamped at or after `start`.

**Worked example** with $L = 1$ minute, using the same incident:

| Step | What you do | Why |
| --- | --- | --- |
| 1 | At 10:00:10, read order 102 and save 10:00:05 | 101 is still invisible |
| 2 | At 10:01:10, compute start = 10:00:05 − 1 min = 09:59:05 | Step back to look for late arrivals |
| 3 | Read 101 (10:00:00) and 102 (10:00:05) | Both are at or after 09:59:05 |
| 4 | Keep the saved time at 10:00:05 | The saved cursor never moves backwards |

The payment is recovered, and order 102 has been read **twice**. If no other rows change, every later run reads both again.

In code, `deliver` is a function that hands rows to the sink. The example assumes order IDs are positive.

```python
from datetime import timedelta

LOOKBACK = timedelta(minutes=1)

def poll_once(conn, saved_time):
    last_time, last_id = saved_time - LOOKBACK, 0   # step back ONCE per run
    newest = saved_time
    while True:
        cur = conn.cursor()
        cur.execute(
            """
            SELECT order_id, status, amount, updated_at
            FROM orders
            WHERE (updated_at, order_id) > (%s, %s)
            ORDER BY updated_at, order_id
            LIMIT 500
            """,
            (last_time, last_id),
        )
        rows = cur.fetchall()
        conn.commit()                  # end the read transaction promptly
        if not rows:
            return newest              # the caller saves this value
        deliver(rows)
        last_id, last_time = rows[-1][0], rows[-1][3]
        newest = max(newest, last_time)
```

Apply the lookback once, before the loop. If you subtract it again for every batch, a window holding more than 500 rows makes the loop keep re-reading it and never finish.

#### What the re-reads cost

Suppose 20 different rows change per second, you poll every 60 seconds, and $L = 300$ seconds. Each run reads about 1,200 new rows plus 6,000 it has seen before. Five of every six rows are repeats, and the live shop database pays for reading them.

The sink must also cope. If it stores every received row as a new line, `SUM(amount)` counts paid orders several times. A lookback is safe only if the sink still ends up with one row per `order_id`. Treat that as a requirement; building it comes later.

> [!question] Faded Example: complete the last three steps  
> $L = 2$ minutes. A refund transaction starts and stamps its row at 14:00:00, then commits at 14:03:30. Other orders keep committing, and the 14:03:00 run saves 14:02:58. The next run is at 14:04:00.
>
> 1. **Given:** $D = 3$ min 30 s.
> 2. Compute `start`.
> 3. Is the refund row returned?
> 4. What is the smallest $L$ that would have caught it *in this trace*?

> [!check]- Answer & Why  
> 2. `start` = 14:02:58 − 2 min = **14:00:58**.  
> 3. **No.** The stamp 14:00:00 is earlier than 14:00:58. Later runs start no earlier, so the row stays missed.  
> 4. You need $14{:}02{:}58 - L \le 14{:}00{:}00$, so $L \ge$ **2 min 58 s**.
>
> That figure depends on luck: when the runs happened and what else committed. To cover this delay under any timing, plan with the full 3 min 30 s or more.

> [!question] Misconception 2: "A few minutes of lookback guarantees nothing is missed"  
> **Predict:** $L = 5$ minutes. A nightly job starts at 02:00:00, stamps rows with `now()`, and commits at 02:20:00. Normal orders keep arriving. Are the job's rows read?

> [!check]- Answer & Why  
> **Refute:** No. Just before 02:20:00, the cursor is near 02:19:50. The next run starts near 02:14:50, far later than the job's stamp of 02:00:00.
>
> **Repair:** A lookback is a bet that no delay will exceed a limit you chose. It shrinks the risk, and it charges you re-reads on every run, including days when nothing is late.

#### The boundary condition

For a single database clock, a late row is caught if

$$
D + R \le L
$$

Here $R$ is how long one polling run takes, which matters because other rows can commit while you page through batches. If stamps come from several machines, add their largest clock disagreement to the left side.

The condition is only as good as your upper limit on $D$. In practice:

- Ask the source owner how long the longest transactions run, including rare jobs.
- Choose $L$ with a margin, then check the re-read cost.
- Schedule a periodic full refresh with atomic publish to repair what still slipped through.
- A source owner can cap transaction length (PostgreSQL 17 added `transaction_timeout`), but that also stops legitimate long jobs.

Some databases behave differently, for example by making a reader *wait* for an uncommitted row. Check the behaviour of the one you are polling.

Later in the course you will read changes from the database's **write-ahead log**, its internal ordered record of changes. That record shows the order of commits, so the pipeline no longer has to guess it from `updated_at`.

### Contrasting Cases

| Case | What happens | Row missed by a plain cursor? | Why |
| --- | --- | --- | --- |
| **Slow commit, fast neighbour** | A stamps, B stamps and commits, poll, A commits | Yes | The cursor passed A's stamp while A was invisible |
| **Same stamps, lucky timing** | No poll runs between B's commit and A's commit | No | The next poll sees both rows together |
| **App-assigned time** | Python sets `updated_at`, then does slow work before committing | Possible | The stamp still precedes visibility |
| **Non-example: rollback** | A stamps, then runs `ROLLBACK` | No | The change never happened |
| **Non-example: hard delete** | A row is removed with `DELETE` | A different failure | No row remains to return, so the sink keeps a ghost row at any $L$ |

The first two rows explain why this bug passes simple tests. The same transactions can succeed or fail depending only on *when the poll runs*.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, draw two transactions and two polls so that one row is missed forever. Explain the miss in two sentences.

> [!check]- Answer & Why  
> The order must be: A stamps, B stamps later, B commits, **poll**, A commits, **poll**.
>
> The first poll moves the cursor to B's stamp while A's row is invisible. When A's row appears, its stamp is behind the cursor, so the query excludes it. It stays excluded unless the row is changed again.

> [!question] 2. Discrimination  
> Which of these can a lookback help with?
>
> - (a) A cancelled order is removed with `DELETE`.
> - (b) A price changes from 10 to 12 to 15 between two polls, and the sink never sees 12.
> - (c) A stock update is stamped, stays uncommitted through a poll that reads newer rows, then commits.

> [!check]- Answer & Why  
> **Only (c)**, and only if the delay is covered by $L$.
>
> (a) is a hard delete: reading further back cannot return a row that no longer exists. (b) is a collapsed intermediate state: the table now holds only 15, so re-reading it cannot recover 12.

> [!question] 3. Novel transfer  
> A support system feeds new messages to an embedding retrieval index. It polls with `WHERE message_id > last_id`. The database hands out `message_id` from an increasing counter **at the moment of insert**. There is no timestamp. Can a message be skipped? Give a timeline and judge the fix "re-read the last 100 IDs".

> [!check]- Answer & Why  
> **Yes.** A takes ID 500, B takes ID 501, B commits, the poller reads 501 and saves it, then A commits. ID 500 is now behind the cursor.
>
> The counter value is assigned before commit, just like a timestamp. Re-reading 100 IDs is a lookback measured in IDs. It fails if more than 100 newer IDs are handed out before A commits, and it causes re-reads.
>
> A gap in the IDs does not prove a miss, because a rolled-back insert can leave a number unused.

> [!question] 4. Spiral link: transactions  
> A colleague says, "Let the poller read order 101 before A commits, and nothing will be late." Why is that a bad trade?

> [!check]- Answer & Why  
> A might still run `ROLLBACK`. The sink would then report a $250 payment that never happened in the source. Atomicity includes the guarantee that a transaction's changes take effect together or not at all.
>
> Hiding uncommitted changes is correct database behaviour. The faulty part is the poller's assumption that stamp order matches visibility order.

### Retention Anchors

**Primitives**

- **Stamp before commit:** `updated_at` is chosen while the transaction is still open.
- **Commit visibility order:** readers see changes when they commit, whatever their stamps say.
- **Lookback:** start each run at the saved time minus $L$.

**Causal chain**

- A commits late → a poll reads newer stamps → the cursor passes A's stamp → A becomes visible behind it → A is silently skipped.
- Larger $L$ → longer delays tolerated → more re-reads on the source and at the sink.

**Refuted**

- "A larger `updated_at` committed later." Stamps do not record commit order.
- "A few minutes of lookback is a guarantee." It holds only while delay plus run time stays within $L$.
- "Matching row counts mean matching data." A missed update leaves the count unchanged.
- "Lookback catches deletes." A deleted row cannot be re-read.
