## Commit Data and Progress Together

### Advance Organizer

**Goal.** Take any loader, stop it at every possible point, predict whether rows are lost or counted twice after restart, and then close the gap.

**The incident.** An orders loader once doubled revenue after a retry. An engineer "fixed" it by saving the loader's progress *before* writing the data. The duplicates stopped. Weeks later, finance found orders missing from the dashboard, with no error anywhere.

**Words used here**

- A **loader** is the program that copies rows from a source to a **sink** (the destination).
- Its **cursor**, here also called the **bookmark**, records the last row it has handled. This is the polling cursor on `(updated_at, order_id)`, not the database cursor object in Python.
- A **crash** means the process stops at once. Its memory is gone and none of its remaining code runs.
- A change is **durable** when it survives that crash.

**Refreshers**

- From *Changing Data Inside Transactions*: `COMMIT` makes all of a transaction's changes permanent together, and `ROLLBACK` discards them all.
- From *Version Guards and Tombstones*: a conditional upsert changes a stored row only when the incoming per-key version is newer, and a tombstone remembers that a key was deleted.

**Use this procedure** whenever a job writes results and also remembers how far it got: polling loaders, backfills and feature jobs.

> [!question] Entry Prediction  
> The sink holds order 100 ($50). The loader fetches orders 101, 102 and 103 ($40, $25, $35). It saves the bookmark "103", and the machine loses power before the rows are committed. The loader restarts and runs normally. What revenue does the dashboard show?
>
> A. $150 B. $250 C. $50 D. The loader raises an error

> [!check]- Answer & Why  
> **C, $50.** The bookmark says 101 to 103 are done, so the loader asks only for rows after 103. The rows existed only in an unfinished write, which the database discarded. Nothing fails and nothing retries them. They stay missing unless one of those orders is updated again or someone repairs the sink.

### Conceptual Why + Worked Example

#### Crash-point analysis

**Crash-point analysis** means examining what is left behind if the process dies between any two steps, and what the restart then does with it.

Only durable steps change what a crash leaves behind. Fetching rows into a Python list is not durable. So you do not need to examine every line of code:

1. **List the durable steps** in order: each commit and each file save.
2. **Mark the crash points**: before the first, between each pair and after the last. With $n$ durable steps, there are $n+1$ saved states to examine.
3. **Write down the saved state** at each point: what the sink holds and what the bookmark says.
4. **Run the restart on paper**: what gets fetched, what gets written, and whether the result is correct, lossy or duplicated.

#### Order 1: bookmark first, then data

Two durable steps give three states. The correct final revenue is $150.

| Crash point | Sink holds | Bookmark | Restart does | Final revenue |
| --- | --- | --- | --- | --- |
| Before either | 100 | 100 | Fetches 101–103 | $150, correct |
| **Between** | 100 | **103** | Fetches nothing | **$50, loss** |
| After both | 100–103 | 103 | Fetches nothing | $150, correct |

Saving the bookmark first is **not** a safe order. It prevents duplicates by allowing loss.

#### Order 2: data first, then bookmark

| Crash point | Sink holds | Bookmark | Restart, plain append | Restart, keyed upsert |
| --- | --- | --- | --- | --- |
| Before either | 100 | 100 | $150, correct | $150, correct |
| **Between** | 100–103 | **100** | **$250, duplicates** | $150, correct |
| After both | 100–103 | 103 | $150, correct | $150, correct |

In the middle row, the restart fetches 101 to 103 again. An append-only load adds another $100. A version-guarded upsert finds the same keys at the same versions and changes nothing.

So **data first with an idempotent write is a correct design**. It gives at-least-once delivery, and replay safety absorbs the repeats. Bookmark first cannot be rescued this way, because an idempotent write cannot repair a row that is never sent again.

#### Why two quick commits are not one

"The second commit runs immediately, so the gap hardly exists." The gap is small, but it is real.

As an illustration, suppose a loader runs one batch per second, the gap lasts 5 ms, and one crash per day arrives at a random moment. The expected number of crashes landing in the gap over a year is:

$$
365 \times \frac{5}{1000} = 1.825
$$

A window that is open for 0.5% of the time will eventually be hit. Shrinking it changes how often the failure happens, not whether it can.

#### Closing the gap

An **atomic data-and-cursor commit** writes the batch *and* the new bookmark inside **one transaction in one database**. There is now one durable step, so there are only two saved states.

```mermaid
flowchart TB
    subgraph TWO["Two commits: three saved states"]
        a1["Old rows, old bookmark"] -->|"COMMIT rows"| a2["New rows, OLD bookmark"]
        a2 -->|"COMMIT bookmark"| a3["New rows, new bookmark"]
    end
    subgraph ONE["One transaction: two saved states"]
        b1["Old rows, old bookmark"] -->|"COMMIT both"| b2["New rows, new bookmark"]
    end
```

This requires moving the bookmark out of its separate file and into a table in the sink database. A file cannot join a database transaction.

#### The complete loader

Save this as `loader.py`. A list stands in for the source database so that you can run it alone.

```python
import os
import sqlite3

# isolation_level=None: Python adds no BEGIN of its own. We control transactions.
sink = sqlite3.connect("analytics.db", isolation_level=None)
sink.executescript("""
CREATE TABLE IF NOT EXISTS orders (
    order_id INTEGER PRIMARY KEY, amount_cents INTEGER NOT NULL,
    updated_at TEXT NOT NULL, version INTEGER NOT NULL);
CREATE TABLE IF NOT EXISTS load_progress (   -- the bookmark lives WITH the data
    loader TEXT PRIMARY KEY, updated_at TEXT NOT NULL, order_id INTEGER NOT NULL);
INSERT OR IGNORE INTO orders VALUES (100, 5000, '2026-12-21T10:00:00Z', 1);
INSERT OR IGNORE INTO load_progress VALUES ('orders', '2026-12-21T10:00:00Z', 100);
""")

SOURCE = [
    {"order_id": 101, "amount_cents": 4000, "updated_at": "2026-12-21T10:01:00Z", "version": 1},
    {"order_id": 102, "amount_cents": 2500, "updated_at": "2026-12-21T10:02:00Z", "version": 1},
    {"order_id": 103, "amount_cents": 3500, "updated_at": "2026-12-21T10:03:00Z", "version": 1},
]

UPSERT = """
INSERT INTO orders (order_id, amount_cents, updated_at, version)
VALUES (:order_id, :amount_cents, :updated_at, :version)
ON CONFLICT (order_id) DO UPDATE SET
    amount_cents = excluded.amount_cents,
    updated_at = excluded.updated_at,
    version = excluded.version
WHERE excluded.version > orders.version
"""

def crash_point(name):
    if os.environ.get("CRASH_AT") == name:
        os._exit(1)   # dies at once: no except, no finally

def fetch_after(bookmark, limit):
    # Stands in for: WHERE (updated_at, order_id) > (?, ?)
    #                ORDER BY updated_at, order_id LIMIT ?
    return [r for r in SOURCE if (r["updated_at"], r["order_id"]) > bookmark][:limit]

def load_one_batch():
    bookmark = sink.execute(
        "SELECT updated_at, order_id FROM load_progress WHERE loader = 'orders'"
    ).fetchone()
    batch = fetch_after(bookmark, limit=3)   # read BEFORE BEGIN: keeps the transaction short
    if not batch:
        return
    crash_point("A_fetched")

    sink.execute("BEGIN")
    try:
        for row in batch:
            sink.execute(UPSERT, row)        # safe if a row arrives again
        crash_point("B_rows_written")
        last = batch[-1]                     # the last row actually handled, not "now"
        sink.execute(
            "UPDATE load_progress SET updated_at = ?, order_id = ? WHERE loader = 'orders'",
            (last["updated_at"], last["order_id"]),
        )
        crash_point("C_bookmark_written")
        sink.execute("COMMIT")               # the single durable step
    except Exception:
        sink.execute("ROLLBACK")             # for errors; after a crash the database discards
        raise
    crash_point("D_committed")

load_one_batch()
print(sink.execute("SELECT COUNT(*), SUM(amount_cents) FROM orders").fetchone())
```

#### Prove it by killing it

Delete `analytics.db` before each experiment. On macOS or Linux, run:

```bash
CRASH_AT=B_rows_written python3 loader.py   # dies and prints nothing
python3 loader.py                           # restart: (4, 15000)
```

| Crash point | Saved state after the crash | Restart does | Result |
| --- | --- | --- | --- |
| `A_fetched` | Old rows, old bookmark | Loads 101–103 | `(4, 15000)` |
| `B_rows_written` | Old rows, old bookmark | Loads 101–103 | `(4, 15000)` |
| `C_bookmark_written` | Old rows, old bookmark | Loads 101–103 | `(4, 15000)` |
| `D_committed` | New rows, new bookmark | Fetches nothing | `(4, 15000)` |

At `B` and `C`, statements had run but were not committed, so none of them became durable.

This also handles request-acknowledgement ambiguity. If a networked database drops the connection during `COMMIT`, you cannot tell whether it succeeded. Reconnect and read the bookmark. Because both changed together, it tells you which state you are in.

### Faded Example

A **backfill** loads historical rows that the live loader never covered. It walks orders by `order_id` up to a fixed `END_ID`, in chunks, with its own progress table so that it never moves the live bookmark.

> [!question] Fill the blanks  
> `fetch_history` returns rows with `after_id < order_id <= upto_id`, ordered by `order_id`. IDs can have gaps.
>
> 
>
```python
def backfill_chunk():
    (last_id,) = sink.execute(
        "SELECT order_id FROM backfill_progress WHERE job = 'history'").fetchone()
    chunk = fetch_history(after_id=last_id, upto_id=END_ID, limit=500)
    if not chunk:
        return False
    sink.execute(_____)                      # 1
    try:
        for row in chunk:
            sink.execute(UPSERT, row)
        sink.execute(
            "UPDATE backfill_progress SET order_id = ? WHERE job = 'history'",
            (_____,))                        # 2
        sink.execute(_____)                  # 3
    except Exception:
        sink.execute(_____)                  # 4
        raise
    return True
```
>
> 5: The process dies after the `UPDATE` but before blank 3 runs. Which rows does the restart fetch?

> [!check]- Answer & Why
>
> 1. `"BEGIN"`: opens one unit covering both the rows and the progress.
> 2. `chunk[-1]["order_id"]`: the last row you handled. `last_id + 500` is wrong because IDs have gaps, so a chunk of 500 rows can reach well past that number. `END_ID` would skip all remaining chunks.
> 3. `"COMMIT"`: makes rows and progress durable together.
> 4. `"ROLLBACK"`: discards both after an error and leaves the connection usable.
> 5. **The same chunk.** The uncommitted progress update was discarded along with the rows.
>
> If the live loader has already stored a newer version of an order, the version guard stops the backfill from overwriting it.

### Boundary Conditions & Failure Modes

#### When the guarantee disappears

| Situation | What goes wrong | Response |
| --- | --- | --- |
| Bookmark is in a file or another database | Two durable steps again | Move it into the sink database. If you cannot, write data first and make the write idempotent |
| **Autocommit** (each statement commits by itself) with no `BEGIN` | Every row and the bookmark commit separately | Open the transaction explicitly and test by killing the process |
| `COMMIT` inside the row loop | A crash leaves part of a batch | One commit per batch, after the bookmark update |
| Two copies of one loader run together | A slower copy can move the bookmark backward | Run one copy, or update the bookmark only if it still holds the value you read, and roll back otherwise |

#### What atomic commit does not fix

It guarantees that **your sink and your bookmark agree**. It does not guarantee that they agree with the source.

- **Late commit visibility.** A row stamped 10:02:30 can become visible after your bookmark has passed 10:03. You still need an overlap window, which deliberately rereads rows. Those rereads require the idempotent upsert.
- **Hard deletes.** Polling `updated_at` never returns a row that no longer exists, so the sink keeps a ghost row. You need soft deletes or key-set reconciliation.
- **Repeated delivery.** One transaction does not mean each row arrives exactly once. Overlap rereads and source updates still send a key again. Keep the version guard.
- **Wrong meaning.** Suppose the source starts sending dollars in `amount_cents`, so 4000 becomes 40. The type is valid, the row count matches, and the transaction commits the error faithfully. You need a check on the values themselves, run before the commit.

A renamed required field is different. If it makes your code raise or violates `NOT NULL`, the whole batch rolls back and the bookmark stays put. The pipeline visibly stalls instead of silently leaving a hole.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the running total  
> Payments are inserted once and never edited. They become visible in `payment_id` order, and there is no overlap window.
>
> 
>
```python
for p in batch:
    sink.execute("BEGIN")
    sink.execute("UPDATE daily_revenue SET cents = cents + ? WHERE day = ?",
                 (p["cents"], p["day"]))
    sink.execute("COMMIT")
sink.execute("BEGIN")
sink.execute("UPDATE load_progress SET payment_id = ? WHERE job = 'payments'",
             (batch[-1]["payment_id"],))
sink.execute("COMMIT")
```
>
> The batch holds payments of 1000, 2000 and 3000 cents for one day, whose total starts at 0.
>
> 1. How many saved states can a crash leave?
> 2. The process dies right after the second payment commits. What is the total after a successful restart?
> 3. Rewrite the structure.
> 4. A colleague then adds an overlap window. Is your rewrite still correct?

> [!check]- Answer & Why
>
> 1. There are four durable steps, so **five** saved states.
> 2. **9000 cents, not 6000.** The first run added $1000 + 2000$. The bookmark never moved, so the restart added $1000 + 2000 + 3000$. Addition is an increment, so replaying it changes the result.
> 3. Use one `BEGIN` before the loop, then all the additions, then the bookmark update, then one `COMMIT`. Catch errors with `ROLLBACK` and re-raise. A crash now leaves either nothing or all of the batch.
> 4. **No.** The overlap deliberately returns payments that were already committed, and the increment adds them again. Upsert one row per `payment_id`, then compute the day's total with `SUM` over those rows. Atomicity handles crash replay, not intentional rereads.

> [!question] Problem 2: transfer to embedding retrieval  
> A job polls `products` and writes each description's embedding (a list of numbers used to search by meaning) to a **separate search index service**. The bookmark is in your own database. The service cannot join your transaction. It does support "write by `product_id` only if the version is newer."
>
> 1. What order and what kind of write do you use?
> 2. Walk the crash points.
> 3. A colleague proposes `BEGIN`, update the bookmark, call the service, `COMMIT`, and says it is atomic. Are they right?

> [!check]- Answer & Why
>
> 1. Write to the index with the version-guarded upsert, wait for it to confirm the write is stored, then commit the bookmark. Atomic commit is unavailable, so choose the order whose failure you can absorb: repetition rather than loss.
> 2. Crash before the index write: nothing changed, so the batch runs again. Crash between the index write and the bookmark commit: the batch is sent again and the version guard makes it harmless. This includes a partly written batch. Crash after the commit: the job continues from the new bookmark.
> 3. **They are not.** `ROLLBACK` cannot undo a call to another service. Their code cannot lose this batch if a failed call raises an error, because the bookmark commits only after the call succeeds. In effect, it is data first. It is still not atomic, and it holds a transaction open during a network call, which can block other writers. Call the service first, then run a short transaction for the bookmark.

### Retention Anchors

**Decision triggers**

- "This job writes results and remembers its progress": count the durable steps and walk $n+1$ states.
- "Data and bookmark can share a database": commit them in one transaction.
- "They cannot": data first, idempotent write, bookmark last.

**Invariants**

- The bookmark never claims more than the sink durably holds.
- With atomic commit, the sink and the bookmark move together.
- Idempotent writes stay, because atomic commit does not stop rereads.

**Error traps**

- "Bookmark first is safe because nothing duplicates." It can lose rows without an error.
- "The commits are back to back, so they act as one." A crash can land between them.
- "It is between `BEGIN` and `COMMIT`, so it is atomic." Only changes in that database are covered.
- "The transaction succeeded, so the data is right." All-or-nothing says nothing about meaning or completeness at the source.
