## Chapter 1 Synthesis: The Naive Pipeline and the Source It Hurts

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SRC["Shop database serves transactional work"]
    NEED["Consumers need fresh, complete, correct data"]
    DIRECT["Large analytical reads on the shop database"]
    SLOW["Checkout slows or stalls"]
    PIPE["Pipeline copies data to a separate sink"]
    FULL["Full-copy refresh"]
    PUB["Build privately, check, publish atomically"]
    POLL["Incremental polling with a cursor"]
    HOLD["Locking reads and long transactions"]
    SAFE["Keyset paging, matching index, small batches, short transactions"]
    DEL["Hard delete leaves a ghost row"]
    LATE["Late commit leaves a missing row or stale value"]
    BETWEEN["Version between polls is never seen"]
    SOFT["Soft delete"]
    BACK["Lookback L"]
    FAN["Join fan-out in the load repeats a key"]
    CHECK["Invariants and reconciliation"]
    FIX["Find the cause, then repair the sink"]

    SRC --> DIRECT
    NEED --> DIRECT
    DIRECT -->|"shared resources"| SLOW
    DIRECT -->|"motivates"| PIPE
    PIPE --> FULL
    FULL --> PUB
    FULL -->|"table grows too large for the freshness target"| POLL
    POLL -->|"if it claims rows or stays open"| HOLD
    HOLD -->|"writers queue"| SLOW
    SAFE -.->|"limits source harm"| POLL
    POLL --> DEL
    POLL --> LATE
    POLL --> BETWEEN
    SOFT -.->|"keeps the removal visible"| DEL
    BACK -.->|"covers bounded delay"| LATE
    DEL --> CHECK
    LATE --> CHECK
    FAN --> CHECK
    CHECK -->|"detects only"| FIX
```

### Side-by-Side Discrimination Table

| Confusable pair | First one | Second one | Failure if you mix them up |
| --- | --- | --- | --- |
| **Full refresh** vs **incremental polling** | Use when the table is small enough and the delay is acceptable. Deleted rows disappear on the next publish. | Use when recopying everything costs too much. Reads only rows that appear changed. | Polling is adopted for speed, and deletes and late commits are silently lost. |
| **Atomic publish** vs **fresh data** | Readers see a whole old copy or a whole new one. | The copy reflects recent source changes. | A complete but hours-old copy is trusted as current. |
| **Writers queue** vs **writers crowd** | A locking read holds rows, so conflicting writes wait. | Heavy or frequent reads compete for shared resources. | Removing locks is expected to fix load from constant full scans. |
| **Short transaction** vs **index** | Reduces how long claims are held. | Reduces the search work needed to find rows. | An index is added while slow work still happens before `COMMIT`. |
| **Keyset** vs **`OFFSET`** | Resumes after a known position. Use it on changing data. | Skips a number of rows. It is only safe if the earlier rows cannot shift. | Rows are skipped when earlier rows move. |
| **Tie-breaker** vs **lookback** | Separates rows that share an `updated_at`. | Re-reads older times to catch late commits. | The unique key is expected to catch a row that commits behind the cursor. |
| **Hard delete** vs **soft delete** | The row is gone, so polling returns nothing. | The row stays, marked, with a new `updated_at`. | Ghost rows stay in the sink, or consumers treat marked rows as live. |
| **Stale value** vs **unseen intermediate version** | The sink disagrees with the current source. | A past version came and went between polls. | A current-state comparison is expected to recover history. |
| **Count check** vs **key-set check** | Compares how many rows there are. | Finds missing, extra and repeated keys. | Offsetting errors pass as healthy. |
| **Key-set check** vs **value comparison** | Shows which records exist. | Shows whether the compared columns agree. | Matching keys hide a wrong price or status. |

### Interleaved Practice Set

> [!question] Problem 1: The growing catalog  
> A pipeline fully refreshes a product table of 3,000,000 rows at 5,000 rows per second. A run starts every 30 minutes, reads the source as of its start, and publishes atomically at the end.
>
> 1. How old can the published data get in normal operation?
> 2. What happens if the table grows to 12,000,000 rows at the same speed?
> 3. A teammate says, "Switch to polling on `updated_at` and everything gets better." What must you check first?

> [!check]- Answer & Why
>
> 1. The run takes $3{,}000{,}000 / 5{,}000 = 600$ seconds, or **10 minutes**. Just before a new copy publishes, readers see data read 30 minutes plus 10 minutes earlier, so up to about **40 minutes** old.
> 2. The run takes $12{,}000{,}000 / 5{,}000 = 2{,}400$ seconds, or **40 minutes**. That is longer than the 30-minute gap, so runs overlap or must be skipped. Atomic publish protects readers from half a copy, but it does not make the copy fresh.
> 3. Check at least these:
>    - Does **every** write set `updated_at`?
>    - Are rows hard-deleted? If so, polling leaves ghost rows.
>    - Can transactions commit late? If so, the cursor can pass them.
>    - Is there a matching index so polls do not scan the whole table?

> [!question] Problem 2: Who gets copied?  
> A poller pages by `(updated_at, id)` with no lookback. Its saved cursor is `(10:00:05, 42)`. Before the next poll, these changes commit:
>
| id | `updated_at` | When it committed |
| --- | --- | --- |
| 57 | 10:00:05 | after the last poll |
| 40 | 10:00:05 | after the last poll |
| 50 | 10:00:02 | 10:00:08, after the last poll |
>
> Which rows does the next poll read? Would a 30-second lookback change that, and what new duty does it create for the sink?

> [!check]- Answer & Why  
> The next poll reads **only id 57**, because `(10:00:05, 57)` comes after the cursor.
>
> Ids 40 and 50 are **behind** the cursor. Id 40 ties on time but has a smaller id. Id 50 has an older stamp. The tie-breaker orders tied rows, but it cannot make a late commit appear ahead of a position already passed.
>
> With a 30-second lookback, the run starts from 09:59:35 and reads all three, assuming commit delay plus run time stays within 30 seconds.
>
> Some rows will now be read again, so the sink must **upsert by key**. Appending them would create repeated keys.

> [!question] Problem 3: The helpful indexer  
> To keep product search current, a new job runs every 2 seconds. It selects changed products with `FOR UPDATE`, calls an embedding service for each one, and then commits. The 2,000,000-row table has no index on `updated_at`. Price updates and checkout begin to stall.
>
> Name each source of harm and the change that addresses it.

> [!check]- Answer & Why
>
| Harm | Why | Change |
| --- | --- | --- |
| Writers queue | `FOR UPDATE` claims the rows until the transaction ends. | Use a plain read, since the job does not modify these rows. |
| Long-running transaction | Embedding calls happen before `COMMIT`. | Read a small batch, end the source transaction, then embed. |
| Heavy search work | Each poll scans the table. | Add an index on `(updated_at, id)` and page by the same columns. |
| Constant load | 30 polls per minute × 2,000,000 rows is 60,000,000 rows examined per minute. | The index cuts this sharply. Also poll only as often as freshness requires. |
>
> No single change fixes all of these. After embedding, write the results and the cursor to the sink **together**, so a crash cannot advance the cursor past unwritten rows.

> [!question] Problem 4: Four equals four  
> A check uses a cut-off of 09:00 and finds these keys. Key 104 was created in the source at 09:03.
>
| Source | Sink |
| --- | --- |
| 101, 102, 103, 104 | 101, 102, 102, 105 |
>
> Both sides show four rows. Which findings are real violations, what could explain each, and what can this check still not see?

> [!check]- Answer & Why
>
> - **103 is missing from the sink.** A late-committing insert behind the cursor is one possible cause.
> - **102 appears twice.** Join fan-out in the load, or appending on a re-read, could cause this.
> - **105 exists only in the sink.** A hard delete that polling never saw is one possibility.
> - **104 is not yet a violation.** It was created after the cut-off. Recheck it after a later run.
>
> The causes are only **hypotheses**, so investigate before repairing. A key check also cannot see that key 101 might hold an old price. That needs a value comparison on the columns that matter.

### Novel Transfer Challenge

> [!question] The ward assistant  
> A hospital assistant answers, "Which medication orders are active for this bed?" It searches a copy of the orders table.
>
> - The copy is updated every 5 minutes by polling `updated_at > last_seen`.
> - Cancelling an order **deletes** its row.
> - A review screen stamps `updated_at` when opened, keeps the transaction open for up to 20 minutes, then commits.
> - A nightly job compares row counts.
> - The table holds only 3,000 active orders and can be copied at 1,500 rows per second.
> - Answers must be no more than 2 minutes behind **committed** changes.
>
> List the ways the assistant can be wrong. Then propose the simplest design that meets the requirement, and state what it still cannot promise.

> [!check]- Answer & Why  
> **Ways it can be wrong**
>
> - **Cancelled orders stay active**, because a deleted row is never returned by the poll.
> - **New orders or edits can be skipped permanently**, because they commit with a stamp behind the cursor.
> - **It is too slow**, since a 5-minute gap already breaks the 2-minute limit.
> - **Tied timestamps can be skipped**, because `>` uses time alone.
> - **The nightly check can pass while data is wrong.** One ghost row and one missing row cancel out, and a wrong dose does not change the count.
> - **The open review transaction can block writers** to any rows it has claimed.
>
> **Simplest design: a frequent full refresh**
>
> - A copy takes $3{,}000 / 1{,}500 = 2$ seconds.
> - Start one every 60 seconds, so the data is at most about 62 seconds behind commits in normal operation.
> - Read with a plain, short query, build privately, check, then publish atomically.
> - Deletes disappear, and late commits are picked up by the next run after they become visible. No cursor or lookback is needed.
> - Alert on failed runs and on the age of the last successful publish. The assistant should show that age, or refuse to answer when it exceeds 2 minutes.
> - Reconcile keys **and** values such as dose and status, using a cut-off and a recheck.
> - Shorten the review transaction, so people can view an order without holding it open.
>
> **What it still cannot promise**
>
> - It does not show changes that are still uncommitted.
> - It can lag behind the source by about a minute, so anyone about to give a medication should confirm in the source system.
> - It keeps no history of versions that appeared and vanished between runs.
> - Data checks alone cannot show that the reads leave the source unharmed. Measure source load and write waits as well.
>
> **The lesson:** incremental polling is not automatically the more advanced choice. For a small table, a full refresh removes whole classes of failure.
